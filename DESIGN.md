<!--
SPDX-FileCopyrightText: Copyright Logically Magic Inc. <hello@logicallymagic.com>
SPDX-FileCopyrightText: Copyright Hamid Jahanzad <Hamid@Jahanzad.com>
SPDX-FileCopyrightText: Copyright Contributors to the Real8
SPDX-License-Identifier: Apache-2.0
-->

# Real8 - Detailed Design Document (Vertical)

> Real estate data intelligence on the Sentin8 platform

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

Per-unit detailed design documents live beside each child repository:
`real8-accounts/DESIGN.md`, `real8-mls/DESIGN.md`, `real8-listings/DESIGN.md`,
`real8-valuation/DESIGN.md`, `real8-floorplan/DESIGN.md`, `real8-geo/DESIGN.md`
and `real8-sdk/DESIGN.md`. This document covers what is visible only at the
vertical level: cross-service flows, the database, the board boundary, the
operational contract and the registration contract.

## 1. Scope & Context

The vertical owns: the `real8` PostgreSQL **database** (created by
`sentin8-cli vertical init`), the board metadata registry, the listing records,
the geocoded place index, the valuation regression model, the floorplan
detection registry, the `real8::` SDK facade, and the runtime registrations
installed by `vertical enroll`. It owns no platform infrastructure and no
other vertical's code.

**What it explicitly does NOT own:**

- Identity, OIDC, JWKS, consent - **Sentin8:Auth**.
- Authorization decisions - **Shield** (the live policy engine).
- Object storage for photos and raw listing payloads - **Sentin8:Storage**.
- Scheduling (index maintenance, model housekeeping) - **Sentin8:Cron**.
- Notifications (welcome, application status) - **Sentin8:Post**.
- Address geocoding provider accounts - an external provider reached with a
  credential reference resolved at call time.
- MLS board feeds - external board systems reach the MLS registry through the
  board adapter.
- The product user interface - the Flutter apps (`real8-app` and
  `real8-admin`), served through **Sentin8:BFF**.

**Every board is a registry row, not a code path.** A board row carries its
code, feed kind, credential secret reference and active state. A second board -
another region, another feed shape - is a board row plus its resource, class
and field metadata, with no release.

```mermaid
graph TD
    subgraph platform["Sentin8 platform (sys org, ops env)"]
        AUTH["Sentin8:Auth"]
        SHIELD["Shield"]
        BUS["Sentin8:Bus"]
        CRON["Sentin8:Cron"]
        SYS["Sentin8:Sys"]
        STOR["Sentin8:Storage"]
        POST["Sentin8:Post"]
        BFF["Sentin8:BFF<br/>/proxy/real8-{service}/*"]
    end
    subgraph real8["real8 vertical (this group)"]
        ACC["Real8:Accounts"]
        MLS["Real8:MLS"]
        LST["Real8:Listings"]
        VAL["Real8:Valuation"]
        FLP["Real8:Floorplan"]
        GEO["Real8:Geo"]
    end
    subgraph trust["Trust boundary"]
        BOARD["MLS board feed"]
        GEOCODER["Address geocoder"]
        APP["Real8:App and Real8:Admin<br/>Flutter web apps"]
    end
    PG[("real8 database<br/>schemas: accounts · mls · listings ·<br/>valuation · floorplan · geo<br/>+ outbox + audit_journal per service")]

    APP -->|"user token"| BFF
    BFF -->|"user token"| ACC & MLS & LST & VAL & FLP & GEO
    ACC & MLS & LST & VAL & FLP & GEO <--> PG
    ACC & MLS & LST & VAL & FLP & GEO -->|"verify token"| AUTH
    ACC & MLS & LST & VAL & FLP & GEO -->|"step-5 policy"| SHIELD
    ACC & MLS & LST & VAL & FLP & GEO -->|"M2M / POST /v1/audit"| SYS
    LST & MLS & VAL & FLP -->|"outbox relay / POST /v1/produce"| BUS
    BUS -->|"real8:listings:listing:changed"| GEO
    BUS -->|"real8:listings:listing:changed"| VAL
    BOARD -->|"metadata and rows"| MLS
    MLS -->|"real8:mls:class:registered"| LST
    GEOCODER -->|"resolve address"| GEO
    LST -->|"object keys"| STOR
    ACC -->|"notification"| POST
    CRON -->|"M2M / schedules"| VAL
```

## 2. Runtime Architecture

### The service set

| Service | Schema | Owns |
|---|---|---|
| `real8:accounts` | `accounts` | Person records, license status, favorites, comparables, search layouts |
| `real8:mls` | `mls` | Boards, resources, classes, fields |
| `real8:listings` | `listings` | Listing records, agents, offices, listing addresses |
| `real8:valuation` | `valuation` | Regression coefficients, appraisals, finance settings |
| `real8:floorplan` | `floorplan` | Detection models, label sets, designs, detections |
| `real8:geo` | `geo` | Places, address digests, coordinate indexes |

