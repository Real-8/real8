<!--
SPDX-FileCopyrightText: Copyright Logically Magic Inc. <hello@logicallymagic.com>
SPDX-FileCopyrightText: Copyright Hamid Jahanzad <Hamid@Jahanzad.com>
SPDX-FileCopyrightText: Copyright Contributors to the Real8
SPDX-License-Identifier: Apache-2.0
-->

# Real8 - the real estate intelligence vertical

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

Real estate data intelligence on the Sentin8 platform: MLS board metadata,
listing records, location indexing, automated valuation, and floorplan
understanding, each as an enrolled service in the `real8` database.

## 1. Summary

Real8 is the real-estate domain unit of the Sentin8 platform. It owns the
`real8` PostgreSQL database, the board and listing registries, the geocoded
place index, the valuation regression model, the floorplan detection registry,
the `real8::` SDK facade, and the runtime registrations installed by
`vertical enroll`.

It owns no platform infrastructure. Identity, authorization, event bus, object
storage, scheduling, notifications, and ingress are consumed from the Sentin8
platform services.

## 2. Motivation

Real estate data arrives from many boards in many shapes. A listing that is a
`crea` row on one board and a `toronto` row on another must normalize into one
indexable record before any downstream question - "what is this property worth",
"where is it on the map", "what does its floorplan contain" - can be answered
consistently.

Three properties drive the decomposition:

- **Metadata is data, not code.** Board resources, classes, and fields are
  registry rows loaded from the board's own metadata, so onboarding another
  board is a row, not a release.
- **The valuation model is provisioned data.** Regression coefficients per
  postal prefix and the floorplan detector registry are operator-provisioned
  rows; a re-trained model is new rows, not a deploy.
- **Location is derived once.** Every listing address resolves to one geocoded
  place with a stable index, so map, search, and valuation all agree on the
  same coordinates.

## 3. Documentation map

| Document | Contents |
|---|---|
| `README.md` | This overview: what the vertical is, why it exists, how it fits |
| `DESIGN.md` | Detailed design record: cross-service flows, the `real8` database, registration contract |
| `BUSINESS.md` | Business requirements: capabilities, events, invariants, roles, KPIs |
| `CHANGELOG.md` | Group version history |
| `design/real8-value-model-design.md` | Design of record for the valuation regression and floorplan detection mechanism |
| `AGENTS.md` | Binding operating rules for work opened in this group |

Per-unit documentation lives beside each child repository: `README.md`,
`DESIGN.md`, `BUSINESS.md`, `PRODUCT.md`, and `SECURITY.md`.

The group also carries one Flutter package, `real8-floorplan-ui/`, holding the
real8-owned floorplan vocabulary (plan model, 2D editor, 3D stage, parametric
door and item catalogues). The generic workspace host, device bridge, page
shell and request queue live in the platform package
`../sentin8/sentin8-flutter` because they are not real-estate specific.

The group also carries the end-to-end suite, `real8-e2e/`, a Playwright
suite that drives the Real8:Admin console and the Real8:App product app
through a real browser and the Sentin8 BFF proxy - no direct SQL, no direct
backend calls. Its `README.md`, `DESIGN.md` and `BUSINESS.md` carry the
suite's own architecture and business framing.

## 4. Architecture & High-Level Design

```mermaid
graph TD
    subgraph platform["Sentin8 platform"]
        AUTH["Sentin8:Auth"]
        SHIELD["Shield"]
        BUS["Sentin8:Bus"]
        CRON["Sentin8:Cron"]
        SYS["Sentin8:Sys"]
        STOR["Sentin8:Storage"]
        POST["Sentin8:Post"]
        BFF["Sentin8:BFF<br/>/proxy/real8-{service}/*"]
    end
    subgraph real8["real8 vertical"]
        ACC["Real8:Accounts<br/>person records, favorites, comparables"]
        MLS["Real8:MLS<br/>boards, resources, classes, fields"]
        LST["Real8:Listings<br/>listing, agent and office records"]
        VAL["Real8:Valuation<br/>regression model and appraisals"]
        FLP["Real8:Floorplan<br/>detection registry and designs"]
        GEO["Real8:Geo<br/>geocoded place index"]
    end
    subgraph external["Trust boundary"]
        BOARD["MLS board feed<br/>RETS / DDF"]
        GEOMAP["Address geocoder<br/>credential by reference"]
        CLIENT["Real8:App and Real8:Admin<br/>Flutter web apps through Sentin8:BFF"]
    end
    PG[("real8 database<br/>schemas: accounts · mls · listings ·<br/>valuation · floorplan · geo")]

    CLIENT -->|"user token"| BFF
    BFF -->|"user token"| ACC
    BFF -->|"user token"| MLS
    BFF -->|"user token"| LST
    BFF -->|"user token"| VAL
    BFF -->|"user token"| FLP
    BFF -->|"user token"| GEO
    ACC & MLS & LST & VAL & FLP & GEO <--> PG
    LST -->|"outbox relay / POST /v1/produce"| BUS
    MLS -->|"outbox relay / POST /v1/produce"| BUS
    VAL -->|"outbox relay / POST /v1/produce"| BUS
    FLP -->|"outbox relay / POST /v1/produce"| BUS
    ACC & MLS & LST & VAL & FLP & GEO -->|"verify tokens"| AUTH
    ACC & MLS & LST & VAL & FLP & GEO -->|"step-5 policy"| SHIELD
    ACC & MLS & LST & VAL & FLP & GEO -->|"M2M / POST /v1/audit"| SYS
    BUS -->|"listing events"| GEO
    CRON -->|"M2M / schedules"| VAL
    BOARD -->|"metadata and listings"| MLS
    MLS -->|"outbox"| LST
    GEOMAP -->|"resolve address"| GEO
    LST -->|"object keys"| STOR
    ACC -->|"notification"| POST
```

