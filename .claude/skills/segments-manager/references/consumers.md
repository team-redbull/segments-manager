# Who calls Segments Manager, and how it is deployed

All repos are in GitHub org `team-redbull` and are usually cloned side by side (siblings of the segments-manager checkout).

- Several local dirs are **branches of the same repo**, so check `git -C <dir> remote get-url origin` and the branch before you trust a dir as "current":
  - `redbull-platform*` → `team-redbull/redbull-platform`
  - `workflows-release-segment` → a stale clone of `team-redbull/workflows`
- Paths below are relative to each repo root. Line numbers drift; grep for the names instead.

## Contents
1. workflows (Temporal) — the only writer
2. Read-only consumers: cluster-navigator, ClickCluster-Navigator, Wingman
3. Release trigger: helm-charts-hostedclusters-setup
4. Deployment (redbull-platform)
5. Known gaps and drift (as of 2026-12)

---

## 1. workflows (`team-redbull/workflows`)

Settings are in `shared/settings/segment_lifecycle.py`:
- `SEGMENTS_MANAGER_URL` and `SEGMENTS_MANAGER_API_TOKEN` are required; local `.env.example` uses `http://localhost:8000` / `dev-token`.
- `DHCP_API_URL` / `DHCP_API_TOKEN` point at dhcp_scope_manager.

The client is in `activities/segment_lifecycle/activities.py`:
- It uses httpx with a 60s timeout and `verify=False`. Activities run on task queue `segment-lifecycle-activity` (`shared/consts.py`) with unbounded retries and backoff capped at 1 minute.
- 401/403 raise `SegmentsManagerAuthError` (non-retryable). Unclassified statuses raise `SegmentsManagerError` (retryable).

The models are in `shared/models/segment_lifecycle.py`:
- `SegmentType` enum = `MCE | HC | INVENTORY | PXE`. **No UPI or HUB.**
- `SegmentEntry.cluster_name: str | None`. **A UPI list would fail validation.**

| Activity | Call | Notes |
|---|---|---|
| `create_segment` | `POST /api/segments` | On 400/409/422, reads `by-segment`. If site/vlan/epg are the same, that is success (idempotent create); if they differ, `SegmentConflictError`. If the segment is missing, `SegmentValidationError`. |
| `get_valid_sites` | `GET /api/sites` | |
| `allocate_segment` | `POST /api/segments/allocate` | 503 → `SegmentPoolExhaustedError` (non-retryable, regardless of detail; a Mongo outage is a 500 and gets retried, so this is almost always a genuinely empty pool). 400/422 → `SegmentValidationError`. |
| `get_segment` | `GET /api/segments/by-segment` | 404 → `SegmentNotFoundError` |
| `get_inventory_segment` | `GET /api/segments?type=INVENTORY` | Exact `cluster_name == mce_cluster`, client-side. 0 hits → `InventorySegmentNotFoundError`; >1 → `AmbiguousInventorySegmentError`. Tolerates an `{"items": [...]}` wrapper. |
| `find_cluster_allocation` | `GET /api/segments?status=Allocated&type=T&fresh=true` | Exact match, client-side. >1 → `AmbiguousAllocationError` |
| `release_segment` | `POST /api/segments/release {segment}` | 200 counts as success, including "already released". 404/400/422 are non-retryable. A 500 is retried deliberately (lost race). |

### Workflows

Routes are in `workflow_domains/segment_lifecycle/router.py`, under `POST /workflows/segment-lifecycle/...` on the orchestrator API (`workflows-orchestrator-api.redbull-workflows.svc:8080`). Each start returns 202; a duplicate workflow id returns 409.

- **initialize-segment**
  - Queue `initialize-segment-workflow`, id `initialize-segment-<network>`. Routes `/initialize-segment` and `/initialize-segment/bulk`.
  - One step: `create_segment`. The body forbids `type`. The segment is Available immediately.
  - Operators POST the segment definition here instead of calling segments-manager directly, so creation is durable and visible in Temporal. Segments-manager used to call the orchestrator after creation; that direction was reversed and `WORKFLOWS_API_URL` was removed from the service.
- **allocate-segment**
  - Queue `allocate-segment-workflow`, id `allocate-segment-<TYPE>-<cluster>`. Body `{cluster, site, type=HC}`.
  - **HC only**; any other type fails `UnsupportedSegmentType`.
  - Steps: `get_valid_sites` (`UnknownSite`), then `allocate_segment`, then a `get_segment` read-back. The read-back must show Allocated with the same cluster, vlan and type, or the run fails `AllocationNotConfirmed`.
  - It runs as an awaited child of **provision-cluster** (`workflow_domains/cluster_lifecycle/provision_cluster.py`). Provision-cluster then writes `vlanId` + `dhcp_values` into the day1 cluster file, opens an MR, waits for the merge and registers day2.
  - The DHCP scope itself is created later by Crossplane (provider-http → dhcp_scope_manager), not by this workflow.
