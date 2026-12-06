# Changing segments-manager itself

The repo's `CLAUDE.md` is the authority on invariants. Read it in full before a non-trivial change. This file adds three things: the layering in one screen, how to test, and **what breaks downstream** when you change something a client can see.

## Layering (one change usually touches all of these, in this order)

1. `src/models/schemas.py`: Pydantic request/response models. Keep `extra="forbid"` on every request model; `SegmentType` and `Layer2Vendor` are `Literal`s.
2. `src/utils/validators/`: input, network (pool containment, mask, overlap), organization (EPG uniqueness, can't-delete-allocated), and layer2.
3. `src/database/mongo_segments.py` / `mongo_layer2.py`: Motor calls. Indexes live in `init_storage()` / `ensure_layer2_indexes()`; startup migrations (unsetting retired fields, wrapping UPI strings) live there too.
4. `src/utils/database/`: the `DatabaseUtils` facade.
5. `src/services/`: business logic, wrapped with `@handle_db_errors` + `@retry_on_network_error` + `@log_operation_timing`.
6. `src/api/routes.py`: thin routes. Auth is **not** per route: one middleware in `src/app.py` protects every non-GET `/api/*` route.
7. `static/`: the UI (`app.js`, the shared `createTableContext`/`bindTableTools`). The Layer 2 view is served at `/layer2`.

Config lives in `src/config/settings.py` (fail-fast parsing of `SITE_NETWORKS`, `LAYER2_*`, `API_TOKEN`, `MONGODB_URL`) and `src/config/constants.py` (`MULTI_CLUSTER_TYPE`, `LAYER2_VENDOR_PROFILES`, `SubnetConstraints`).

## Invariants that are easy to break

- Available ⇔ `type is None` ⇔ `cluster_name is None`. Any write path that changes status must move all three together.
- The CIDR is the only external identifier. Don't add `/{id}` routes or accept `_id`.
- Allocation must stay a single atomic `find_one_and_update` on `{site, status: Available}`.
- Writes must invalidate `CACHE_KEY_SEGMENTS`; the Mongo write functions already do.
- Layer 2 never reads or validates against layer 3, or vice versa.
- Retired concepts must stay retired: VRF/IPAM, the `Locked` status and `/unlock`, `PUT /segments/type`, creation-time type, layer 2 `owner`, the `INVENTORY_*` split, outbound calls (`WORKFLOWS_API_URL`), and the top-level `/api/allocate-segment`.
- The service makes **no outbound calls**. If a feature seems to need one, the orchestrator should call in instead.

## Testing

- Integration tests (`tests/`) run over HTTP against a **live** server and skip if it is unreachable. They clean up after themselves.
- The server must use the exact `SITE_NETWORKS` from `tests/README.md` and `API_TOKEN=test-token` (or set `SEGMENTS_MANAGER_API_TOKEN` to match).

```bash
podman run -d --name mongo -p 27017:27017 mongo:7
MONGODB_URL=mongodb://localhost:27017 API_TOKEN=test-token \
SITE_NETWORKS='{"site1": {"pool": "192.10.0.0/16", "pool-exceptions": ["172.20.4.0/22"]}, "site2": {"pool": "193.51.0.0/16"}, "site3": {"pool": "194.52.0.0/16"}}' \
python main.py &
pytest tests/ -v
```

Use Python 3.11; the pinned pydantic/pandas don't build on 3.14. `test_config.py` covers startup validation, `test_api.py` covers layer 3 and `test_layer2.py` covers layer 2.

## Blast radius: what breaks where

Before changing anything in the "change" column, update or at least warn about the consumers listed next to it. Repo paths are in `consumers.md`.

| Change in segments-manager | Who breaks |
|---|---|
| Rename/remove a field in the segment dict (`cluster_name`, `type`, `status`, `vlan_id`, `segment`, `epg_name`, `site`) | workflows `SegmentEntry`/`SegmentAllocation` models (read-backs fail → `AllocationNotConfirmed`/`ReleaseNotConfirmed`); cluster-navigator collector; ClickCluster `data_transformer.py`; Wingman |
| `GET /api/segments` stops returning a bare list, or renames a filter | workflows `find_cluster_allocation` / `get_inventory_segment` (they tolerate `{"items": [...]}`); ClickCluster sync |
| `search` semantics (substring → exact, or new fields searched) | cluster-navigator relies on substring search + client-side exact match |
| Allow lists for another type (beyond UPI) | ClickCluster `.strip()` crash; workflows `SegmentEntry.cluster_name: str`; every exact-equality match in workflows |
| Add a `SegmentType` value | workflows `SegmentType` enum (otherwise read-backs of that type fail validation); ClickCluster `SEGMENT_TYPES` |
| Remove/rename a type | Stored segments with the old value fail response validation until they are migrated (see the INVENTORY revert in CLAUDE.md) |
| Allocate status codes (esp. 503 for an empty pool, 400 vs 422) | workflows `allocate_segment` error mapping |
| Release becoming non-idempotent, or adding a required field | workflows `release_segment` (relies on 200 for already-released); the hostedclusters PostDelete hook indirectly |
| Create becoming idempotent, or its duplicate code changing from 400 | workflows `create_segment` (does a by-segment read on 400/409/422) |
| Auth (header name, token source) | workflows worker (`SEGMENTS_MANAGER_API_TOKEN`); the platform secrets `segments-manager-api-token` / `segments-manager-token` |
| `SITE_NETWORKS` shape | the redbull-platform chart's ConfigMap template; the gitops-day2-prod `siteNetworks` merge; the worker's copy of the site list |
| Layer 2 routes or fields | no current consumer, but update `api.md` in this skill and any new PowerFlex workflow |
| `/api/health` path or status | k8s probes in the redbull-platform chart |

After a contract change:
1. Bump the image (CI does it on push to main).
2. Update the redbull-platform chart if config changed.
3. Update this skill's `api.md` / `consumers.md` so the next session isn't misled.
