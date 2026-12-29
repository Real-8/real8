<!--
SPDX-FileCopyrightText: Copyright Logically Magic Inc. <hello@logicallymagic.com>
SPDX-FileCopyrightText: Copyright Hamid Jahanzad <Hamid@Jahanzad.com>
SPDX-FileCopyrightText: Copyright Contributors to the Real8
SPDX-License-Identifier: Apache-2.0
-->

# Real8 - Business Requirements & Functionality

> Audience: product owners and business analysts. See [architecture](README.md)
> and [detailed design](DESIGN.md).

## 1. Business Purpose

Real8 turns MLS board data into usable real estate intelligence. It delivers:

- **One listing view across boards.** Metadata and listings from different
  boards normalize into one searchable record with a stable index.
- **Instant valuation.** A user supplies a postal code and a value and receives
  sale and lease estimates with a stated accuracy tier.
- **Location intelligence.** Every listing address resolves to one geocoded
  place, so map, search and valuation agree.
- **Floorplan understanding.** Floorplan images run through a registered
  detection model that reports objects and rooms with labels.
- **Personal workspace.** Users save favorites, comparables and search layouts.

## 2. Business Scope (What the Vertical Provides)

| # | Capability | Description |
|---|---|---|
| 1 | Board registry | Register an MLS board with its feed type and credential reference |
| 2 | Board metadata | Capture resources, classes and fields from board metadata |
| 3 | Listing records | Store normalized listings with price, status and location |
| 4 | Address resolution | Resolve an address to a place with coordinates |
| 5 | Valuation model | Load regression coefficients per postal prefix |
| 6 | Appraisal | Estimate sale and lease value with an accuracy tier |
| 7 | Floorplan detection | Register detection models and run detections |
| 8 | Personal workspace | Favorites, comparables and saved search layouts |
| 9 | Event publishing | Publish listing, model and detector changes to the Bus |

**What the vertical does NOT own (business boundary)**

| Out of scope | Owner |
|---|---|
| User identity and sign-in | Sentin8:Auth |
| Permission decisions | Shield |
| Object storage for photos | Sentin8:Storage |
| Email and in-app notification delivery | Sentin8:Post |
| Scheduling | Sentin8:Cron |
| Board feed credentials and accounts | Board operator, by reference |
| Geocoder provider account | External provider, by reference |
| Product user interface | Flutter `real8-app` and `real8-admin` through Sentin8:BFF |

## 3. Business Capabilities

| Capability | Business rule |
|---|---|
| Register a board | A board needs a code, a feed kind and an active flag; the credential is a reference |
| Capture metadata | A class belongs to one resource; a field belongs to one class |
| Store a listing | A listing must reference an existing board, resource and class |
| Normalize an address | Address text reduces to a digest; the same digest never creates a second place |
| Estimate value | A postal code matches at full, five-character or four-character precision |
| State accuracy | Accuracy tier three means exact prefix, two means five-character, one means four-character, zero means no match |
| Handle no match | A zero accuracy tier returns zero estimates; the service never fabricates a value |
| Register a detector | A detector carries a non-empty label set and its recorded metrics |
| Record a detection | A detection names a label that belongs to its detector |
| Keep board data apart | One board's listing is never shown as another board's listing |

## 4. Business Events (Outbound)

| Event | Fires when |
|---|---|
| `real8:mls:board:registered` | A board is registered or updated |
| `real8:mls:class:registered` | A class and its fields are captured |
| `real8:listings:listing:changed` | A listing is created or changed |
| `real8:valuation:model:updated` | Regression rows are loaded or replaced |
| `real8:floorplan:detector:registered` | A detection model and its labels are registered |
| `real8:geo:place:resolved` | An address resolves to a place |

**Inbound (consumed):**

| Event | Purpose |
|---|---|
| `real8:listings:listing:changed` | Geo resolves the address and valuation refreshes comparables |

## 5. Business Rules & Invariants

- A listing always belongs to one board, one resource and one class.
- One normalized address produces one place per environment.
- An appraisal result cites the prefix tier that matched.
- A regression row is keyed by postal prefix and model version.
- A detector label set is non-empty and unique within the detector.
- Credentials for boards, geocoders and detectors are never stored as values.
- Every data row is isolated to the environment that wrote it.

## 6. Target-User Roles & Use Cases

| Role | Use case |
|---|---|
| Real estate agent | Searches listings, appraises a property, saves comparables |
| Buyer or seller | Views a listing, reviews floorplans, checks an estimate |
| Compliance reviewer | Reviews a person application and its license status |
| Board administrator | Registers a board and loads its metadata |
| Model operator | Loads regression rows and registers a detection model |

## 7. KPIs / Success Criteria

- A listing read resolves in one query with a stable index.
- An appraisal answers from at most three regression rows.
- An address resolves to exactly one place per digest.
- A floorplan detection names a label in its detector's registered set.

## 8. Dependencies & Reliance on Other Services

| Dependency | Purpose |
|---|---|
| Sentin8:Auth | Token verification and workload identity |
| Shield | Authorization decisions per action |
| Sentin8:Bus | Listing, model and detector change events |
| Sentin8:Cron | Scheduled maintenance of the valuation registry |
| Sentin8:Storage | Listing photos and raw payload objects |
| Sentin8:Post | User notifications |
| Sentin8:BFF | Ingress for the Flutter `real8-app` and `real8-admin` |

## 9. Acceptance Criteria

- A user can search listings and read one listing with its class metadata.
- A user can appraise a property from a postal code and a value and see the
  accuracy tier.
- A listing change produces a place resolution without blocking the listing
  write.
- A floorplan image produces detections with labels from the registered model.
- Every operator page resolves and reads a served data endpoint.

## 10. Open Business Questions

- Which additional boards are in scope for the first production tenant.
- Whether appraisals should record their comparable set for audit.
- Whether the floorplan model should be refreshed on a schedule or on demand.