- **release-segment**
  - Queue `release-segment-workflow`, id `release-segment-<TYPE>-<cluster>`. Body `{cluster, type}`, HC only. Design doc: `docs/design/release-segment.md`.
  - Steps:
    1. `find_cluster_allocation`. If nothing is found, the run completes with `released=false`.
    2. The DHCP scope at `GET /api/v1/scopes/{network}` on dhcp_scope_manager is deleted and read back. If it is still present, the run fails `DhcpScopeStillPresentError`.
    3. The segment is re-read with `get_segment`. Another cluster as holder → `AllocationOwnerMismatchError`; already Available → success. Then `release_segment` runs.
    4. Read back: the run requires Available with `cluster_name` and `type` both null, or it fails `ReleaseNotConfirmedError`.
  - It never sends `cluster_name` on release. That field is UPI-only server-side, not an ownership guard; ownership is the client-side re-read in step 3.
- **Server lifecycle: add-server-to-mce, publish-infraenv-to-pxe-server, remove-server-from-mce (best effort)**
  - Each calls `get_inventory_segment` on the segment-lifecycle activity queue and re-checks `cluster_name == mce_cluster` (`InventorySegmentMismatchError`).
  - They use the segment's VLAN for NMStateConfig and its `site` to pick the PXE VM.
  - **The MCE name must equal the `cluster_name` its INVENTORY segment was allocated to** (`shared/settings/server_lifecycle.py`). `install-server` is the older name of this flow and survives only in stale clones.

### Debugging a failed segment workflow
1. Open the run in the Temporal UI and find which activity failed and with which error class. The error class names above map 1:1 to a cause.
2. Reproduce the read side without a token:
   - `GET /api/segments/by-segment?segment=…` shows the segment's real state.
   - `GET /api/segments?status=Allocated&type=HC&fresh=true` shows what the cluster holds.
   - `GET /api/health` returns the server version and whether Mongo is up.
3. Typical causes:
   - **Pool exhausted.** At that instant the site had no segment with status exactly `Available`. If it now shows free segments, they were most likely released since (release-segment runs, manual releases), or the free rows aren't exactly `Available` (missing status, a legacy `Locked`). See "Diagnosing pool exhausted" in SKILL.md. Rerunning provision-cluster is safe, because allocate is idempotent per (cluster, site, type).
   - **Long stall of retried 500s.** MongoDB is unreachable; `/api/health` returns 500. Fix Mongo; the activity keeps retrying on its own.
   - **401.** The worker's `segments-manager-token` secret differs from the service's `segments-manager-api-token`.
   - **400 unknown site.** `SITE_NETWORKS` differs between segments-manager and the worker. Both must come from the same `siteNetworks` value.
   - **422.** A stale client is sending a removed field (`owner`, `type` on create, `site` on release) or a removed type (`INVENTORY_REDFISH`).
   - **Ambiguous allocation/inventory.** The same cluster name holds two segments of one type, usually through a manual `PUT /clusters` edit.

## 2. Read-only consumers (no token)

- **cluster-navigator**
  - The collector (`backend/navigator/collector/segments.py`) calls `GET /api/segments/search?q=<cluster>&status=Allocated`.
  - Its `_cluster_names` accepts a string or a list and does an exact, lowercase match, because search is a substring match.
  - When one name appears at two sites, it picks the site whose CIDRs contain the cluster's node or router IPs.
  - Env `SEGMENTS_MANAGER_URL` is optional (from chart value `segmentsManagerUrl`); collectors on other clusters use the external Route.
- **ClickCluster-Navigator**
  - `src/services/segments_manager/api_client.py` calls `GET /api/segments?status=Allocated` and `/api/sites`, syncing every 300s.
  - Env `SEGMENTS_MANAGER_URL` and `SEGMENT_TYPES` (default `HC,MCE`). TLS verification is set by `segments_manager_insecure_tls_verify`.
  - **In production the type list comes from the redbull-platform chart value `app.segmentTypes`** (`gitops/charts/clickcluster-navigator/values.yaml`), rendered into `config.json`; the Deployment sets no `SEGMENT_TYPES` env. ClickCluster's own `helm/` chart and `config.json` only affect dev.
  - **`data_transformer.py` calls `cluster_name_raw.strip()`**. Adding `UPI` to the type list raises `AttributeError` on a list:
    - the 300s loop logs it and keeps serving a stale cache, so HC/MCE stop updating too;
    - the startup sync in `src/main.py` has no `try`, so a new pod would crash-loop;
    - a manual sync returns 500.

    Fix the code (one entry per name in the list), ship the image, and only then add `UPI` to `app.segmentTypes`.
- **Wingman** (chart only here; source elsewhere)
  - Env `SEGMENTS_MANAGER_URL`, `SEGMENTS_MANAGER_SSL_VERIFY`, `SEGMENTS_MANAGER_TIMEOUT_SECONDS` (default 5) and `SEGMENTS_MANAGER_UI_URL`.
  - Read-only lookups.

