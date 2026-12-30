# AGENTS.md - Real8 Operating Rules

> Binding for all AI agent work opened in the `real8/` group. Inherits the
> platform rules from the aggregation root `../AGENTS.md` (the canonical
> file); this file carries the shared digest below plus the real8-specific
> facts and invariants. Nothing here loosens a platform rule.

## Identity and kind

- Domain unit: **vertical**. GitHub org: `Real-8` (domain `real8.dev`).
- Group version: `VERSION` = `1.0.0` (carried by group `CHANGELOG.md`).
- Platform facade: `sentin8` git tag (the current platform SDK line).
- Group facade: `real8-sdk`, crate namespace `real8::`.
- Registry: `catalog.json` (group root, captain catalog via
  `SENTIN8_CAPTAIN_CATALOG_PATHS`). No group `vertical-registry.json` -
  scopes, triggers, schedules, SQL, roles and admin UI come from each
  binary's `--print-registration`.
- The perimeter: real estate intelligence over MLS board data, geocoded
  places, appraisals and floorplan detection. Every board, postal prefix and
  detection model is a registry row, never a code path.

## Repository map

| Repo | Role |
|---|---|
| `real8-sdk/` | Facade SDK workspace (`real8::…` namespace) carrying the shared wire contracts |
| `real8-accounts/` | Person records, license status, favorites, comparables and saved search layouts (`real8:accounts`) |
| `real8-mls/` | Board registry: boards, resources, classes and fields (`real8:mls`) |
| `real8-listings/` | Normalized listing records, agents, offices and listing addresses (`real8:listings`) |
| `real8-valuation/` | Regression coefficients per postal prefix, appraisals and finance settings (`real8:valuation`) |
| `real8-floorplan/` | Detection models, label sets, designs and detections (`real8:floorplan`) |
| `real8-geo/` | Geocoded place index keyed by address digest (`real8:geo`) |
| `real8-floorplan-ui/` | Real8 vertical Flutter package: floorplan plan model, 2D editor, 3D stage, parametric door and item catalogues (`real8_floorplan_ui`) |
| `real8-e2e/` | Playwright end-to-end suite driving the console and the product app over the browser and the BFF proxy (UI only) |

## Build, run, and enroll

- Group make targets: `make build` (DAG: `build-sdk` -> `build-services`),
  `make test`, `make clean`, `make status`, `make enroll`, `make start`,
  `make stop`.
- Compile only via make targets; builds are stamped
  (`SENTIN8_BUILD_PROFILE`, `SENTIN8_GIT_SHA`).
- Dependencies: `sentin8 = git = "https://github.com/Sentin8/sentin8-sdk",
  tag = "sdk-v1.0.14"`. Each service depends on the platform SDK by tag only.
  `real8-sdk` is a facet of this vertical; services do not depend on it
  until it is released by tag.
- Per-service PostgreSQL role (`real8_{service}_service`, `bypass_rls: false`,
  database `real8`), one schema per service, no cross-schema grants.

## Registration contract

- `catalog.json` entry per service: `service_type` (`real8:{service}`),
  `binary` (`real8-{service}`), `database_env_vars`
  (`REAL8_{SERVICE}_DATABASE_URL`).
- Each service repo carries `service-registration.json`; scopes, event
  triggers, schedules, SQL, M2M grants, PostgreSQL roles, policy sets,
  relations, admin UI and OpenAPI are emitted by the binary's
  `--print-registration --section=...` and applied by
  `sentin8-cli vertical init` then `vertical enroll`.
- Event names carry the `real8:` prefix and colon segments:
  `real8:mls:board:registered`, `real8:mls:class:registered`,
  `real8:listings:listing:changed`, `real8:valuation:model:updated`,
  `real8:floorplan:detector:registered`, `real8:geo:place:resolved`.

## Testing

- Unit tests pin the pure rules: address digest normalization, postal prefix
  tiers, appraisal accuracy tier, and floorplan label validation.
- Contract tests per service: every registered SDUI page resolves and every
  data endpoint a page names is a served route; the router and the OpenAPI
  document stay in parity.
- `real8-e2e` is UI-only through the browser and the BFF proxy; no direct
  SQL, no direct backend calls.

## Group invariants

1. A listing references an existing board, resource and class; the board
   registry is the single source of board metadata.
2. One place exists per `(env_id, address_digest)`; geo resolves an address
   once and indexes the result.
3. An appraisal derives only from registered regression rows and states its
   accuracy tier; no matching prefix returns zero with tier zero.
4. A detector label set is non-empty, and every detection label belongs to its
   detector.
5. Board, geocoder and model credentials are secret references resolved at
   call time, never stored values.
