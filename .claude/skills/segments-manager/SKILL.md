---
name: segments-manager
description: Segments Manager, team-redbull's FastAPI+MongoDB service that allocates VLAN/CIDR segments (layer 3) and PowerFlex storage-array subnets (layer 2) to OpenShift clusters per site, plus everything that calls it — the Temporal segment-lifecycle workflows (initialize/allocate/release-segment, add-server-to-mce INVENTORY lookup), cluster-navigator, ClickCluster-Navigator, Wingman, and the redbull-platform deployment. Use it whenever a task touches segments, VLANs, EPGs, allocate/release, segment types (MCE, HC, INVENTORY, PXE, UPI, HUB), layer2-segments/PowerFlex arrays, SITE_NETWORKS or SEGMENTS_MANAGER_URL/_API_TOKEN — writing a client or activity in another repo, debugging a failed segment workflow or API error, an ops task on a live instance, or changing the service's code. Use it even for casual asks like "allocate a vlan for ocp4-foo" or "why did release-segment fail".
---

# Segments Manager

Segments Manager hands out network segments to clusters. It is the system of record for **which VLAN + CIDR each cluster holds at each site**. It talks to MongoDB and nothing else — it never calls out. Everything else calls in.

- Repo: `team-redbull/segments-manager`; this skill lives in it at `.claude/skills/segments-manager/` and is kept in sync with the code (see the repo's `CLAUDE.md`). That `CLAUDE.md` holds the deep invariants; read it before changing the service's code.
- In-cluster URL: `http://segments-manager.segments-manager.svc.cluster.local:8000` (namespace `segments-manager`). An OpenShift Route (edge TLS) serves the UI externally.
- Live contract: `GET /openapi.json` and `/docs`. `GET /api/health` returns `version`. Deployed copies have lagged the repo by several versions, so when a live instance behaves differently from this file, check its version before assuming a bug.

## Mental model (get this right and most questions answer themselves)

**Layer 3 segments** (`/api/segments`, collection `segments`):
- A segment is `{site, vlan_id, epg_name, segment (CIDR), dhcp}` plus allocation state `{status, type, cluster_name, allocated_at}`.
- **The CIDR is the identity.** It is globally unique and immutable; reads/deletes take `?segment=<cidr>`, writes carry `segment` in the body. There are no `/{id}` routes; the Mongo `_id` appears in responses but is never accepted.
- **Two states only: `Available ⇄ Allocated`.** A new segment is born Available. No Locked state, no unlock, no firewall step (all removed).
- **`type` is allocation state, not identity.** An Available segment has `type: null`. Each site has ONE shared Available pool; `allocate` picks any Available segment at the site and stamps the requested type on it. So you cannot create a segment "as HC" (`type` on create → 422), and there is nothing to "convert".
- Types: `MCE | INVENTORY | HC | PXE | UPI | HUB`. There is exactly one `INVENTORY` (the `INVENTORY_REDFISH`/`INVENTORY_IPMI` split was reverted; those values now fail validation).
- **UPI is the only shared type**: its `cluster_name` is a JSON **list**; every other type's is a string. Any client reading `cluster_name` must accept both.
- Per site: VLAN ID unique, EPG name unique. Every CIDR must sit inside its site's `pool` from `SITE_NETWORKS` (or exactly equal a `pool-exceptions` entry).
- No VRF, no central IPAM. Do not introduce either.

**Layer 2** (`/api/layer2-segments`, collection `layer2_segments`) is a separate resource, independent of layer 3:
- One document per **storage array** (`storage_name` is the key). A PowerFlex array has exactly 4 networks, each a VLAN → /16.
- Attaching a cluster carves one /24 at the **same offset** from each of the 4 /16s, on the array's same VLANs (`10.1.N.0/24, 10.2.N.0/24, …`). So VLANs repeat across an array's clusters by design.
- A cluster can be on at most one array per vendor. There is no `owner` field (sending one → 422).
- Allocatable offsets come from `LAYER2_CLUSTER_OFFSETS` (default `2-254`). Per-array exclusions come from `LAYER2_EXCLUDED_SEGMENTS`.
- **No merged code calls layer 2 yet, but work is in flight.** Before writing layer 2 client code, search the workflows repo's branches *and* `.claude/worktrees/` for `layer2`/`pflex` work and build on what is there. As of 2026-12 there is an uncommitted allocate-pflex-segment workflow with no detach; see `references/consumers.md`.

## Endpoints at a glance

Reads are unauthenticated. **Every POST/PUT/PATCH/DELETE under `/api/` needs `Authorization: Bearer <API_TOKEN>`** (401 otherwise). There is no login and there are no cookies.

| Call | Purpose | Idempotent? |
|---|---|---|
| `GET /api/segments?site=&status=&type=&fresh=` | List segments. **No `cluster_name` filter** — an unknown param is silently ignored, so filter client-side. `fresh=true` drops the 60s server cache. | read |
| `GET /api/segments/search?q=&site=&status=` | Case-insensitive **substring** match on cluster name/EPG/CIDR (an exact match on VLAN if `q` is numeric). `q=ocp4-a` also matches `ocp4-ab`, so post-filter for an exact name. | read |
| `GET /api/segments/by-segment?segment=<cidr>` | One segment; 404 if unknown | read |
| `POST /api/segments` | Create `{site, vlan_id, epg_name, segment, dhcp?}` → Available | no: a second call gets 400 "already exists" |
| `POST /api/segments/bulk` | List of the above. If every row passes the schema: 200 `{created, errors[]}`, where business-rule failures are per row, so check `errors`. One schema-invalid row (extra field, bad VLAN) fails the **whole** batch with 422. | partial |
| `PATCH /api/segments` | `{segment, dhcp}` — the only editable field | yes |
| `PUT /api/segments/clusters` | Manual allocation edit `{segment, cluster_name, type}`. For UPI, a list **replaces** the whole list. Empty/omitted `cluster_name` releases (then `type` must be omitted). | yes |
| `DELETE /api/segments?segment=` | Delete an Available segment (400 if Allocated) | no |
| `POST /api/segments/allocate` | `{cluster_name, site, type}` → `{vlan_id, segment, epg_name, site, type, cluster_name, allocated_at}` | **yes, per (cluster, site, type)**: a repeat call returns the same segment |
| `POST /api/segments/release` | `{segment}` or, for UPI only, `{segment, cluster_name}`. Takes no site/type (422). | **yes**: an Available segment → 200 "already released" |
| `GET /api/sites`, `/api/stats`, `/api/health` | `{"sites": [...]}`; per-site counts; health + `version` | read |
| `GET /api/export/{segments/csv, segments/excel, layer2-segments/csv, stats/csv}` | Exports | read |
| `GET /api/layer2-segments?site=&status=&vendor=&storage_name=&cluster_name=` | Arrays, plus derived `status`, `capacity`, `free` | read |
| `GET /api/layer2-segments/by-storage-name?storage_name=` | One array | read |
| `POST /api/layer2-segments` | `{vendor, site, storage_name, networks:[{vlan_id, segment}]}` (no clusters) | no |
| `DELETE /api/layer2-segments?storage_name=` | 400 while any cluster is attached | no |
| `POST /api/layer2-segments/allocate` | `{cluster_name, site, vendor, storage_name}` → `{…, segments:[{vlan_id, segment}]}` | **yes, per (storage, cluster)** |
| `POST /api/layer2-segments/release` | `{storage_name, cluster_name}` | yes |

Allocate and release are POST on purpose (RPC actions). Don't "fix" them to PUT/PATCH. The old top-level `/api/allocate-segment`, `/api/release-segment`, `PUT /api/segments/type` and `/unlock` are gone (404).

Full bodies, response shapes and curl/httpx examples: **`references/api.md`**.

## Status codes, and what a client should do with them

This is where clients go wrong. Error bodies are FastAPI's `{"detail": ...}`: a string for 4xx/5xx raised by the service, and a list of field errors for 422.

| Code | Meaning | Retry? |
|---|---|---|
| 400 | Business-rule rejection: unknown site, bad CIDR, outside the pool, VLAN/EPG/CIDR already exists, overlap, delete of an allocated segment, layer 2 site/vendor mismatch with the array, layer 2 delete with clusters attached, `cluster_name` on release of a non-UPI segment | No: fix the input |
| 401 | Missing or wrong bearer token | No: config problem |
| 404 | Unknown CIDR / storage_name (or a removed route) | No |
| 409 | **Layer 2 only.** On allocate, either "is already attached to … array 'Y'" (permanent: release it there first) or "Concurrent allocation…; retry" (transient). On array create, "Conflicts with a storage array created concurrently…; retry" (transient). **Tell them apart by the permanent phrase.** | All except "is already attached to" |
| 422 | Schema rejection: unknown/extra field (`extra="forbid"` everywhere), bad `type`/`vendor` literal, a list `cluster_name` for a non-UPI type | No |
| 500 | `"Internal server error: …"`: anything unexpected, **including MongoDB being unreachable** (pymongo errors are not built-in `ConnectionError`/`OSError`, so they land here). Also, occasionally, a lost write race on release/update. | Yes, with backoff |
| 503 | Capacity: `"No available segments for site: X"` (no segment at that site has status exactly `Available`), or for layer 2 `"Storage array '…' is full"`. A rare `"Unable to connect to database…"` 503 exists, but it fires only on raw built-in socket errors. | Capacity: no, a human must free or add segments. The DB variant: yes. |

So a MongoDB outage looks like a **500** to clients, not a 503. The workflows `allocate_segment` activity maps every 503 to non-retryable `SegmentPoolExhaustedError`. That is right in practice, and the only hardening it needs is to treat the rare DB-variant 503 as retryable.

**Diagnosing "pool exhausted" when the pool now looks non-empty:**
- The 503 means that at that instant no site segment had status *exactly* `Available`.
- Releases (the release-segment workflows from the cluster-delete hook, or manual ones) refill the pool without anyone "adding" segments.
- The UI counts more rows as free than the allocator does: a missing status shows as Available, and the filter ignores case.
- Leftover `Locked` documents from before that state was removed are never migrated and never allocated.
- Check with `GET /api/segments?site=…&fresh=true`, grouped by exact `status`.

## Who calls it (summary — details in `references/consumers.md`)

- **workflows** (`team-redbull/workflows`, Temporal): the **only writer** in practice. That repo has its own `redbull-workflows` skill and `scripts/check_conventions.py`, which own its conventions (activity/interface pairing, where models and exceptions live). Follow them when writing code there.
  - `segment-lifecycle-worker` (namespace `redbull-workflows`, activity queue `segment-lifecycle-activity`) reads `SEGMENTS_MANAGER_URL` and `SEGMENTS_MANAGER_API_TOKEN`.
  - initialize-segment → `POST /api/segments`.
  - allocate-segment (HC only; a child of provision-cluster) → `/sites`, `/allocate`, read-back.
  - release-segment (HC only; triggered by the hostedclusters Argo PostDelete hook) → find allocation, delete the DHCP scope in dhcp_scope_manager, `/release`, read-back.
  - add-server-to-mce / publish-infraenv-to-pxe-server / remove-server-from-mce → `GET /api/segments?type=INVENTORY`, matched on `cluster_name == <MCE name>`.
- **cluster-navigator** collector: `GET /api/segments/search?q=<cluster>&status=Allocated`. Handles the UPI list form.
- **ClickCluster-Navigator**: `GET /api/segments?status=Allocated` + `/api/sites`. Assumes `cluster_name` is a string, which is safe only while `SEGMENT_TYPES` excludes UPI.
- **Wingman**: read-only lookups via `SEGMENTS_MANAGER_URL`.
- Operators call `POST /api/segments` or bulk-import through the web UI.

## Working in another repo against this API

1. Use the env names the platform already uses: `SEGMENTS_MANAGER_URL`, `SEGMENTS_MANAGER_API_TOKEN`. The worker's token must equal segments-manager's `API_TOKEN` (Secret `segments-manager-api-token`, key `api-token`).
2. Send only the documented fields; any extra field is a 422.
3. Lean on server idempotency (allocate, release, layer 2 attach/detach) for Temporal retries, but **read back** after a write when correctness matters. That is the workflows convention: confirm status, cluster, vlan and type.
4. Find "what does cluster X hold" with `GET /api/segments?status=Allocated&type=<T>&fresh=true`, then filter by exact `cluster_name` (string equality, or list membership for UPI). Avoid `search` for exact matching.
5. Map status codes per the table above. Never retry 400/401/404/422 forever. Retry 500 with backoff. Match `detail` on the *specific permanent phrase* (`"No available segments"`, `"is full"`, `"is already attached to"`), not a generic word like "retry", because details embed user-supplied names.
6. This file is a map, not the territory. When a fact here decides a diagnosis or a design (an error code, a field, a default), confirm it in the code first. Then fix this skill if it has drifted.

## Working on a live instance (ops)

- Reads need no token: `curl -s $URL/api/segments/by-segment --get --data-urlencode segment=192.10.1.0/24`. **Always URL-encode the CIDR**; the `/` breaks a hand-built query string.
- Writes change shared production state that workflows depend on. Show the exact request and get the user's confirmation before you send any POST/PUT/PATCH/DELETE to a non-local instance.
- Releasing a segment that still has a DHCP scope, or that a live cluster still uses, leaves dangling infra. The release-segment workflow deletes the DHCP scope first, so prefer triggering it over calling `/release` by hand.
- Never print, log or commit the API token or the Mongo URL (it embeds a password).

## Changing the service itself

Read the repo's `CLAUDE.md` first: it is long and authoritative on invariants. `references/developing.md` has the layering, test setup, and a **blast-radius table** of which consumer breaks when you change a field, status code, type or route. Check it before changing anything a client can see.