### Cross-service flow - listing intake to index and search

```mermaid
sequenceDiagram
    participant Board as MLS board feed
    participant MLS as Real8:MLS
    participant LST as Real8:Listings
    participant Bus as Sentin8:Bus
    participant GEO as Real8:Geo
    participant VAL as Real8:Valuation
    Board->>MLS: metadata (resources, classes, fields)
    MLS->>MLS: upsert board metadata, emit class registered
    MLS->>Bus: outbox real8:mls:class:registered
    Board->>LST: listing row
    LST->>LST: validate board/resource/class, normalize address digest
    LST->>Bus: outbox real8:listings:listing:changed
    Bus->>GEO: consume listing changed
    GEO->>GEO: resolve address to place (one place per digest)
    GEO->>GEO: write place with coordinates and geohash
    Bus->>VAL: consume listing changed
    VAL->>VAL: refresh comparable cache for the postal prefix
```

### Cross-service flow - appraisal

```mermaid
sequenceDiagram
    participant App as Real8:App
    participant BFF as Sentin8:BFF
    participant VAL as Real8:Valuation
    App->>BFF: POST /proxy/real8-valuation/v1/appraisals
    BFF->>VAL: POST /v1/appraisals (user token)
    VAL->>VAL: verify token, step-5 policy
    VAL->>VAL: resolve postal prefix (full, five, four)
    VAL->>VAL: compute sale and lease estimates with accuracy tier
    VAL-->>BFF: AppraisalView
    BFF-->>App: AppraisalView
```

The appraisal reads only the regression rows for the postal prefix. It never
calls another service on the request path.

## 3. Data Model

```mermaid
erDiagram
    BOARD ||--o{ RESOURCE : declares
    RESOURCE ||--o{ CLASS : holds
    CLASS ||--o{ FIELD : describes
    CLASS ||--o{ LISTING : classifies
    LISTING ||--|| PLACE : locates
    PLACE ||--o{ LISTING_ADDRESS : resolves
    REGRESSION ||--o{ APPRAISAL : scores
    DETECTOR ||--o{ DETECTION : detects
    DESIGN ||--o{ DETECTION : contains
    PERSON ||--o{ FAVORITE : saves
    PERSON ||--o{ COMPARABLE : groups
```

Every service schema holds its domain tables plus the per-service `outbox` and
`audit_journal` tables created by its own `init.sql`. Every table enables and
forces row-level security on `env_id`.

- **`accounts`** - `persons`, `favorites`, `comparables`, `search_layouts`.
- **`mls`** - `boards`, `resources`, `classes`, `fields`, `board_settings`.
- **`listings`** - `listings`, `listing_addresses`, `agents`, `offices`,
  `listing_photos`.
- **`valuation`** - `regressions`, `appraisals`, `finance_settings`,
  `model_versions`.
- **`floorplan`** - `detectors`, `detector_labels`, `designs`, `detections`.
- **`geo`** - `address_digests`, `places`, `place_listings`.

All identifier columns carry `env_id` and the natural key of the entity. A
cross-schema read is never performed; data travels through owner APIs or the
Bus.

## 4. API Surface

### Public (user-token) routes

| Service | Route groups |
|---|---|
| `accounts` | `/v1/persons`, `/v1/persons/{id}`, `/v1/favorites`, `/v1/comparables`, `/v1/layouts`, `/v1/workspace/layouts`, `/v1/subscriptions` |
| `mls` | `/v1/boards`, `/v1/boards/{id}/resources`, `/v1/boards/{id}/resources/{r}/classes`, `/v1/classes/{id}/fields` |
| `listings` | `/v1/listings`, `/v1/listings/{id}`, `/v1/listings/search`, `/v1/listings/query`, `/v1/listings/aggregates`, `/v1/agents`, `/v1/offices` |
| `valuation` | `/v1/appraisals`, `/v1/regressions`, `/v1/finance-settings` |
| `floorplan` | `/v1/designs`, `/v1/designs/{id}`, `/v1/detections`, `/v1/detections/detect`, `/v1/detectors` |
| `geo` | `/v1/places`, `/v1/places/resolve`, `/v1/places/search`, `/v1/schools`, `/v1/malls`, `/v1/building-tiles/{z}/{x}/{y}` |

### Internal routes

| Service | Route | Gate |
|---|---|---|
| every service | `GET /v1/health` | none |
| validation | `POST /v1/internal/schedules/run` | schedules scope |
| `geo` | `POST /v1/internal/places/refresh` | M2M scope |

### Operator surface (SDUI)

Each service publishes `GET /v1/admin/ui/{page}` and admin relative data and
form endpoints (`/v1/admin/...`). The pages are the service's operator view
over its own schema; a page definition always resolves and always points at a
route the service serves.

