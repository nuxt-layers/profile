# Profile Contract

> **In short:** everything a host or consumer needs to install, compose, call, substitute and verify `@nuxt-layers/profile`, without reading its source. [`docs/contracts.md`](docs/contracts.md) is the maintainers' specification of version 2 and is not needed to consume it.

## Contract status

| Item | State |
|---|---|
| This document | Target contract **3.0.0-target**: the public surface to implement |
| Implemented on `master` | Contract version **2** (`capability.json`). It is everything in this document that is **not** marked **[3]** |
| Marked **[3]** | Target only. Not implemented, released or verified. Do not expect it from the package; a substitute may stand in for it |
| Releases | None; consumers follow `master` (ADR-0008) |
| Acceptance | No independent (G3) or integrated (G4) acceptance is claimed for either version |

Version 3 adds to version 2. Every version 2 export, function, endpoint, event, error code and setting stays. A host that passes only version 2 composition keys gets version 2 behaviour, except for the changes listed in [Version 2 compared with this contract](#version-2-compared-with-this-contract). The change that implements a **[3]** item removes its mark.

## Purpose and ownership

Profile answers two questions: **what describes this person**, and **what may this viewer see of it, now?** It is the only canonical source of a person's names, contact details and personal preferences: one record for each human identifier (a UUIDv7) the host's directory issues in the installation. Accountless guests and service identities have no record, and Profile never links two identities or two installations.

| Profile owns | Profile never owns |
|---|---|
| Attributes, their provenance and versions; disclosure choices and contextual overrides **[3]**; channel choices, quiet hours and theme references **[3]**; contact verification; departure attribution; its own part of each data-subject request and its legal holds; claim-transfer receipts **[3]**; wrapped per-person data keys; its events | Identities, groups, memberships and standing (the directory); credentials, sign-in identifiers and sessions; permissions and access decisions; consent, lawful basis and legal interpretation; notice delivery; audit custody; theme definitions; the global data-subject or account-claim case |

Profile names no other layer in its code: it states every port, command and request part in its own terms, and the host translates. A Profile email is not a sign-in email.

## Install

```bash
pnpm add "@nuxt-layers/profile@git+https://github.com/nuxt-layers/profile.git#master"
```

The layer is a Nuxt layer: peer dependency `nuxt` `^4.6.0`, Node.js 26.13 or later, PostgreSQL 16 (**[3]** PostgreSQL 18). It extends Clock (`@nuxt-layers/clock`, installed with it, following `master`), which owns every date and time Profile keeps, judges or shows.

```ts
// nuxt.config.ts
export default defineNuxtConfig({ extends: ['@nuxt-layers/profile'] })
```

```ts
// server/plugins/profile.ts
export default defineNitroPlugin(() => {
  composeProfile({
    database: { dialect: 'postgres', pool: runtimePool, migrationPool: ownerPool, runtimeRole: 'profile_runtime' },
    keyWrapper: myKmsKeyWrapper, // or createLocalProfileKeyWrapper({ keys, current })
    disclosureContext: myDirectory,
    subjectResolver: { resolve: event => mySignedInPerson(event) },
  })
})
```

`composeProfile` is the only way to compose Profile and is called once. It supplies every port at once and starts the migrations, returning their promise. It is all or nothing: a missing required port throws `ProfileCompositionError`, an invalid port or unknown option throws `TypeError`, and nothing is left supplied. Server functions wait for the migrations; a failed migration fails every call as `unavailable`. `examples/minimal-host` is a complete host within the 50-line budget.

### Public entry points

| Entry point | Holds |
|---|---|
| `@nuxt-layers/profile` | The Nuxt layer: server functions (Nitro auto-imports), endpoints, composables, components, pages |
| `@nuxt-layers/profile/contracts` | Types, schemas, constants and pure functions. Imports only `zod` |
| `@nuxt-layers/profile/capability` | The manifest, `capability.json` |
| `@nuxt-layers/profile/presentation` | Semantic classes, deliberate pairings and message catalogue |
| `@nuxt-layers/profile/testing` | `createProfileTestPorts` |
| `@nuxt-layers/profile/tailwind.css` | Tailwind source paths |

Every other path, including `server/internal` and `server/database`, is private.

## Settings

| Setting | Default | Does |
|---|---|---|
| `NUXT_PROFILE_BASE_URL` (`runtimeConfig.profile.baseUrl`) | empty | The host's public origin. State-changing requests must carry a matching `Origin` or `Referer`; while empty, all are refused |
| `NUXT_PUBLIC_PROFILE_LOCALE` | `en-GB` | Locale of the pages' text |
| `NUXT_PUBLIC_PROFILE_ROUTES_SIGN_IN` (`profile.routes.signIn`) | `/sign-in` | Where pages send a person to sign in, with a local `?redirect=` |
| `NUXT_PUBLIC_PROFILE_ROUTES_CLOSE_ACCOUNT` (`profile.routes.closeAccount`) | empty | The host's account-closure page, the only route to whole-record erasure. Hidden while empty |
| `profile.routes.rightsCentre` **[3]** | empty | The controller's privacy or rights page. Hidden while empty |
| `profile.presentation` (`nuxt.config.ts`) | `true` | `false` registers no pages, components or presentation auto-imports |
| `profile.pages.enabled` | `true` | `false` keeps the components without the pages |
| `profile.pages.paths` | see [Screens](#screens) | Moves the pages; the person path keeps `:subjectId` |
| `profile.messages` (`app.config.ts`) | built-in catalogue | Wording overrides and further locales |
| `composeProfile({ timeZone })` | `UTC` | The IANA zone the controller's deadlines are read in, spelt exactly, e.g. `Europe/London`. Due dates, archive windows, escalation, hold limits and retention are calendar days and months in it. Changing it moves no existing deadline |
| `composeProfile({ retention: { outboxDays, requestDays, endedHoldDays, riskTreatment } })` | 30, 730, 365 | Retention within `PROFILE_RETENTION_BOUNDS` (7–365, 365–2555, 30–2555). Shorter than a default needs `riskTreatment` |
| `composeProfile({ policy: { archiveDays, transferWindowDays, lookupRate, workerConcurrency } })` **[3]** | 7, 30, 60, 4 | Ranges 1–7, 1–30, 1–60, 1–4. May only tighten; an existing archive is never extended |
| `composeProfile({ purposes })` **[3]** | `[]` | At most 32 `ProfilePurposeDeclaration`; removing one stops delivery for it at once |

Invalid values fail composition. Fixed limits, exported and not configurable: `PROFILE_LOOKUP_RATE_LIMIT` (60 lookups a minute for each viewer, 200 people each), `PROFILE_STEP_UP_SECONDS` (900), `PROFILE_REQUEST_POLICY` (due one calendar month after opening, escalated 7 days before), `PROFILE_VERIFICATION_POLICY` (6 digits, 600 s, 5 attempts, 5 sends an hour; **[3]** 60 s between sends). A person's own preferences are data, never settings.

## Host passes

Required ports fail closed. There is no in-memory store and no default key.

| `composeProfile` key | Port type | Required | Duty |
|---|---|---|---|
| `database` | `ProfileDatabase` | Yes | A `pg`-compatible pool connecting as a runtime role that owns nothing; `migrationPool` and `runtimeRole` so migrations run as owner and grant data access only |
| `keyWrapper` | `ProfileKeyWrapper` | Yes | Wrap and unwrap each person's 256-bit key with a versioned host key, bound to `identityId` |
| `disclosureContext` | `ProfileDisclosureContextPort` | Yes | The directory's answer at every lookup |
| `subjectResolver` | `ProfileSubjectResolver` | For endpoints | The signed-in person, or `null` |
| `requestParts` | `ProfileRequestPartsDeclaration` | No | Parts of requests beside Profile's own |
| `requestCoordinator` | `ProfileRequestCoordinator` | When a part is `coordinated` | That part's access bundle |
| `accessDecision` | `ProfileAccessDecision` | For `administration` lookups | Whether the viewer holds a permission on a group |
| `notifier` | `ProfileNotifier` | For verification (or `mail`, `sms` **[3]**) | Deliver a code |
| `clock` | `ProfileClock` | No | Clock's `ClockPort`; the system clock without it |
| `mail`, `sms` **[3]** | `ProfileSendPort` | No | The shared send shape for email and SMS codes. Passing `notifier` with either is a `TypeError` |
| `caller` **[3]** | `ProfileCallerResolver` | For the **[3]** endpoints | The verified caller of a request |
| `access` **[3]** | `ProfileDecide` | For operator, destination and claim functions | Exact resource decision |
| `evidence` **[3]** | `ProfileEvidencePort` | For operator, destination and claim functions | Durable evidence admission before the effect |
| `memberDirectory` **[3]** | `ProfileMemberDirectory` | For `findGroupMemberNames` | A group's members, under the caller's authority |
| `constraints` **[3]** | `ProfileConstraintPort` | For `resolveProfileDestination` | Privacy restrictions on disclosure and delivery |
| `procedures` **[3]** | `ProfileProcedurePort` | For claim transfer and where policy requires | Verified completion of a required procedure |
| `rightsCoordination` **[3]** | `{ enabled: true }` | No | One external coordinator owns cases; Profile keeps only its part |
| `extendedEvents` **[3]** | `boolean` | No | Also emit `profile.disclosure-changed` for version 2 disclosure changes |

A feature whose port is absent is off: its functions reject `unavailable` and its controls are not offered. Nothing else is degraded.

### Version 2 port types

```ts
export interface PostgresPoolLike {
  query(text: string, values?: readonly unknown[]): Promise<unknown>
  connect(): Promise<unknown>
}
export interface ProfileDatabase {
  dialect: 'postgres'
  pool: PostgresPoolLike
  schema?: string                    // default 'profile'
  migrationPool?: PostgresPoolLike
  runtimeRole?: string
}
export interface WrappedProfileKey { version: string, wrapped: string /* base64 */ }
export interface ProfileKeyWrapper {
  currentVersion(): string
  wrap(key: Uint8Array, context: { identityId: string }): Promise<WrappedProfileKey>
  unwrap(key: WrappedProfileKey, context: { identityId: string }): Promise<Uint8Array>
}
export interface ProfileDisclosureContextPort {
  describe(
    request: { viewerId: string, subjectIds: string[], groupId: string | null },
    options: { consistency: 'strong' | 'bounded' },
  ): Promise<DisclosureContext>
}
export interface ProfileSubject {
  principalId: string                // the identifier the person's record is kept under
  authenticatedAt: string
  assurance: { level: 'aal1' | 'aal2', phishingResistant: boolean }
}
export interface ProfileSubjectResolver { resolve(event: unknown): Promise<ProfileSubject | null> }
export interface ProfileRequestCoordinator {
  exportPart(input: { identityId: string, part: string, correlationId: string }): Promise<unknown | null>
}
export interface ProfileAccessDecision {
  allows(input: { subject: ProfileSubject, permission: string, groupId: string }): Promise<boolean>
}
export interface ProfileNotifier {
  send(message: {
    channel: 'email' | 'sms', to: string, purpose: 'contact-verification',
    attribute: 'email' | 'phone_number', code: string, locale: string | null, expiresInSeconds: number,
  }): Promise<void>
}
export interface ProfileClock { now(): string /* UTC ISO 8601 */ }
```

`createLocalProfileKeyWrapper({ keys: Record<string, string>, current: string })` returns a `ProfileKeyWrapper` over 32-byte base64 keys the host holds, for development and self-hosting; a malformed key or unknown `current` throws `TypeError`.

A port that rejects or answers in the wrong shape fails the operation as `unavailable`, and nothing is written. The exception: a failed `exportPart` leaves that part pending for retry. A `notifier` rejection means the code is not counted as sent.

### Disclosure context

`describe` is asked about at most 200 people (Profile may ask in smaller batches). The answer is parsed before use; extra fields are dropped.

| Field | Values |
|---|---|
| `viewerId`, `groupId` | Echoed |
| `departurePolicy` | `{ attribution: 'keep-name' \| 'pseudonymise' \| 'anonymise' }` for the group context, or `null` |
| `subjects[]` | `{ subjectId, relationship, standing, membershipInGroup? }` |
| `relationship` | `self`, `same-group` (a shared group, both memberships in effect), `former-member` (left the group context), `same-tenant`, `none` (also an unknown person) |
| `standing` | `visible`, `paused` (own choice; attribution only), `suspended`, `closing`, `gone` |
| `membershipInGroup` | `{ state: 'active' \| 'paused' \| 'suspended' \| 'ended' }` or `null`; paused or suspended hides the person in that group |
| `readAt` | UTC instant |

The directory answers `none` across tenants and for unknown people, and does not treat a shared or parent group as membership unless that membership is explicitly in effect.

### Request parts

Profile knows one part by name: its own, `profile` (`PROFILE_REQUEST_PART`). Every other part is declared in `requestParts` and checked at composition:

```ts
type ProfileRequestPartsDeclaration = {
  parts: { name: string, coordinated?: boolean, holdable?: boolean, directory?: boolean }[]  // at most 15
  defaults?: Partial<Record<'access' | 'correction' | 'erasure' | 'restriction', string[]>>
}
```

`name` matches `^[a-z][a-z0-9]*(-[a-z0-9]+)*$`, at most 32 characters, unique, not `profile`. `coordinated`: the access bundle comes from `requestCoordinator`; otherwise an operator settles it. `holdable`: a legal hold can cover it. `directory`, at most one: Profile settles it from its commands (pausing completes a restriction; renaming every named group completes a correction and, after closure, an erasure); naming groups needs it. A type without a default gets `profile`, plus every coordinated part for `access`.

### Version 3 port types

Profile states its own shapes. Each is structurally satisfiable by the suite's shared shapes (ADR-0012 §2), and extra properties are ignored. All are **[3]**.

```ts
export interface ProfileCaller {
  tenantId: string | null            // null only for the person's own installation-wide scope
  subjectId: string | null           // null: unauthenticated, always refused
  kind?: 'person' | 'service'        // absent means 'person'
  assurance: { level: 'aal1' | 'aal2', phishingResistant: boolean, authenticatedAt: string }
}
export interface ProfileCallerResolver { resolve(event: unknown): Promise<ProfileCaller | null> }

export interface ProfileResource {
  tenantId: string | null
  ownerGroupId: string | null
  type: 'profile.person' | 'profile.group' | 'profile.request' | 'profile.hold' | 'profile.claim' | 'profile.installation'
  id: string
  purpose: string
}
export interface ProfileDecide {
  decide(caller: ProfileCaller, permission: string, resource: ProfileResource):
    Promise<{ allowed: boolean, reason?: string, decisionRef?: string, validUntil?: string }>
}

export interface ProfileSendPort {
  send(message: {
    to: string
    template: 'profile.contact-verification'
    data: { attribute: 'email' | 'phone_number', code: string, locale: string | null, expiresInSeconds: number }
  }): Promise<{ receiptId: string, state: 'accepted' | 'rejected' }>
}

export interface ProfileEvidence {
  evidenceId: string                 // UUIDv7, the idempotency key
  type: `profile.${'attribute-change' | 'disclosure-change' | 'protected-read' | 'access-denied'
    | 'contact-verification' | 'rights-disposition' | 'hold-change' | 'disposal' | 'claim-evidence'
    | 'transfer' | 'key-management' | 'operation-control' | 'configuration-change' | 'export'}`
  actorId: string
  subjectId: string | null
  resource: ProfileResource
  outcome: 'attempted' | 'committed' | 'refused' | 'unknown'
  decisionRef: string | null
  procedureRef: string | null
  correlationId: string
  occurredAt: string
}
export interface ProfileEvidencePort {
  admit(evidence: ProfileEvidence): Promise<
    { state: 'accepted', receiptRef: string } | { state: 'rejected' | 'uncertain' | 'unavailable' }>
}

export interface ProfileMemberDirectory {
  readonly sorts: readonly ('membership' | 'joined-ascending' | 'joined-descending')[]
  listMembers(input: {
    caller: ProfileCaller, groupId: string, sort: string, after: string | null,
    limit: number /* at most 200 */, correlationId: string,
  }): Promise<{ members: { membershipId: string, subjectId: string }[], nextCursor: string | null, revision: string, readAt: string }>
}

export interface ProfileConstraintPort {
  evaluate(input: { subjectId: string, purpose: string, attributes: string[], tenantId: string | null, correlationId: string }):
    Promise<{ permitted: string[], policyRevision: string, validUntil: string }>
}

export interface ProfileProcedurePort {
  verify(input: { procedureRef: string, permission: string, resource: ProfileResource, actorId: string }):
    Promise<{ completed: boolean, completedAt?: string }>
}

export interface ProfilePurposeDeclaration {
  purpose: string                    // lower-case code, at most 64 characters
  owner: string                      // the consumer that registered it
  attributes: ('email' | 'phone_number' | 'locale' | 'zoneinfo')[]
  channels: ('email' | 'sms' | 'in-app')[]
  policyRef: string
}
```

A decision past `validUntil`, `completed: false`, an evidence state other than `accepted`, or any rejection refuses the operation before any effect. No provider may call back into Profile while Profile calls it.

### The host also

1. Maps its directory's changes onto Profile's [commands](#commands), passing the event's identifier as `commandId`; after closing an account, erases its own holdable parts unless `profileLegalHoldParts` lists them, then reports each with `recordProfileRequestPart`.
2. Drains the outbox with `relayProfileOutbox({ publish })` to its name caches and handlers.
3. Runs `profileTasks()` on its scheduler, and `rewrapProfileKeys()` after each change of wrapping-key version.
4. Gives operators tooling over the server functions. Version 2 never exposes them over HTTP; Profile's own `/admin` endpoints **[3]** are the only supported HTTP form.
5. Takes `subjectId`, `viewerId` and `caller` only from the verified sign-in, never from a request body.

## Client and server functions

### Data types

```ts
type ProfileAttribute = 'name' | 'given_name' | 'family_name' | 'preferred_username' | 'locale' | 'zoneinfo' | 'email' | 'phone_number'
type ProfileAttributes = Partial<Record<ProfileAttribute, string>> & { email_verified?: boolean, phone_number_verified?: boolean }
type ProfileChanges = Partial<Record<ProfileAttribute, string | null>>   // null removes; absent keeps; at least one
type DisclosureAudience = 'nobody' | 'group' | 'tenant'
type DisclosureSettings = {
  audiences: Record<ProfileAttribute, DisclosureAudience>
  displayName: 'name' | 'preferred_username' | 'given_name'
  anonymiseOnDeparture: boolean
}
type DisplayName = { kind: 'name', value: string } | { kind: 'pseudonym', number: number } | { kind: 'former-member' } | { kind: 'hidden' }
type LookupPurpose = 'listing' | 'attribution' | 'administration'
type OwnProfile = { attributes: ProfileAttributes, settings: DisclosureSettings, version: number }  // version 0: nothing stored
type ProfilePersonView = { subjectId: string, displayName: DisplayName, attributes: ProfileAttributes }
type ProfileDepartureView = { groupId: string, endedAt: string, anonymised: boolean }
type ProfileExport = {
  attributes: ProfileAttributes, settings: DisclosureSettings,
  departures: { groupId: string, endedAt: string, name: string | null, pseudonym: number | null, anonymised: boolean }[]
}
type RequestType = 'access' | 'correction' | 'erasure' | 'restriction'
type RequestView = {
  requestId: string, subjectId: string, type: RequestType, origin: 'person' | 'operator', reasonCode: string | null,
  status: 'open' | 'completed', openedAt: string, dueAt: string, completedAt: string | null, escalatedAt: string | null,
  groupIds: string[],
  parts: { part: string, status: 'pending' | 'done' | 'exempt' | 'held', reasonCode: string | null, updatedAt: string }[],
  archiveUntil: string | null, timeZone: string,
}
type LegalHoldView = {
  holdId: string, identityId: string, parts: string[], reasonCode: string,
  placedAt: string, endsAt: string, endedAt: string | null,
}
```

Identifiers are lower-case UUIDv7; `correlationId` is a lower-case RFC 9562 UUID; instants are UTC ISO 8601 strings; reason codes match `^[a-z][a-z0-9]*(-[a-z0-9]+)*$` (at most 64). Input schemas are strict: unknown fields are `validation-failed`.

**Attribute rules.** `name`, `given_name`, `family_name` (1–200 code points) and `preferred_username` (1–64) are NFC, trimmed, with space runs collapsed, and free of control, private-use, unassigned and invisible formatting characters. Version 2 also refuses unusual script mixtures (`mixed-script`); **[3]** accepts legitimate mixed-script names, including joiners an orthography requires. `locale` is a BCP 47 tag (at most 35 characters; **[3]** 64). `zoneinfo` is an exact IANA zone checked by Clock. `email` is a valid address of at most 254 characters (**[3]** octets). `phone_number` is E.164. No name is required. `email_verified` and `phone_number_verified` are derived, never set, and become `false` when the value changes.

**Display name** is the person's chosen source, if the viewer may see it; otherwise `hidden`, which the presentation renders as "Member". A withheld value is never reconstructed from others.

### Server functions

Each is a Nitro auto-import, asynchronous, and rejects with `ProfileFailure { code }`.

```ts
composeProfile(composition: ProfileComposition): Promise<string[]>    // the migrations applied
getOwnProfile(i: { subjectId: string }): Promise<OwnProfile | null>    // null once erased
updateProfile(i: { subjectId: string, changes: ProfileChanges, correlationId: string, expectedVersion?: number }): Promise<OwnProfile>
setProfileDisclosure(i: { subjectId: string, settings: DisclosureSettings, correlationId: string, expectedVersion?: number }): Promise<OwnProfile>
anonymiseProfileDeparture(i: { subjectId: string, groupId: string, correlationId: string }): Promise<void>
listProfileDepartures(i: { subjectId: string }): Promise<ProfileDepartureView[]>
consumeProfileLookup(i: { viewerId: string }): Promise<void>          // counts one lookup; 'rate-limited'
lookupProfileDisplayNames(i: { viewerId: string, subjectIds: string[], groupId?: string | null, purpose: LookupPurpose, subject?: ProfileSubject }):
  Promise<{ subjectId: string, displayName: DisplayName }[]>          // 1–200; duplicates removed, order kept
viewProfile(i: { viewerId: string, subjectId: string, groupId?: string | null }): Promise<ProfilePersonView>
exportProfileData(i: { subjectId: string }): Promise<ProfileExport | null>
eraseProfile(i: { identityId: string, reasonCode: string, correlationId: string }): Promise<boolean>   // 'conflict' (legal-hold) while held
rewrapProfileKeys(i?: { limit?: number }): Promise<number>
profileKeyVersionsInUse(): Promise<{ version: string, keys: number }[]>
relayProfileOutbox(i: { publish: (event: ProfileEvent) => Promise<void>, limit?: number }): Promise<number>
startProfileContactVerification(i: { subjectId: string, attribute: 'email' | 'phone_number', correlationId: string }):
  Promise<{ attribute: 'email' | 'phone_number', status: 'sent' | 'verified', expiresAt: string | null }>
confirmProfileContactVerification(i: { subjectId: string, attribute: 'email' | 'phone_number', code: string, correlationId: string }): Promise<OwnProfile>
openProfileRequest(i: { subjectId: string, type: RequestType, origin: 'person' | 'operator', reasonCode?: string | null, parts?: string[], groupIds?: string[], correlationId: string }): Promise<RequestView>
listProfileRequests(i: { subjectId: string }): Promise<RequestView[]>
getProfileRequest(i: { requestId: string }): Promise<RequestView | null>
getProfileRequestArchive(i: { subjectId: string, requestId: string }):
  Promise<{ requestId: string, subjectId: string, openedAt: string, completedAt: string, parts: Record<string, unknown> }>
settleProfileRequestPart(i: { requestId: string, part: string, outcome: 'done' | 'exempt', reasonCode?: string | null, correlationId: string }): Promise<RequestView>
recordProfileRequestPart(i: { identityId: string, part: string, correlationId: string }): Promise<void>
placeProfileLegalHold(i: { identityId: string, parts: string[], reasonCode: string, endsAt: string, correlationId: string }): Promise<LegalHoldView>
releaseProfileLegalHold(i: { holdId: string, reasonCode: string, correlationId: string }): Promise<void>
listProfileLegalHolds(i: { identityId: string }): Promise<LegalHoldView[]>
profileLegalHoldParts(identityId: string): Promise<string[]>
runProfileMaintenance(): Promise<{ holdsEnded: number, archivesDeleted: number, escalated: number, accessRetried: number, codesExpired: number, retention: { outboxEvents: number, requests: number, legalHolds: number } }>
profileTasks(): { name: string, every: number /* seconds */, run: () => Promise<unknown> }[]   // 'profile.maintenance', 300
```

`lookupProfileDisplayNames` with `administration` needs `groupId` and a `subject` whose `principalId` is `viewerId` (`validation-failed`: `group-required`). An operator opening a request gives a `reasonCode`; a person opens only `access` or `restriction`.

### Commands

The host tells Profile what happened in its directory. Each command takes `commandId` (UUIDv7) and `correlationId`, applies once, and returns `'applied' | 'duplicate'`.

| Function | Input beside the ids | Effect |
|---|---|---|
| `provisionProfileRecord` | `subjectId` | Creates the empty record and key (`profile.created`). People only; an erased identifier is never recreated |
| `recordProfileDeparture` | `subjectId`, `groupId`, `endedAt` | Keeps how the leaver is shown there: name, pseudonym, or nothing if they chose anonymity |
| `closeProfileSubject` | `subjectId` | Erases record, departures and key (`profile.anonymised`, `identity-closed`), or keeps them unread while a hold covers `profile`; marks held parts `held`; settles the directory part |
| `recordProfilePause` | `subjectId` | Completes the directory part of open restriction requests |
| `recordProfileGroupRenamed` | `groupId` | Completes the directory part of requests naming it, once all they name are renamed |
| `disposeProfileGroup` | `groupId` | Call when disposal is due: deletes the group's departures, pseudonyms (held people's kept), request references and, **[3]**, overrides and theme references (`profile.group-disposed`) |
| `recordProfileResume` **[3]** | `subjectId` | The person resumed; nothing derived from the pause remains |

A late command never reopens a closed or erased record. A `commandId` reused with different input is, **[3]**, `conflict`.

### Version 3 server functions

All are **[3]**. Each takes `caller` and `correlationId`; each mutation also takes `idempotencyKey` (1–200 characters) and, where a resource exists, `expectedVersion`. Aborting `signal` before commit changes nothing; after commit the result stands. Self functions act on `caller.subjectId` only.

```ts
type Ctx = { caller: ProfileCaller, correlationId: string, signal?: AbortSignal }
type Mut = Ctx & { idempotencyKey: string }
type Page<T> = { items: T[], nextCursor: string | null, observedAt: string }   // 50 a page; cursor lasts 15 min

// Context overrides and preferences
type OverrideKey = { tenantId: string, groupId: string | null, purpose: string, attribute: ProfileAttribute }
type ContextOverride = OverrideKey & {
  value?: string,                    // only for 'name' or 'preferred_username'; same rules; base audience still applies
  audience?: DisclosureAudience,     // only narrower than the base
}
listContextOverrides(i: Ctx & { tenantId?: string, groupId?: string, cursor?: string }): Promise<Page<ContextOverride>>
setContextOverride(i: Mut & { override: ContextOverride | (OverrideKey & { remove: true }), expectedVersion: number }): Promise<{ version: number }>   // at most 20 a person

type ProfilePreferences = {
  channels: { purpose: string, channel: 'email' | 'sms' | 'in-app', choice: 'allow' | 'decline' }[]
  quietHours: { zone: string, days: (1 | 2 | 3 | 4 | 5 | 6 | 7)[] /* Monday = 1 */, startLocal: string /* HH:mm */, endLocal: string } | null
  themeReferences: { tenantId: string | null, groupId: string | null, themeId: string, consentAt: string }[]
  version: number
}
getProfilePreferences(i: Ctx): Promise<ProfilePreferences>
setProfilePreferences(i: Mut & { preferences: Omit<ProfilePreferences, 'version'>, expectedVersion: number }): Promise<ProfilePreferences>
getProfileThemeReference(i: Ctx & { subjectId: string, tenantId: string | null, groupId: string | null }): Promise<{ themeId: string, version: number } | null>

// Destinations: dispatchers only, with profile.destination:resolve
resolveProfileDestination(i: Ctx & { subjectId: string, purpose: string, channel: 'email' | 'sms' | 'in-app', tenantId: string | null, groupId: string | null, sendAt: string }):
  Promise<
    | { outcome: 'permitted', destination: { channel: 'email' | 'sms' | 'in-app', to: string /* address, number or subjectId */ }, deferUntil: string | null, version: number }
    | { outcome: 'denied' }>

// Group member names
findGroupMemberNames(i: Ctx & { groupId: string, prefix: string /* 2–100 */, sort?: 'membership' | 'joined-ascending' | 'joined-descending', pageSize?: number /* 1–100, default 25 */, cursor?: string }):
  Promise<{ groupId: string, matches: { membershipId: string, subjectId: string, displayName: DisplayName }[], complete: boolean, nextCursor: string | null, sourceRevision: string, observedAt: string }>

// Import, export and correction
importProfileData(i: Mut & { mode: 'preview' | 'commit', schemaVersion: 1, format: 'json' | 'csv', data: string, mapping?: Record<string, ProfileAttribute>, subjectId?: string, expectedVersion: number }):
  Promise<{ changed: ProfileAttribute[], problems: { field: string, code: string }[], version: number }>
prepareProfileExport(i: Mut & { format: 'json' | 'csv' }): Promise<{ operationId: string }>
getProfileExportResult(i: Ctx & { operationId: string }):
  Promise<{ status: 'pending' } | { status: 'ready', format: 'json' | 'csv', content: string, expiresAt: string } | { status: 'failed' | 'expired' }>
getProfileOperationStatus(i: Ctx & { operationId: string }):
  Promise<{ operationId: string, outcome: 'accepted' | 'committed' | 'unchanged' | 'rejected' | 'pending' | 'unknown', updatedAt: string }>
correctProfileAttributes(i: Mut & { subjectId: string, changes: ProfileChanges, instructionRef: string, expectedVersion: number }): Promise<{ version: number }>

// Profile's part of a rights case
type RightsPartType = 'access' | 'portability' | 'correction' | 'restriction' | 'erasure'
type RightsPartState = 'received' | 'processing' | 'completed' | 'refused' | 'restricted' | 'held' | 'partially-completed' | 'cancelled'
type RightsPart = {
  partId: string, caseRef: string, subjectId: string, type: RightsPartType, state: RightsPartState,
  scope: { attributes?: ProfileAttribute[], departures?: boolean, groupId?: string },
  dueAt: string, deadlineZone: string, policyRef: string, reasonCodes: string[], version: number,
  archiveUntil: string | null, updatedAt: string,
}
applyProfileRightsPart(i: Mut & Pick<RightsPart, 'caseRef' | 'subjectId' | 'type' | 'scope' | 'dueAt' | 'deadlineZone' | 'policyRef'> & { instructionRef: string }): Promise<RightsPart>
queryProfileRights(i: Ctx & { tenantId?: string, type?: RightsPartType, state?: RightsPartState, from?: string, to?: string, cursor?: string }): Promise<Page<RightsPart>>
exportProfileRights(i: Ctx & { tenantId?: string, type?: RightsPartType, state?: RightsPartState, format: 'json' | 'csv' }): Promise<{ content: string, observedAt: string }>

// Claim assistance
getProfileClaimEvidence(i: Ctx & { claimRef: string, sourcePersonId: string, destinationPersonId: string, fields: ProfileAttribute[], procedureRef: string }):
  Promise<{ results: { attribute: ProfileAttribute, result: 'match' | 'no-match' | 'indeterminate', verifiedAt: string | null }[], observedAt: string }>   // at most 10 a case a day
type TransferStatus = { transferId: string, claimRef: string, state: 'prepared' | 'applied' | 'denied' | 'cancelled' | 'reversed', fields: ProfileAttribute[], reversibleUntil: string | null, updatedAt: string }
prepareProfileTransfer(i: Mut & { claimRef: string, sourcePersonId: string, destinationPersonId: string, fields: { attribute: ProfileAttribute, replace: boolean }[], procedureRef: string }):
  Promise<TransferStatus & { sourceVersion: number, destinationVersion: number, conflicts: ProfileAttribute[] }>
applyProfileTransfer(i: Mut & { transferId: string, sourceVersion: number, destinationVersion: number, procedureRef: string }): Promise<TransferStatus>
reverseProfileTransfer(i: Mut & { transferId: string, destinationVersion: number, procedureRef: string }): Promise<TransferStatus>
getProfileTransferStatus(i: Ctx & { claimRef: string }): Promise<TransferStatus[]>

// Measures and operations
type ProfileMeasure = 'records-by-state' | 'verifications' | 'rights-parts' | 'holds' | 'disposals' | 'transfers' | 'outbox-backlog'
type MeasureInput = Ctx & { measure: ProfileMeasure, tenantId: string | null, from: string, to: string }
queryProfileMeasures(i: MeasureInput & { cursor?: string }): Promise<Page<{ key: Record<string, string>, count: number | 'suppressed' }> & { complete: boolean }>
exportProfileMeasures(i: MeasureInput & { format: 'json' | 'csv' }): Promise<{ content: string, observedAt: string }>
getProfileHealth(i: Ctx): Promise<{
  status: 'ready' | 'degraded' | 'unavailable', observedAt: string, schemaVersion: string,
  pendingWork: number, oldestWorkSeconds: number | null,
  ports: { name: string, status: 'ready' | 'unavailable' | 'absent' }[], keyVersions: { version: string, keys: number }[],
}>
retryProfileWork(i: Mut & { workId: string, expectedVersion: number }): Promise<{ workId: string, version: number }>
```

**Extensions to version 2 functions**, all **[3]** and optional: mutations accept `idempotencyKey`; `placeProfileLegalHold` accepts `reviewAt` (default one year), `attributes`, `departures` and `instructionRef`; `startProfileContactVerification` also returns `challengeId` and `delivery: 'accepted' | 'unknown'`; `confirmProfileContactVerification` accepts `challengeId`; `exportProfileData` accepts `format`.

Measures suppress cohorts under ten and any complement that would reveal them. Import takes only the person's own supported attributes, imports no verification or consent, and applies one version or nothing. CSV output neutralises spreadsheet formulae. An export holds no secret, code, key or other person's private data.

### HTTP API

Base path `/api/profile` (`PROFILE_API_PREFIX`). Bodies and answers are JSON (CSV where asked). Personal answers are `Cache-Control: no-store`. State-changing requests pass the origin check. `x-correlation-id` (a UUID) is optional. The person comes from the resolver, never from the request. "Recent" means signed in within 900 s.

| Method and path | Body or query → answer | Needs |
|---|---|---|
| `GET /me` | → `OwnProfile` | Signed in |
| `PATCH /me` | `{ expectedVersion, changes }` → `OwnProfile` | Signed in; recent for `email` or `phone_number` |
| `PUT /me/disclosure` | `{ expectedVersion, settings }` → `OwnProfile` | Signed in |
| `GET /me/departures` | → `{ departures: ProfileDepartureView[] }` | Signed in |
| `POST /me/departures/:groupId/anonymise` | → `{ groupId, status: 'anonymised' }` | Signed in |
| `GET /me/export` | → `ProfileExport` (**[3]** `?format=csv`) | Recent |
| `POST /display-names` | `{ subjectIds, groupId?, purpose }` → `{ subjectId, displayName }[]` | Signed in; rate-limited |
| `GET /people/:subjectId` | `?groupId=` → `ProfilePersonView`, as a listing | Signed in; rate-limited |
| `GET /me/requests` | → `{ requests: RequestView[] }` | Signed in |
| `POST /me/requests` | `{ type: 'access' \| 'restriction' }` → 201 `RequestView` | Recent |
| `GET /me/requests/:requestId/archive` | → the access archive | Recent |
| `POST /me/verification/:attribute/send` | → `{ attribute, status, expiresAt }` | Recent |
| `POST /me/verification/:attribute/confirm` | `{ code }` → `OwnProfile` | Signed in |

**[3]** endpoints. Each body or query is the function's input without `caller`, `correlationId`, `signal` and `idempotencyKey`; the key is the `Idempotency-Key` header, required on every mutation. Answers are 200, 201 (new resource) or 202 (durable acceptance with `operationId`).

| Method and path | Function | Needs |
|---|---|---|
| `GET /me/contexts`, `PUT /me/contexts` | overrides | Signed in |
| `GET /me/preferences`, `PUT /me/preferences` | preferences | Signed in |
| `POST /group-member-names` | `findGroupMemberNames` | Signed in; the member directory checks `identity.memberships:view` |
| `POST /me/import` | `importProfileData` | Signed in; recent when a contact changes |
| `POST /me/exports`, `GET /me/exports/:id` | prepare, result | Recent |
| `GET /me/requests/:requestId` | own request | Signed in |
| `GET /operations/:id` | `getProfileOperationStatus` | Initiator, or `profile.operations:view` |
| `GET /admin/rights`, `POST /admin/rights/export` | query, export | `profile.rights:view`; `profile.report:export` |
| `POST /admin/rights/:requestId/disposition` | `settleProfileRequestPart` | `profile.rights:manage` |
| `GET /admin/holds`, `POST /admin/holds`, `POST /admin/holds/:id/release` | holds | `profile.hold:view`; `profile.hold:manage` |
| `GET /admin/claims/:claimId` | `getProfileTransferStatus` | `profile.claim:review` |
| `GET /admin/measures`, `POST /admin/measures/export` | measures | `profile.report:view`; `profile.report:export` |
| `GET /admin/status`, `POST /admin/work/:id/retry` | health, retry | `profile.operations:view`; `profile.operations:manage` |

There is no erasure, transfer, claim-evidence, destination or key endpoint. `/admin` endpoints answer `unavailable` unless `caller`, `access` and `evidence` are composed. **[3]** Bodies are at most 64 KiB (import 10 MiB), else 413.

`useProfile()` is the browser client, for the user experience only: `me()`, `update(expectedVersion, changes)`, `setDisclosure(expectedVersion, settings)`, `anonymiseDeparture(groupId)`, `exportData()`, `displayNames(subjectIds, purpose, groupId?)`, `person(subjectId, groupId?)`, `departures()`, `requests()`, `openRequest(type)`, `requestArchive(requestId)`, `sendVerification(attribute)`, `confirmVerification(attribute, code)`.

### Pure functions and schemas

`@nuxt-layers/profile/contracts` also exports the rules a consumer or substitute may apply without a server: `discloseAttributes`, `discloseDisplayName`, `chosenDisplayName`, `standingInGroup`, `checkSafeName`, `resolveProfileRequestParts`, `orderRequestParts`, `resolveProfileRetention`; the schemas `attributeSchemas`, `profileChangesSchema`, `profileAttributesSchema`, `disclosureSettingsSchema`, `disclosureContextSchema`, `profileSubjectSchema`, `profileEventSchema`, `PROFILE_EVENT_PAYLOADS` and the command, request, hold and HTTP body schemas; `ProfileFailure`, `ProfileCompositionError`, `PROFILE_ERROR_CODES`, `PROFILE_ERROR_STATUS`, `PROFILE_PERMISSIONS` and `DEFAULT_DISCLOSURE_SETTINGS`. `discloseDisplayName` takes `{ relationship, standing, purpose, attributes, settings, departureAttribution, departure: { name, pseudonym, anonymised } | null, administrator? }` and returns a `DisplayName`.

## Disclosure rules

| Relationship | `visible` | `paused` | `suspended`, `closing`, `gone` |
|---|---|---|---|
| `self` | Everything | Everything | Everything while the record is readable |
| `same-group` | Audience `group` or `tenant` | Attribution only | Nothing |
| `same-tenant` | Audience `tenant` | Attribution only | Nothing |
| `former-member` | By departure policy: kept name, pseudonym, or "Former member" | Attribution only | Nothing |
| `none` | Nothing | Nothing | Nothing |

Defaults: `name` to `group`, everything else `nobody`, display name from `name`. An `administration` lookup also names a `suspended` fellow member, display name only, to a viewer the access decision allows. A person's anonymity choice overrides any departure policy and cannot be reversed for that departure. Without a departure policy the leaver is "Former member". Standing is read at every lookup and never cached. Hidden, unknown, malformed and erased people are answered alike, and batches keep input order. **[3]** Precedence: mandatory restriction and hold, standing and authority, purpose and field, base audience, narrower contextual choice; the most restrictive wins. An override applies only in its exact tenant, group and purpose.

`findGroupMemberNames` **[3]** matches the start of the permitted display name, or of a word in it, case-insensitively after Unicode normalisation; never a withheld value, contact detail, neutral label or past name. It examines at most 1,000 members the caller may already list, returns at most 100 matches within 5 s, and reveals no withheld count. `complete: false` with no matches does not mean no match. The cursor is bound to viewer, group, sort and prefix, lasts 15 minutes and is re-authorised on use.

`resolveProfileDestination` **[3]** permits a destination only when the purpose is registered for that channel, the person allows it (an absent choice allows nothing external), the contact is verified, constraints permit it, and standing and membership hold. `deferUntil` is the end of the person's quiet hours (the later instant in a repeated hour; the first valid instant in a skipped one). Resolve again immediately before sending; do not store the destination.

## Lifecycle and state

| Object | States and transitions |
|---|---|
| Record | none → active (`provisionProfileRecord`, or the person's first save); active → erased, or closed-held → erased (after the hold ends and closure runs); **[3]** active ↔ restricted. An erased identifier is never recreated |
| Departure | recorded at membership end → optionally anonymised (irreversible) → deleted with the group or record |
| Verification code | pending → verified, or expired, exhausted (5 wrong) or cancelled (value changed, replaced, closure). One pending for each attribute |
| Request (version 2) | open → completed when no part is `pending` or `held`; a part goes pending → done, exempt or held; held → pending when the hold ends |
| Rights part **[3]** | received → processing → completed, refused, restricted, held or partially-completed; held and partially-completed → processing; cancelled only before an irreversible effect |
| Legal hold | active → ended (released, or `endsAt` reached). Overlapping holds protect their union; at most 7 years each |
| Transfer **[3]** | prepared → applied, denied or cancelled; applied → reversed within the window if the affected versions are unchanged. It copies only approved fields, never verification, consent, overrides or holds, and does not erase the source |

Erasure destroys the wrapped key; backups keep ciphertext until they expire, unreadable once the wrapping-key version is retired. After a restore, the host replays closures and erasures before serving reads.

With `rightsCoordination` **[3]**, `openProfileRequest` accepts only Profile's own part (`conflict` otherwise) and cases arrive through `applyProfileRightsPart`. Requests already open finish with the same identifiers and holds; two coordinators never run one case.

## Consistency, concurrency and failure

- A mutation commits its rows, key, receipt and outbox events in one transaction, or nothing.
- A stale `expectedVersion` is `conflict` (`version-changed`). A change that changes nothing keeps the version and emits nothing.
- Commands are idempotent by `commandId`. **[3]** A mutation repeated with the same `idempotencyKey` and input returns the first result for at least 365 days; the same key with other input is `conflict`.
- Events are delivered at least once; consumers deduplicate by `eventId` and do not assume order across relays. A rejected `publish` leaves the event.
- Profile caches no value, standing or decision. `useProfileNames()` holds names in memory for the current viewer only (**[3]** at most 60 s); `forgetProfileNames()` clears them.
- **[3]** Immediate operations end within 5 s; long exports within 10 min. A write whose commit cannot be confirmed is `outcome-unknown`: query it before retrying. Background work claims expire after 5 min and retry from 30 s doubling to 1 h; after 10 attempts they wait for `retryProfileWork`. Refused or invalid work is not retried.

| Unavailable | Effect |
|---|---|
| Database, key wrapper, clock | Affected operations `unavailable`; nothing shown from memory |
| Disclosure context | Lookups of other people `unavailable`; the person's own record still works |
| Access decision (version 2) | An `administration` lookup that would name a suspended member is `unavailable` |
| Request coordinator | The part stays `pending`, retried by maintenance |
| Notifier or send port | The code is not counted as sent; the detail stays unverified and editable |
| Access, evidence, procedures, constraints **[3]** | Protected operations refuse before any effect |
| Member directory **[3]** | `findGroupMemberNames` `unavailable`, or `complete: false` |
| Event consumer | Events wait in the outbox |

## Errors

Server functions reject with `ProfileFailure`; endpoints answer `{ code, messageKey, reason? }` (`ProfileErrorBody`; `messageKey` is `profile.error.<code>`).

| `code` | HTTP | Meaning and `reason` | Retry |
|---|---|---|---|
| `unauthenticated` | 401 | No signed-in person | Sign in |
| `forbidden` | 403 | Refused; never says whether a person or record exists | No |
| `insufficient-assurance` | 403 | Sign in again (900 s; **[3]** `aal2`) | After step-up |
| `validation-failed` | 400 | A problem code, e.g. `invalid-email`, `invalid-time-zone`, `forbidden-character`, `no-changes`, `wrong-code`, `group-required`, `unknown-part`, `invalid-part`, `groups-not-allowed`, `not-for-person`, `reason-required`, `invalid-attribute` | With corrected input |
| `conflict` | 409 | `version-changed`, `legal-hold`, `code-expired` | Reload first |
| `rate-limited` | 429 | Lookups or codes spent | After the window |
| `unavailable` | 503 | A port, the database or the clock failed | Later |
| `procedure-required` **[3]** | 403 | A required procedure is not verified | After completing it |
| `archive-unavailable` **[3]** | 404 | Archive or export expired or not yours, alike | No |
| `outcome-unknown` **[3]** | 503 | Commit or custody unconfirmed | Query status first |
| `internal` **[3]** | 500 | Unexpected fault | Reconcile first |

Version 2 functions and endpoints never raise a **[3]** code. **[3]** The body also carries `sourceCode: 'profile.<code>'`, and `retryAfterSeconds` when rate-limited, and the package exports an Error Normalisation source catalogue `profile`. No error carries a value, a hidden identifier, a stack or a provider's text.

## Events

```ts
type ProfileEvent = { eventId: string, type: ProfileEventType, occurredAt: string, correlationId: string, data: object }
```

Events carry identifiers, attribute names and codes only, never a value. Parts are named as stored.

| Type | `data` |
|---|---|
| `profile.created` | `{ identityId }` |
| `profile.changed` | `{ identityId, attributes: ProfileAttribute[], disclosure: boolean }` |
| `profile.departure-anonymised` | `{ identityId, groupId }`: drop any name cached there |
| `profile.anonymised` | `{ identityId, reasonCode }`: drop every cached name |
| `profile.contact-verified` | `{ identityId, attribute }` |
| `profile.request-opened` | `{ requestId, identityId, type, origin, parts, dueAt }` |
| `profile.request-completed` | `{ requestId, identityId, parts: { part, status, reasonCode }[] }` |
| `profile.request-escalated` | `{ requestId, identityId, reasonCode }` |
| `profile.legal-hold-placed` | `{ holdId, identityId, parts, reasonCode, endsAt }` |
| `profile.legal-hold-ended` | `{ holdId, identityId, parts, released, identityClosed, reasonCode }` |
| `profile.group-disposed` | `{ groupId, departures, heldDepartures }` |
| `profile.retention-applied` | `{ outboxEvents, requests, legalHolds }` |
| `profile.disclosure-changed` **[3]** | `{ identityId, tenantId, groupId, version }` |
| `profile.contact-verification-revoked` **[3]** | `{ identityId, attribute }` |
| `profile.restricted`, `profile.restriction-released` **[3]** | `{ identityId, partId, scopeCode }` |
| `profile.request-disposition-changed` **[3]** | `{ partId, caseRef, identityId, type, state, reasonCode }` |
| `profile.transfer-prepared`, `profile.transfer-applied`, `profile.transfer-reversed` **[3]** | `{ claimRef, transferId, attributes }` |

Consumers ignore types they do not know. A handoff to a message broker adds source `profile` and schema version 1; durable custody, not delivery, acknowledges an event.

## Permissions

`PROFILE_PERMISSIONS` is Profile's declaration (`{ name, description, risk, effect }`) for the host to register. The access owner grants them: no wildcard grants a `high` or `critical` one, and no parent group, ownership or role name implies one. A person needs no permission for their own record.

| Permission | Risk | Allows |
|---|---|---|
| `profile.suspended-people:view` | high | Naming a group's suspended members (`aal2`) |
| `profile.attributes:correct` **[3]** | high | Approved correction or import for another person |
| `profile.destination:resolve` **[3]** | high | A dispatcher's destination lookup |
| `profile.rights:view` **[3]** | medium | Status of rights parts |
| `profile.rights:manage` **[3]** | high | Disposition and erasure |
| `profile.hold:view` **[3]** | high | Hold metadata, never held values |
| `profile.hold:manage` **[3]** | high | Place or release a hold |
| `profile.claim:evidence` **[3]** | high | Match or no-match for approved fields |
| `profile.claim:transfer` **[3]** | critical | Apply or reverse a transfer, after a completed procedure |
| `profile.claim:review` **[3]** | high | Transfer status |
| `profile.report:view` **[3]** | medium | Aggregate measures |
| `profile.report:export` **[3]** | high | Export of measures or rights status |
| `profile.operations:view` **[3]** | medium | Redacted health |
| `profile.operations:manage` **[3]** | high | Retry of work |
| `profile.keys:manage` **[3]** | critical | Key rotation and status; never key material |

Version 3 `high` and `critical` operations need a recent `aal2` sign-in; hold, claim and key management also need phishing resistance.

## Screens

| Page | Default path | Shows |
|---|---|---|
| `profile` | `/profile` | Own details, audiences, display name, departure choice, data download, contact verification |
| `person` | `/profile/people/:subjectId` | A person's disclosed name and details; `?groupId=` applies the departure policy |
| `departures` | `/profile/departures` | Groups left, with the anonymity choice |
| `requests` | `/profile/requests` | Own requests, progress and download; link to account closure |
| `preferences` **[3]** | `/profile/preferences` | Audiences, overrides, channels, quiet hours, theme opt-in |
| Operator pages **[3]** | `/profile/admin/rights`, `/profile/admin/holds`, `/profile/admin/claims/:claimId`, `/profile/admin/measures`, `/profile/admin/status` | Operator work within the permissions held |

**Components.** `ProfilePersonName` (props `identityId: string`, `groupId: string | null = null`, `purpose: 'listing' | 'attribution' = 'listing'`, `link: boolean = false`) renders "Member" until a name is disclosed. `ProfileGroupName` (prop `groupId: string`) is overridden by the host with a component of the same name that shows the group's name. Neither emits events or has slots.

**Composables.** `useProfile()`, `useProfileText()`, `useProfileAction()`, `useProfileRoutes()`, `useProfileNames()` (batched name lookup), `useProfileDates()` (dates in the signed-in person's `zoneinfo`), `forgetProfileNames()` (call when the viewer changes without a page load).

**Styling.** A provider of SemanticPresentationTheme supplies `presentation.css`, imported before `@nuxt-layers/profile/tailwind.css`. Version 2 renders unstyled without one; that mode is deprecated. **[3]** Accepted presentation requires a provider; without one, set `profile.presentation: false`.

**Text and help.** All text comes from the message catalogue (`en-GB`), overridden through `profile.messages`. A host words its request parts as `profile.requests.part.<name>`. **[3]** Profile contributes help under `profile.details`, `.verification`, `.disclosure`, `.preferences`, `.person`, `.departures`, `.rights`, `.export`, `.admin.rights`, `.admin.holds`, `.admin.claims`, `.admin.measures`, `.admin.operations` and `.integration`.

## Headless surface

Any screen drawing Profile, the default ones included, must:

- decide nothing: every change is decided again on the server;
- send changes against the version shown and reload on `conflict`, keeping unsaved input on a validation failure;
- ask for a recent sign-in on `insufficient-assurance`, and never resubmit on its own when an outcome is unknown;
- show unknown, hidden and malformed people identically, and "Member" until a name is disclosed;
- look names up in the browser only, batched through `useProfileNames()`; never put a name in a title, address or persistent browser storage; clear them on sign-out;
- offer no erasure: deletion is account closure;
- say that a channel preference is not consent, and that completing one source's part does not complete the whole case;
- meet WCAG 2.2 AA, with reflow at 320 CSS pixels and no meaning carried by colour alone.

## Security and privacy obligations

Profile encrypts every value and kept name with the person's key, authenticated against identity and purpose; stores verification codes only as keyed digests bound to the value; needs only data access for its runtime database role; and puts no value, code or destination in events, errors, logs or metrics. It sends nothing to a contact detail but a code the person asked for, and uses no data for another purpose.

The host terminates TLS, sets the base URL, protects wrapping keys and database credentials, supplies a trusted clock, resolves identity honestly, backs up and restores, and rate-limits at its edge as well. Consumers store identifiers, never copies of names; any authorised projection is revocable and dropped on `profile.anonymised` and `profile.departure-anonymised`.

## Testing, substitutes and conformance

`createProfileTestPorts(options?: { demonstration?: boolean })` returns `keyWrapper` (random key), `disclosureContext`, `subjectResolver`, `accessDecision`, `notifier` (records to `sent`), `requestCoordinator` and `clock`, steered with `signIn(principalId, { authenticatedAt?, assurance? })`, `signOut()`, `relate(viewerId, subjectId, relationship, groupId?)`, `setStanding(subjectId, standing)`, `setDeparturePolicy(groupId, attribution | null)`, `grant(viewerId, permission, groupId)` and `setNow(instant | null)`. It throws unless `NODE_ENV` is `test` or `demonstration: true` is passed. The database is always real PostgreSQL. **[3]** It also returns stand-ins for `mail`, `sms`, `caller`, `access`, `evidence`, `memberDirectory`, `constraints` and `procedures`, each refusing until told otherwise.

A consumer may instead substitute Profile itself. A conforming substitute:

1. exposes only the signatures, schemas, codes and events of this document, validating inputs with the exported schemas;
2. takes the subject or viewer from its sign-in stand-in and refuses anonymous callers;
3. decides disclosure with `discloseAttributes` and `discloseDisplayName` (default settings until changed), so hidden, unknown and erased answer alike;
4. enforces versions, command and key idempotency, recency, rate limits, permissions, tenant separation and the state tables above;
5. can be told to fail each row of the unavailability table, and to answer `outcome-unknown`;
6. refuses to start outside tests or an explicit demonstration, holds no real personal data, and is never a fallback for the real layer.

A substitute defines no contract: where it differs from this document, it is wrong.

**Acceptance** of an implementation requires at least:

- replayed provisioning, closure and departure have one effect, and stale or concurrent edits lose nothing;
- no plaintext value or code in the database, events, errors or logs, and an erased identifier is never recreated;
- the disclosure table holds, including cross-tenant and suspended cases, and overrides only narrow;
- code limits hold across instances, and holds defer erasure without revealing anything;
- every endpoint refuses without its authority exactly as its function does;
- loss of each dependency fails as tabled, and a host composes within 50 lines from this document alone;
- **[3]** a match beyond the first membership page is found, and the first page for 1,000 members arrives within 2 s at p95;
- **[3]** an unaccepted evidence admission prevents the effect, and matching contact details alone transfer nothing;
- **[3]** at 100 sessions, 100,000 records, 20 reads and 5 writes a second, single operations stay under 500 ms and 200-name batches under 1 s at p95.

Integrated (G4) acceptance is separate and belongs to the composing host and suite.

## Dependencies and provided interfaces

Profile's code depends on Clock and `zod` only. The rest are ports the host fills; the "usual provider" is where the suite expects the adapter to come from, not a package dependency.

| Profile consumes | Usual provider | When required | Provider's contract today |
|---|---|---|---|
| Time, zones, calendar arithmetic | Clock | Always (package) | Published and used |
| Disclosure context, directory facts, member directory **[3]** | Identity | Always; member directory for its feature | Published version 1; see item 1 below |
| Signed-in person or caller | Authentication, through host composition | HTTP | Published; the host maps `principalId` |
| Access decisions, procedures | Authorisation; the procedure's owner | Protected operations | Authorisation target published; the host adapts |
| Code delivery | Mailer or a conforming mail or message port | Each verified channel | Shared send shape |
| Evidence admission | Audit | Protected operations **[3]** | Published; the host adapts receipts |
| Constraints, instructions, holds | Privacy, Legal Compliance | As applicable **[3]** | Not yet published for this need |
| Rights and claim coordination | IAM Integration | Coordinator mode **[3]** | Published contract predates version 2 |
| Scheduling, event custody, error mapping, theme | Scheduler, Message Queue, Error Normalisation, Theme Manager | By mode | The host adapts published or target shapes |

| Profile provides | To | Through | If Profile fails, the consumer |
|---|---|---|---|
| Display names | Capabilities and hosts | `ProfilePersonName`, `useProfileNames`, `POST /display-names`, `lookupProfileDisplayNames` | Shows "Member"; never blocks on a name |
| Disclosed details | Hosts, domain capabilities | `viewProfile`, `GET /people/:subjectId` | Shows nothing |
| Own details and preferences | The person, hosts | `getOwnProfile`, the pages | Reports unavailable |
| Destinations **[3]** | Notifications and other dispatchers | `resolveProfileDestination` | Does not send |
| Theme reference **[3]** | Theme composition | `getProfileThemeReference` | Uses its default theme |
| Events | Name caches, coordinators | Outbox | Waits; deduplicates on replay |

**Open reconciliation.** None changes this contract; each is settled at its owner.

1. Identity's `listMembers` publishes no sort choice or filter: the adapter declares `sorts: ['membership']` until it does.
2. Identity's design limits a disclosure read to 100 people and its contract to 200: Profile may batch in hundreds.
3. IAM Integration's published contract uses Profile interfaces removed in version 2 (`provide*`, `applyProfileIdentityEvent`) and must move to `composeProfile` and commands. Its shared caller and decision shapes are still a proposal.
4. Privacy and Workflow publish no contract for constraints, instructions or procedures; Legal Compliance, Logging and Scheduler publish narrower ones.
5. No catalogued artefact delivers SMS; the host supplies the port.

## Compatibility and versioning

The contract version is the major number of this document; `capability.json` `provides` states what is **implemented**. New optional inputs, functions and event types are compatible. Removing or narrowing anything needs a new major version, a migration note here and in `CHANGELOG.md`, and for stored data a tested migration. Released migrations are never edited. Consumers ignore unknown response fields and event types.

### Version 2 compared with this contract

| Topic | Version 2 today | Version 3 | Host action |
|---|---|---|---|
| Surface | Everything unmarked | Adds everything marked **[3]** | None until wanted |
| Database | PostgreSQL 16 | PostgreSQL 18 | Upgrade before adopting version 3 |
| Code resend | 5 an hour | Also 60 s apart (`rate-limited`) | None |
| Names and locale | Refuses some script mixtures; locale at most 35 | Accepts them; at most 64 | Widen any copied limit |
| Unstyled pages | Supported | Deprecated, not accepted | Compose a theme or go headless |
| Multi-part requests | Profile coordinates the host's parts | Kept for compatibility; an external coordinator preferred | Enable `rightsCoordination` when one exists |
| Operator functions | Server only, never HTTP | Also protected `/admin` endpoints | Compose `caller`, `access`, `evidence` to enable |
| Code delivery | `notifier` | Also `mail`, `sms` | Optional |

Deprecated but kept in version 3: unstyled presentation and Profile-held host parts.

## You will hit this

- Only people have a record: call `provisionProfileRecord` for nothing else.
- Without `NUXT_PROFILE_BASE_URL`, every state-changing request is refused.
- Export, contact changes, opening requests and sending codes need a sign-in within 15 minutes.
- Lookups answer alike for hidden and unknown people: they cannot test existence.
- Removing a part from `requestParts` leaves stored rows readable, but new requests and holds cannot name it.
- No function reads a held closed record; `eraseProfile` is refused until the hold ends.
- A contact email here is independent of the sign-in email.
- Dates show in the person's `zoneinfo`, else Clock's `timeZone`, except due and archive dates, shown in `RequestView.timeZone` and named. Never use `zoneinfo` for deadlines; a host showing times elsewhere passes it to `useClock({ timeZone })` and keeps no second preference.
- `zoneinfo` is checked by Clock, spelt exactly; `attributeSchemas.zoneinfo` checks its shape only.
