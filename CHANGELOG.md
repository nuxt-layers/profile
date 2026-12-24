# Changelog

> **In short:** major changes to `@nuxt-layers/profile`, newest first. Formal releases are suspended during development (ADR-0008); consumers follow `master`.

## 2026-12-24

Target contract only; nothing implemented.

- **[3]** `findGroupMemberNames` accepts membership filters, which `ProfileMemberDirectory` declares and applies; `useProfile().groupMemberNames` calls it from the browser.

## 2026-12-23

Documentation and declarations only: no code, behaviour or published interface changes.

- `CONTRACT.md` is now a complete **version 3 target** (`3.0.0-target`) and, with the conceptual design, the canonical record the code is rebuilt from: exact definitions, operation behaviour, HTTP rules, components and stored data formats. Items marked **[3]** are new in version 3 and **not implemented**. Version 3 keeps every version 2 export, endpoint, event and error code; the deliberate differences in behaviour are listed under *Changes from the version 2 code*.
- Added `AGENTS.md` (now the agent instructions; `CLAUDE.md` imports it), `CONTRIBUTING.md`, `infrastructure-requirements.json`, `toolchain.json` and the shared Git, editor and Node configuration from Development Tools.
- `capability.json`: interface identifiers and port purposes added; the subject resolver is recorded as optional, as composition already treats it; Authorisation's contract version updated to 5.
- `RESOURCES.md` moved to the current `nuxt-layers/architecture`; the earlier references are kept for the version 2 documents.

## 2026-11-09