### Emitted events

Event names follow `real8:{service}:{resource}:{operation}` and are written to
the local outbox in the same transaction as the domain change. The parity work
added `real8:accounts:workspace:layout_saved`, `real8:accounts:subscription:saved`,
`real8:floorplan:detection:recorded` and `real8:geo:place:resolved` remain the
event contract for the new routes. The full list:

| Event | Service |
|---|---|
| `real8:mls:board:registered` | `mls` |
| `real8:mls:class:registered` | `mls` |
| `real8:listings:listing:changed` | `listings` |
| `real8:valuation:model:updated` | `valuation` |
| `real8:floorplan:detector:registered` | `floorplan` |
| `real8:geo:place:resolved` | `geo` |

## 5. Cross-Cutting Concerns

### Authentication and authorization

Every handler verifies the bearer token through `Sentin8:Auth` and then
evaluates the Shield policy action. The scope naming is
`real8:{service}:{resource}:{action}`; read scopes are distinct from write
scopes. No handler trusts a claim without a Shield decision.

### Tenant resolution and RLS

Every request resolves `env_id` from the verified identity. The handler opens a
transaction, sets the tenant context, and every statement runs under forced
row-level security. A missing tenant context denies rather than leaks.

### Idempotency

A create or update carries the natural key of the entity. A repeated request
with identical facts returns the existing row; a request that changes facts
appends a new version or conflicts. An appraisal is recorded against a request
key.

### Audit journaling

Every mutating handler writes an audit event in the same transaction. The shell
pushes pending journal rows to `Sentin8:Sys` and retries on failure; an outage
delays the push but never drops the record.

### Health and readiness

`/v1/health` returns status, service name, version, and build hash. Captain
polls it; a failing probe removes the instance from rotation.

### Observability

Each service emits request counts and telemetry through the shell. The admin
surface exposes only data already recorded; it never synthesizes metrics.

## 6. Failure Modes & Recovery

| Situation | Behavior |
|---|---|
| Board feed unavailable | MLS keeps the last known metadata; listings continue with existing classes |
| Geocoder unavailable | Listing write succeeds; geo retries from the Bus event |
| Valuation has no matching prefix | Returns zero estimates with accuracy tier zero |
| Bus outage | Outbox rows persist and relay retries; no event is lost |
| Sys audit outage | Journal rows persist and the push loop retries |
| Database outage | Handler returns 500; no partial write survives the transaction |

## 7. Concurrency & Performance Model

- Listings are partitioned by `env_id` and `board_id`; the index on
  `(env_id, board_id, index)` serves the common lookup.
- Geo lookups index on the address digest and the coordinate geohash.
- Appraisal computation reads at most three regression rows per request.
- The model registry is read-through cached in process memory and refreshed on
  a registry change.

## 8. Invariants, Insecure-Defaults Rejected, Unsafe Rationale

- A listing references an existing board, resource, and class.
- One place exists per `(env_id, address_digest)`.
- An appraisal result is derived only from registered regression rows.
- A detector's label set is non-empty and every detection names a label in its
  detector's set.
- Credentials for boards, geocoders, and detection models are secret references.
- The build rejects `unsafe`, and the vertical contains none.
- Every SQL column read matches its declared type: a JSONB document decodes
  through `serde_json::Value` (never a typed `Vec`), and an aggregate reads its
  NUMERIC average through a `float8` cast. A mismatch panics the request and
  reaches a proxying caller as an opaque upstream failure.
- A query projection names a column the schema actually has (`listing_index`
  keys `listing_id`); the read aliases it to the wire name.
- Every service's `init.sql` is re-appliable: policy creation is preceded by
  `DROP POLICY IF EXISTS`, so a changed body can re-apply through
  `sentin8-cli vertical init`.
- The nearby point reads depend on `cube` and `earthdistance` installed in
  `public`, matching the service role's `geo, public` search path.

## 9. Testing Strategy

- Unit tests pin the normalization rules: address digest, postal prefix tiers,
  appraisal accuracy tier, floorplan label validation.
- Contract tests pin the SDUI surface: every registered page resolves and every
  page data endpoint is served by the router.
- OpenAPI drift tests pin router-spec parity for every service.
- The end-to-end suite (`real8-e2e/`) drives the console and the product app
  through the browser and the BFF proxy only; it provisions a run-scoped tenant
  through `sentin8-cli`, walks every published page, exercises the operator and
  product journeys, and asserts the refusal and tenant boundaries. It never
  touches the database directly and never modifies the platform group.

## 10. Open Questions

- Whether board synchronization runs as a dedicated connector service or as a
  scheduled job inside MLS.
- Whether search relevance ranking belongs in listings or a future search
  service.
- Whether floorplan detections should remain per-design rows or be merged into
  a unified asset model.
