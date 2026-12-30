# Changelog - real8

## Unreleased - full parity migration

- **The end-to-end suite is green end to end.** `real8-e2e/` is the Playwright suite driving the
  Real8:Admin console and the Real8:App product app through the browser and the
  Sentin8 BFF proxy: it provisions a run-scoped tenant (operator + customer) via
  `sentin8-cli`, walks every published SDUI page, checks the manifest and the
  select vocabularies against the services' published definitions, exercises the
  operator and product journeys per surface, and asserts the refusal, tenant and
  registry-genericity boundaries.
- **Console select vocabularies.** `real8:mls` and `real8:listings` publish the
  options for their select form fields (`feed_kind`, `transaction`, `status`);
  a select with no options rendered an empty dropdown an operator could never
  set.
- **Listings search projection.** `real8:listings` refreshes
  `listings.listing_index` in the same transaction as the listing write, so the
  structured query and aggregate routes scan what was stored.
- **Geo schools and malls console forms.** `real8:geo` stores the submitted
  school or mall through `POST /v1/admin/{schools,malls}` and moves the embedded
  profile apply to `POST /v1/admin/{schools,malls}/seed`.
- **Group catalog fix.** The real8 group Makefile appends its own `catalog.json`
  to `SENTIN8_CAPTAIN_CATALOG_PATHS` in the `start` recipe, so a group start
  always registers the real8 services and their platform labels with the
  captain.
- **Design writes and reads decode.** `real8:floorplan` reads a design's `rooms`
  JSONB document through `rooms_from_row`; the `Vec<Value>` read asked sqlx for
  `JSONB[]` and panicked on every design read and write, which a proxying caller
  saw as an opaque upstream 502.
- **Listing query projection and aggregates.** `real8:listings` aliases
  `listing_index.listing_id` as `id` in the structured query (the table has no
  `id` column) and casts `avg(price)` to `float8` in the aggregate reads (a
  NUMERIC returned into `Option<f64>` panicked).
- **Geo nearby reads.** `real8-geo` creates the `cube` and `earthdistance`
  extensions in `public` (guarded, relocated if a prior apply put them under the
  migration connection's first `search_path` schema), so the nearby school and
  mall reads resolve `ll_to_earth`. Every service's `init.sql` makes its
  `CREATE POLICY` statements idempotent so a changed SQL file re-applies.
- **Console and product app hash routing.** Both apps declare `onGenerateRoute`
  (keeping the route settings) so a browser hash change renders the shell
  instead of throwing in Flutter's Router; every service serves
  `/v1/admin/ui/{*page}` so a two-segment page resolves.
- **New vertical parity routes.** `real8:listings` gains the structured query
  evaluator (`POST /v1/listings/query`) and aggregates
  (`GET /v1/listings/aggregates`); `real8:geo` gains operator schools and malls
  (`GET/POST /v1/schools`, `GET/POST /v1/malls`) and cached building tiles
  (`GET /v1/building-tiles/{z}/{x}/{y}`); `real8:floorplan` gains the detection
  run (`POST /v1/detections/detect`); `real8:accounts` gains workspace layouts
  (`GET/POST /v1/workspace/layouts`) and subscriptions
  (`GET/POST /v1/subscriptions`).
- **New tables.** `geo.schools`, `geo.malls`, `geo.building_tiles`,
  `listings.listing_index`, `accounts.workspace_layouts` and
  `accounts.subscriptions`, each with forced row-level security on `env_id`.
- **Flutter SDK workspace primitives.** `sentin8` gains a layout tree
  (`LayoutTree`, `SplitNode`, `PanelNode`, `WorkspaceLayout`), a workspace event
  bus (`WorkspaceBus`), a multi-panel host with draggable splitters and pop-out
  support (`WorkspaceHost`, `PoppedOutPanel`), a floorplan plan model
  (`Plan`, `Wall`, `Room`, `Item`, `FloorGeometry`) and a two-dimensional and
  three-dimensional floorplan editor (`Floorplan2DEditor`, `Floorplan3DStage`).
- **The Real8:App parity surfaces.** The product app gains the workspace page,
  the floorplan editor page, the message center, the subscription page, the ask,
  feedback and contact pages, the privacy policy and terms of service pages, and
  the globe, agent, listing, preview, camera, scanner, augment, speech, share
  and print panels, all reachable from the shell navigation.

## 1.0.0 - the Real8 vertical: real estate intelligence

- **The real8 vertical group** (`Real-8`, domain `real8.dev`): the real
  estate data intelligence vertical, where any MLS board is a registry row,
  any postal prefix is a regression row, and any detection model is a detector
  row, not a release. Group docs (`README.md`, `DESIGN.md`, `BUSINESS.md`) and
  the design corpus under `design/` are the design of record; the service
  repos land against them.

- **The service set**: `real8:accounts` (person records, favorites,
  comparables, layouts), `real8:mls` (board metadata registry),
  `real8:listings` (normalized listing records, agents, offices),
  `real8:valuation` (regression model and appraisals), `real8:floorplan`
  (detection models, designs, detections), and `real8:geo` (the geocoded
  place index). Each service owns one schema in the `real8` database and one
  PostgreSQL role.

- **Operator-provisioned rows.** Boards, board metadata, regression
  coefficients and detection models are registry rows applied through the
  operator surface; each service carries an idempotent
  `POST /v1/admin/.../seed` applying its embedded deployment profile.

- **The SDK facade** `real8-sdk` carries the shared wire contracts for the
  vertical. Services depend on the platform SDK by git tag only.