## 3. Release trigger: helm-charts-hostedclusters-setup

`templates/release-segment-hook.yaml` + `files/release-segment.sh` form an Argo CD **PostDelete** hook:
- It POSTs `{"cluster": <name>, "type": "HC"}` to `${WORKFLOWS_API_URL}/workflows/segment-lifecycle/release-segment`, and treats 202 and 409 as success.
- It retries with capped backoff for up to 55 minutes, because Argo CD never retries a failed hook.
- Value `release_segment.workflows_api_url`; when empty, no hook is rendered.

So deleting a hosted cluster's Argo app is what frees its HC segment. Nothing calls segments-manager's `/release` directly on cluster delete.

## 4. Deployment (`team-redbull/redbull-platform`)

- Chart: `gitops/charts/segments-manager/` in redbull-platform. **Not** in the segments-manager repo, despite older docs that mention `deploy/helm/`.
  - CI (`.github/workflows/build.yml`, reusable `team-redbull/.github` workflow) builds `ghcr.io/team-redbull/segments-manager` and bumps the image tag in that chart's `values.yaml`, then tags `segments-manager/vX.Y.Z` on redbull-platform `main`.
- Argo CD app: `gitops/services/segments-manager/app.yaml`, namespace `segments-manager`. The ApplicationSet uses release name = folder name, so the Service is `segments-manager.segments-manager.svc.cluster.local:8000`. The Route uses edge TLS.
- Config:
  - `SITE_NETWORKS` is rendered from chart value `siteNetworks` into a ConfigMap; the template fails the render if it is empty. gitops-day2-prod merges a hub `siteNetworks` layer so the service and the worker agree.
  - `API_TOKEN` comes from the **pre-created** Secret `segments-manager-api-token`, key `api-token` (`auth.existingSecret`), created by hand with `oc create secret`.
  - `MONGODB_URL` comes from a chart-generated Secret (from `mongodb.url`), or `mongodb.existingSecret`.
  - Mongo runs in the same namespace, as Helmfile release `segments-manager-mongodb` with service `segments-mongodb` and DB user `segments_manager`.
- Probes: liveness, readiness and startup all hit `/api/health`.
- Worker side: `segment-lifecycle-worker` runs in namespace `redbull-workflows`.
  - `SEGMENTS_MANAGER_URL` comes from ConfigMap `workflows-orchestrator-config`.
  - The token comes from Secret `segments-manager-token`, key `SEGMENTS_MANAGER_API_TOKEN`; its value must match `API_TOKEN` above.
  - DHCP comes from `segment-lifecycle-config` + Secret `dhcp-api-token`.
- Branch copies (`redbull-platform-kubevirt-stack`, `-eso`, `-vm-lifecycle`) pin different image versions. Some older ones still set the `mongodb.collection` chart key. On `main` the chart now **fails the render** if that key is present; it must be `mongodb.layer3Collection` (and `mongodb.layer2Collection` is required). The service itself still accepts the deprecated env name `MONGODB_COLLECTION`. The chart exposes no `LAYER2_CLUSTER_OFFSETS` / `LAYER2_EXCLUDED_SEGMENTS` values yet, so deployments run on the defaults.

## 5. Known gaps and drift (as of 2026-12; re-verify before relying on them)

1. No merged code calls `/api/layer2-segments`. WIP (uncommitted) is in `workflows/.claude/worktrees/allocate-pflex-segment`, branch `feat/allocate-pflex-segment`:
   - the `allocate-pflex-segment` workflow (`workflow_domains/segment_lifecycle/allocate_pflex_segment.py`), which reads a cluster's day2 `csi/` folder, resolves its layer 3 HC/MCE segment, checks the array, allocates, verifies, and writes `nncp-pf/values.yaml`;
   - `activities/segment_lifecycle/layer2_api.py`, with tests and replay histories;
   - **no detach/release yet.**

   Its docstring claims a cluster is known to Segments Manager by its day2 folder name *without* `ocp4-`, while ClickCluster keeps only `ocp4-`-prefixed names. Verify that naming against live data before relying on either. New layer 2 code should build on this branch; model it on allocate-segment (validate site → allocate → read back) and use the 409/503 split in `api.md`.
2. workflows' `SegmentType` lacks `UPI`/`HUB`, and `SegmentEntry.cluster_name` is `str`. Both must change before workflows handles UPI.
3. workflows maps every allocate 503 to pool exhaustion. That is correct for the real cases; only the rare raw-socket DB 503 would be misclassified.
4. `workflows/docs/design/release-segment.md` says shared segments were removed, but UPI brought them back as lists.
5. ClickCluster's `CLAUDE.md` and the kubevirt-stack `clickcluster-navigator/values.yaml` still mention `INVENTORY_REDFISH`/`INVENTORY_IPMI`, which have been reverted to `INVENTORY`.
6. gitops-day1's `.gitlab-ci.yml` still references `scripts/allocate_segment.py`. That flow was retired (2026-11-11) and the script no longer exists.
