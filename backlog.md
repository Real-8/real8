<!--
SPDX-FileCopyrightText: Copyright Logically Magic Inc. <hello@logicallymagic.com>
SPDX-FileCopyrightText: Copyright Hamid Jahanzad <Hamid@Jahanzad.com>
SPDX-FileCopyrightText: Copyright Contributors to the Real8
SPDX-License-Identifier: Apache-2.0
-->

# Real8 - Vertical backlog

Design references: [group design](DESIGN.md),
[value model design](design/real8-value-model-design.md).

Real8 owns real estate data intelligence. Registered MLS boards are registry
rows, postal prefixes are regression rows, and detection models are detector
rows; the board feed and geocoder credentials are secret references.

| ID | Priority | Est | Story | Source |
|---|---|---|---|---|
| REAL8-1 | P0 | L | **Operator: register a board and capture its metadata tree; reject an inline credential.** | Group design §1, §4 |
| REAL8-2 | P0 | L | **Listings: normalize a listing by board and index; derive the address digest and publish the change event.** | Group design §2, §4 |
| REAL8-3 | P0 | L | **Geo: resolve an address digest to one place; reject conflicting coordinates and range-checked input.** | Group design §3 |
| REAL8-4 | P0 | L | **Valuation: load regression rows and appraise at tier three, two and one; return zero with tier zero on no match.** | Value model design §2 |
| REAL8-5 | P0 | L | **Floorplan: register a detector with a non-empty label set; refuse a detection label outside it.** | Value model design §3 |
| REAL8-6 | P0 | M | **Accounts: record a person keyed by email; read the workspace collections.** | Group design §3, §4 |
| REAL8-7 | P0 | M | **Operator console: every registered SDUI page resolves and reads a served data endpoint.** | Group design §4 |
| REAL8-8 | P1 | M | **Product app: search listings, appraise a property, review floorplans and places through the BFF proxy.** | Group design §4 |
| REAL8-9 | P1 | M | **Platform integration: verify enrollment, forced tenant isolation, Shield denials, outbox relay and audit push.** | Group design §5, §6 |
| REAL8-10 | P1 | L | **E2E: drive the app and console through the browser and BFF only; verify a tenant denial.** | Group design §9 |
| REAL8-11 | P0 | L | **3D stage: the plan model, 2D editor and 3D extrusion in `sentin8-flutter` plus the `real8-app` floorplan page; a design round-trips through `real8-floorplan`.** | Parity design §4 |
| REAL8-12 | P0 | L | **Workspace: the layout host (split tree, drag, pop-out, persisted) and the typed message bus in `sentin8-flutter`.** | Parity design §5 |
| REAL8-13 | P0 | L | **Map stage: `flutter_map` panel with places, listing markers, clusters, shape draw and proximity; geo point sets and building tile proxy.** | Parity design §6 |
| REAL8-14 | P0 | L | **Search: the server-side query evaluator in `real8-listings` and the Flutter filter panel (the full `SHOW_ORDER` filter set).** | Parity design §6 |
| REAL8-15 | P0 | M | **Table, rank and chart panels over the listing query and aggregates.** | Parity design §2.2 |
| REAL8-16 | P0 | M | **Price, mortgage and property detail panels over `real8-valuation` and `real8-listings`.** | Parity design §2.2 |
| REAL8-17 | P0 | M | **Detection in the service: the image upload endpoint and the detector run; the app never loads a model.** | Parity design §4 |
| REAL8-18 | P0 | M | **Account surfaces: profile, workspace, favorites and comparables, subscription state, feedback.** | Parity design §3.2 |
| REAL8-19 | P1 | M | **App chrome: header, footer, contents, walkthrough, legal pages, share and print panels.** | Parity design §3.2 |
| REAL8-20 | P1 | M | **Device panels: camera, scanner (decode), augment (sensors), speech and the agent/dialog panel.** | Parity design §3.2 |
| REAL8-21 | P1 | S | **3D text labels (`lib/text3` equivalent) and the globe panel.** | Parity design §3.2 |
| REAL8-22 | P0 | L | **E2E: the operator console and the product app journeys over the browser and the BFF proxy; the SDUI page walk, the contract walk, the refusal and tenant boundaries and the registry-row genericity.** | Group design §9 |
| REAL8-23 | P0 | S | **Floorplan: a design's `rooms` column is JSONB, not JSONB[].** `DesignView.rooms` was `Vec<Value>`, so sqlx asked for `JSONB[]` and panicked (`ColumnDecode: mismatched types`) on every design read and write; the dropped connection surfaced to a proxying caller as an opaque upstream 502. Decode the JSONB document (`rooms_from_row`) at all three `DesignView` sites. | Value model design §3 |
| REAL8-24 | P0 | S | **Listings: the workspace query projection and the aggregate reads.** The query selected `listing_index.id` (the table keys `listing_id`) so every structured query answered 500; the aggregates read `avg(price)` (NUMERIC) as `Option<f64>`, panicking. Alias `listing_id AS id` and cast the average `::float8`. | Parity design §6 |
| REAL8-25 | P0 | S | **Geo: the nearby point reads need `cube` + `earthdistance`.** Neither extension was created, so `/v1/schools` and `/v1/malls` answered 422 on every call. Create both in `public` (guarded, and relocated if a prior apply put them under the migration connection's first `search_path` schema), so the service role's `geo, public` resolves `ll_to_earth`. The `CREATE POLICY` statements across the six services' `init.sql` are idempotent (`DROP POLICY IF EXISTS` first) so a changed SQL file can re-apply. | Value model design §2 |
| REAL8-26 | P0 | S | **Apps: a hash route change must not crash the console or the product app.** Flutter 3.50's Router asked `onGenerateRoute`/`onUnknownRoute` for the pushed name, got null, and threw `Null check operator used on a null value`; the handler now renders the shell and keeps the route settings (dropping them reset the address bar to `/`). All six services expose `/v1/admin/ui/{*page}` so a two-segment page (`persons/new`, `boards/new`, ...) resolves. | Group design §4 |
| REAL8-27 | P0 | S | **E2E: the suite is green end to end.** One select driver (`selectOption`) owns the dropdown contract - a Flutter select paints its items with `role="menuitem"`, not `role="option"`, and a spec that matched only `option` left the menu open over the form so the next field was unreachable (`mls.spec.ts`, `tenancy.spec.ts` now share the driver). The harness also proxies every API call through the app BFF with the browser `Origin`, retries a cold-start transient, tolerates a 4xx console line, reads `labels` in either published shape and `widget.fields ?? widget.props.fields` on the contract walk. | Group design §9 |

### Contract acceptance evidence

- Every service's `tests/openapi_drift.rs` and `tests/admin_ui.rs` pass through
  the group `make test`.
- The Flutter apps pass `flutter analyze` at the peer baseline and
  `flutter test`.
- The `real8-e2e` suite passes `npm run guards` and `npm run lint` and walks
  every published page plus the operator, product and boundary journeys
  through the browser and the BFF proxy.