The vertical group is orchestrated by its root `Makefile`; every child is an
independent repository. `DESIGN.md` documents the cross-service flows, the
database schema layout, and the registration contract.

## 5. Key Traits and Data Structures

- **Board** - one MLS board definition: prefix, feed kind, credential secret
  reference, active state. Credentials are references, never values.
- **Resource / Class / Field** - the board's metadata tree: a resource holds
  classes, a class holds fields captured from the board's own table metadata.
- **Listing** - one normalized listing: board, resource, class, index, status,
  address, location, price, digest, update and expiry timestamps, and the
  reference to the stored raw payload.
- **Place** - one geocoded address with latitude, longitude, geohash, and a
  stable index derived from the coordinates and listing id.
- **Regression** - per postal prefix (full, five-character, four-character)
  coefficients for sale and lease prediction, plus the accuracy tier of the
  match.
- **Appraisal** - a valuation request result: estimated sale and lease values,
  accuracy tier, and the postal prefix matched.
- **Detector / Design / Detection** - floorplan detection models with their
  label sets and recorded metrics, the floorplan designs the user draws, and
  the detections recorded against a design.
- **Workspace layout** - a person's multi-panel workspace tree: split axes,
  split weights and the tool id per panel. A save with the same name replaces
  the stored tree.
- **Subscription** - the person's plan selection and the billing reference the
  platform returned; the accounts service never prices a plan.
- **School / Mall** - operator-provisioned nearby place rows (name, address,
  coordinates) that the map, the listing detail and the three-dimensional globe
  read instead of a client-side asset file.
- **Building tile** - cached building footprint geometry addressed by zoom, x
  and y; a tile with no stored geometry is 404.
- **Listing index** - the flat projection the structured query and aggregate
  routes scan; refreshed from the listing write path.
- **Query filter** - a compiled field, operator and value tree with composite
  and/or groups, bound as SQL parameters; an unknown field or operator is 400.

## 6. Rationale, Trade-offs, and Alternatives

- **Separate metadata from listings.** Board metadata changes rarely and is
  shared by every listing on that board. Keeping it in its own service lets
  listings reference classes by identity instead of embedding repeated field
  dictionaries in every row.
- **One place index for the whole vertical.** Geocoding is expensive and
  non-deterministic across providers. Resolving once and indexing the result
  makes map, search, and valuation agree.
- **Model as provisioned rows over embedded model files.** Coefficients and
  detector descriptors live in the database so an operator can load a
  re-trained model without a restart. The cost is a registry table; the benefit
  is operational independence from code releases.
- **Event-driven geo indexing.** Listings publish their geocoded location and
  geo consumes it asynchronously. A geo outage delays the index but never
  blocks a listing write.
- **Rejected:** embedding regression coefficients in the binary, writing
  listings into the geo schema, geocoding inside the request path, storing
  board credentials in plain columns, and treating a missing regression prefix
  as a zero estimate instead of a "not available" result.

## 7. Internal Implementation & Invariants

- Every tenant table carries forced row-level security keyed by environment id;
  each service sets tenant context on the connection before any query.
- Every service owns its schema and its PostgreSQL role; cross-schema writes
  never happen.
- A listing's board, resource, and class must exist in the board registry.
- An address resolves to exactly one place per normalized address digest.
- An appraisal with no matching postal prefix returns a zero estimate with an
  accuracy tier of zero, never a fabricated value.
- A valuation or floorplan registry change publishes an outbox event in the
  same transaction as the change.
- Board, geocoder, and detection model credentials are secret references
  resolved at call time.

## 8. Operations & Service Contracts

### Authentication and authorization

Every service verifies the bearer token (or the certificate workload identity)
then evaluates the Shield policy action for the resource. The scope names
follow `real8:{service}:{resource}:{action}`.

### Tenant isolation and data ownership

Each service owns one schema in the `real8` database. Every table enables and
forces row-level security on `env_id`. The tenant context is set per
connection before any statement.

### Health and readiness

Each service serves `/v1/health` with status, service name, version, and build
hash on its own shell mount. Captain polls it and drains on upgrade.

### Registration and enrollment

`catalog.json` at the group root lists the services for the captain catalog.
Each child carries `service-registration.json`; the binary's
`--print-registration` emits scopes, SQL migrations, PostgreSQL roles, policies,
admin UI, OpenAPI, and event triggers for `sentin8-cli vertical init` and
`vertical enroll`.

## 9. Development

Build through the group Makefile wrappers:

- `make build` builds the SDK facade first, then each service.
- `make test` runs the SDK and every service test target.
- `make e2e` runs the end-to-end suite (the browser and the BFF proxy only).
- `make status` lists child repository heads and `make enroll` invokes the
  platform enrollment command.
- `make start` and `make stop` manage this group's fleet scope.

## 10. Unresolved Questions / Future Designs

- Live board synchronization runs as a board adapter that writes into the MLS
  registry and listings through their own owner APIs.
- Geocoder provider selection stays an operator choice; the place index is
  provider-neutral.
- Search relevance ranking is kept out of this vertical until a dedicated
  consumer requires it.
