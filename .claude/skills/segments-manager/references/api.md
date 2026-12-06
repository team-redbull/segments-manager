# Segments Manager API reference

Base: `$SEGMENTS_MANAGER_URL` (in-cluster `http://segments-manager.segments-manager.svc.cluster.local:8000`, local dev `http://localhost:8000`).
Writes need `-H "Authorization: Bearer $SEGMENTS_MANAGER_API_TOKEN"`. The live schema is at `/openapi.json`; when it disagrees with this file, trust the live schema and note the server's version from `/api/health`.

## Contents
1. Shared conventions
2. Layer 3 segments: reads, create, allocate, release, manual edits, delete
3. Layer 2 storage arrays
4. Sites, stats, health, exports
5. Client snippets (curl, httpx, Temporal activity pattern)

---

## 1. Shared conventions

- Every request model uses `extra="forbid"`, so an unknown field returns 422. This catches stale callers sending `owner`, `type` on create, `site` on release, and similar.
- CIDRs must be **strict network addresses** (`192.10.1.0/24`, not `192.10.1.5/24`) and IPv4, with a mask between /16 and /31.
- Cluster names allow `[A-Za-z0-9_.-]`, max 100 chars. EPG names allow `[A-Za-z0-9_./-]`, max 64. VLANs run 1–4094.
- Site names come from the `SITE_NETWORKS` keys (`GET /api/sites`). Matching is case-insensitive; the configured spelling is stored.
- A segment as served (list/search/by-segment):

```json
{
  "_id": "665f...",            // internal; never send it back
  "site": "site1",
  "vlan_id": 120,
  "epg_name": "EPG_HC_120",
  "segment": "192.10.12.0/24",
  "dhcp": true,
  "status": "Allocated",       // "Available" | "Allocated"
  "type": "HC",                // null while Available
  "cluster_name": "ocp4-prod-a", // null while Available; a LIST for type UPI
  "allocated_at": "2026-11-02T09:14:03.120000"
}
```

## 2. Layer 3 segments

### Reads

```bash
# all Allocated HC segments, bypassing the 60s cache
curl -s "$URL/api/segments" --get -d status=Allocated -d type=HC -d fresh=true
# one segment by CIDR (URL-encode the slash)
curl -s "$URL/api/segments/by-segment" --get --data-urlencode segment=192.10.12.0/24
# fuzzy search (substring, case-insensitive; a numeric q also matches vlan_id exactly)
curl -s "$URL/api/segments/search" --get -d q=ocp4-prod -d status=Allocated
```

`GET /api/segments` returns a bare JSON array. Filters: `site`, `status`, `type` and nothing else. A `type` filter never matches an Available segment, because those have no type.

To answer "which segment does cluster C hold as type T at site S":

```python
rows = get("/api/segments", params={"status": "Allocated", "type": T, "site": S, "fresh": "true"})
def holds(row, c):
    cn = row.get("cluster_name")
    return c in cn if isinstance(cn, list) else cn == c
hits = [r for r in rows if holds(r, C)]   # expect 0 or 1 for non-UPI types
```

### Create (`POST /api/segments`)

```json
{"site": "site1", "vlan_id": 120, "epg_name": "EPG_HC_120", "segment": "192.10.12.0/24", "dhcp": true}
```
- 200 returns `{"message": "Segment created", "id": "<oid>"}`.
- 400 if: the site is unknown; the CIDR is malformed or not a strict network; it is outside the site pool (and not an exact `pool-exceptions` entry); the mask is outside /16–/31; it falls in a reserved range; it overlaps an existing segment; the VLAN already exists at the site; the EPG already exists at the site.
- 422 for an extra field (e.g. `type`) or an out-of-range VLAN.
- It is **not idempotent**: a retry after a lost response gets 400. The workflows `create_segment` activity handles this. On 400/409/422 it GETs `by-segment`: if site/vlan/epg match, it counts as success; if they differ, it is a conflict. Copy that pattern.

`POST /api/segments/bulk` takes a JSON list of the same objects. It returns 200 `{"message": "Created N segments", "created": N, "errors": [..] | null}`, and business-rule failures are reported per row in `errors`. Schema validation runs on the whole body first, so a single row with an extra field or an out-of-range VLAN makes the **entire** request a 422 and nothing is created. An empty list is a 400.

### Allocate (`POST /api/segments/allocate`)

