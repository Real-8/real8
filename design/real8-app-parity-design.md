<!--
SPDX-FileCopyrightText: Copyright Logically Magic Inc. <hello@logicallymagic.com>
SPDX-FileCopyrightText: Copyright Hamid Jahanzad <Hamid@Jahanzad.com>
SPDX-FileCopyrightText: Copyright Contributors to the Real8
SPDX-License-Identifier: Apache-2.0
-->

# Real8 - Product app parity design

> Status: design of record for `real8-app` and the backend behaviours the
> Angular iReal application used to provide in-browser. Group-level
> architecture: `real8/DESIGN.md`.

## 1. Scope & Context

The Angular iReal application is the source product. It is replaced by the
Flutter `real8-app` (and the SDUI `real8-admin` console). This design lists
every surface of the source application and names where each one lands.

The migration is **complete and target-state**: nothing in the source
application is dropped and nothing is left as a follow-up. A capability that
lives in the browser today moves to the service that owns its data (the
platform rule: the browser never does the service's work).

## 2. What the source application contains

Measured on the Angular tree (`frontend/projects/ireal`):

| Area | Source | Lines |
|---|---|---|
| Blueprint 3D engine | `lib/blueprint/**` (62 files, 43 three.js imports) | 15,439 |
| Workspace tools | `components/tool/**` (15 tools) | 15,081 |
| Pages | `pages/**` (map, chats, verification, login, legal, test) | 2,000 |
| Services | `services/**` (mls, google, map, school, queue, email, speech) | 5,044 |
| Components | `components/**` (floorplan, payment, profile, property, social, form, header, footer, contents, walkthrough, test) | 5,900 |
| Text 3D | `lib/text3/**` | 363 |

### 2.1 The 3D engine

`lib/blueprint` is a room planner: a plan model (corners, walls, rooms, half
edges), parametric doors and windows, floor and wall materials, a 2D editor
(`viewer2d`, the directory itself was dropped from the tree; `blueprint.ts`
is dead code), a three.js 3D viewer (`viewer3d`, 11 files), and an OpenCV
line-detection step (`detect`).

### 2.2 The workspace tools

Each tool is a panel in the workspace message bus
(`defs/messages/messages.ts`): map, map3d, globe, search, table, view
(layout host), price (appraisal), mortgage, rank, chart, agent, camera,
augment, scanner, listing, preview.

The Angular tools talk through a shared event bus (`LMBaseComponent` message
subscriptions: `FilterSet`, `TableSelectItem`, `MLSQueryResult`, bounds,
markers, `Map3dView`, `ActivateAR`, `Theme`). The message classes are the
contract between panels.

### 2.3 The pages

- Login and legal pages: identity is Sentin8:Auth; the legal pages are static
  content.
- Verification: the email-verification loop; identity is Sentin8:Auth.
- Chats: the message center; delivery is Sentin8:Post.
- Map: the workspace page that hosts the map and the tool panels.
- Test: developer fixtures.

### 2.4 The services

`MLSService` (1,400 lines) is the local data layer: it reads listing records
and keeps the in-memory index, filters, groupings, favorites, comparables and
the finance settings. `DataFile` (833 lines) loads the per-board data files.
`Regressions` (266 lines) is the appraisal regression reader. `query.ts`
(333 lines) is the filter evaluator. The Google, map, school, queue, email
and speech services wrap external providers or browser sensors.

## 3. Where each surface lands

### 3.1 Platform-first rules that decide the destination

1. **The browser never does the service's work.** Appraisal arithmetic,
   filter evaluation, geocoding, building tiles, detection and CSV parsing
   move to the owning `real8` service.
2. **The app is a rendering host.** It holds the panel chrome, the layout and
   the interaction state; every fact comes from a service through
   `Sentin8:BFF`.
3. **Generic infrastructure goes in the platform package; vertical vocabulary
   stays in the vertical.** The workspace layout host, device bridge, page
   shell and request queue are vertical-neutral, so they live in
   `../sentin8/sentin8-flutter`. The floorplan model, editor, 3D stage and
   door/item catalogues are real-estate vocabulary, so they live in the
   real8-owned `real8-floorplan-ui` package; only real8 depends on it.

### 3.2 Destination matrix

| Source | Destination | Owner |
|---|---|---|
| `lib/blueprint/model` (plan model) | `real8-floorplan` service: designs, rooms, walls, corners as JSONB + validation rules | `real8-floorplan` |
| `lib/blueprint/viewer3d` + `viewer2d` | `real8-floorplan-ui` 3D/2D stage widgets; `real8-app` floorplan page | `real8-floorplan-ui` + `real8-app` |
| `lib/blueprint/parametrics` + `items` | `real8-floorplan-ui` parametric catalogue + `real8-floorplan` item registry | `real8-floorplan-ui` + `real8-floorplan` |
| `lib/blueprint/materials` + textures | `real8-app` asset bundle + `Sentin8:Storage` object keys | `real8-floorplan` |
| `lib/blueprint/detect` + opencv + tflite | `real8-floorplan` detection endpoint; the app uploads an image and reads detections | `real8-floorplan` |
| `tools/i-map`, `i-map3d`, `i-globe` | `sentin8-flutter` map stage + `real8-geo` tiles/places; `real8-app` workspace | SDK + `real8-geo` |
| `tools/i-search` + `query.ts` | `real8-listings` search endpoint (filter evaluation server side) + `sentin8-flutter` filter panel | `real8-listings` |
| `tools/i-table` | `sentin8-flutter` table widget + `real8-listings` paged query | SDK + `real8-listings` |
| `tools/i-view` (layout) | `sentin8-flutter` window/layout host; layout saved in `real8-accounts` | SDK + `real8-accounts` |
| `tools/i-price` + `regressions.ts` | `real8-valuation` appraisal endpoint (already present) + `real8-app` price panel | `real8-valuation` |
| `tools/i-mortgage` + `affordability` | `real8-valuation` finance settings + `real8-app` mortgage panel | `real8-valuation` |
| `tools/i-rank`, `i-chart` | `real8-app` panels over `real8-listings` aggregates | `real8-app` |
| `tools/i-agent`, `i-listing`, `i-preview` | `real8-app` panels over `real8-listings` / `real8-mls` | `real8-app` |
| `tools/i-camera`, `i-augment`, `i-scanner` | `sentin8-flutter` device sensors + `real8-app` scan panel | SDK + `real8-app` |
| `components/floorplan` | `real8-app` floorplan editor page | `real8-app` |
| `components/payment` | `real8-accounts` subscription state + `sentin8-flutter` payment panel | `real8-accounts` |
| `components/profile` | `real8-accounts` person + workspace + `real8-app` profile page | `real8-accounts` |
| `components/property` | `real8-listings` listing detail + `real8-app` property panel | `real8-listings` |
| `components/social` | `real8-app` share/print panels | `real8-app` |
| `components/header`, `footer`, `contents`, `walkthrough`, `form` | `sentin8-flutter` shell widgets | SDK |
| `pages/login`, `verification` | Sentin8:Auth through the BFF session | Sentin8:Auth + BFF |
| `pages/legal` | `real8-app` static legal pages | `real8-app` |
| `pages/chats` | Sentin8:Post message center | Sentin8:Post |
| `pages/map` | `real8-app` workspace page | `real8-app` |
| `services/school`, `mall` | `real8-geo` point-of-interest sets (CSV loaded by the operator seed) | `real8-geo` |
| `services/map/building3d` | `real8-geo` building tile proxy | `real8-geo` |
| `services/google/*` | Sentin8:AI (dialog flow) + `real8-geo` geocoder proxy (credential reference) | Sentin8:AI + `real8-geo` |
| `services/email` | Sentin8:Post | Sentin8:Post |
| `services/speech`, `mobile-sensors` | `sentin8-flutter` device bridge | SDK |
| `services/queue/http-queue` | `sentin8-flutter` request queue (or drop: the service is the queue) | SDK |
| `lib/text3` | `real8-floorplan-ui` 3D text labels | `real8-floorplan-ui` |

### 3.3 What the SDK gained (built and tested)

| Module | Public surface | Tests |
|---|---|---|
| `workspace/layout_tree.dart` | `SplitAxis`, sealed `LayoutNode` (`SplitNode`, `PanelNode`), `WorkspaceLayout`, `LayoutTree` | `workspace_layout_test.dart` |
| `workspace/workspace_bus.dart` | `WorkspaceEvent` (`SelectionChanged`, `FilterChanged`, `BoundsChanged`, `QueryResult`), `WorkspaceBus` with replay | `workspace_layout_test.dart` |
| `workspace/workspace_host.dart` | `WorkspaceHost`, `WorkspaceTool`, `PanelBuilder`, `PoppedOutPanel` | `workspace_layout_test.dart` |
| `real8-floorplan-ui`: `floorplan/plan_model.dart` | `Plan`, `PlanPoint`, `PlanWall`, `PlanRoom`, `PlanItem`, `FloorGeometry` (floor, ceiling, wall, item quads) | `floorplan_model_test.dart` |
| `real8-floorplan-ui`: `floorplan/floorplan_editor.dart` | `Floorplan2DEditor`, `Floorplan3DStage` with item surface colouring and label sprites | `floorplan_model_test.dart` |
| `real8-floorplan-ui`: `floorplan/parametric_door.dart` | `ParametricDoor` over six `DoorModel` values, `DoorParameters`, `DoorOpenDirection`, `DoorHandleType`, `RgbColor`, `ParametricCatalogue` | `floorplan_catalogue_test.dart` |
| `real8-floorplan-ui`: `floorplan/item_catalogue.dart` | `ItemDefinition`, `ItemAttachment`, `ItemCatalogue` (doors, window, furniture) | `floorplan_catalogue_test.dart` |
| `real8-floorplan-ui`: `floorplan/text3d.dart` | `Text3D`, `Text3DOptions`, `Text3DAlign`, `Text3DKind`, `RoomLabel` | `floorplan_catalogue_test.dart` |
| `device/device_bridge.dart` (+ `_web` / `_io`) | capability probe, camera capture, position, motion, speech | `device_bridge_test.dart` |
| `shell/content_shell.dart` | `ContentHeader`, `ContentsList`, `WalkerView`, `ContentFooter` | `shell_queue_test.dart` |
| `utils/request_queue.dart` | `RequestQueue`, `QueuedRequest`, `QueueOutcome`, `DrainResult` | `shell_queue_test.dart` |

Vertical arithmetic stays in the app: `real8-app/lib/domain/finance.dart` holds
the mortgage and affordability calculator (the app's own `calcMortagePayment`
and `calcAffordable` port), so the shared SDK stays vertical-neutral.

## 4. The 3D stage

The tree already renders 3D in Flutter: `loon8/loon8-3d` runs on
`flutter_scene` (a `SceneView` over a `Scene`, glTF models, camera, lights).
Real8 uses the same engine rather than a browser WebGL stack.

```mermaid
graph TD
    subgraph App["real8-app"]
        FP[Floorplan editor page] --> STAGE[Floor3DStage]
        FP --> PLAN[Plan model controller]
        STAGE --> SCENE[flutter_scene SceneView]
        PLAN -->|save design JSON| FLP[real8-floorplan]
        FP -->|detect image| FLP
        STAGE -->|pick/room click| PANEL[Room / item inspector]
    end
```

- **Plan model** - the room planner data (boundary polygon, wall segments,
  corners, rooms, room items) is a Dart model in `sentin8-flutter` and a
  JSONB schema in `real8-floorplan`. The 2D editor edits it; the 3D stage
  extrudes it.
- **Extrusion** - walls become quads, floors and ceilings become planes, the
  parametric door and window catalogue places openings, and the item catalogue
  emits a bounding box per placed item. The geometry builder is a pure
  function so it is unit tested without a GPU.
- **Items and doors** - a `PlanItem.kind` resolves through `ItemCatalogue`; a
  door kind builds its parametric frame, leaf, handle and glass quads. An
  unknown kind is skipped rather than drawn as a placeholder box.
- **Labels** - room names are `Text3D` sprites anchored at the room centroid
  and painted over the geometry, front to back.
- **Detection** - the service receives the image bytes (through
  `Sentin8:Storage`), runs the detector, and records the detections. The app
  never loads a model.

## 5. Multi-window and the workspace

The source workspace is a golden-layout tree: a layout is a tree of splits
(`COLS`, `ROWS`) and leaves (a tool panel), with a panel that can pop out to
its own window.

- **Layout model** - a Dart tree in `sentin8-flutter` (`LayoutNode`: split
  with children and weights; panel with a tool id). The tree is persisted
  through `real8-accounts` (`search_layouts` / a new `workspace_layouts`
  table) so a user keeps the layout across sessions.
- **Host** - `sentin8-flutter` renders the tree with draggable splitters and a
  pop-out action that opens a Flutter web popup route, or a Flutter `Overlay`
  on native. The host owns the panel registry: a tool id maps to a panel
  builder.
- **Message bus** - the Angular bus is replaced by a typed `WorkspaceBus`
  (`ChangeNotifier` + event stream) in `sentin8-flutter`. Panels emit and
  listen; the bus is the only cross-panel channel.

```mermaid
flowchart LR
    Search[Search panel] -->|FilterChanged| Bus[(WorkspaceBus)]
    Bus -->|FilterChanged| Map[Map panel]
    Bus -->|FilterChanged| Table[Table panel]
    Table -->|RowSelected| Bus
    Bus -->|RowSelected| Price[Price panel]
    Bus -->|RowSelected| Detail[Property detail]
```

## 6. Backend surface added for parity

Each addition is an owned route on the service that owns the data:

| Route | Service | Purpose |
|---|---|---|
| `POST /v1/schools`, `GET /v1/schools/nearby` | `real8-geo` | School point set (operator seed from `assets/schools.csv`) |
| `POST /v1/malls`, `GET /v1/malls/heatmap` | `real8-geo` | Mall point set (operator seed from `assets/malls_ontario.csv`) |
| `GET /v1/building-tiles/{z}/{x}/{y}` | `real8-geo` | Building tile proxy with cache |
| `POST /v1/places/geocode` | `real8-geo` | Geocoder proxy (credential reference) |
| `POST /v1/listings/query` | `real8-listings` | Server-side filter evaluation (`FSQuery` shape) |
| `GET /v1/listings/aggregates` | `real8-listings` | Rank and chart aggregates |
| `POST /v1/designs/{id}/extrude` | `real8-floorplan` | Validate and normalize a design for the 3D stage |
| `POST /v1/detections/detect` | `real8-floorplan` | Run a detector on an uploaded image |
| `GET /v1/detectors/{id}/labels` | `real8-floorplan` | The detector label set |
| `GET/POST /v1/workspace/layouts` | `real8-accounts` | Saved workspace layouts |
| `GET/POST /v1/subscriptions` | `real8-accounts` | Subscription state (no card data) |

## 7. Acceptance

- Every tool in the source has a Flutter panel reachable from the workspace.
- The floorplan editor draws in 2D and extrudes in 3D; a design round-trips
  through `real8-floorplan`.
- Detection runs in the service; the app shows the detections.
- The layout host splits, drags, and persists a layout.
- No capability of the source application is absent, and no browser-side
  business rule remains.
