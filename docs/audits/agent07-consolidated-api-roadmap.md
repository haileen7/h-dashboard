# Consolidated API Audit — Findings, Priorities, Dependencies & Implementation Roadmap

**Repository:** [asgarimehdi/h-dashboard](https://github.com/asgarimehdi/h-dashboard)
**Audited revision:** `57f9c0440f9300f67b3aa78f41723ca5f32cced3` (2026-12-11)
**Consolidation basis:** Agent 01–06 reports in [#2203](https://github.com/asgarimehdi/h-dashboard/discussions/2203)–[#2208](https://github.com/asgarimehdi/h-dashboard/discussions/2208), plus their comments.
**Mode:** analysis and planning only. No repository file, route, migration, test, config or commit was created or changed.

---

## 1. Executive summary

The six audits agree on the overall shape: **the existing API is a real, well-hardened JSON API, but it is not yet feature-parity with the Livewire web application.** Across the reports, the same strengths recur — Sanctum token lifecycle with rotation/lineage/replay detection, two-layer ability+permission gates, fail-closed unit scoping, `no-store` responses, a committed OpenAPI 3.1 contract with a CI drift check, and a large API test suite. No report found an **unconditional P0 exploit** in the shipped API surface.

The gaps are concentrated and predictable:

1. **Shared catalogs are not exposed.** There is no API for semat/tahsil/estekhdam/radif, unit types, allowed parent types or regions. Unit and person create/edit forms cannot be completed by an independent client without hardcoded database ids.
2. **Identity administration is web-only.** There is no user, role or permission API, no API password change, and deactivation does not revoke credentials.
3. **File workflows are web-only.** Hardware/persons/units exports are signed web-session routes; imports are Livewire wizards; there is no bearer-token path.
4. **Operational edges are missing.** Ticket sent view/date filters/content search/bulk actions, unit lifecycle flags/population, reports parity, dashboard, maintenance, Zabbix device registry, activity log, settings, global search and GIS geometry read/write have no API.
5. **Cross-cutting contract consistency is incomplete.** Three success/pagination shapes, mixed date formats, `{error}` on Zabbix 503, generated route names and an existence-revealing 403 for out-of-scope Person/Unit reads.

**Consolidated result: 62 canonical findings.**

| Priority | Count |
|---|---:|
| **P0** | **1** (conditional: CORS for a browser client on another origin) |
| **P1** | **24** |
| **P2** | **26** |
| **P3** | **11** |

| Status | Count |
|---|---:|
| COMPLETE | 0 (no canonical finding is complete; completed capabilities are recorded as strengths, not findings) |
| PARTIAL | 28 |
| MISSING | 24 |
| NOT_IMPLEMENTED | 8 |
| NEEDS_VERIFICATION | 2 |

> Counts overlap by design: priority and status are independent axes. The 62 findings merge 285 capability rows from the six reports and preserve every original agent reference.

**Recommended first phase:** **Phase 0 — Decisions and guardrails**, followed immediately by **Phase 1 — Contract foundation**. The first code work should be the route-wide authentication/ability guard test plus lookup/classifier read endpoints, because the first protects every future route and the second unblocks every create/edit form.

---

## 2. Scope and methodology

### 2.1 What was reviewed

- All six reports in full, including Agent 01's continuation reply and the six status comments on #2202.
- The repository at the audited revision `57f9c044` (identical to the local `upstream/beta` checkout). The working tree contained only a pre-existing `package-lock.json` modification, left untouched.
- Route surface (`php artisan route:list --json`: 160 routes, 84 under `/api/*`), `routes/api.php`, `routes/web.php`, `bootstrap/app.php`, `config/cors.php`, `config/sanctum.php`.
- API controllers, requests, rules, models, services, middleware and selected Livewire components.
- `docs/api/openapi.json` (OpenAPI 3.1.2; 65 paths, 84 operations), ADR 0001–0003, and the agent docs under `docs/agents/`.
- Existing tests by static inspection; **the suite was not executed** in this consolidation.

### 2.2 Status vocabulary

`COMPLETE` — implemented and exercised by code/tests; `PARTIAL` — implemented but not at parity or incomplete; `MISSING` — the web capability exists but no API; `NOT_IMPLEMENTED` — the capability does not exist on either surface; `NEEDS_VERIFICATION` — code suggests behaviour but runtime/data state could not be confirmed.

### 2.3 Evidence rules

Every consolidated finding cites repository evidence and the original agent references. A route's existence is never treated as completion. Where reports disagreed, the repository was read directly; where runtime state could not be inspected, the finding stays `NEEDS_VERIFICATION`.

### 2.4 Limits

No test suite, HTTP request, database query, CORS preflight, browser session, Flutter client or production deployment was exercised. Test counts are static. Production permission seeding, boundary/region coverage, and client platform/scope are not inferable from the repository.

---

## 3. Six source reports and review status

| # | Agent | Discussion | Reviewed | Reported result | Consolidation verdict |
|---|---|---|---|---|---|
| 01 | API Architecture & Infrastructure | [#2203](https://github.com/asgarimehdi/h-dashboard/discussions/2203) | Yes — report + reply | 32 capabilities: 11 C / 10 P / 10 M / 1 NI; conditional P0 CORS | Confirmed; one priority correction (out-of-scope 403) |
| 02 | Identity & Access | [#2204](https://github.com/asgarimehdi/h-dashboard/discussions/2204) | Yes | 67 capabilities: 41 C / 7 P / 13 M / 4 NI / 2 V; no P0 | Confirmed; deactivation-revocation raised to P1 |
| 03 | Business Modules | [#2205](https://github.com/asgarimehdi/h-dashboard/discussions/2205) | Yes | 71 capabilities: 31 C / 8 P / 29 M / 1 NI / 2 V | Confirmed; several P0 labels reassessed to P1 |
| 04 | Organization & HR | [#2206](https://github.com/asgarimehdi/h-dashboard/discussions/2206) | Yes | 47 capabilities: 14 C / 9 P / 19 M / 5 NI | Confirmed; test-count discrepancy corrected |
| 05 | GIS & Maps | [#2207](https://github.com/asgarimehdi/h-dashboard/discussions/2207) | Yes | 34 capabilities: 23 C / 4 P / 4 M / 2 NI / 1 V | Confirmed; no P0 found |
| 06 | Reports & Supporting Services | [#2208](https://github.com/asgarimehdi/h-dashboard/discussions/2208) | Yes | 34 capabilities: 6 C / 7 P / 19 M / 2 NI | Confirmed; dashboard/report gate mismatch validated |

All six reports were accessible. None was unavailable. The opening posts are one-line placeholders; the substantive reports are the comments (and Agent 01's reply), all of which were read.

---

## 4. Consolidated findings

Legend: **C** = COMPLETE, **P** = PARTIAL, **M** = MISSING, **NI** = NOT_IMPLEMENTED, **V** = NEEDS_VERIFICATION.
Source codes: **A1-F#** = Agent 01 finding, **A2-W#/F-##** = Agent 02, **A3-G/T/H/U/P/R/S/E/M/N/Z/X** = Agent 03 capability IDs, **A4-ORG-##** = Agent 04, **A5-#** = Agent 05 capability IDs, **A6-##** = Agent 06 capability rows.

### 4.1 Foundations and contract

| ID | Finding | Status | Priority | Sources | Evidence |
|---|---|---|---|---|---|
| F01 | CORS allows only `APP_URL` (+ localhost outside production), with credentials enabled. A production browser client on another origin is blocked; a native bearer client is unaffected. | P | **P0 conditional** | A1-P0-1; A2-F10/W10 | `config/cors.php:22-37`; no CORS preflight test under `tests/` (only a config-string assertion, `NoExternalRuntimeAssetsTest:159`) |
| F02 | No API versioning or deprecation policy. `/api` is unversioned; OpenAPI `info.version` is informational. | NI | P1 | A1-2/P1-6 | No `/v1`, no `Accept-Version`; `config/scramble.php` |
| F03 | Success/pagination shapes differ: `{data,meta}`, `{data,links,meta}`, `{success:true,data}`, bare GeoJSON/aggregate. Page sizes differ (defaults 10/15/20; caps 50/100); Ticket and Notification are fixed at 20 and ignore `per_page`. | P | P1 | A1-F7/F12; A3-W18; A4-ORG-13 | `UnitController:61-68`; `HardwareController:161-178`; `TicketController:225`; `NotificationController:48,59` |
| F04 | Error envelope is mostly `{message,errors?}`, but both Zabbix endpoints return `{error}` on 503; 403 messages vary. | P | P2 | A1-F10/P2-8; A6 §8 | `TrafficController:95`; `MultiLatestValueController:71` |
| F05 | No route-wide authentication/ability guard test. A future route outside the auth group could silently become public. | M | P1 | A1-F5/P1-4 | `OpenApiSpecTest:136` enumerates routes for documentation only; `ApiRateLimitTest` checks only its own two routes |
| F06 | Permission→ability mapping is hand-maintained and incomplete for gating: `manage_users`, `manage_roles`, `manage_zabbix`, `manage_org_chart`, `manage_diseases` and `op-cache` produce no ability; `/api/me` exposes abilities only, not roles/permissions. | P | P1 | A1-F4; A2-F02/W6 | `app/Models/User.php:206-268`; `routes/api.php:120-160` |
| F07 | Date/time serialization is mixed (`toISOString`, `toIso8601String`, raw Carbon, `Y-m-d`). | P | P2 | A1-P2-4 | `TicketResource`/`NotificationController` vs `HardwareController`/`TodoResource` |
| F08 | PII identifiers are exposed inconsistently: `/api/user` returns raw `n_code`, `/api/me` masks it; Person/HR paths bind by `n_code`, putting national codes in URLs/logs. | P | P2 | A1-F3; A2-F11; A3-W19; A4-ORG-21 | `routes/api.php:111-113,120-160`; `app/Models/Person.php:47-50` |
| F09 | Out-of-scope Person/Unit reads return **403** (exists-but-out-of-scope) while missing rows return 404 — an existence oracle for national codes. | P | P1 | A1-F1/P1-5; A3-7; A4-ORG-21 | `PersonController:119-125`; `UnitController:72-80`; ADR 0003 uses 404 for patients |
| F10 | Only a global 60/min throttle; no per-endpoint budget for heavy reads and no `Idempotency-Key` for POST retries. | P | P2 | A1-P2-1/P2-2 | `AppServiceProvider:122-174`; no idempotency middleware |
| F11 | ~280 lines of auth/token logic live in `routes/api.php` closures; web-only export controllers sit in `App\Http\Controllers\Api`. | P | P2 | A1-23/P2-3/P2-6 | `routes/api.php:32-317`; `routes/web.php:36-38,96-98,126-128` |
| F12 | 69 of 84 API routes have `generated::*` names; only 15 are explicitly named. | P | P3 | A1-P3-2; A4-ORG-20 | `php artisan route:list --json` |
| F13 | OpenAPI omits the Zabbix 503 and notification 304, mistypes some fields, and lists the union of GIS filters on endpoints that ignore them. | P | P2 | A1-P2-7; A2-W13/E2; A5-11 | `docs/api/openapi.json`; `GisRequest` |
| F14 | API JSON responses lack `X-Content-Type-Options: nosniff` (attachment downloads add it). | P | P3 | A1-P3-1 | `TicketAttachmentController:41-50`; no API nosniff middleware |

### 4.2 Identity, authentication and access

| ID | Finding | Status | Priority | Sources | Evidence |
|---|---|---|---|---|---|
| I01 | No user-management API (list/create/edit/deactivate/restore). Admin clients cannot manage accounts. | M | P1 | A2-F01/W1; A1-26; A3-adjacent | `routes/api.php` has only login/user/me/logout/refresh; `resources/views/livewire/users/index.blade.php` |
| I02 | No role/permission API (list/create/edit/delete/assign). | M | P1 | A2-F01/W2; A1-26 | `roles/index.blade.php`; `permissions/index.blade.php`; no `/api/roles` |
| I03 | No API password-change endpoint; the only revocation-on-password-change path is the web Livewire page. | M | P1 | A1-F7/P1-1; A2-C4; A3-G-7; A6 | `resources/views/livewire/auth/changepassword.blade.php`; no route |
| I04 | No self-service password reset, email/phone channel, or email verification. | NI | P2 | A2-F06/W3 | Login link `href="#"`; `users` has no email column |
| I05 | Deactivation soft-deletes but does not delete tokens, clear `remember_token` or bump `session_epoch`; restore revives pre-deactivation credentials. | P | P1 | A2-F05/W5 | `users/index.blade.php:264-313` |
| I06 | API login/logout, user/role/permission mutations, password changes/resets and failed step-up write no `activity_logs` rows. | M | P1 | A2-F04/W4; A3-W17 | No `ActivityLogService` call in `routes/api.php`; web login logs via `login.blade.php:60`, no surface logs logout |
| I07 | No MFA/TOTP/WebAuthn and no second factor. | NI | P2 | A2-F07/W9 | No columns/routes/dependencies |
| I08 | `/api/me` returns direct memberships, not the server's effective unit scope (all memberships + descendants). | P | P2 | A2-F03/W7; A4-ORG-10 | `routes/api.php:147-152`; `AccessService:45-108` |
| I09 | No per-device token/session listing or selective revocation; tokens are all named `flutter-app`. | M | P3 | A2-F12/W11 | `routes/api.php:70,275`; logout deletes only the current row |
| I10 | Admin-write safeguards are session-bound (step-up), and provisioning/hard-delete/lockout policies are undefined or deployment-dependent. | P | P3 | A2-F08/F09/W12/W14/W16 | `ConfirmsPassword`; `UsersTableSeeder`; `users/index:378-405` |
| I11 | The `/users` route gate (`manage_users`) is weaker than the component's effective gate (`manage_users` + `manage_roles` because `role_ids` is required); future API docs must state the real gate. | P | P3 | A2-F09 | `routes/web.php:89-91`; `users/index:378-405` |

### 4.3 Business and operational modules

| ID | Finding | Status | Priority | Sources | Evidence |
|---|---|---|---|---|---|
| B01 | No lookup/classifier read API: semat, tahsil, estekhdam, radif, unit types, allowed parent types, regions. Create/edit forms cannot be populated without hardcoded ids. | M | P1 | A3-W1/G-3; A4-ORG-01/C1-C7 | `UnitController:97-105` requires `unit_type_id`; `PersonRules:105-118`; no routes |
| B02 | No lookup CRUD API (web pages exist under `kargozini/*`). | M | P2 | A3-W11/G-4; A4-C8 | `routes/web.php:112-116`; no API |
| B03 | Unit-type and region administration is seed-only (no web CRUD, no API). | NI | P2 | A4-C2/C4/C6/ORG-16 | `UnitTypeSeeder`; `RegionSeeder` |
| B04 | Unit create/update cannot write `can_receive_tickets`, `is_active` or base-type population; no activate/deactivate endpoint. Ticket routing depends on the flags. | P | P1 | A3-W5/U-3/U-4/U-5; A4-ORG-04/05 | `UnitController:97-105`; `units/index.blade.php:656-696,877-975` |
| B05 | Unit list has no search, sort, filters or `ORDER BY`; it omits `region`/`parent` names that `show` returns; default 15, cap 100. Pagination is unstable. | P | P1 | A3-W6/U-1; A4-ORG-03/B1 | `UnitController:51-75` |
| B06 | Unit tree/org-chart detail is HR-gated, has no search, returns direct personnel counts only (not descendants/users/roster), and `subtree` returns children excluding the requested root. | P | P2 | A4-ORG-09/H5; A3-§5.6 | `OrgChartController:247-252`; `hr/org-chart.blade.php:82-120` |
| B07 | Web `/hr/org-chart` accepts `manage_org_chart|view_hr_dashboard`; `/api/hr/*` requires `hr:read` + `view_hr_dashboard`. A `manage_org_chart`-only user gets 403 on every HR endpoint. | P | P1 | A3-6; A4-A3/ORG-02 | `routes/web.php:143-145`; `routes/api.php:531`; `User.php:246-249` |
| B08 | Person list (`/api/persons`) has search and allowlisted sort, but filters only `unit_id`/`semat_id`; the web kargozini page also filters tahsil/estekhdam/radif (no status). (`/api/hr/personnel` already supports all five plus `status`.) `n_code` is the path key. | P | P1 | A3-W7/P-3; A4-ORG-08/B2 | `PersonController:60-100`; `kargozini/person.blade.php:63-75` |
| B09 | `persons.status` (`active/inactive/retired`) is read by the HR dashboard and the `/api/hr/personnel` filter, but no API, web form or importer writes it. | NI | P2 | A4-P8/ORG-12 | `PersonRules:88-104`; `HrStatsController:177,210`; `hr/dashboard.blade.php:52-53` |
| B10 | Ticket list lacks the web sent view (owner/assignee/activity actor), Jalali date range, pending/closed group mapping, content search and `per_page`; page size is fixed at 20. | P | P1 | A3-W2/T-1/T-2; A1-F12 | `TicketController:170-227`; `⚡inbox.blade.php:175-194` |
| B11 | No bulk complete/forward endpoint; the web action resolves select-all, locks rows, skips closed/archived, forwards/unassigns and auto-completes linked todos. | M | P2 | A3-W4/T-7 | `⚡inbox.blade.php:386-669`; no endpoint |
| B12 | No ticket archive endpoint; archiving is web-admin-only, timestamp-based, one-way. | M | P2 | A3-W16/T-12 | `tools.blade.php:81-91`; no endpoint |
| B13 | API `accept`/`complete`/`reject`/`forward` skip the global `activity_logs` row the web path writes (`audit: true`). | P | P2 | A3-W17; A1-§7 | `TicketsInboxFlow:404`; `TicketController:524` |
| B14 | Hardware create cannot set `shutdown` (update can); no deleted-hardware list/trash; restore-by-audit only. | P | P2 | A3-W14/W20/H-10 | `HardwareRules:19-25`; `trash-modal.blade.php` |
| B15 | No maintenance-schedule API (list/create/edit/delete); scheduler `GenerateDueMaintenance` exists. | M | P2 | A3-W9/X-1; A6-12 | `maintenance/index.blade.php`; `bootstrap/app.php:54` |
| B16 | No Zabbix device registry API and no sync-status API. Telemetry clients must hardcode item IDs and cannot render the dashboard sync banner. | M | P1 | A3-W10/Z-2; A6-07/08/14/15 | `it/zabbix-devices.blade.php`; `zabbix_sync_logs`; no routes |
| B17 | No dashboard aggregate endpoint. `/dashboard` is open to authenticated users, while the only aggregate APIs are gated `manage_personnel`/`view_hr_dashboard`; users/roles/today/avg-resolution/recent activity/sync state have no equivalent. | M | P1 | A3-W12; A6-01/02/03/04/20 | `routes/web.php:87`; `dashboard.blade.php:67-380` |
| B18 | Reports are aggregates only; no persons report, no-boundary report, hierarchy/date/status filters, `overdue`/`by_unit`/detail rows or units inventory. | P | P1 | A3-W8/S-1..S-6; A6-02/03/04; A4-ORG-14 | `ReportController:29-143`; `reports/*.blade.php` |
| B19 | No global search API (tickets/todos/users/units, permission-gated, scoped). | M | P2 | A3-W13/G-5; A6-11 | `search/index.blade.php` |
| B20 | No activity-log API (browse/search/type stats/detail). | M | P2 | A1-27; A2-D16; A6-09 | `activity-log/index.blade.php` |
| B21 | No settings/profile API; five preferences persist in `user.settings` on the web. | M | P2 | A1-25; A2-C6; A6-10 | `settings/index.blade.php:55-90` |
| B22 | Imports are Livewire wizards + queued jobs; no API upload/preview/confirm/status/history. `ImportStatus` is cache-based. | M | P1 | A3-W14; A4-ORG-06/07; A6-06/14; A1-F14 | `app/Jobs/Import*Job.php`; `app/Support/ImportStatus.php` |
| B23 | Hardware/persons/units exports are signed web GETs only; the audit export is the only API export. | M | P1 | A1-F15/P1-3; A3-W3/H-8/U-9/P-5; A4-ORG-06/07; A6-05 | `routes/web.php:36-38,96-98,126-128` |
| B24 | Ticket attachment delete does not exist on either surface; cleanup is the scheduled orphan-prune command. | NI | P3 | A3-T-11; A6-13 | `PruneOrphanAttachments`; no route |
| B25 | No API writes for disease case/patient registry/catalogue (web CRUD exists). Deliberate per ADR 0002/0003; a product/PII decision, not an oversight. | M | P2 | A1-28; A3-E-2..E-5; A5 | `routes/web.php:149-163`; `docs/adr/0002...`; `0003...` |
| B26 | No backup/tools API, no daily-report reader, no notification-preferences API, no system-config API. Admin-only or client-local by design; confirm product scope. | M | P3 | A1-F16; A6-15/16/17/18/19 | `BackupController`; `daily_reports`; `settings/index` |

### 4.4 GIS, spatial and maps

| ID | Finding | Status | Priority | Sources | Evidence |
|---|---|---|---|---|---|
| G01 | No boundary geometry read API. `UnitController` exposes `boundary_id` only; `/api/gis/units` returns points. | M | P1 | A5-11/12/13; A4-ORG-11 | `UnitController:38-43`; `GisController:99-141` |
| G02 | No boundary write/delete API; save/delete lives in `units.map` Livewire and must null `boundary_id` before deleting the boundary row (CASCADE). | M | P1 | A5-3; A4-ORG-11 | `units/map.blade.php:89-170`; `units` migration:35-37 |
| G03 | No scoped region polygon API; region polygons exist only inside the disease choropleth. | M | P1 | A5-2 | `DiseaseMapService:377-421`; no `/api/gis/regions` |
| G04 | No map-config endpoint (tile template, routing, geocoding, center/zoom, `ZOOM_SWITCH`). | M | P2 | A5-4; A3-M-5 | `config/map.php`; Blade data attributes |
| G05 | Spatial Eloquent scopes exist (within bounds, nearby, containing point, intersects), but no HTTP endpoint exposes them. | NI | P2 | A5-7/23 | `Unit.php:424-499` |
| G06 | `units.geom` is a migration-time duplicate of `lat/lng` with no write path; it is excluded from the API and can go stale. | P | P2 | A5-4/§6 | `2026_08_03_004321...`; `UnitController:26-28` |
| G07 | Offline is LAN/on-prem only: tiles/routing/geocoding can be served by an internal gateway, but there is no tile/route cache or PWA; a disconnected client gets a blank map. | P | P2 | A5-30/§10 | `public/sw.js` (push only); `config/map.php` |
| G08 | No GPS/location history model, table, ingest route or retention policy. | NI | P3 | A5-9/24 | No `LocationLog` in `app/` or migrations |
| G09 | Geocoding search exists only inside `/maps/route2` via Nominatim; no unified API search. | P | P3 | A5-29 | `map-pages.js:294-309` |
| G10 | Web `/map` requires `map`, while the API accepts `map|bw`; a `bw`-only holder can read unit locations via API but not open the map. Intent unconfirmed. | V | P3 | A5-§7 | `routes/web.php:166-174`; `routes/api.php:582` |
| G11 | Production boundary/region coverage and `Polygon`→`MULTIPOLYGON` typmod coercion were not verified. | V | P3 | A5-14/15/34 | Seeders only; no runtime check |

---

## 5. Duplicate findings and merged references

The six reports overlap heavily. The canonical findings above merge the following clusters; no original finding was discarded.

| Canonical | Merged originals |
|---|---|
| F01 CORS | A1 P0-1; A2 F-10/W10; A6 uncertainty |
| F03 envelope/pagination | A1 F7/F12; A3 W18; A4 ORG-13; A6 §8 |
| F04 error envelope | A1 F10/P2-8; A6 §8 |
| F05 route guard test | A1 F5/P1-4; A2 §9.2; A3 §9 |
| F06 permission→ability | A1 F4; A2 F-02/W6; A4 A10 |
| F08 PII in identity/paths | A1 F3; A2 F-11/E5; A3 W19; A4 ORG-21; A5 §6 |
| F09 403 existence oracle | A1 F1/P1-5; A3 #7; A4 ORG-21 |
| F10 throttles/idempotency | A1 P2-1/P2-2 |
| F11 auth closures/namespace | A1 #23/P2-3/P2-6 |
| I01/I02 admin APIs | A1 §5; A2 F-01/W1/W2; A3 §5.15 |
| I03 password change | A1 F7/P1-1; A2 C4; A3 G-7; A6 §5 |
| I05 deactivation revocation | A2 F-05/W5 |
| I06 audit logging | A2 F-04/W4; A3 W17 |
| I08 effective scope | A2 F-03/W7; A4 ORG-10 |
| B01 lookups | A3 W1/G-3; A4 ORG-01/C1-C7 |
| B04 unit writes | A3 W5/U-3..U-5; A4 ORG-04/05 |
| B05 unit list | A3 W6/U-1; A4 ORG-03/B1 |
| B07 org-chart gate | A3 #6; A4 A3/ORG-02 |
| B08 person filters | A3 W7/P-3; A4 ORG-08/B2 |
| B10 ticket list | A3 W2/T-1/T-2; A1 F12 |
| B13 transition audit | A3 W17; A1 §7 |
| B16 Zabbix devices/sync | A3 W10/Z-2; A6 07/08/14/15 |
| B17 dashboard | A3 W12; A6 01–04/20 |
| B18 reports | A3 W8/S-1..S-6; A6 02–04; A4 ORG-14 |
| B22 imports/status | A3 W14; A4 ORG-06/07; A6 06/14; A1 F14 |
| B23 exports | A1 F15/P1-3; A3 W3; A4 ORG-06/07; A6 05 |
| G01/G02 boundary | A5 11/12/3; A4 ORG-11; A3 U-7 |
| G03 region polygons | A5 13/2; A4 G2 |
| G04 map config | A5 25/4; A3 M-5 |
| G06 units.geom | A5 4/§6 |
| G07 offline | A5 30/§10 |

---

## 6. Contradictions and resolutions

| # | Conflict | Evidence check | Resolution |
|---|---|---|---|
| 1 | CORS is a **conditional P0** (A1) vs **P2** (A2) vs “no P0” (A5). | `config/cors.php:22-37` allows only `APP_URL`; native bearer clients ignore CORS. | Retain **conditional P0**: it is a hard blocker only if the independent client is a browser SPA/Flutter Web on another origin. With no client yet, the decision is an immediate gate, not a current production incident. |
| 2 | Out-of-scope Person/Unit 403 is a **P1 privacy issue** (A1) vs a **deliberate pinned contract** (A3). | `PersonController:119-125`, `UnitController:72-80` return 403; tests pin it. ADR 0003 uses 404 for patient registry. | Confirmed behaviour. Canonical **P1** security hardening: existence only is disclosed, not record data, and no authorization bypass exists. Breaking change; version/announce. |
| 3 | Exports are **P0** (A3) vs **P1** (A1, A6). | Export routes are signed web GETs; the controllers use `UnitScopedRequest` but are wired only to `web.php`. | **P1**: a parity gap, not a safety blocker. The `Api` namespace suggests unfinished migration. |
| 4 | Lookup catalogs are **P0** (A3, A4) vs P2-adjacent (A1). | `POST /api/units` requires `unit_type_id`; `POST /api/persons` requires four lookup ids; no read endpoints exist. | **P1**: no client can complete a create form without hardcoded ids, but this is a completeness blocker, not an exploitable defect. |
| 5 | `manage_org_chart` mismatch is **P0** (A4) vs **P2** (A3). | Web accepts the permission; API requires `hr:read`+`view_hr_dashboard`; the ability map mints `hr:read` only from `view_hr_dashboard`. | Confirmed real parity defect. **P1** (small, local fix; over-restriction, no security impact). |
| 6 | `UnitApiTest` has **44** and `PersonApiTest` **33** tests (A4) vs **41/32** (A1, A3). | `grep -c "function test_"` gives 41 and 32. | A4 overcounted (likely included datasets/helper assertions). Use 41/32. |
| 7 | API ticket search: A3 says the web searches `content`; an API code comment says monitoring does not. | `⚡inbox.blade.php:184-185` searches `subject,ticket_code,content`; `TicketController:207-215` searches subject/code only. | Both are true: **inbox** searches content, **monitoring** does not. The API lacks the inbox arm. |
| 8 | API `accept` audit: A3 says the global activity row is skipped. | `TicketsInboxFlow:404` passes `audit: true`; `TicketController:524` does not. | Confirmed. Canonical B13 (P2). |
| 9 | Test counts “615 in 16 files” (A3) vs “688 in 28 files” (A1). | 16 key files contain exactly 615 `test_` methods; 27 `*Api*` files contain 677, plus Pest `test()` blocks in files such as `ApiCacheControlTest` (10) and `SanctumTokenRevocationTest` (17). | Not a contradiction: different file sets. Report both scopes, not a single absolute. |
| 10 | “No P0” (A2/A5/A6) vs “one conditional P0” (A1). | See #1. | Compatible: no unconditional exploitable P0; one conditional deployment blocker. |

---

## 7. Evidence validation results

Validated directly against `57f9c044`. No repository file was modified.

| Claim | Result | Evidence |
|---|---|---|
| 84 `/api/*` routes; 65 OpenAPI paths / 84 operations | **Confirmed** | `php artisan route:list --json`; `docs/api/openapi.json` |
| All API routes are under `auth:sanctum` except `POST /api/login` | **Confirmed** | `routes/api.php:110` wraps the authenticated group; login at `:32` |
| Ticket read/write abilities are independent | **Confirmed** | `routes/api.php:385,439` |
| CORS allows only `APP_URL` (+ localhost outside production), credentials enabled | **Confirmed** | `config/cors.php:22-37` |
| No API password-change route | **Confirmed** | No route in `routes/api.php`; only `password` login validation |
| User/role/permission APIs absent | **Confirmed** | No `/api/users|roles|permissions`; only 5 identity routes |
| Deactivation does not revoke tokens/remember/epoch | **Confirmed** | `users/index.blade.php:264-313`; `delete()` only |
| Identity mutations/API login write no audit rows | **Confirmed** | No `ActivityLogService` in `routes/api.php`; the web login Livewire component logs via `ActivityLogService::login()`, no surface logs logout |
| Ability map omits 6 permissions | **Confirmed** | `User.php:206-268` |
| `/api/me` masks `n_code`; `/api/user` returns it raw | **Confirmed** | `routes/api.php:111-160` |
| `manage_org_chart` works on web, 403 on API | **Confirmed** | `routes/web.php:143-145`; `routes/api.php:531`; `User.php:246-249` |
| Lookup/unit-type/region endpoints absent | **Confirmed** | Route table: no matching `/api/*` route |
| Unit create/update lacks `can_receive_tickets`, `is_active`, population | **Confirmed** | `UnitController:97-105` validation list |
| Unit list has no `ORDER BY`, search or sort | **Confirmed** | `UnitController:51-75` |
| Person list filters only unit+semat (search/sort exist) | **Confirmed** | `PersonController:60-100`; `/api/hr/personnel` already filters all five + `status` |
| Ticket list has no sent/date/content/per_page; fixed 20 | **Confirmed** | `TicketController:170-227` |
| Web inbox searches content; API does not | **Confirmed** | `⚡inbox.blade.php:184-185`; `TicketController:210-215` |
| API accept skips `audit: true` | **Confirmed** | `TicketController:524` vs `TicketsInboxFlow:404` |
| Exports are signed web GETs only; audit export is the only API export | **Confirmed** | `routes/web.php:36-38,96-98,126-128`; `routes/api.php:361` |
| Reports are aggregates only; dashboard is not gated by `manage_personnel` | **Confirmed** | `ReportController:29-143`; `routes/web.php:87` |
| Zabbix 503 body is `{error}` | **Confirmed** | `TrafficController:95`; `MultiLatestValueController:71` |
| No boundary/region/map-config API; GIS returns points | **Confirmed** | `GisController:99-141`; route table |
| `units.boundary_id` is `ON DELETE CASCADE` | **Confirmed** | `2025_03_20_000011_create_units_table.php:35-37` |
| 69 generated route names | **Confirmed** | `php artisan route:list --json` |
| No route-wide auth guard test | **Confirmed** | `OpenApiSpecTest:136` is documentation-only; no auth assertion |
| No CORS preflight test | **Confirmed** | No `Access-Control-Allow-Origin` test in `tests/` |
| “688 API tests” / “615 in 16 files” | **Partially confirmed** | 677 `test_` methods in 27 `*Api*` files; 615 in the 16 named files; additional Pest `test()` blocks |
| Production permission seeding / boundary coverage | **Not verifiable** | No live database or deployment |
| Flutter dependence on `/api/user` raw `n_code` | **Not verifiable** | Client repository not available |
| Full suite green at `57f9c044` | **Not verifiable** | Suite not executed in this consolidation |

---

## 8. Reassessed priorities

The following priority changes are deliberate and evidence-based.

| Item | Original | Consolidated | Reason |
|---|---|---|---|
| CORS | A1 conditional P0; A2 P2 | **P0 conditional** | Hard blocker for a cross-origin browser client; irrelevant to native. Decision must precede client choice. |
| Exports | A3 P0; A1/A6 P1 | **P1** | Essential parity, not a safety/authorization blocker. |
| Lookups | A3/A4 P0 | **P1** | Blocks forms, but no exploit; highest-leverage P1. |
| `manage_org_chart` | A4 P0; A3 P2 | **P1** | Confirmed permission-parity defect; small local fix. |
| Out-of-scope 403 | A1 P1; A3 P2/contract | **P1** | Existence oracle for national codes; no data read. Treat as privacy hardening with a breaking-change plan. |
| Deactivation credential revival | A2 P2 (finding), P1 (work item) | **P1** | A restored account can reuse pre-deactivation credentials; security lifecycle gap. |
| Identity audit | A2 P1 | **P1** | Accountability for the highest-risk operations. |
| Dashboard/report gate mismatch | A6 P1 | **P1** | Ordinary authenticated users cannot reproduce `/dashboard`; reports require `manage_personnel`. |
| Unit list query | A4 P1 | **P1** | No `ORDER BY` means unstable pagination; data-correctness issue. |
| Person status lifecycle | A4 P1 (NI) | **P2** | The column is dead on all surfaces; fixing it is data/product work, not API parity alone. |
| Disease writes | A1/A3 P2 (intentional) | **P2 / product** | Deliberate PII decision; do not schedule as parity without revisiting ADR 0002/0003. |
| GPS/location | A5 P3 | **P3** | Greenfield; no existing capability. |
| Offline | A5 P2 | **P2** | Existing LAN mode works; disconnected mode is a documented limitation, not an API defect. |

No report's evidence justified an unconditional P0. The consolidated P0 is explicitly conditional on the client platform decision.

---

## 9. Dependency map

### 9.1 Root causes and symptoms

| Root problem | Symptoms / dependent findings |
|---|---|
| **No shared catalog read surface** | Unit/person create forms need hardcoded ids (B01); person/unit filters incomplete (B04/B05/B08); reports lack labels (B18); lookup CRUD cannot be designed (B02/B03). |
| **Identity administration never left Livewire** | No user/role APIs (I01/I02); no password change (I03); no audit (I06); no effective scope endpoint (I08); org admin depends on web (B06). |
| **File workflows are session-shaped** | Exports (B23), imports (B22), backup (B26), async status (B22) all depend on Livewire/session state. |
| **Response contract grew per module** | Envelope/pagination (F03), error body (F04), dates (F07), OpenAPI precision (F13), generated names (F12). |
| **Authorization is duplicated in routes + Livewire + ability map** | Org-chart mismatch (B07), permission discoverability (F06), unknown-permission 403 risk (I10), step-up API gap (I10). |
| **Boundary/GIS writes are Livewire-only** | Boundary read/write (G01/G02), region polygons (G03), map config (G04), spatial helpers (G05). |
| **Aggregates are module-local** | Dashboard (B17), reports (B18), Zabbix sync (B16), activity feed (B20). |

### 9.2 Hard dependencies

```text
Phase 0 decisions ──► Phase 1 contract ──► all new endpoints
Phase 0 client type ──► CORS (F01) / no CORS for native
Phase 1 ability map ──► every new route gate (F06)
Phase 1 route guard test ──► safety net for Phases 2–6
Phase 1 out-of-scope policy ──► Person/Unit/Boundary APIs (F09, G01/G02)
Phase 1 envelope decision ──► new paginated endpoints (F03)
Phase 2 identity API ──► Phase 3 org admin (units/persons assignments)
Phase 2 effective scope ──► Phase 6 boundary/region scope
Phase 3 catalogs ──► Phase 3 unit/person writes ──► Phase 4 business forms
Phase 4 Zabbix registry ──► telemetry client ──► Phase 7 verification
Phase 5 exports/imports ──► Phase 7 file workflows
Phase 6 GIS geometry ──► map editing client ──► Phase 7 GIS verification
```

### 9.3 Parallelizable work

- **Catalog reads** (B01) can proceed beside **identity password-change/deactivation** (I03/I05) and **contract tests** (F05/F03).
- **User API** (I01) and **role/permission API** (I02) share `RoleGuard`/scope but can be separate lanes.
- **Ticket list parity** (B10) and **unit query parity** (B05) are independent.
- **Reports parity** (B18) and **export APIs** (B23) share aggregation/filters but can run in parallel once the contract is fixed.
- **GIS boundary read** (G01) and **region polygons** (G03) are read-only and independent of boundary writes (G02).
- **Docs/OpenAPI precision** (F13) can trail each lane, but must land in the same PR as the route/response change.

### 9.4 Sequential work

- Client-platform decision → CORS implementation.
- Versioning/envelope decision → any breaking change to existing responses.
- Catalog reads → unit/person create forms → business workflow tests.
- Identity admin API → delegated-privilege/last-admin tests → org admin features.
- Boundary service extraction → web + API share write/delete validation → cascade-safety test.
- Import job/status contract → API import endpoints.

---

## 10. Phased implementation roadmap

### Phase 0 — Decisions and guardrails

**Objective:** settle the decisions that change scope and prevent rework, and add the cheap safety nets.

**Findings:** F01, F02, F05, F09, F03 (policy only).

**Priority:** P0 conditional / P1.

**Dependencies:** none.

**Order:**
1. Decide the independent client platform (native bearer vs browser SPA/Flutter Web). If browser, F01 is P0.
2. Decide parity scope: admin APIs, imports/exports, backups, disease/patient writes, MFA.
3. Decide versioning/deprecation policy (`/api/v1` vs media type) and the breaking-change policy for 403→404 and envelopes.
4. Add the route-wide auth/ability guard test and CORS/envelope contract tests.

**Deliverables:** decision record(s); a parity-scope matrix with explicit exclusions; route-guard test; CORS preflight test skeleton; contract-test skeleton.

**Acceptance:** decisions recorded and linked from #2202; the guard test fails on a deliberately unguarded fixture route; CORS test asserts configured vs unconfigured origins.

**Verification:** `composer test` targeted files; route enumeration test; no behavior change.

**Risks:** decisions stall the roadmap; a browser client choice escalates CORS; breaking changes affect the existing Flutter client.

---

### Phase 1 — Contract foundation

**Objective:** make every API response, error, route and permission gate predictable before adding surface area.

**Findings:** F02, F03, F04, F05, F06, F07, F09, F11, F13.

**Priority:** P1.

**Dependencies:** Phase 0 decisions (versioning/envelope/out-of-scope).

**Order:**
1. Route-wide auth/ability guard test + CORS preflight test.
2. Central permission→ability map/service, with a test that every route ability is minted by a seeded role.
3. Shared success/pagination contract for new endpoints; document existing exceptions; add `per_page` to Ticket; standardize Zabbix 503 to `{message}`.
4. Out-of-scope reads return 404 (or a generic 403) for Person/Unit, with a version/announcement.
5. Extract auth/token closures into a controller/service; move web-only export controllers out of `Api`.
6. OpenAPI precision: 503/304/binary, typed fields, per-endpoint GIS parameters; regenerate in the same PR.

**Deliverables:** guard tests, contract schemas, ability-map service, normalized errors, updated OpenAPI.

**Acceptance:** no `/api/*` route without `auth:sanctum` (except login); every non-self-scoped route has an ability; every ability is reachable from a seeded role; one paginated shape (or documented allowlist); 422/401/403/404/503 bodies match the contract; OpenAPI drift check passes.

**Verification:** `composer verify`; targeted contract tests; route enumeration; preflight test.

**Risks:** breaking existing clients; ability-map drift; Scramble transformer gaps.

---

### Phase 2 — Identity and access

**Objective:** make account, role and permission administration possible from an independent client without weakening the delegated-admin model.

**Findings:** I01, I02, I03, I05, I06, I08 (plus I04/I07/I09/I10 later).

**Priority:** P1.

**Dependencies:** Phase 1 ability map and route guard.

**Order:**
1. `POST /api/user/password` (current password, confirmation, revoke all tokens, throttle, audit).
2. Deactivation/restore: delete tokens, clear `remember_token`, bump `session_epoch`; test both directions.
3. Identity audit: API login/logout, user mutations, role/permission mutations, password change/reset, failed step-up; allowlisted deltas only.
4. User API, reusing `RoleGuard`, unit scope, last-admin/self-demotion guards and step-up design.
5. Role/permission API (read first, writes behind the delegation ceiling).
6. `GET /api/me/scope` (memberships + effective ids).

**Deliverables:** controllers/services, requests, resources, audit calls, OpenAPI paths, tests.

**Acceptance:** a `manage_users`-only token gets 403 on role/permission deltas; a target outside scope gets 403/404 and no data; last admin cannot be removed; deactivation leaves zero active tokens; audit rows contain no secrets; `[]` scope stays fail-closed.

**Verification:** feature tests with real bearer tokens mirroring `UsersManagementTest`, `RolePermissionMutatorAuthorizationTest`, `SanctumTokenRevocationTest`; cross-unit and privilege-escalation cases.

**Risks:** step-up is session-bound (design an API re-auth); unknown permission names silently 403; seeding must run everywhere.

---

### Phase 3 — Shared catalogs and Organization/HR writes

**Objective:** let a client build every unit/person form and perform the missing unit lifecycle operations without hardcoded ids.

**Findings:** B01, B02, B03, B04, B05, B06, B07, B08, B09.

**Priority:** P1 (B02/B03/B06/B09 P2).

**Dependencies:** Phase 1 contract; Phase 2 effective scope for assignments.

**Order:**
1. Lookup/classifier reads: unit types + allowed parents, regions, semat/tahsil/estekhdam/radif.
2. Org-chart permission parity: accept `manage_org_chart` on `/api/hr/*`.
3. Unit list query contract: search, sort allowlist, filters, deterministic order, region/parent names.
4. Unit lifecycle write parity: `can_receive_tickets`, `is_active`, activate/deactivate, population.
5. Person filter parity: tahsil/estekhdam/radif/status; decide the status write path.
6. Tree/org-chart detail parity: search, descendant/user counts, documented subtree semantics.
7. Lookup CRUD and unit-type/region administration only if the product requires runtime administration.

**Deliverables:** catalog endpoints, unit/person request updates, response-shape fixes, OpenAPI, parity tests.

**Acceptance:** a token client can create a unit and a person using only API-discovered ids; two page requests on unchanged data contain no duplicates/omissions; flags and population round-trip; `manage_org_chart`-only users get 200; region/parent/cycle/root rules unchanged.

**Verification:** `UnitApiTest`/`PersonApiTest`/`HrApiTest` extensions; `SidebarPermissionsTest` parity; region-scope and empty-scope cases.

**Risks:** region-scope divergence (province→county); reactivation after a unit leaves ancestor scope; type-change subtree validation; cache invalidation.

---

### Phase 4 — Business workflows and operational parity

**Objective:** close the ticket, hardware, maintenance, Zabbix and dashboard gaps.

**Findings:** B10, B11, B12, B13, B14, B15, B16, B17.

**Priority:** P1 (B11–B15 P2).

**Dependencies:** Phase 1 contract; Phase 3 catalogs/units for form pickers.

**Order:**
1. Ticket list parity: sent view, date range on a documented calendar, group mapping, content search, `per_page`.
2. Transition audit parity (`audit: true`) and a parity test against the web rows.
3. Bulk complete/forward with identical skip/lock/notification/todo side effects.
4. Archive endpoint (timestamp-only, one-way, idempotent).
5. Hardware create `shutdown` + deleted-hardware list.
6. Maintenance schedule CRUD.
7. Zabbix device registry read + sync status.
8. Dashboard aggregate endpoint with the same scope and null-unit todo rule.

**Deliverables:** controllers/requests/resources, services, OpenAPI, parity tests.

**Acceptance:** a sent ticket is visible to creator/assignee/activity actor and not to an unrelated same-unit user; date/content/group filters match; bulk retries are idempotent; API transitions write the same audit rows; dashboard counters match the web for the same scope; empty scope returns zeros, not an error.

**Verification:** `TicketApiTest`/`TicketsFilterParityTest`, new bulk/archive tests, `TrafficApiTest`, dashboard tests, Zabbix registry fail-closed tests.

**Risks:** bulk side effects (todos, notifications, audit); cache invalidation; `zabbix_devices` is global (no unit column); dashboard gate decision.

---

### Phase 5 — Reports, files and supporting services

**Objective:** deliver export/import/report/activity/settings/search parity.

**Findings:** B18, B19, B20, B21, B22, B23, B26 (P3 items later).

**Priority:** P1 (B18/B22/B23); P2/P3 others.

**Dependencies:** Phase 1 contract; Phase 3 filters; Phase 4 report data.

**Order:**
1. Bearer-token exports for hardware/persons/units with the web filters, scope and columns.
2. Report parity: persons report, no-boundary report, hierarchy/date/status filters, `overdue`/`by_unit`/detail slices.
3. Import workflow API: upload/preview/confirm/status/history, reusing `import_runs`/`ImportStatus`.
4. Activity-log API and settings/profile API.
5. Global search API (permission-aware, scoped).
6. Backup/tools/daily-report/notification-preference APIs only after explicit product approval.

**Deliverables:** export/import endpoints, report endpoints, activity/settings/search APIs, OpenAPI, tests.

**Acceptance:** a bearer token downloads the same file as the web export; empty scope returns an empty sheet, never all rows; exports get a dedicated throttle; import confirm is idempotent per dispatch; reports return the same aggregates/rows as the pages; activity/settings expose only allowlisted fields.

**Verification:** `HardwareExportTest`/`PersonsExportTest`/`UnitsExportTest` equivalents on the API path; import job tests; report parity tests; empty-scope tests.

**Risks:** session-shaped controllers cannot be aliased; file size/mime; async status; report cache keys must include filters.

---

### Phase 6 — GIS geometry and map services

**Objective:** make map editing and geometry consumption possible through the API without breaking the CASCADE invariant.

**Findings:** G01, G02, G03, G04, G05, G06, G07 (G08–G11 optional/verification).

**Priority:** P1 (G01–G03); P2 others.

**Dependencies:** Phase 1 out-of-scope policy; Phase 2 effective scope; Phase 3 unit writes.

**Order:**
1. Extract boundary save/delete logic from Livewire into a shared service.
2. `GET /api/.../boundary` (choose bare geometry vs Feature and document it).
3. `PUT/DELETE` boundary, null `boundary_id` before deleting inside a transaction.
4. Scoped region polygon endpoint.
5. Map-config endpoint.
6. Spatial query helpers (point-in-polygon, nearby, intersects).
7. Resolve/drop stale `units.geom`; document LAN-vs-disconnected offline.

**Deliverables:** geo endpoints, service, OpenAPI, PostGIS tests, offline matrix.

**Acceptance:** 200 with Polygon/MultiPolygon; 404 when null; 403 out of scope; empty scope returns an empty FeatureCollection; invalid geometry is 422; deleting a boundary never removes a unit/subtree; config matches `config('map.*')`.

**Verification:** `BoundaryModelTest`, `UnitsMapLivewireTest` parity, `GisApiTest`, PostGIS geometry tests, cascade-safety test.

**Risks:** CASCADE data loss; Polygon→MultiPolygon coercion; production boundary coverage; stale `geom`.

---

### Phase 7 — Independent-client verification and parity sign-off

**Objective:** prove an independent client can complete the agreed workflows using only the API.

**Findings:** all P0/P1/P2 findings; F05/F13 verification; T gaps.

**Priority:** P1.

**Dependencies:** Phases 1–6.

**Order:**
1. Build a token-only client harness (no session, no Livewire) covering login → catalogs → units/persons → tickets → reports → exports → GIS.
2. Run conformance against the committed OpenAPI; fail on undocumented shapes.
3. Run the full `composer verify` suite and the CI matrix; add the external-client E2E lane.
4. Produce the final parity matrix and sign-off, with explicit exclusions.

**Deliverables:** external-client E2E suite, parity matrix, final audit note.

**Acceptance:** every required workflow completes without Livewire/session internals; empty scope is fail-closed; 401/403/404/422/429/503 are predictable; OpenAPI matches behavior; documented exclusions are approved.

**Verification:** external-client E2E in CI; route guard; contract tests; PostGIS; full suite.

**Risks:** no client exists yet; client platform undecided; runtime-only defects; production data gaps.

---

## 11. API feature-parity acceptance criteria

Parity is **not** “all routes exist”. It is satisfied only when all of the following hold for the agreed scope:

1. **Capability mapping.** Every relevant web capability is mapped to an API operation (or an explicitly approved exclusion) in a maintained matrix.
2. **Authorization.** Every API operation has `auth:sanctum` plus the correct ability **and** Spatie permission/role, with nested groups treated as AND; self-scoped/public exemptions are an explicit allowlist.
3. **Scope.** Every unit-scoped read/write uses `UnitScopedRequest`/`AccessService` unconditionally; `[]` means “nothing”, never “all”.
4. **Validation.** Request inputs are validated (`PerPage`, `ReportDays`, numeric FK `integer` before `exists`, file mimes/size); malformed input returns 422, not 500.
5. **Response consistency.** Paginated lists use one documented shape; mutations use a documented shape; dates are ISO-8601 UTC or `Y-m-d`; booleans are real booleans.
6. **Predictable errors.** 401/403/404/422/429/503 have one documented envelope; out-of-scope resources are indistinguishable from missing where required.
7. **Pagination/filtering/sorting/relationships.** Lists support the documented controls; relationships are eager-loaded without N+1; sort columns are allowlisted.
8. **GIS correctness.** PostGIS `geometry(MULTIPOLYGON,4326)` is read/written through one documented serialization; boundary delete nulls the FK first; empty scope yields empty geometry sets.
9. **Behavioral tests.** Tests exercise real bearer tokens and database state; a route’s existence is not evidence of behavior; empty-scope, cross-unit, last-admin, replay and cascade cases are covered.
10. **Documentation.** `docs/api/openapi.json` is regenerated in the same PR as every route/response change; the docs reflect the implemented contract.
11. **Independent-client proof.** A token-only client can perform the agreed workflows — login/refresh/logout, catalogs, unit/person management, tickets/comments/attachments, reports, exports/imports (if in scope), GIS reads/writes (if in scope), notifications — without Livewire internals or web-session behavior.
12. **Explicit exclusions.** Disease/patient writes, backups, tools, MFA, GPS and system configuration are either implemented or recorded as approved product exclusions with a revisit trigger.

---

## 12. Testing and verification strategy

### 12.1 Layers

| Layer | What it must prove |
|---|---|
| Route inventory guard | Every `/api/*` route is authenticated and carries an ability, except the documented allowlist. |
| Ability/permission parity | Every ability used by a route is mintable from at least one seeded role; unknown permissions do not silently 403 normal users. |
| Contract tests | Success/error/pagination shapes, date formats, OpenAPI drift, 503/304/binary responses. |
| Domain feature tests | Real bearer tokens, explicit abilities, database assertions, empty scope, cross-unit 403/404, last-admin/delegation, replay/family revocation. |
| File tests | MIME/size/cap, private disk, scoped download, empty-scope export, idempotent import dispatch. |
| PostGIS tests | Bare geometry vs Feature contract, Polygon/MultiPolygon, point-in-polygon, boundary cascade safety, stale `geom`. |
| CORS test | Configured origin passes preflight; unconfigured origin is rejected; credentials only with explicit origins. |
| External-client E2E | Token-only workflows with no session/Livewire; CI lane. |
| Full suite | `composer verify` at the settled state; CI matrix is the final authority. |

### 12.2 Rules

- Use `InteractsWithTestSetup`; never re-seed ad hoc. After explicit IDs, resync Postgres sequences.
- Assert on the database, not on Livewire component status.
- Run Pest only through `composer test`/`composer verify`.
- Regenerate the PHPStan baseline after editing baselined code; the diff must add 0 entries.
- Regenerate `docs/api/openapi.json` in the same PR.
- New routes ship with a guard test and a contract test.
- A test that only asserts a route is registered does **not** count as coverage.

### 12.3 What this consolidation did not do

No test suite, HTTP request, CORS preflight, database query or independent-client run was executed. Every “works” statement is static evidence from `57f9c044`. Re-run the suite and re-verify the P0/P1 findings against the target branch before implementation.

---

## 13. Risks, blockers and unresolved questions

| # | Risk / blocker | Impact | Needed decision / mitigation |
|---|---|---|---|
| R1 | Client platform undecided (native vs browser SPA) | CORS is P0 or irrelevant | Product decision in Phase 0 |
| R2 | Admin/import/export/backup/disease scope undecided | Some “MISSING” items may be approved exclusions | Parity-scope matrix in Phase 0 |
| R3 | No independent client exists yet | Parity cannot be proven at runtime | Build a token-only harness in Phase 7 |
| R4 | Existing Flutter client depends on `/api/user` raw `n_code` and current status codes | Breaking changes risk the shipped client | Version/announce; additive fields first |
| R5 | Production permission seeding unknown | Unknown permission ⇒ silent 403 for non-admins | Verify seeders in every deployment; reuse permissions |
| R6 | Breaking envelope/403→404 changes | Client breakage | Versioning/deprecation decision before implementation |
| R7 | Boundary CASCADE and stale `units.geom` | Data loss / wrong spatial results | Shared service + null-before-delete test; drop or sync `geom` |
| R8 | Production boundary/region coverage unknown | Maps can be structurally complete but empty | Data audit before GIS parity sign-off |
| R9 | `persons.status` and `hire_date` are effectively unwritten | HR dashboards/analytics may be misleading | Data-owner verification; decide write path |
| R10 | Zabbix devices are global and registry is web-only | Telemetry client cannot discover item IDs | Registry read API; decide per-unit scoping |
| R11 | Offline definition ambiguous (LAN vs disconnected) | Expectation mismatch | Document “LAN-only”; add caching only if required |
| R12 | Step-up is session-bound | Admin API needs a different re-auth design | Design re-auth before user/role writes |
| R13 | Import/export controllers are session-shaped | Simple route aliasing will not work | Design request-shaped endpoints and async status |
| R14 | Test counts are static; suite not run | Findings may drift | Re-run `composer verify` before implementation |
| R15 | OpenAPI is generated from code but not a runtime validator | Undocumented shapes can ship | Contract tests + transformer coverage |

**Unresolved questions:** target client platform; whether admin APIs are required; whether import/export/backup are mobile requirements; whether `manage_org_chart` holders exist in production; whether `persons.status` is maintained externally; whether offline means LAN or fully disconnected; whether Zabbix monitoring should be unit-scoped; whether disease writes remain excluded.

---

## 14. Recommended immediate next actions

1. **Decide the client platform and parity scope** (native vs browser; admin/import/export/backup/disease). Record the decision and link it from #2202.
2. **Add the route-wide auth/ability guard test** — the cheapest protection against future regressions.
3. **Add the lookup/classifier read endpoints** — the highest-leverage unblocker for every create/edit form.
4. **Add API password change and deactivation credential revocation** — the two smallest security-lifecycle fixes.
5. **Fix the `/api/hr/*` `manage_org_chart` gate parity** — one route-level change plus a test.
6. **Agree the versioning/envelope/out-of-scope policy** before changing any existing response or status code.
7. **Re-run `composer verify` and re-verify the consolidated findings** at the target branch before starting Phase 1 implementation.

---

## 15. Publication status

- This consolidated report is published in [#2209](https://github.com/asgarimehdi/h-dashboard/discussions/2209).
- A summary comment is published in the central initiative [#2202](https://github.com/asgarimehdi/h-dashboard/discussions/2202).
- No repository file, commit, branch, PR or Issue was created.