```json
{"cluster_name": "ocp4-prod-a", "site": "site1", "type": "HC"}
```
- 200 returns `{"vlan_id": 120, "segment": "192.10.12.0/24", "epg_name": "EPG_HC_120", "site": "site1", "type": "HC", "cluster_name": "ocp4-prod-a", "allocated_at": "..."}`.
- It is idempotent per (cluster_name, site, type). If the cluster already holds that type at that site, you get the same segment back. One cluster can hold several types at a site (e.g. MCE + HC).
- It is atomic (`find_one_and_update`): two concurrent callers never get the same segment.
- `type: "UPI"` takes a **fresh** segment and stores `["ocp4-prod-a"]`. It never joins an existing UPI segment; use `PUT /clusters` for that.
- 400 for an unknown site or a bad cluster name. 422 for a missing or invalid type.
- **503** with `detail: "No available segments for site: site1"` means no segment at the site has status exactly `Available`. A MongoDB outage surfaces as a **500** instead (`"Internal server error: …"`). See the status table in SKILL.md.

### Release (`POST /api/segments/release`)

```json
{"segment": "192.10.12.0/24"}
{"segment": "192.10.40.0/24", "cluster_name": "ocp4-upi-b"}   // UPI only: remove one cluster
```
- It sets `status=Available` and clears `type` and `cluster_name`. **`allocated_at` is left as it was**, so on an Available segment it is the time of the *last* allocation. There is no `released_at`.
- Possible 200 `message` values: `"Segment released successfully"`, `"Segment already released"`, `"Cluster X released from segment"` and `"Cluster X already released from segment"`.
- A UPI segment becomes Available when its last cluster is pulled.
- 404 for an unknown CIDR. 400 if `cluster_name` is sent for a non-UPI segment. 422 if `site` or `type` is sent.
- It does **not** check ownership. Without `cluster_name`, it frees the segment no matter who holds it. A caller that must not free someone else's segment has to re-read first (release-segment does), which leaves a small race window.

### Manual allocation edit (`PUT /api/segments/clusters`)

```json
{"segment": "192.10.12.0/24", "cluster_name": "ocp4-prod-a", "type": "HC"}
{"segment": "192.10.40.0/24", "cluster_name": ["ocp4-upi-a", "ocp4-upi-b"], "type": "UPI"}
{"segment": "192.10.12.0/24", "cluster_name": null}     // release; type must be absent
```
- `type` is required when assigning a cluster and forbidden when releasing.
- A list is allowed only with `type: "UPI"`, and it **replaces** the current list. To add a cluster, GET the current list, append, and PUT.
- This route is how UPI sharing is managed by hand.

### DHCP flag (`PATCH /api/segments`)

`{"segment": "...", "dhcp": false}` changes the only in-place-editable field. Everything else is immutable; to change it, delete and recreate.

### Delete (`DELETE /api/segments?segment=<cidr>`)

The segment must be Available; deleting an Allocated one is a 400. A success returns `{"message": "Segment deleted"}`.

## 3. Layer 2 storage arrays

Vendor profiles live in `src/config/constants.py` (`LAYER2_VENDOR_PROFILES`); today it holds only `PowerFlex`, with 4 networks, /16 each, /24 per cluster. Never hard-code 4, /16 or /24 in a client; read them from the array.

### Create an array

```json
POST /api/layer2-segments
{"vendor": "PowerFlex", "site": "site1", "storage_name": "pflex-s1-01",
 "networks": [{"vlan_id": 7,   "segment": "10.1.0.0/16"},
              {"vlan_id": 42,  "segment": "10.2.0.0/16"},
              {"vlan_id": 108, "segment": "10.3.0.0/16"},
              {"vlan_id": 215, "segment": "10.4.0.0/16"}]}
```
- 200 returns `{"message": "Storage array created", "array": {...}}`.
- 400 if: the network count or prefix is wrong for the vendor; a VLAN repeats within the array; a VLAN is already used by another array at the site; a network overlaps any other array's (at any site); the `storage_name` already exists. 422 for an unknown vendor or for `clusters`/`owner`. 409 `"Conflicts with a storage array created concurrently…; retry"` is a lost race; retry.
- **No site-pool check and no layer 3 check.** Layer 2 is independent of `SITE_NETWORKS` pools.

### Read

`GET /api/layer2-segments` returns a list of arrays. `GET /api/layer2-segments/by-storage-name?storage_name=` returns one array (404 if unknown). Shape:
```json
{"vendor": "PowerFlex", "site": "site1", "storage_name": "pflex-s1-01",
 "networks": [{"vlan_id": 7, "segment": "10.1.0.0/16"}, ...],
 "clusters": [{"cluster_name": "ocp4-prod-a", "allocated_at": "...",
               "segments": [{"vlan_id": 7, "segment": "10.1.2.0/24"}, {"vlan_id": 42, "segment": "10.2.2.0/24"}, ...]}],
 "status": "Allocated", "capacity": 253, "free": 252}
```
- `status`, `capacity` and `free` are derived: Allocated means at least one cluster is attached.
- Filter `cluster_name=` returns the whole array(s) that have that cluster attached.

