# Changelog - real8

## Unreleased - full parity migration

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