- Housekeeping: the repository keeps only `master`. The 1.0.0 and 1.1.0 releases are recorded in this changelog only; no release tags or release branches are kept.
- **Dates in the person's own time zone.** Profile owns a person's display time zone, `zoneinfo` (iam-integration improvement register D4, nuxt-layers/iam-integration#27). The default pages now show the signed-in person's dates (requests made, groups left) in it, through the new auto-imported `useProfileDates()`; without one, Clock's configured `timeZone` as before. Deadlines stay in the zone they were counted in, named. Hosts showing times elsewhere pass the person's `zoneinfo` to `useClock({ timeZone })` and keep no separate time-zone preference.
- The rename-escalation halfway point now uses Clock's `midpoint` (nuxt-layers/clock#29, added by Clock's PR #30; the lockfile follows Clock's `master` at `96e71c0`). It keeps Clock's full nanosecond precision instead of averaging epoch milliseconds; existing stored values are unchanged. Profile works out no other elapsed difference by hand: its lookup rate-limit window and UUIDv7 identifiers use epoch milliseconds as a protocol format, not as a difference.
- **Clock's new exports adopted** (nuxt-layers/clock#25, #26, #27, resolved by Clock's PR #28; the lockfile follows Clock's `master` at `bab3caa`).
  - Errors: Profile recognises Clock's failures with `instanceof ClockError` from `@nuxt-layers/clock/server`, no longer by reading a `CLOCK_` code prefix. They still fail closed as `unavailable`.
  - Zones: Profile's own zone list (`Intl.supportedValuesOf('timeZone')` plus `UTC`) is gone. `zoneinfo` is validated by Clock's `isValidTimeZone` in `updateProfile` and in the details page; `attributeSchemas.zoneinfo` now checks its shape only (non-empty, no spaces, at most 64 characters), since the contract imports only zod. Names must be spelt exactly (`europe/london` is refused); links such as `Europe/Kiev` stay valid. The picker lists Clock's `timeZones()` and renders during SSR; a stored value outside the list stays selectable.
  - **Deadlines across daylight saving:** new optional `composeProfile({ timeZone })`, the IANA zone the controller's deadlines are read in (`UTC` without it; a name Clock rejects fails composition). A request's due date (one calendar month), the access-archive window (7 days), escalation (7 days before due), the legal-hold limit and retention periods are calendar units in that zone with Clock's `compatible` disambiguation, no longer 24-hour blocks. Behaviour is unchanged for hosts that leave it unset.
  - `RequestView` gains `timeZone`, the zone its deadlines were computed in; the requests page shows due and archive dates in it and names it (`profile.requests.dateInZone`).
  - Rename escalation: a correction or erasure is raised to operators for an unrenamed group at `rename_escalate_at`, halfway to its due date, computed through Clock when the request opens. Migration `0009_rename_escalate_at` adds the column and backfills existing requests once with the same halfway point the database used to compute at each run, so none escalates at a different time. The retention floors in `apply_retention_before` remain PostgreSQL interval arithmetic by design (docs/contracts.md §16).
  - Migration `0007_retention_cutoffs` adds the owner's `apply_retention_before(at, requestBefore, holdBefore)`, taking cutoffs Profile computes through Clock and keeping the hard floors (365 and 30 days); migration `0008_drop_day_retention` drops the day-based `apply_retention`, and the runtime role is no longer granted it.
- **Breaking: Profile requires Clock** (Layer Standard §5, which forbids reimplementing an owning capability). `@nuxt-layers/clock` is a dependency following `master`, and Profile's layer extends it.
  - `ProfileClock` is now Clock's `ClockPort`, `{ now(): string }`, answering a UTC ISO 8601 instant, where it was `{ now(): Date }`. Without it, Profile uses Clock's system clock. An answer Clock rejects fails the operation as `unavailable`, as before.
  - Every time Profile keeps, judges or shows goes through Clock: reading the clock, elapsed and calendar arithmetic, comparison, driver and supplied instants, and UUIDv7 milliseconds on the server; date formatting on the departures and requests pages (now in Clock's configured time zone, so SSR and hydration agree); and the name cache in `useProfileNames`.
  - `requestDueAt` is removed from `./contracts`. A request's due date is still a calendar month on, clamped to the month's last day, now through Clock.
  - `createProfileTestPorts()`: `setNow` and `signIn`'s `authenticatedAt` take an ISO 8601 instant string, not a `Date`.
  - Hosts need Node.js 26.13 or later (`engines`) and `nuxt` ^4.6.0, as Clock does. Clock's `runtimeConfig.public.clock` settings are the host's.
  - **Migrating a host:** change a supplied clock from `{ now: () => new Date() }`-style to `{ now: () => '2026-11-05T14:30:00.000Z' }`-style (the same object a host gives Clock fits), move the runtime to Node.js 26.13, and set `runtimeConfig.public.clock.timeZone` if the pages' dates should not be in UTC.
- Resources: architecture rules reviewed at `3436b1c`; Clock's contract added.
- **Breaking: Profile knows no other layer** (contract version 2). It describes everything in its own terms; the host translates.
  - Request parts: Profile names only its own part, `profile`. The host declares every other part in `composeProfile({ requestParts: { parts, defaults } })`: which are `coordinated` (answered through `requestCoordinator`), which are `holdable`, at most one `directory` part (settled by Profile's commands), and the parts each request type gets by default. Requests, holds and `recordProfileRequestPart` are validated against the declaration. `REQUEST_PARTS`, `COORDINATED_PARTS`, `LEGAL_HOLD_PARTS`, `DEFAULT_REQUEST_PARTS`, `CoordinatedPart` and `LegalHoldPart` are removed; `PROFILE_REQUEST_PART`, `requestPartSchema`, `REQUEST_PART_PATTERN`, `MAX_REQUEST_PARTS`, `requestPartsDeclarationSchema`, `resolveProfileRequestParts`, `orderRequestParts`, `ProfileRequestPartsDeclaration` and `ProfileRequestParts` are added; `RequestPart` is now a string. Migration `0006_host_declared_parts` replaces the fixed lists in the `request_part.part` and `legal_hold.parts` checks with the part-name grammar, so every stored value stays valid and readable.
  - Events in: `applyProfileIdentityEvent`, `IdentityEventLike` and `IDENTITY_EVENTS_HANDLED` are removed. Profile's own idempotent commands replace them, each taking `commandId` and `correlationId`: `provisionProfileRecord`, `recordProfileDeparture`, `closeProfileSubject`, `recordProfilePause`, `recordProfileGroupRenamed` and `disposeProfileGroup` (schemas exported from `./contracts`). Behaviour, idempotency, hold handling and outbox writes are unchanged.
  - Ports: `ProfileDisclosureContextPort`, `ProfileSubject` (with `PROFILE_ASSURANCE_LEVELS`), their enums, `ProfileRequestCoordinator` (`part` is now any declared coordinated part) and `PROFILE_PERMISSIONS` are restated in Profile's terms, with the same structure: existing disclosure-context, subject-resolver and access-decision adapters still fit.
  - Composition: declaring a coordinated part without `requestCoordinator` now fails composition; an access request with no coordinated part no longer needs the coordination port.
  - Presentation: the four other parts' names are gone from `presentation/messages.ts`; a host words its parts with `profile.requests.part.<name>`, and any it does not word reads "Another part of your account".
  - **Migrating a host:** (1) pass `requestParts` declaring the parts it used to rely on, for example `{ parts: [{ name: 'identity', coordinated: true, directory: true }, { name: 'authentication', coordinated: true, holdable: true }, { name: 'authorisation', coordinated: true, holdable: true }, { name: 'configuration', coordinated: true }], defaults: { erasure: ['identity', 'authentication', 'authorisation'] } }` keeps the old names and behaviour; (2) replace each `applyProfileIdentityEvent(event)` call with the command for that event (`identity.provisioned` of a person → `provisionProfileRecord`, `membership.ended` → `recordProfileDeparture` with `endedAt: event.occurredAt`, `identity.closed` → `closeProfileSubject`, `identity.paused` → `recordProfilePause`, `group.renamed` → `recordProfileGroupRenamed`, `group.deleted` with disposal due or `group.disposal-due` → `disposeProfileGroup`), passing `commandId: event.eventId` so that already-processed events stay duplicates; (3) word the declared parts in `profile.messages` if the defaults' wording was shown; (4) import `RequestPart` in place of `CoordinatedPart` and `LegalHoldPart`.
- `createProfileTestPorts()` (and `@nuxt-layers/profile/testing`): stand-ins for every port but the database, refused outside tests unless a demonstration opts in; the minimal host uses them. `profileTasks()`: Profile's scheduled work in ADR-0012's shape. Both additions. The gaps between Profile's caller, access and mail ports and ADR-0012's shared shapes are recorded in the specification (§18).
- Dependency review allows no advisories: the simple-git, braces and node-forge exceptions no longer match anything installed, and the `@simple-git/argv-parser` override is gone with simple-git. glob 14.0.2 and minimatch 11.0.1 are forced by override (GHSA-3g3m-2fjr-6pw4, GHSA-g3hv-75wg-m249) until nitropack's dependencies accept them.
- Development toolchain moves to the ADR-0013 baseline: Node.js 26, pnpm 12.16.1 through Corepack, `@types/node` 26 and Nuxt 4.6.3 for development; `zod` ^4.6.7. Hosts' requirements are unchanged (Node.js 22 or later, `nuxt` ^4.5.0).
- CI sets pnpm up with Corepack instead of a third-party action (ADR-0013 §5). The layer workflow had not started since the move to `nuxt-layers`, most likely because the organisation's Actions policy refuses that action.
- Theme Manager is declared as `github:nuxt-layers/theme-manager#master`; pnpm 12 records it as an HTTPS Git resolution.

## 2026-11-08

- `composeProfile(composition)` is now the only way to compose Profile (ADR-0012 §1): one call, all or nothing, then migrations. **Breaking:** the `provide*` functions and `migrateProfileDatabase()` are no longer public; a host passes the same ports under `database`, `keyWrapper`, `disclosureContext`, `subjectResolver` (optional), `requestCoordinator`, `accessDecision`, `notifier`, `clock` and `retention`. New type `ProfileComposition` in `./contracts`.
- `examples/minimal-host`: the smallest host composing Profile alone (ADR-0012 §4), built and smoke-tested in CI against PostgreSQL, and held to the 50-line composition budget by `tests/minimal-host.test.ts`.
- Moved from the `nuxt4-layers` organisation to `nuxt-layers`: the package is now `@nuxt-layers/profile` (formerly `@nuxt4-layers/profile`), and the repository `nuxt-layers/profile`. Hosts change their dependency to `git+https://github.com/nuxt-layers/profile.git#master` and every `@nuxt4-layers/profile` import, `extends` entry and stylesheet import to `@nuxt-layers/profile`. No API, runtime key, environment variable, schema or event changes.
- Theme Manager (development only) now follows `nuxt-layers/theme-manager` on `master`.
- Root `CONTRACT.md`, `RESOURCES.md`, `PLAN.md` (formerly `docs/roadmap.md`) and `STORAGE-REGISTER.md`; `docs/composition-contract.md` folded into `CONTRACT.md`. External links now appear only in `RESOURCES.md`.
- Versioning follows ADR-0008: the semantic-versioning promise is withdrawn while releases are suspended, and the earlier 1.0.0 and 1.1.0 releases are recorded here only, not as consumer pins. Contract version 1 is unchanged.

## Before the move (1.1.0)

- Access requests gain a `configuration` part: the configuration layer's settings for the person's own account, answered through the coordination port like another member's part, and `null` where the host composes no configuration layer. `REQUEST_PARTS` and `COORDINATED_PARTS` gain the value, with migration `0005_configuration_part`; erasure requests are unchanged, since the configuration layer deletes those settings itself on closure. An addition: hosts' coordination ports answer the new part through iam-integration's `profileRequestCoordinatorFromMembers`.
- The layer's own tests pass on Windows as well as on Linux and macOS: the paths they compare with import specifiers and routes are written with `/` on every platform (`tests/support/paths.ts`). On Windows the contract, architecture and endpoint tests used to fail, or check nothing.

## 1.0.0 (2026-10-11)

Everything in contract version 1 ([specification](docs/contracts.md)).

- The person's record under their control: every value encrypted with their own key, wrapped by the host's key service, with key rotation.
- Disclosure chosen by the person, the departure data policy, display-name lookups and contact-detail verification.
- Data-subject requests, legal holds, erasure on closure, export, end of life and retention.
- The `/api/profile/*` endpoints and the accessible default pages, including `ProfilePersonName`.