### Attach / detach a cluster

```json
POST /api/layer2-segments/allocate
{"cluster_name": "ocp4-prod-a", "site": "site1", "vendor": "PowerFlex", "storage_name": "pflex-s1-01"}
→ {"vendor": "PowerFlex", "site": "site1", "storage_name": "pflex-s1-01", "cluster_name": "ocp4-prod-a",
   "allocated_at": "...", "segments": [{"vlan_id": 7, "segment": "10.1.2.0/24"}, ... 4 pairs]}

POST /api/layer2-segments/release
{"storage_name": "pflex-s1-01", "cluster_name": "ocp4-prod-a"}
```
- **allocate**:
  - It picks the lowest free offset within `LAYER2_CLUSTER_OFFSETS` (default 2–254) minus that array's `LAYER2_EXCLUDED_SEGMENTS`.
  - It is idempotent per (storage_name, cluster_name).
  - 400 when the site or vendor doesn't match the array. 404 for an unknown array. 503 `"Storage array '…' is full"` (not retryable).
  - 409 has two meanings:
    - `"Cluster X is already attached to PowerFlex array 'Y' … release it there first"` is permanent.
    - `"Concurrent allocation conflict; retry"` and `"Concurrent allocations on this storage array; retry"` are transient. The server already retried internally with jittered backoff, so retry a few more times with backoff.
- **release**:
  - It is idempotent: 200 `"Cluster X is not attached to 'Y'"` when there is nothing to do.
  - 404 for an unknown array. The freed offset becomes reusable.
- `DELETE /api/layer2-segments?storage_name=` is refused (400) while any cluster is attached.
- CSV: `GET /api/export/layer2-segments/csv?site=&status=` gives one row per array × cluster × VLAN.

## 4. Sites, stats, health, exports

- `GET /api/sites` returns `{"sites": ["site1", "site2", "site3"]}`.
- `GET /api/stats` returns `[{"site", "total_segments", "allocated", "by_type": {"HC": n, ...}}]`.
- `GET /api/health` returns `{"status": "healthy", "version": "v0.1.x", "sites": [...], "storage": "accessible", "total_segments", "sites_summary": {site: {total, allocated, available, utilization}}, ...}`. When Mongo is unreachable the ping raises and the endpoint returns **500**. It is also the k8s liveness/readiness/startup probe.
- Exports: `/api/export/segments/csv`, `/api/export/segments/excel` (both take `site`, `status`), `/api/export/stats/csv`.
- `GET /api/logs?lines=N` and `/api/logs/info` expose the service log file.

## 5. Client snippets

### curl (write)
```bash
curl -sS -X POST "$SEGMENTS_MANAGER_URL/api/segments/allocate" \
  -H "Authorization: Bearer $SEGMENTS_MANAGER_API_TOKEN" -H 'Content-Type: application/json' \
  -d '{"cluster_name":"ocp4-prod-a","site":"site1","type":"HC"}'
```

### Temporal activity pattern (matches `workflows/activities/segment_lifecycle/activities.py`)
```python
async with httpx.AsyncClient(base_url=settings.segments_manager_url, timeout=60, verify=False) as client:
    resp = await client.post("/api/layer2-segments/allocate", json=body,
                             headers={"Authorization": f"Bearer {settings.segments_manager_api_token}"})
detail = _detail(resp)  # resp.json().get("detail") — str for 4xx/5xx, list for 422
if resp.status_code == 200:
    return Layer2Allocation.model_validate(resp.json())
if resp.status_code in (401, 403):
    raise SegmentsManagerAuthError(...)            # non-retryable
if resp.status_code in (400, 404, 422):
    raise SegmentValidationError(detail)            # non-retryable
# Match the PERMANENT phrase; details embed cluster/array names, so a generic
# word like "retry" would also match a cluster called "retry-lab".
if resp.status_code == 409:
    if "is already attached to" in str(detail):
        raise ClusterOnAnotherArrayError(detail)    # non-retryable
    raise SegmentsManagerError(detail)              # retryable (concurrent-attach race)
if resp.status_code == 503:
    if "is full" in str(detail):
        raise ArrayFullError(detail)                # non-retryable
    raise SegmentsManagerError(detail)              # retryable (DB variant, router 503)
raise SegmentsManagerError(f"{resp.status_code}: {detail}")  # retryable
```
- Non-retryable means the exception type is listed in the activity's `RetryPolicy.non_retryable_error_types`, or it is raised as `ApplicationError(non_retryable=True)`. Follow whichever convention the target repo uses.
- After any write, read back (`by-segment`, or `by-storage-name`) and assert the state you expect. Fail with a dedicated "not confirmed" error if it doesn't match.