6. Cross-service reactions ride the Bus (outbox-first), never a synchronous
   call on the request path.

## Documentation map

- Group level: `README.md` (overview), `DESIGN.md` (vertical DDD),
  `BUSINESS.md` (business requirements), `CHANGELOG.md`, `VERSION`.
- Design corpus: `design/real8-value-model-design.md`.
- Per service: `README.md` + `DESIGN.md` + `BUSINESS.md` + `PRODUCT.md` +
  `SECURITY.md`, refreshed in the same change as code.
- Code comments reference the relevant service `DESIGN.md` section.

<!-- AGENTS-DIGEST-START -->
## Platform Rules Digest

The binding rule set, restated compactly. This block is the embeddable
source of truth: every domain-unit group (`{group}/AGENTS.md` in each
vertical and extension repo) carries it verbatim - verified by
`scripts/check-agents-md.sh`. The sections below the digest expand these
rules; when the digest and a long section disagree, the long section wins
and the digest is repaired.

- **English only** in all communication and all written artifacts.
- **No em/en-dash** (U+2014/U+2013) in any repo artifact - use a spaced
  plain hyphen. Range and compound hyphens keep plain `-`.
- **No machine-absolute paths** (`/home/...`, `/Users/...`, drive letters)
  in any artifact - repo-relative or runtime-resolved references only;
  dependency pins by git tag, never local path deps or `[patch]` shims.
- **Scratch files only under `/tmp/`** (system temp, never tracked); never
  pipe raw output into the transcript - redirect to a `/tmp/` file, then
  read a small window.
- **Terminal discipline**: no `!` inside double quotes; check every
  command's result before continuing; chain defensively.
- **Design-first**: no implementation without a design-doc update + a
  `backlog.md` story + the service `README.md`/`DESIGN.md`/`BUSINESS.md`
  refresh, in the same change as the code. Comments reference `DESIGN.md`.
- **Documentation follows `documents.md`**: greenfield, reality over plans,
  no migrations/history/dates in docs, rustdoc standard for public items.
- **No service counts and no implementation-language names** in doc/site
  prose ("eleven services", "Rust service", "Built with Rust" badges are
  banned); literal make targets, file names, and code-fence hints are fine.
- **Target state only** - no phases, waves, transitional defaults, or
  partial ships.
- **SDK version discipline**: platform SDK is `1.0.x`; only the patch
  component changes without owner approval; pins propagate by git tag.
- **Event names**: `vertical:service:resource:operation`, colon-separated,
  no dots. Scope names follow the same shape.
- **Zero vertical references in the platform group**; verticals never touch
  the platform database; every cross-service edge rides one of the four
  planes (`acme`/`auth`/`sys`/`bus`), one-way, never on the request path.
- **Restarts/deploys only via the group Makefile wrappers** (Sentin8:Captain
  under the hood); no `pkill`/`kill`/direct CLI when a make target exists.
- **Compile only via make targets** (`make build` at group root, the
  service repo's `make build`); never run `cargo build/check/clippy`
  directly; a warning-emitting build is not acceptable.
- **No migration code** - greenfield; change the `CREATE TABLE` schema and
  structs, re-run init; `sqlx::query!` caches are committed per repo.
- **E2E is UI-only** through the browser + BFF proxy; no direct SQL, no
  direct backend calls, no auth bypass in tests.
- **Tenant isolation is mandatory**: RLS + `FORCE ROW LEVEL SECURITY` on
  every tenant table, `set_tenant_context` awaited on the same connection,
  explicit `env_id` filters, Shield (`sentin8-policy`) decides authorization
  from live-resolved roles, `scope` only pre-filters.
- **Persistence via Sentin8:DB / Sentin8:Storage only**; secrets as
  references; capped connection pools; each service its own schema, its own
  PostgreSQL role - cross-schema reads declared `cross_schema_grants`,
  never blanket.
- **Service data access order**: membus refresh → Bus event → owner HTTP
  API; never another service's tables; events self-contained in payload;
  triggers declared in `vertical-registry.json`, registered at enroll.
- **Domains derive from `SENTIN8_DOMAIN`** - nothing hardcoded; Sentin8:Proxy
  is the single ingress; post-quantum TLS exclusive via `sentin8-tls`.
- **Flutter**: one shared package (`sentin8/sentin8-flutter`); apps never
  call backends directly - always `Bff8ApiClient` through Sentin8:BFF.
- **Group repos**: services/apps are sibling child repos, facade SDKs are
  separate tag-pinned git repos; registration via `catalog.json` +
  `service-registration.json` + the binary's `--print-registration`, applied
  by `sentin8-cli vertical init` / `vertical enroll`.
<!-- AGENTS-DIGEST-END -->
