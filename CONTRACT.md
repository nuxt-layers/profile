# Profile Contract

> **In short:** the canonical specification of `@nuxt-layers/profile`. With the approved conceptual design, it is what the code is built from and what hosts, consumers and substitutes rely on. No source code is needed to implement or use it.

## Contract status

| Item | State |
|---|---|
| This document | Contract **3.0.0-target**: everything here is to be built |
| Canonical records | The approved Profile conceptual design ([resources](RESOURCES.md)) and this document. Where code or any other document differs, they govern. The design governs purpose, ownership and policy; this document governs exact interfaces and behaviour. A conflict between them is a defect to raise, not to resolve in code |
| **[3]** | Added by version 3: not present in version 2. Unmarked items are the surface version 2 hosts already use, which a rebuild keeps |
| Existing data | A rebuild opens an existing version 2 database: see [Stored data](#stored-data) |
| `capability.json` `provides` | The version actually implemented and published (**2** until version 3 is) |
| Releases and acceptance | No formal releases (ADR-0008); no independent (G3) or integrated (G4) acceptance is claimed |

A host that passes only version 2 composition keys gets the behaviour of this document for the version 2 surface, which differs from the code it replaces only as listed in [Changes from the version 2 code](#changes-from-the-version-2-code).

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

A port that rejects or answers in the wrong shape fails the operation as `unavailable`, and nothing is written. `ProfileCompositionError.port` is `ProfileDatabase`, `ProfileKeyWrapper`, `ProfileDisclosureContext` or `ProfileRequestCoordinator` at composition. The exception: a failed `exportPart` leaves that part pending for retry. A `notifier` rejection means the code is not counted as sent.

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

export interface ProfileMemberFilters {     // the meaning of each value is the directory's
  kinds?: ('member' | 'guest')[], states?: string[], standings?: string[],
  effectiveFrom?: string, effectiveTo?: string, owner?: boolean
}

export interface ProfileMemberDirectory {
  readonly sorts: readonly ('membership' | 'joined-ascending' | 'joined-descending')[]
  readonly filters: readonly (keyof ProfileMemberFilters)[]   // applied by the directory before paging; may be empty
  listMembers(input: {
    caller: ProfileCaller, groupId: string, sort: string, filters?: ProfileMemberFilters, after: string | null,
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
type ProfileOwnView = { attributes: ProfileAttributes, settings: DisclosureSettings, version: number }  // 0: nothing saved yet, provisioned or not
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
getOwnProfile(i: { subjectId: string }): Promise<ProfileOwnView | null>    // null once erased
updateProfile(i: { subjectId: string, changes: ProfileChanges, correlationId: string, expectedVersion?: number }): Promise<ProfileOwnView>
setProfileDisclosure(i: { subjectId: string, settings: DisclosureSettings, correlationId: string, expectedVersion?: number }): Promise<ProfileOwnView>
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
confirmProfileContactVerification(i: { subjectId: string, attribute: 'email' | 'phone_number', code: string, correlationId: string }): Promise<ProfileOwnView>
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

[Operation behaviour](#operation-behaviour) gives the exact effect of each. `createLocalProfileKeyWrapper` and `createProfileTestPorts` are the other server exports.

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
findGroupMemberNames(i: Ctx & { groupId: string, prefix: string /* 2–100 */, sort?: 'membership' | 'joined-ascending' | 'joined-descending', filters?: ProfileMemberFilters, pageSize?: number /* 1–100, default 25 */, cursor?: string }):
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

Base path `/api/profile` (`PROFILE_API_PREFIX`). Bodies and answers are JSON (CSV where asked). Every answer is `Cache-Control: no-store`. The person comes from the resolver, never from the request.

- **Origin:** a request other than `GET`, `HEAD` or `OPTIONS` needs an `Origin`, or failing that a `Referer`, whose origin equals the base URL's; otherwise `forbidden`.
- **Order:** origin, sign-in (`unauthenticated`), recency where needed, path parameters, body or query (`validation-failed`), rate limit, then the operation. `PATCH /me` reads the body before judging recency, because the body decides whether it is needed.
- **Recent:** `authenticatedAt` is no more than 900 s before now and no more than 60 s after it; otherwise `insufficient-assurance`.
- **Correlation:** `x-correlation-id` is used, lower-cased, when it is a UUID; otherwise one is generated.
- **Errors:** the status in [Errors](#errors), with Nitro's error body whose `data` member is the `ProfileErrorBody`: `{ "statusCode": 409, "statusMessage": "conflict", "data": { "code": "conflict", "messageKey": "profile.error.conflict", "reason": "version-changed" } }`. `reason` appears only for `validation-failed` and `conflict`, as one code or several joined by commas (at most 128 characters).

| Method and path | Body or query → answer | Needs |
|---|---|---|
| `GET /me` | → `ProfileOwnView` | Signed in |
| `PATCH /me` | `{ expectedVersion, changes }` → `ProfileOwnView` | Signed in; recent for `email` or `phone_number` |
| `PUT /me/disclosure` | `{ expectedVersion, settings }` → `ProfileOwnView` | Signed in |
| `GET /me/departures` | → `{ departures: ProfileDepartureView[] }` | Signed in |
| `POST /me/departures/:groupId/anonymise` | → `{ groupId, status: 'anonymised' }` | Signed in |
| `GET /me/export` | → `ProfileExport` (**[3]** `?format=csv`) | Recent |
| `POST /display-names` | `{ subjectIds, groupId?, purpose }` → `{ subjectId, displayName }[]` | Signed in; rate-limited |
| `GET /people/:subjectId` | `?groupId=` → `ProfilePersonView`, as a listing | Signed in; rate-limited |
| `GET /me/requests` | → `{ requests: RequestView[] }` | Signed in |
| `POST /me/requests` | `{ type: 'access' \| 'restriction' }` → 201 `RequestView` | Recent |
| `GET /me/requests/:requestId/archive` | → the access archive | Recent |
| `POST /me/verification/:attribute/send` | → `{ attribute, status, expiresAt }` | Recent |
| `POST /me/verification/:attribute/confirm` | `{ code }` → `ProfileOwnView` | Recent |

`GET /me` and `GET /me/export` answer `forbidden` for an erased or held person. `:attribute` is `email` or `phone_number` (`invalid-attribute` otherwise). A malformed identifier in a path or `groupId` query is `validation-failed`.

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

`useProfile()` is the browser client, for the user experience only: `me()`, `update(expectedVersion, changes)`, `setDisclosure(expectedVersion, settings)`, `anonymiseDeparture(groupId)`, `exportData()`, `displayNames(subjectIds, purpose, groupId?)`, `person(subjectId, groupId?)`, `departures()`, `requests()`, `openRequest(type)`, `requestArchive(requestId)`, `sendVerification(attribute)`, `confirmVerification(attribute, code)`, and **[3]** `groupMemberNames(input)`, which takes the `POST /group-member-names` body and returns its response.

### Pure functions and schemas

`@nuxt-layers/profile/contracts` also exports the rules a consumer or substitute may apply without a server: `discloseAttributes`, `discloseDisplayName`, `chosenDisplayName`, `standingInGroup`, `checkSafeName`, `resolveProfileRequestParts`, `orderRequestParts`, `resolveProfileRetention`; the schemas `attributeSchemas`, `profileChangesSchema`, `profileAttributesSchema`, `disclosureSettingsSchema`, `disclosureContextSchema`, `profileSubjectSchema`, `profileEventSchema`, `PROFILE_EVENT_PAYLOADS` and the command, request, hold and HTTP body schemas; `ProfileFailure`, `ProfileCompositionError`, `PROFILE_ERROR_CODES`, `PROFILE_ERROR_STATUS`, `PROFILE_PERMISSIONS` and `DEFAULT_DISCLOSURE_SETTINGS`. `discloseDisplayName` takes `{ relationship, standing, purpose, attributes, settings, departureAttribution, departure: { name, pseudonym, anonymised } | null, administrator? }` and returns a `DisplayName`.

## Operation behaviour

"Withheld" means erased, or closed and kept under a hold: no function reads, changes or recreates that record. Every mutation is one transaction with its events. Identifiers Profile creates are UUIDv7 from the clock.

### Record and disclosure

| Operation | Exact behaviour |
|---|---|
| `getOwnProfile` | `null` if withheld. With no record: no attributes, default settings, `version` 0 |
| `updateProfile` | Checks `expectedVersion` against the stored version (0 if none). Creates the record if absent (`profile.created`); `forbidden` if withheld. Only attributes whose normalised value differs are changes. None: nothing is written or emitted, and the current version is returned. Otherwise the version rises by one, a changed contact becomes unverified and its pending code is cancelled, and `profile.changed` names the changed attributes with `disclosure: false`. A new record is version 0, so a first save returns 1 |
| `setProfileDisclosure` | The same version and withheld rules, replacing all settings. Unchanged settings write and emit nothing; otherwise `profile.changed` with `attributes: []`, `disclosure: true` |
| `anonymiseProfileDeparture` | Deletes the kept name and pseudonym for that group and marks it anonymous, creating the mark (dated now) if no departure is recorded. The choice persists for later departures from the same group and cannot be undone. Repeating it changes and emits nothing; `forbidden` if withheld |
| `listProfileDepartures` | Newest `endedAt` first, then group; at most 1,000; empty if withheld |
| `consumeProfileLookup` | Counts in fixed 60 s windows aligned to the epoch; the 61st in a window is `rate-limited`. Endpoints call it before a lookup; direct server calls are not otherwise limited |
| `lookupProfileDisplayNames`, `viewProfile` | Ask the directory once with `consistency: 'bounded'`. An answer for another viewer is `unavailable`; a person the answer omits is `hidden`. With a group context, a `same-group` person's membership makes standing stricter (`standingInGroup`). The access decision is asked once, only for `administration`, only when the answer echoes the group and a suspended fellow member is asked about; its failure is `unavailable` |
| `exportProfileData` | `null` if withheld; departures oldest first |

### Commands, closure and erasure

| Operation | Exact behaviour |
|---|---|
| Every command | Records `commandId` with the effect; a repeat is `duplicate` and does nothing |
| `recordProfileDeparture` | Nothing for an erased person. If the settings say anonymise, or the group was already anonymised, only the anonymous mark and date are kept. Otherwise it keeps the chosen display name if its audience is not `nobody` (never read from a held record), and a pseudonym: the person's existing number in that group, or the next one. No event |
| `closeProfileSubject` | Records the closure. A hold covering `profile` keeps the record unread and marks open erasures' `profile` part `held`; otherwise erases with reason `identity-closed` and marks it `done`. Other held parts of open erasures become `held`; the directory part is settled |
| Erasure | Removes departures, the wrapped key and with it the record and codes, and every stored request bundle; records the identifier for ever; emits `profile.anonymised`. Done once: a repeat has no effect |
| `eraseProfile` | `conflict` (`legal-hold`) while a hold covers `profile`; `false` if already erased |
| `recordProfilePause` | Marks the directory part of open restriction requests `done`; nothing without a directory part |
| `recordProfileGroupRenamed` | Marks the group renamed in open requests, then settles directory parts: done for a correction once every named group is renamed, and for an erasure also only after closure |
| `disposeProfileGroup` | Treats the group as renamed in open requests; removes it from completed ones; deletes its departures except people a hold on `profile` covers; drops the pseudonym counter once none remain; `profile.group-disposed` with both counts |

### Requests and holds

`openProfileRequest` validates in this order: a person opens only `access` or `restriction`, without a reason (`not-for-person`); an operator gives one (`reason-required`); groups only for `correction` or `erasure` (`groups-not-allowed`), and only with a directory part; named parts are declared (`unknown-part`); a correction involving the directory part names groups (`groups-required`); an access request with coordinated parts needs the coordinator (`unavailable`, nothing recorded). A withheld subject is `forbidden`. Up to 50 group identifiers, duplicates removed. `dueAt` is one calendar month after opening. It emits `profile.request-opened`. A restriction immediately sets every audience to `nobody` (creating the record if needed), emits `profile.changed` and marks `profile` done; the person may share again later. An access request gathers what it can before returning.

An access bundle is gathered part by part: `profile` by Profile, coordinated parts by `exportPart`, each sealed with the person's key and marked `done`. A failure leaves that part `pending` for maintenance; other parts wait for an operator. `profile`'s bundle is `{ attributes, settings, departures, requests: RequestView[], legalHolds: { holdId, parts, reasonCode, placedAt, endsAt, endedAt }[] }`. `getProfileRequestArchive` answers `{ requestId, subjectId, openedAt, completedAt, parts }`, `parts` holding each `done` part's bundle or `null`, in part order; for anything else, including a withheld subject or an expired archive, `forbidden`.

| Operation | Exact behaviour |
|---|---|
| `listProfileRequests` | Newest first, at most 100 |
| `getProfileRequest` | `null` if unknown |
| `settleProfileRequestPart` | Only a `pending` or `held` part of an open request (`conflict`, `not-pending`); `exempt` needs a reason |
| `recordProfileRequestPart` | Marks that declared part `done` in the person's open erasures; `profile`, the directory part and unknown names are `invalid-part` |
| Completion | A request completes when no part is `pending` or `held`: `completedAt`, then `profile.request-completed` |
| `placeProfileLegalHold` | `endsAt` after now and within 2,562 calendar days (`invalid-end`); only holdable parts (`invalid-part`); the person need not have a record. Emits `profile.legal-hold-placed` |
| `releaseProfileLegalHold` | `conflict` (`not-active`) if unknown or ended. Parts no other hold covers are released: a closed person's held record is erased; released host parts of open erasures return to `pending`. Emits `profile.legal-hold-ended` |
| `listProfileLegalHolds` | Newest first, at most 100 |

A part's order is `profile`, then declaration order, then parts no longer declared, alphabetically. A request due date or hold end never changes when `timeZone` changes.

### Verification

`startProfileContactVerification`: `forbidden` if withheld; `nothing-to-verify` without a saved value; `{ status: 'verified', expiresAt: null }` if already verified. At most 5 sends for each person and attribute in an hour counted from the first, surviving value changes (`rate-limited`). A new six-digit code replaces the last, lasts 600 s and allows 5 attempts. The notifier receives `channel` `email` or `sms`, the value, `purpose: 'contact-verification'`, the attribute, code, the person's `locale` and `expiresInSeconds: 600`; if it rejects, nothing is stored or counted (`unavailable`).

`confirmProfileContactVerification`: no usable code is `conflict` (`code-expired`); a wrong one spends an attempt (`validation-failed`, `wrong-code`), the fifth destroying the code; a right one sets the verification claim, raises the version, destroys the code and emits `profile.contact-verified`.

### Maintenance, events and keys

`runProfileMaintenance` ends up to 100 expired holds (reason `expired`, as a release); deletes archives 7 calendar days after completion; escalates each open request once when due within 7 days (`due-soon`), and once when a named group is still not renamed halfway, in elapsed time, between opening and due (`group-rename-overdue`); retries up to 50 access requests; clears expired codes; then applies retention: delivered events after `outboxDays`, completed requests (unless the person is held) after `requestDays`, ended holds after `endedHoldDays`, emitting `profile.retention-applied` when anything was deleted. Calendar periods are in `timeZone` with Clock's `compatible` disambiguation; seconds are elapsed time.

`relayProfileOutbox` publishes oldest first, stops at the first rejection, marks what was accepted and returns the count; `limit` defaults to 100, from 1 to 1,000. `rewrapProfileKeys` moves up to `limit` (same bounds) keys not on the current version, all or nothing for the batch, and returns the count. `profileKeyVersionsInUse` is ordered by version.

## Disclosure rules

| Relationship | `visible` | `paused` | `suspended`, `closing`, `gone` |
|---|---|---|---|
| `self` | Everything | Everything | Everything while the record is readable |
| `same-group` | Audience `group` or `tenant` | Attribution only | Nothing |
| `same-tenant` | Audience `tenant` | Attribution only | Nothing |
| `former-member` | By departure policy: kept name, pseudonym, or "Former member" | Attribution only | Nothing |
| `none` | Nothing | Nothing | Nothing |

Defaults: `name` to `group`, everything else `nobody`, display name from `name`. An `administration` lookup also names a `suspended` fellow member, display name only, to a viewer the access decision allows. A person's anonymity choice overrides any departure policy and cannot be reversed for that departure. Without a departure policy the leaver is "Former member". Standing is read at every lookup and never cached. Hidden, unknown, malformed and erased people are answered alike, and batches keep input order. **[3]** Precedence: mandatory restriction and hold, standing and authority, purpose and field, base audience, narrower contextual choice; the most restrictive wins. An override applies only in its exact tenant, group and purpose.

`findGroupMemberNames` **[3]** matches the start of the permitted display name, or of a word in it, case-insensitively after Unicode normalisation; never a withheld value, contact detail, neutral label or past name. It examines at most 1,000 members the caller may already list, returns at most 100 matches within 5 s, and reveals no withheld count. `complete: false` with no matches does not mean no match. The cursor is bound to viewer, group, sort, filters and prefix, lasts 15 minutes and is re-authorised on use. Filters are passed to the member directory and narrow the members before matching and before the 1,000 limit; a filter the directory does not list is `validation-failed`, never ignored.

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

## Stored data

A rebuilt implementation opens an existing version 2 database without loss. That fixes the formats below. New version 3 storage is added by later migrations; released migrations are never changed, and existing tables are only altered compatibly.

**Schema** (default name `profile`; `timestamptz` times, `text` identifiers):

| Table | Columns (**key**) |
|---|---|
| `schema_migration` | **id**, applied_at |
| `subject_key` | **identity_id**, key_version, wrapped_key (base64), created_at, rewrapped_at? |
| `record` | **identity_id** → subject_key (cascade), ciphertext `bytea`, disclosure `jsonb` (`DisclosureSettings`), version `integer` default 1, created_at, updated_at |
| `departure` | **group_id, identity_id**, ended_at, name_ciphertext `bytea`?, pseudonym `integer`? (unique in the group), anonymised `boolean` |
| `pseudonym_counter` | **group_id**, last `integer` |
| `erased` | **identity_id**, reason_code, erased_at |
| `processed_event` | **event_id** (the `commandId`), processed_at |
| `outbox` | **sequence** `bigserial`, event `jsonb` (`ProfileEvent`), created_at, published_at? |
| `lookup_window` | **viewer_id, window_start**, count |
| `request` | **request_id**, identity_id, type, origin, reason_code?, status `open`/`completed`, correlation_id, opened_at, due_at, completed_at?, escalated_at?, rename_escalated_at?, rename_escalate_at, archive_deleted_at? |
| `request_part` | **request_id** → request (cascade), **part**, status, reason_code?, ciphertext `bytea`?, updated_at |
| `request_group` | **request_id** → request (cascade), **group_id**, renamed_at? |
| `legal_hold` | **hold_id**, identity_id, parts `text[]`, reason_code, placed_at, ends_at, ended_at?, end_reason? |
| `closed_identity` | **identity_id**, closed_at |
| `held_closure` | **identity_id** → subject_key (cascade), closed_at |
| `contact_verification` | **identity_id** → subject_key (cascade), **attribute**, code_digest `bytea`?, expires_at?, attempts, window_start, sends |

**Migrations** applied by version 2, recorded by id in `schema_migration`, under a transaction advisory lock on `hashtext('profile-migrations:<schema>')`: `0001_records_keys_departures_outbox`, `0002_lookup_rate_limit`, `0003_requests_holds_verification`, `0004_retention`, `0005_configuration_part`, `0006_host_declared_parts`, `0007_retention_cutoffs`, `0008_drop_day_retention`, `0009_rename_escalate_at`. An empty database reaches the same end state under the same ids.

**Database rules:** part names match the part pattern (at most 32 characters; a hold has 1 to 16); an operator's request has a reason; an exempt part has a reason; an anonymised departure has no name or pseudonym. Requests and holds are deleted only by the owner-defined `apply_retention_before(at, request_before, hold_before) returns jsonb` (`security definer`), which keeps requests under 365 days old or whose person is held, and ended holds under 30 days old. The runtime role gets `select, insert, update, delete` on working tables; `select, insert, update` only on `request`, `legal_hold` and `closed_identity`; `select, insert` only on `erased`; the outbox sequence; and execute on that function. It owns nothing.

**Encryption.** Each person has a random 256-bit data key. A sealed value is `nonce (12 bytes) | tag (16 bytes) | ciphertext`, AES-256-GCM with a fresh nonce, over UTF-8 text, with this additional authenticated data:

| Value | Plaintext | Authenticated data |
|---|---|---|
| `record.ciphertext` | JSON `ProfileAttributes`, verification claims included | `profile:record:v1:<identityId>` |
| `departure.name_ciphertext` | the name | `profile:departure-name:v1:<identityId>:<groupId>` |
| `request_part.ciphertext` | JSON bundle or `null` | `profile:request-part:v1:<identityId>:<requestId>:<part>` |

A verification digest is HMAC-SHA-256 under the data key of `profile:contact-verification:v1:<identityId>:<attribute>:<JSON string of the value>:<code>`, compared in constant time.

**Local key wrapper.** `createLocalProfileKeyWrapper` seals the base64 text of the data key under the 32-byte master key with authenticated data `profile:data-key:v1:<identityId>`, and stores the base64 of the sealed bytes; versions match `^[A-Za-z0-9._:-]{1,200}$`. A host's own wrapper chooses its format and keeps it.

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
| `validation-failed` | 400 | Problem codes: `empty`, `too-long`, `forbidden-character`, `mixed-script`, `invalid-locale`, `invalid-time-zone`, `invalid-email`, `invalid-phone-number`, `no-changes`, `invalid-attribute`, `invalid-code`, `wrong-code`, `nothing-to-verify`, `group-required`, `groups-required`, `groups-not-allowed`, `unknown-part`, `invalid-part`, `invalid-end`, `not-for-person`, `reason-required` | With corrected input |
| `conflict` | 409 | `version-changed`, `legal-hold`, `code-expired`, `not-pending` (settling a part), `not-active` (releasing a hold) | Reload first |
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

**Components** (auto-registered with the `Profile` prefix). None has a slot except `ProfileAlert`.

| Component | Props | Emits | Behaviour |
|---|---|---|---|
| `ProfileOwnProfile` | — | — | Loads the person's record; holds `Details`, `Disclosure` and `DataExport`; reloads on `reload` |
| `ProfileDetails` | `me: ProfileOwnView` | `updated(view)`, `reload` | One field for each attribute (time zone as a list from Clock, keeping a stored link name selectable). Checks fields with `attributeSchemas`, focuses the first invalid one, sends only changed fields with `me.version`; on `conflict` emits `reload`. Offers verification for an unchanged saved contact |
| `ProfileDisclosure` | `me: ProfileOwnView` | `updated(view)`, `reload` | Audience for each attribute, display-name source, departure choice; links to departures |
| `ProfileContactVerification` | `me`, `attribute: 'email' \| 'phone_number'` | `updated(view)` | "Verified", or send/resend and a 6-digit code field |
| `ProfileDataExport` | — | — | Downloads `GET /me/export` as a file named by `profile.export.fileName`; links to requests |
| `ProfileDepartures` | — | — | Groups left; anonymity behind an explicit confirmation |
| `ProfileRequests` | — | — | Open access or restriction, each request's parts and dates, archive download, account-closure link |
| `ProfilePerson` | `subjectId: string`, `groupId: string \| null = null` | — | Disclosed name and details; hidden, unknown, forbidden and malformed all read "This profile is not available to you." |
| `ProfilePersonName` | `identityId: string`, `groupId: string \| null = null`, `purpose: LookupPurpose = 'listing'`, `link: boolean = false` | — | "Member" until a name is disclosed; links only a disclosed name while the person page is on; `data-identity-id` carries the identifier |
| `ProfileGroupName` | `groupId: string` | — | "A group you left"; the host overrides it with a component of the same name |
| `ProfileSignInLink` | `again: boolean = false` | — | The sign-in route with `?redirect=` the current path |
| `ProfileSignedOut` | — | — | Sign-in prompt |
| `ProfileUnavailable` | `code: string` | — | Signed-out prompt, or the message for `forbidden`, `unavailable`, `insufficient-assurance` or `rate-limited` |
| `ProfileAlert` | `tone: 'error' \| 'success' \| 'info' \| 'warning' = 'info'`, `title?: string`, `focusOnMount: boolean = true` | — | `role="alert"` and focus for errors, `status` otherwise; default slot |

Every default page sends `X-Frame-Options: DENY`, `Content-Security-Policy: frame-ancestors 'none'`, `Referrer-Policy: no-referrer` and `Cache-Control: no-store` unless the host sets them, and has one `main` landmark and one `h1`. Titles are static; a person's name never enters one. A page path must start with a single `/`, or composition of the module throws.

**Composables.**

```ts
useProfile()        // methods as listed under HTTP API, each answering that endpoint's body; uses useRequestFetch()
useProfileText(): { locale: string, t(key: string, params?: Record<string, string | number>): string, nameOf(name: DisplayName): string }
useProfileAction(): { pending: Ref<boolean>, disabled: ComputedRef<boolean> /* also until mounted */, error: Ref<string | null>,
  code: Ref<ProfileErrorCode | null>, run<T>(action: () => Promise<T>): Promise<T | null>, messageFor(body: ProfileErrorBody | null): string, t }
profileErrorOf(error: unknown): ProfileErrorBody | null
useProfileRoutes(): { profile(): string | null, person(subjectId: string, groupId?: string | null): string | null,
  departures(): string | null, requests(): string | null, signIn(): string, closeAccount(): string | null }
useProfileNames(): { displayName(identityId: string, groupId: string | null, purpose: LookupPurpose): Promise<DisplayName> }
useProfileDates(): Promise<{ timeZone: ComputedRef<string | undefined>, dateOf(instant: string): string, deadlineOf(instant: string, zone: string): string }>
forgetProfileNames(): void   // call when the viewer changes without a page load
PROFILE_NAME_CACHE_MS        // 60000
```

Name lookups asked in one tick for one group and purpose are one request (split at 200); on the server, or on failure, the answer is `hidden`, and only answers received are cached.

**Presentation exports** (`@nuxt-layers/profile/presentation`): `PROFILE_MESSAGES_EN_GB`, `ProfileMessageKey`, `ProfileMessages`, `formatMessage`, `resolveMessage(key, locale, overrides, params?)` (host override for the locale, then en-GB, then the key), `profileClasses` and `DELIBERATE_PAIRINGS`: `pen-muted-default` on `fill-base-default`, `edge-error-default` on `fill-input-default`, `edge-base-active` on `fill-base-default`. A host's theme keeps those three legible; every other Fill, Pen and Edge combination shares one role and state.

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

### Changes from the version 2 code

The only places where this contract deliberately differs from the code it replaces.

| Topic | Version 2 code | This contract | Host action |
|---|---|---|---|
| Unchanged values | A save that changes nothing raises the version, emits an event and marks a resubmitted contact unverified | Writes and emits nothing | None |
| First version | A record starts at 1, so a first save returns 2 | Starts at 0, as the design requires; existing records keep their numbers | Send back the version read; assume no particular number |
| Departure of a held person | Reads the held record to keep the name | Keeps no name: a held record is not read | None |
| Confirming a code | Any signed-in session | Needs a recent sign-in, as the design requires | Offer sign-in again on `insufficient-assurance` (the default pages do) |
| Sends of codes | Changing the value resets the hourly count | The count survives | None |
| Repeating departure anonymity | Emits again; accepted for an erased person | Emits nothing; `forbidden` if withheld | None |
| `Cache-Control: no-store` | On some answers | On every answer | None |
| Database **[3]** | PostgreSQL 16 | PostgreSQL 18 | Upgrade before adopting version 3 |
| Code resend **[3]** | 5 an hour | Also 60 s apart | None |
| Names and locale **[3]** | Refuses some script mixtures; locale at most 35 | Accepts them; at most 64 | Widen any copied limit |
| Unstyled pages **[3]** | Supported | Deprecated, not accepted | Compose a theme or go headless |
| Multi-part requests **[3]** | Profile coordinates the host's parts | Kept; an external coordinator preferred | Enable `rightsCoordination` when one exists |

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

## Appendix A: the contract module

These are the definitions `@nuxt-layers/profile/contracts` exports. They are normative: an implementation exports the same names with the same behaviour, importing only `zod`. Names not exported by the module (helpers inside a block) are shown because the exported behaviour depends on them.

They are written as version 2 publishes them. **[3]** changes exactly these: `safe-names` accepts legitimate mixed-script names and orthographic joiners, so `mixed-script` is no longer produced; `locale` allows 64 characters; `email` is limited to 254 octets; `PROFILE_ERROR_CODES` for the version 3 surface adds `procedure-required`, `archive-unavailable`, `outcome-unknown` and `internal`; event types, permissions and composition keys gain those listed above; `PROFILE_VERIFICATION_POLICY` gains a 60 second interval between sends.

### Identifiers

```ts
export const UUID_V7_PATTERN = /^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/

export const UUID_PATTERN = /^[0-9a-f]{8}-[0-9a-f]{4}-[1-8][0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/

export const identifierSchema = z.string().regex(UUID_V7_PATTERN, 'Expected a lower-case UUIDv7')

export const correlationIdSchema = z.string().regex(UUID_PATTERN, 'Expected a lower-case UUID')

export const instantSchema = z.iso.datetime()

export const REASON_CODE_PATTERN = /^[a-z][a-z0-9]*(?:-[a-z0-9]+)*$/
export const reasonCodeSchema = z.string().max(64).regex(REASON_CODE_PATTERN, 'Expected a reason code such as legal-hold')
```

### Safe names

```ts
export const SAFE_NAME_MAX_LENGTH = 200

export const SAFE_NAME_PROBLEMS = [
  'empty',
  'too-long',
  'forbidden-character',
  'mixed-script',
] as const

export type SafeNameProblem = typeof SAFE_NAME_PROBLEMS[number]

export type SafeNameResult =
  | { ok: true, value: string }
  | { ok: false, problem: SafeNameProblem }

const FORBIDDEN = /[\p{Cc}\p{Cf}\p{Co}\p{Cn}\p{Cs}\p{Zl}\p{Zp}]/u
const SPACES = /\p{Zs}+/gu
const NEUTRAL = /[\p{Script=Common}\p{Script=Inherited}]/u

const SCRIPTS: ReadonlyArray<readonly [string, RegExp]> = [
  ['Latin', /\p{Script=Latin}/u],
  ['Greek', /\p{Script=Greek}/u],
  ['Cyrillic', /\p{Script=Cyrillic}/u],
  ['Armenian', /\p{Script=Armenian}/u],
  ['Hebrew', /\p{Script=Hebrew}/u],
  ['Arabic', /\p{Script=Arabic}/u],
  ['Devanagari', /\p{Script=Devanagari}/u],
  ['Bengali', /\p{Script=Bengali}/u],
  ['Gurmukhi', /\p{Script=Gurmukhi}/u],
  ['Gujarati', /\p{Script=Gujarati}/u],
  ['Tamil', /\p{Script=Tamil}/u],
  ['Telugu', /\p{Script=Telugu}/u],
  ['Kannada', /\p{Script=Kannada}/u],
  ['Malayalam', /\p{Script=Malayalam}/u],
  ['Sinhala', /\p{Script=Sinhala}/u],
  ['Thai', /\p{Script=Thai}/u],
  ['Lao', /\p{Script=Lao}/u],
  ['Khmer', /\p{Script=Khmer}/u],
  ['Myanmar', /\p{Script=Myanmar}/u],
  ['Georgian', /\p{Script=Georgian}/u],
  ['Ethiopic', /\p{Script=Ethiopic}/u],
  ['Han', /\p{Script=Han}/u],
  ['Hiragana', /\p{Script=Hiragana}/u],
  ['Katakana', /\p{Script=Katakana}/u],
  ['Bopomofo', /\p{Script=Bopomofo}/u],
  ['Hangul', /\p{Script=Hangul}/u],
]

const ALLOWED_COMBINATIONS: ReadonlyArray<ReadonlySet<string>> = [
  new Set(['Latin', 'Han', 'Hiragana', 'Katakana']),
  new Set(['Latin', 'Han', 'Bopomofo']),
  new Set(['Latin', 'Han', 'Hangul']),
]

function scriptOf(character: string): string | null {
  if (NEUTRAL.test(character)) return null
  for (const [name, pattern] of SCRIPTS) if (pattern.test(character)) return name
  return 'Other'
}

export function scriptsOf(value: string): ReadonlySet<string> {
  const scripts = new Set<string>()
  for (const character of value) {
    const script = scriptOf(character)
    if (script) scripts.add(script)
  }
  return scripts
}

function isRestrictive(scripts: ReadonlySet<string>): boolean {
  if (scripts.size <= 1) return true
  return ALLOWED_COMBINATIONS.some(allowed => [...scripts].every(script => allowed.has(script)))
}

export function checkSafeName(input: string, maxLength: number = SAFE_NAME_MAX_LENGTH): SafeNameResult {
  if (typeof input !== 'string') return { ok: false, problem: 'empty' }
  const normalised = input.normalize('NFC')

  if (FORBIDDEN.test(normalised)) return { ok: false, problem: 'forbidden-character' }
  const value = normalised.replace(SPACES, ' ').trim()
  if (value.length === 0) return { ok: false, problem: 'empty' }
  if ([...value].length > maxLength) return { ok: false, problem: 'too-long' }
  if (!isRestrictive(scriptsOf(value))) return { ok: false, problem: 'mixed-script' }
  return { ok: true, value }
}

export function safeNameSchema(maxLength: number = SAFE_NAME_MAX_LENGTH) {
  return z.string().transform((input, context) => {
    const result = checkSafeName(input, maxLength)
    if (!result.ok) {
      context.addIssue({ code: 'custom', message: result.problem })
      return z.NEVER
    }
    return result.value
  })
}
```

### Attributes

```ts
export const PROFILE_ATTRIBUTES = [
  'name',
  'given_name',
  'family_name',
  'preferred_username',
  'locale',
  'zoneinfo',
  'email',
  'phone_number',
] as const

export type ProfileAttribute = typeof PROFILE_ATTRIBUTES[number]

export const LOCALE_PATTERN = /^[A-Za-z]{2,3}(?:-[A-Za-z0-9]{2,8})*$/

export const PHONE_NUMBER_PATTERN = /^\+[1-9][0-9]{6,14}$/

export const attributeSchemas = {
  name: safeNameSchema(),
  given_name: safeNameSchema(),
  family_name: safeNameSchema(),
  preferred_username: safeNameSchema(64),
  locale: z.string().max(35).regex(LOCALE_PATTERN, 'invalid-locale'),
  
  zoneinfo: z.string().min(1, 'invalid-time-zone').max(64, 'invalid-time-zone').regex(/^\S+$/, 'invalid-time-zone'),
  email: z.string().trim().max(254).pipe(z.email('invalid-email')),
  phone_number: z.string().trim().regex(PHONE_NUMBER_PATTERN, 'invalid-phone-number'),
} as const satisfies Record<ProfileAttribute, z.ZodType<string>>

export const profileChangesSchema = z.strictObject(
  Object.fromEntries(PROFILE_ATTRIBUTES.map(key => [key, attributeSchemas[key].nullable().optional()])) as {
    [K in ProfileAttribute]: z.ZodOptional<z.ZodNullable<(typeof attributeSchemas)[K]>>
  },
).refine(changes => Object.keys(changes).length > 0, 'no-changes')

export type ProfileChanges = z.input<typeof profileChangesSchema>

export const profileAttributesSchema = z.strictObject({
  ...Object.fromEntries(PROFILE_ATTRIBUTES.map(key => [key, z.string().optional()])) as { [K in ProfileAttribute]: z.ZodOptional<z.ZodString> },
  email_verified: z.boolean().optional(),
  phone_number_verified: z.boolean().optional(),
})

export type ProfileAttributes = z.infer<typeof profileAttributesSchema>

export const VERIFICATION_CLAIMS: Readonly<Partial<Record<ProfileAttribute, 'email_verified' | 'phone_number_verified'>>> = Object.freeze({
  email: 'email_verified',
  phone_number: 'phone_number_verified',
})
```

### Disclosure

```ts
export const DISCLOSURE_AUDIENCES = ['nobody', 'group', 'tenant'] as const
export type DisclosureAudience = typeof DISCLOSURE_AUDIENCES[number]

export const DISPLAY_NAME_SOURCES = ['name', 'preferred_username', 'given_name'] as const
export type DisplayNameSource = typeof DISPLAY_NAME_SOURCES[number]

export const disclosureSettingsSchema = z.strictObject({
  audiences: z.strictObject(
    Object.fromEntries(PROFILE_ATTRIBUTES.map(key => [key, z.enum(DISCLOSURE_AUDIENCES)])) as { [K in ProfileAttribute]: z.ZodEnum<{ [A in DisclosureAudience]: A }> },
  ),
  displayName: z.enum(DISPLAY_NAME_SOURCES),
  
  anonymiseOnDeparture: z.boolean(),
})

export type DisclosureSettings = z.infer<typeof disclosureSettingsSchema>

export const DEFAULT_DISCLOSURE_SETTINGS: DisclosureSettings = Object.freeze({
  audiences: Object.freeze({
    name: 'group',
    given_name: 'nobody',
    family_name: 'nobody',
    preferred_username: 'nobody',
    locale: 'nobody',
    zoneinfo: 'nobody',
    email: 'nobody',
    phone_number: 'nobody',
  }),
  displayName: 'name',
  anonymiseOnDeparture: false,
}) as DisclosureSettings

export const RELATIONSHIPS = ['self', 'same-group', 'former-member', 'same-tenant', 'none'] as const
export type Relationship = typeof RELATIONSHIPS[number]

export const SUBJECT_STANDINGS = ['visible', 'paused', 'suspended', 'closing', 'gone'] as const
export type SubjectStanding = typeof SUBJECT_STANDINGS[number]

export const DEPARTURE_ATTRIBUTIONS = ['keep-name', 'pseudonymise', 'anonymise'] as const
export type DepartureAttribution = typeof DEPARTURE_ATTRIBUTIONS[number]

export const MEMBERSHIP_STATES = ['active', 'paused', 'suspended', 'ended'] as const
export type MembershipState = typeof MEMBERSHIP_STATES[number]

export function standingInGroup(standing: SubjectStanding, membership: MembershipState | null | undefined): SubjectStanding {
  if (standing !== 'visible' && standing !== 'paused') return standing
  if (membership === 'suspended') return 'suspended'
  if (membership === 'paused') return 'paused'
  return standing
}

export const DISCLOSURE_MAX_SUBJECTS = 200

export const disclosureContextSchema = z.object({
  viewerId: identifierSchema,
  groupId: identifierSchema.nullable(),
  departurePolicy: z.object({ attribution: z.enum(DEPARTURE_ATTRIBUTIONS) }).nullable(),
  subjects: z.array(z.object({
    subjectId: identifierSchema,
    relationship: z.enum(RELATIONSHIPS),
    standing: z.enum(SUBJECT_STANDINGS),
    
    membershipInGroup: z.object({ state: z.enum(MEMBERSHIP_STATES) }).nullable().optional(),
  })).max(DISCLOSURE_MAX_SUBJECTS),
  readAt: instantSchema,
})

export type DisclosureContext = z.infer<typeof disclosureContextSchema>

export const LOOKUP_PURPOSES = ['attribution', 'listing', 'administration'] as const
export type LookupPurpose = typeof LOOKUP_PURPOSES[number]

export type DisplayName =
  | { kind: 'name', value: string }
  | { kind: 'pseudonym', number: number }
  | { kind: 'former-member' }
  | { kind: 'hidden' }

export interface DepartureFacts {
  
  name: string | null
  
  pseudonym: number | null
  
  anonymised: boolean
}

export interface DisclosureInput {
  relationship: Relationship
  standing: SubjectStanding
  purpose: LookupPurpose
  
  attributes: ProfileAttributes | null
  settings: DisclosureSettings
  
  departureAttribution: DepartureAttribution | null
  departure: DepartureFacts | null
  
  administrator?: boolean
}

const AUDIENCE_RANK: Readonly<Record<DisclosureAudience, number>> = { nobody: 0, group: 1, tenant: 2 }

function reach(relationship: Relationship): number {
  switch (relationship) {
    case 'same-group': return AUDIENCE_RANK.group
    case 'same-tenant': return AUDIENCE_RANK.tenant
    default: return Number.POSITIVE_INFINITY
  }
}

function shown(standing: SubjectStanding, purpose: LookupPurpose): boolean {
  if (standing === 'visible') return true
  return standing === 'paused' && purpose === 'attribution'
}

function namedToAdministrator(input: DisclosureInput): boolean {
  return input.purpose === 'administration' && input.administrator === true && input.standing === 'suspended' && input.relationship === 'same-group'
}

export function discloseAttributes(input: Omit<DisclosureInput, 'departureAttribution' | 'departure'>): ProfileAttributes {
  const { attributes, settings, relationship } = input
  if (!attributes) return {}
  if (relationship === 'self') return { ...attributes }
  if (relationship !== 'same-group' && relationship !== 'same-tenant') return {}
  if (!shown(input.standing, input.purpose)) return {}
  const disclosed: Record<string, unknown> = {}
  for (const key of PROFILE_ATTRIBUTES) {
    const value = attributes[key]
    if (value === undefined) continue
    if (AUDIENCE_RANK[settings.audiences[key]] < reach(relationship)) continue
    disclosed[key] = value
    const claim = VERIFICATION_CLAIMS[key]
    if (claim) disclosed[claim] = attributes[claim] === true
  }
  return disclosed as ProfileAttributes
}

export function chosenDisplayName(attributes: ProfileAttributes | null, settings: DisclosureSettings): string | null {
  return attributes?.[settings.displayName] ?? null
}

export function discloseDisplayName(input: DisclosureInput): DisplayName {
  const { relationship, settings } = input
  if (relationship === 'self') {
    const own = chosenDisplayName(input.attributes, settings)
    return own === null ? { kind: 'hidden' } : { kind: 'name', value: own }
  }
  if (namedToAdministrator(input)) {
    const visible = discloseAttributes({ ...input, standing: 'visible', purpose: 'listing' })
    const name = visible[settings.displayName]
    return name === undefined ? { kind: 'hidden' } : { kind: 'name', value: name }
  }
  if (!shown(input.standing, input.purpose)) return { kind: 'hidden' }
  if (relationship === 'former-member') {
    const departure = input.departure
    if (!departure || departure.anonymised) return { kind: 'former-member' }
    switch (input.departureAttribution) {
      case 'keep-name': return departure.name === null ? { kind: 'former-member' } : { kind: 'name', value: departure.name }
      case 'pseudonymise': return departure.pseudonym === null ? { kind: 'former-member' } : { kind: 'pseudonym', number: departure.pseudonym }
      default: return { kind: 'former-member' }
    }
  }
  const visible = discloseAttributes(input)
  const name = visible[settings.displayName]
  return name === undefined ? { kind: 'hidden' } : { kind: 'name', value: name }
}
```

### HTTP shapes

```ts
export const PROFILE_API_PREFIX = '/api/profile'

export const PROFILE_CORRELATION_HEADER = 'x-correlation-id'

export const PROFILE_ASSURANCE_LEVELS = ['aal1', 'aal2'] as const
export type ProfileAssuranceLevel = typeof PROFILE_ASSURANCE_LEVELS[number]

export const profileSubjectSchema = z.strictObject({
  principalId: identifierSchema,
  authenticatedAt: z.iso.datetime(),
  assurance: z.strictObject({
    level: z.enum(PROFILE_ASSURANCE_LEVELS),
    phishingResistant: z.boolean(),
  }),
})

export type ProfileSubject = z.infer<typeof profileSubjectSchema>

export const PROFILE_STEP_UP_SECONDS = 900

export const STEP_UP_ATTRIBUTES: readonly ProfileAttribute[] = Object.freeze(['email', 'phone_number'])

export const PROFILE_LOOKUP_RATE_LIMIT = Object.freeze({ requests: 60, windowSeconds: 60 })

export interface ProfileOwnView {
  attributes: ProfileAttributes
  settings: DisclosureSettings
  
  version: number
}

export interface ProfilePersonView {
  subjectId: string
  displayName: DisplayName
  attributes: ProfileAttributes
}

const expectedVersion = z.number().int().min(0)

export const updateProfileRequestSchema = z.strictObject({ expectedVersion, changes: profileChangesSchema })

export const disclosureRequestSchema = z.strictObject({ expectedVersion, settings: disclosureSettingsSchema })

export const displayNamesRequestSchema = z.strictObject({
  subjectIds: z.array(identifierSchema).min(1).max(DISCLOSURE_MAX_SUBJECTS),
  groupId: identifierSchema.nullable().optional(),
  purpose: z.enum(LOOKUP_PURPOSES),
}).refine(body => body.purpose !== 'administration' || typeof body.groupId === 'string', 'group-required')

export interface ProfileDepartureView {
  groupId: string
  endedAt: string
  
  anonymised: boolean
}
```

### Commands

```ts
const command = {
  
  commandId: identifierSchema,
  
  correlationId: correlationIdSchema,
}

export const provisionCommandSchema = z.strictObject({ ...command, subjectId: identifierSchema })

export const departureCommandSchema = z.strictObject({ ...command, subjectId: identifierSchema, groupId: identifierSchema, endedAt: instantSchema })

export const closureCommandSchema = z.strictObject({ ...command, subjectId: identifierSchema })

export const pauseCommandSchema = z.strictObject({ ...command, subjectId: identifierSchema })

export const groupRenamedCommandSchema = z.strictObject({ ...command, groupId: identifierSchema })

export const groupDisposalCommandSchema = z.strictObject({ ...command, groupId: identifierSchema })

export type ProvisionCommand = z.input<typeof provisionCommandSchema>
export type DepartureCommand = z.input<typeof departureCommandSchema>
export type ClosureCommand = z.input<typeof closureCommandSchema>
export type PauseCommand = z.input<typeof pauseCommandSchema>
export type GroupRenamedCommand = z.input<typeof groupRenamedCommandSchema>
export type GroupDisposalCommand = z.input<typeof groupDisposalCommandSchema>

export type ProfileCommandResult = 'applied' | 'duplicate'
```

### Contact verification

```ts
export const VERIFIABLE_ATTRIBUTES = ['email', 'phone_number'] as const
export type VerifiableAttribute = typeof VERIFIABLE_ATTRIBUTES[number]

export const VERIFICATION_CHANNELS: Readonly<Record<VerifiableAttribute, 'email' | 'sms'>> = Object.freeze({
  email: 'email',
  phone_number: 'sms',
})

export const PROFILE_VERIFICATION_POLICY = Object.freeze({
  
  codeDigits: 6,
  
  codeSeconds: 600,
  
  attempts: 5,
  
  sends: 5,
  sendWindowSeconds: 3600,
})

export const verificationCodeSchema = z.string().regex(/^[0-9]{6}$/, 'invalid-code')

export const confirmVerificationRequestSchema = z.strictObject({ code: verificationCodeSchema })
```

### Requests, holds and retention

```ts
export const REQUEST_TYPES = ['access', 'correction', 'erasure', 'restriction'] as const
export type RequestType = typeof REQUEST_TYPES[number]

export const PERSON_REQUEST_TYPES = ['access', 'restriction'] as const satisfies readonly RequestType[]

export const REQUEST_ORIGINS = ['person', 'operator'] as const
export type RequestOrigin = typeof REQUEST_ORIGINS[number]

export const PROFILE_REQUEST_PART = 'profile'

export const REQUEST_PART_PATTERN = /^[a-z][a-z0-9]*(?:-[a-z0-9]+)*$/
export const requestPartSchema = z.string().max(32).regex(REQUEST_PART_PATTERN, 'Expected a part name such as accounts')
export type RequestPart = string

export const MAX_REQUEST_PARTS = 16

export const PART_STATUSES = ['pending', 'done', 'exempt', 'held'] as const
export type PartStatus = typeof PART_STATUSES[number]

export const REQUEST_STATUSES = ['open', 'completed'] as const
export type RequestStatus = typeof REQUEST_STATUSES[number]

export const requestPartDeclarationSchema = z.strictObject({
  name: requestPartSchema.refine(name => name !== PROFILE_REQUEST_PART, 'reserved-part'),
  coordinated: z.boolean().optional(),
  holdable: z.boolean().optional(),
  directory: z.boolean().optional(),
})

const partList = z.array(requestPartSchema).max(MAX_REQUEST_PARTS)

export const requestPartsDeclarationSchema = z.strictObject({
  parts: z.array(requestPartDeclarationSchema).max(MAX_REQUEST_PARTS - 1),
  defaults: z.strictObject({ access: partList.optional(), correction: partList.optional(), erasure: partList.optional(), restriction: partList.optional() }).optional(),
})

export type ProfileRequestPartsDeclaration = z.input<typeof requestPartsDeclarationSchema>

export interface ProfileRequestParts {
  
  all: readonly RequestPart[]
  coordinated: readonly RequestPart[]
  holdable: readonly RequestPart[]
  directory: RequestPart | null
  defaults: Readonly<Record<RequestType, readonly RequestPart[]>>
}

export function resolveProfileRequestParts(input: ProfileRequestPartsDeclaration = { parts: [] }): ProfileRequestParts {
  const result = requestPartsDeclarationSchema.safeParse(input)
  if (!result.success) throw new TypeError(`composeProfile: \`requestParts\` is invalid: ${[...new Set(result.error.issues.map(issue => issue.message))].join(', ')}.`)
  const declared = result.data.parts
  const names = declared.map(part => part.name)
  if (new Set(names).size !== names.length) throw new TypeError('composeProfile: `requestParts` names a part twice.')
  const directories = declared.filter(part => part.directory === true)
  if (directories.length > 1) throw new TypeError('composeProfile: `requestParts` may declare one directory part at most.')
  const all = Object.freeze([PROFILE_REQUEST_PART, ...names])
  const coordinated = Object.freeze(declared.filter(part => part.coordinated === true).map(part => part.name))
  const order = (parts: Iterable<string>) => Object.freeze(all.filter(part => new Set(parts).has(part)))
  const defaults = {} as Record<RequestType, readonly RequestPart[]>
  for (const type of REQUEST_TYPES) {
    const listed = result.data.defaults?.[type]
    const unknown = (listed ?? []).filter(part => !all.includes(part))
    if (unknown.length) throw new TypeError(`composeProfile: \`requestParts.defaults.${type}\` names undeclared parts: ${unknown.join(', ')}.`)
    defaults[type] = order([PROFILE_REQUEST_PART, ...(listed ?? (type === 'access' ? coordinated : []))])
  }
  return Object.freeze({
    all,
    coordinated,
    holdable: Object.freeze([PROFILE_REQUEST_PART, ...declared.filter(part => part.holdable === true).map(part => part.name)]),
    directory: directories[0]?.name ?? null,
    defaults: Object.freeze(defaults),
  })
}

export function orderRequestParts<T>(declaration: ProfileRequestParts, items: readonly T[], partOf: (item: T) => string): T[] {
  const rank = (part: string) => {
    const index = declaration.all.indexOf(part)
    return index === -1 ? declaration.all.length : index
  }
  return [...items].sort((a, b) => rank(partOf(a)) - rank(partOf(b)) || partOf(a).localeCompare(partOf(b)))
}

export const PROFILE_REQUEST_POLICY = Object.freeze({
  
  dueMonths: 1,
  
  archiveDays: 7,
  
  escalateDaysBeforeDue: 7,
  
  holdMaxDays: 7 * 366,
})

const groupIds = z.array(identifierSchema).max(50)

export const openRequestSchema = z.strictObject({
  subjectId: identifierSchema,
  type: z.enum(REQUEST_TYPES),
  origin: z.enum(REQUEST_ORIGINS),
  
  reasonCode: reasonCodeSchema.nullable().optional(),
  
  parts: z.array(requestPartSchema).min(1).max(MAX_REQUEST_PARTS).optional(),
  groupIds: groupIds.optional(),
  correlationId: correlationIdSchema,
})

export type OpenRequestInput = z.input<typeof openRequestSchema>

export const requestPartViewSchema = z.strictObject({
  part: requestPartSchema,
  status: z.enum(PART_STATUSES),
  reasonCode: reasonCodeSchema.nullable(),
  updatedAt: instantSchema,
})

export const requestViewSchema = z.strictObject({
  requestId: identifierSchema,
  subjectId: identifierSchema,
  type: z.enum(REQUEST_TYPES),
  origin: z.enum(REQUEST_ORIGINS),
  reasonCode: reasonCodeSchema.nullable(),
  status: z.enum(REQUEST_STATUSES),
  openedAt: instantSchema,
  dueAt: instantSchema,
  completedAt: instantSchema.nullable(),
  escalatedAt: instantSchema.nullable(),
  groupIds,
  parts: z.array(requestPartViewSchema),
  
  archiveUntil: instantSchema.nullable(),
  
  timeZone: z.string().min(1).max(64),
})

export type RequestView = z.infer<typeof requestViewSchema>
export type RequestPartView = z.infer<typeof requestPartViewSchema>

export const settlePartSchema = z.strictObject({
  requestId: identifierSchema,
  part: requestPartSchema,
  outcome: z.enum(['done', 'exempt']),
  
  reasonCode: reasonCodeSchema.nullable().optional(),
  correlationId: correlationIdSchema,
})

export const placeHoldSchema = z.strictObject({
  identityId: identifierSchema,
  
  parts: z.array(requestPartSchema).min(1).max(MAX_REQUEST_PARTS),
  reasonCode: reasonCodeSchema,
  endsAt: instantSchema,
  correlationId: correlationIdSchema,
})

export const legalHoldViewSchema = z.strictObject({
  holdId: identifierSchema,
  identityId: identifierSchema,
  parts: z.array(requestPartSchema),
  reasonCode: reasonCodeSchema,
  placedAt: instantSchema,
  endsAt: instantSchema,
  endedAt: instantSchema.nullable(),
})

export type LegalHoldView = z.infer<typeof legalHoldViewSchema>

export const personRequestSchema = z.strictObject({ type: z.enum(PERSON_REQUEST_TYPES) })

export const PROFILE_RETENTION_BOUNDS = Object.freeze({
  outboxDays: { default: 30, min: 7, max: 365 },
  requestDays: { default: 730, min: 365, max: 2555 },
  endedHoldDays: { default: 365, min: 30, max: 2555 },
} as const)

export type ProfileRetentionSetting = keyof typeof PROFILE_RETENTION_BOUNDS
export type ProfileRetention = Readonly<Record<ProfileRetentionSetting, number>>

export const profileRetentionInputSchema = z.strictObject({
  outboxDays: z.number().int().min(PROFILE_RETENTION_BOUNDS.outboxDays.min).max(PROFILE_RETENTION_BOUNDS.outboxDays.max).optional(),
  requestDays: z.number().int().min(PROFILE_RETENTION_BOUNDS.requestDays.min).max(PROFILE_RETENTION_BOUNDS.requestDays.max).optional(),
  endedHoldDays: z.number().int().min(PROFILE_RETENTION_BOUNDS.endedHoldDays.min).max(PROFILE_RETENTION_BOUNDS.endedHoldDays.max).optional(),
  riskTreatment: z.string().regex(/^[A-Za-z0-9][A-Za-z0-9._:/#-]{0,63}$/).nullable().optional(),
})

export type ProfileRetentionInput = z.input<typeof profileRetentionInputSchema>

export function resolveProfileRetention(input: ProfileRetentionInput = {}): ProfileRetention {
  const { riskTreatment, ...values } = profileRetentionInputSchema.parse(input)
  const resolved = Object.fromEntries((Object.keys(PROFILE_RETENTION_BOUNDS) as ProfileRetentionSetting[])
    .map(key => [key, values[key] ?? PROFILE_RETENTION_BOUNDS[key].default])) as Record<ProfileRetentionSetting, number>
  for (const key of Object.keys(resolved) as ProfileRetentionSetting[]) {
    if (resolved[key] < PROFILE_RETENTION_BOUNDS[key].default && !riskTreatment) {
      throw new TypeError(`Profile retention: ${key} below its default needs a riskTreatment reference.`)
    }
  }
  return Object.freeze(resolved)
}
```

### Events

```ts
const id = identifierSchema

const payloads = {
  
  'profile.created': z.strictObject({ identityId: id }),
  
  'profile.changed': z.strictObject({ identityId: id, attributes: z.array(z.enum(PROFILE_ATTRIBUTES)).max(PROFILE_ATTRIBUTES.length), disclosure: z.boolean() }),
  
  'profile.departure-anonymised': z.strictObject({ identityId: id, groupId: id }),
  
  'profile.anonymised': z.strictObject({ identityId: id, reasonCode: reasonCodeSchema }),
  
  'profile.contact-verified': z.strictObject({ identityId: id, attribute: z.enum(VERIFIABLE_ATTRIBUTES) }),
  
  'profile.request-opened': z.strictObject({
    requestId: id,
    identityId: id,
    type: z.enum(REQUEST_TYPES),
    origin: z.enum(REQUEST_ORIGINS),
    parts: z.array(requestPartSchema).max(MAX_REQUEST_PARTS),
    dueAt: instantSchema,
  }),
  
  'profile.request-completed': z.strictObject({
    requestId: id,
    identityId: id,
    parts: z.array(z.strictObject({ part: requestPartSchema, status: z.enum(PART_STATUSES), reasonCode: reasonCodeSchema.nullable() })).max(MAX_REQUEST_PARTS),
  }),
  
  'profile.request-escalated': z.strictObject({ requestId: id, identityId: id, reasonCode: reasonCodeSchema }),
  
  'profile.legal-hold-placed': z.strictObject({ holdId: id, identityId: id, parts: z.array(requestPartSchema).max(MAX_REQUEST_PARTS), reasonCode: reasonCodeSchema, endsAt: instantSchema }),
  
  'profile.legal-hold-ended': z.strictObject({
    holdId: id,
    identityId: id,
    parts: z.array(requestPartSchema).max(MAX_REQUEST_PARTS),
    released: z.array(requestPartSchema).max(MAX_REQUEST_PARTS),
    identityClosed: z.boolean(),
    reasonCode: reasonCodeSchema,
  }),
  
  'profile.group-disposed': z.strictObject({ groupId: id, departures: z.number().int().min(0), heldDepartures: z.number().int().min(0) }),
  
  'profile.retention-applied': z.strictObject({ outboxEvents: z.number().int().min(0), requests: z.number().int().min(0), legalHolds: z.number().int().min(0) }),
} as const

export type ProfileEventType = keyof typeof payloads
export const PROFILE_EVENT_TYPES = Object.freeze(Object.keys(payloads) as ProfileEventType[])

function eventSchema<T extends ProfileEventType>(type: T) {
  return z.strictObject({
    
    eventId: id,
    type: z.literal(type),
    occurredAt: instantSchema,
    correlationId: correlationIdSchema,
    data: payloads[type],
  })
}

export const profileEventSchema = z.discriminatedUnion(
  'type',
  PROFILE_EVENT_TYPES.map(type => eventSchema(type)) as unknown as [ReturnType<typeof eventSchema>, ...ReturnType<typeof eventSchema>[]],
)

export type ProfileEvent = {
  [T in ProfileEventType]: { eventId: string, type: T, occurredAt: string, correlationId: string, data: z.infer<(typeof payloads)[T]> }
}[ProfileEventType]

export const PROFILE_EVENT_PAYLOADS: Readonly<Record<ProfileEventType, z.ZodType>> = Object.freeze(payloads)
```

### Errors

```ts
export const PROFILE_ERROR_CODES = [
  'unauthenticated',
  'forbidden',
  'insufficient-assurance',
  'validation-failed',
  'conflict',
  'rate-limited',
  'unavailable',
] as const

export type ProfileErrorCode = typeof PROFILE_ERROR_CODES[number]

export const PROFILE_ERROR_STATUS: Readonly<Record<ProfileErrorCode, number>> = {
  'unauthenticated': 401,
  'forbidden': 403,
  'insufficient-assurance': 403,
  'validation-failed': 400,
  'conflict': 409,
  'rate-limited': 429,
  'unavailable': 503,
}

export interface ProfileErrorBody {
  code: ProfileErrorCode
  
  messageKey: string
  reason?: string
}

export function isProfileErrorCode(value: unknown): value is ProfileErrorCode {
  return typeof value === 'string' && (PROFILE_ERROR_CODES as readonly string[]).includes(value)
}

export class ProfileCompositionError extends Error {
  readonly port: string

  constructor(port: string) {
    super(`Profile port '${port}' has not been supplied by the host application. See CONTRACT.md.`)
    this.name = 'ProfileCompositionError'
    this.port = port
  }
}

export class ProfileFailure extends Error {
  readonly code: ProfileErrorCode

  constructor(code: ProfileErrorCode, detail?: string) {
    super(detail ? `${code}: ${detail}` : code)
    this.name = 'ProfileFailure'
    this.code = code
  }
}
```

### Permissions

```ts
export interface ProfilePermissionDefinition {
  name: string
  description: string
  risk: 'low' | 'medium' | 'high' | 'critical'
  effect: 'view' | 'change'
}

export const PROFILE_SUSPENDED_PEOPLE_PERMISSION = 'profile.suspended-people:view'

export const PROFILE_PERMISSIONS: readonly ProfilePermissionDefinition[] = Object.freeze([
  Object.freeze({
    name: PROFILE_SUSPENDED_PEOPLE_PERMISSION,
    description: 'See the names of the group\'s suspended members',
    risk: 'high',
    effect: 'view',
  }),
])
```

### Ports and composition

```ts
export interface PostgresPoolLike {
  query(text: string, values?: readonly unknown[]): Promise<unknown>
  connect(): Promise<unknown>
}

export interface ProfileDatabase {
  dialect: 'postgres'
  pool: PostgresPoolLike
  
  schema?: string
  migrationPool?: PostgresPoolLike
  
  runtimeRole?: string
}

export interface WrappedProfileKey {
  
  version: string
  
  wrapped: string
}

export interface ProfileKeyWrapper {
  
  currentVersion(): string
  wrap(key: Uint8Array, context: { identityId: string }): Promise<WrappedProfileKey>
  unwrap(key: WrappedProfileKey, context: { identityId: string }): Promise<Uint8Array>
}

export interface DirectoryReadOptions {
  consistency: 'strong' | 'bounded'
}

export interface ProfileDisclosureContextPort {
  describe(
    request: { viewerId: string, subjectIds: string[], groupId: string | null },
    options: DirectoryReadOptions,
  ): Promise<DisclosureContext>
}

export type ProfileEventPublisher = (event: ProfileEvent) => Promise<void>

export interface ProfileSubjectResolver {
  resolve(event: unknown): Promise<ProfileSubject | null>
}

export interface ProfileRequestCoordinator {
  exportPart(input: { identityId: string, part: RequestPart, correlationId: string }): Promise<unknown | null>
}

export interface ProfileAccessDecision {
  allows(input: { subject: ProfileSubject, permission: string, groupId: string }): Promise<boolean>
}

export interface ProfileNotifier {
  send(message: {
    channel: 'email' | 'sms'
    
    to: string
    purpose: 'contact-verification'
    attribute: VerifiableAttribute
    code: string
    
    locale: string | null
    
    expiresInSeconds: number
  }): Promise<void>
}

export interface ProfileClock {
  now(): string
}

export interface ProfileComposition {
  database: ProfileDatabase
  keyWrapper: ProfileKeyWrapper
  disclosureContext: ProfileDisclosureContextPort
  
  subjectResolver?: ProfileSubjectResolver
  
  requestCoordinator?: ProfileRequestCoordinator
  
  accessDecision?: ProfileAccessDecision
  
  notifier?: ProfileNotifier
  
  clock?: ProfileClock
  
  timeZone?: string
  
  retention?: ProfileRetentionInput
  
  requestParts?: ProfileRequestPartsDeclaration
}
```

## Appendix B: test ports and message catalogue

### Test ports

```ts
export type ProfileTestNotification = Parameters<ProfileNotifier['send']>[0]

export interface ProfileTestPorts {
  
  keyWrapper: ProfileKeyWrapper
  
  disclosureContext: ProfileDisclosureContextPort
  
  subjectResolver: ProfileSubjectResolver
  
  accessDecision: ProfileAccessDecision
  
  notifier: ProfileNotifier
  
  requestCoordinator: ProfileRequestCoordinator
  
  clock: ProfileClock

  signIn(principalId: string, options?: { authenticatedAt?: string, assurance?: ProfileSubject['assurance'] }): void
  signOut(): void
  relate(viewerId: string, subjectId: string, relationship: Relationship, groupId?: string | null): void
  setStanding(subjectId: string, standing: SubjectStanding): void
  setDeparturePolicy(groupId: string, attribution: DepartureAttribution | null): void
  grant(viewerId: string, permission: string, groupId: string): void
  readonly sent: ProfileTestNotification[]
  setNow(now: string | null): void
}

export declare function createProfileTestPorts(options?: { demonstration?: boolean }): ProfileTestPorts
```

`disclosureContext` answers `self` for the viewer, otherwise the relationship set for that viewer, person and group (`none` if unset), standing `visible` unless set, no membership state, and the departure policy set for the group. `signIn` defaults to the clock's now, `aal2` and phishing resistant. The coordinator answers `{ part, identityId, note: 'test stand-in' }`.

### Message catalogue

`@nuxt-layers/profile/presentation` exports this catalogue and its helpers. Hosts override by key, so keys are part of the contract.

```ts
export const PROFILE_MESSAGES_EN_GB = {

  'profile.common.cancel': 'Cancel',
  'profile.common.save': 'Save',
  'profile.common.signIn': 'Sign in',
  'profile.common.signInAgain': 'Sign in again',
  'profile.common.signInRequired': 'Sign in to see this page.',
  'profile.common.notSet': 'Not set',
  'profile.common.backToProfile': 'Back to your profile',

  'profile.person.hidden': 'Member',
  'profile.person.formerMember': 'Former member',
  'profile.person.pseudonym': 'Former member {number}',

  'profile.error.unauthenticated': 'Sign in to continue.',
  'profile.error.forbidden': 'This is not available to you.',
  'profile.error.insufficient-assurance': 'For your security, sign in again to confirm it is you, then try again.',
  'profile.error.validation-failed': 'Some of the details are not valid. Check them and try again.',
  'profile.error.conflict': 'Your profile changed somewhere else. It has been reloaded: check it and try again.',
  'profile.error.rate-limited': 'Too many requests. Wait a minute and try again.',
  'profile.error.unavailable': 'Something went wrong. Try again later.',

  'profile.reason.empty': 'Enter a value, or clear the field to remove it.',
  'profile.reason.too-long': 'This is too long.',
  'profile.reason.forbidden-character': 'This contains a character that is not allowed.',
  'profile.reason.mixed-script': 'Use one writing system.',
  'profile.reason.invalid-locale': 'Enter a language tag, such as en-GB.',
  'profile.reason.invalid-time-zone': 'Choose a time zone from the list.',
  'profile.reason.invalid-email': 'Enter an email address, such as name@example.com.',
  'profile.reason.invalid-phone-number': 'Enter a telephone number in international format, such as +447700900123.',
  'profile.reason.version-changed': 'Your profile changed somewhere else. It has been reloaded: check it and try again.',
  'profile.reason.no-changes': 'There is nothing to save.',
  'profile.reason.invalid-code': 'Enter the 6-digit code from the message.',
  'profile.reason.wrong-code': 'That code is not right. Check the message and try again.',
  'profile.reason.code-expired': 'That code has expired or been used too many times. Send a new one.',
  'profile.reason.nothing-to-verify': 'Save the detail first, then verify it.',
  'profile.reason.invalid-attribute': 'Only a contact email or telephone number can be verified.',
  'profile.reason.not-for-person': 'You cannot ask for that here.',
  'profile.reason.group-required': 'Choose the group this is for.',

  'profile.attribute.name': 'Full name',
  'profile.attribute.given_name': 'Given name',
  'profile.attribute.family_name': 'Family name',
  'profile.attribute.preferred_username': 'Nickname',
  'profile.attribute.locale': 'Language',
  'profile.attribute.zoneinfo': 'Time zone',
  'profile.attribute.email': 'Contact email',
  'profile.attribute.phone_number': 'Contact telephone',
  'profile.hint.locale': 'A language tag, such as en-GB or cy-GB.',
  'profile.hint.zoneinfo': 'Used to show times as you expect them.',
  'profile.hint.email': 'Separate from the address you sign in with.',
  'profile.hint.phone_number': 'In international format, such as +447700900123.',
  'profile.zoneinfo.none': 'No time zone',

  'profile.audience.nobody': 'Only you',
  'profile.audience.group': 'People in your groups',
  'profile.audience.tenant': 'Everyone in your organisation',

  'profile.own.title': 'Your profile',
  'profile.own.intro': 'You decide what is held about you here, and who may see it.',
  'profile.details.title': 'Your details',
  'profile.details.explained': 'Every detail is optional. Clear a field to remove it.',
  'profile.details.contactNotice': 'Nothing is sent to your contact details except a code to verify them, when you ask for one. Changing or verifying one needs a recent sign-in, and a changed detail must be verified again.',
  'profile.details.saved': 'Your details have been saved.',
  'profile.disclosure.title': 'Who can see your details',
  'profile.disclosure.explained': 'Choose who can see each detail. Nobody sees a detail you have not filled in.',
  'profile.disclosure.audiencesLegend': 'Who can see each detail',
  'profile.disclosure.displayNameLegend': 'The name others see',
  'profile.disclosure.displayNameExplained': 'Others see this name only if they can see that detail. Otherwise they see "Member".',
  'profile.disclosure.displayNameSource.name': 'Full name',
  'profile.disclosure.displayNameSource.preferred_username': 'Nickname',
  'profile.disclosure.displayNameSource.given_name': 'Given name',
  'profile.disclosure.departureLegend': 'When you leave a group',
  'profile.disclosure.anonymiseOnDeparture': 'Show me as "Former member" in every group I leave',
  'profile.disclosure.anonymiseOnDepartureHint': 'Otherwise each group decides: your name as it was, "Former member" with a number, or "Former member".',
  'profile.disclosure.saved': 'Your choices have been saved.',
  'profile.disclosure.departuresLink': 'Choose this for a group you have already left',
  'profile.export.title': 'Download your data',
  'profile.export.explained': 'A copy of everything this service holds about you in your profile, as a JSON file. It needs a recent sign-in.',
  'profile.export.download': 'Download my profile data',
  'profile.export.ready': 'Your download has started.',
  'profile.export.fileName': 'profile-data.json',
  'profile.export.requestsExplained': 'For a copy of everything every part of this service holds about you, or to restrict who sees your details:',
  'profile.export.requestsLink': 'Your requests about your data',

  'profile.verification.verified': 'Verified',
  'profile.verification.unverified': 'Not verified',
  'profile.verification.send': 'Send a code to verify it',
  'profile.verification.resend': 'Send a new code',
  'profile.verification.sent.email': 'We have sent a 6-digit code to this email address. It lasts 10 minutes.',
  'profile.verification.sent.phone_number': 'We have sent a 6-digit code to this telephone number by text message. It lasts 10 minutes.',
  'profile.verification.codeLabel': 'Code',
  'profile.verification.confirm': 'Verify',

  'profile.group.unnamed': 'A group you left',
  'profile.departures.title': 'Groups you have left',
  'profile.departures.explained': 'Choose, for any group you have left, to be shown there as "Former member" from now on, whatever the group decided. This cannot be undone.',
  'profile.departures.none': 'You have not left any groups.',
  'profile.departures.left': 'Left on {date}',
  'profile.departures.anonymised': 'Shown as "Former member"',
  'profile.departures.action': 'Show me as "Former member" here',
  'profile.departures.confirm': 'This cannot be undone. Continue?',
  'profile.departures.confirmLabel': 'Confirm your choice',
  'profile.departures.confirmAction': 'Yes, show me as "Former member"',
  'profile.departures.done': 'Done. You are shown there as "Former member" from now on.',

  'profile.requests.title': 'Your requests about your data',
  'profile.requests.explained': 'You can ask for a copy of everything this service holds about you, or restrict who sees your details. Each request is answered within a month.',
  'profile.requests.newTitle': 'Make a request',
  'profile.requests.accessExplained': 'A copy of everything held about you, from every part of the service, to download within 7 days of it being ready. It needs a recent sign-in.',
  'profile.requests.access': 'Ask for a copy of my data',
  'profile.requests.restrictionExplained': 'Hide every detail of yours from everyone else at once. You can share them again later.',
  'profile.requests.restriction': 'Restrict who sees my details',
  'profile.requests.deletionExplained': 'To have your data deleted, close your account.',
  'profile.requests.closeAccount': 'Close your account',
  'profile.requests.opened.access': 'Your request has been made. Your copy appears below when it is ready.',
  'profile.requests.opened.restriction': 'Your details are now hidden from everyone else.',
  'profile.requests.listTitle': 'Your requests',
  'profile.requests.none': 'You have not made any requests.',
  'profile.requests.openedAt': 'Made on',
  'profile.requests.dueAt': 'Due by',
  'profile.requests.download': 'Download my data',
  'profile.requests.availableUntil': 'Available until {date}',
  'profile.requests.dateInZone': '{date} ({zone} time)',
  'profile.requests.fileName': 'my-data.json',
  'profile.requests.type.access': 'A copy of your data',
  'profile.requests.type.correction': 'A correction',
  'profile.requests.type.erasure': 'Deleting your data',
  'profile.requests.type.restriction': 'A restriction',
  'profile.requests.status.open': 'In progress',
  'profile.requests.status.completed': 'Completed',
  'profile.requests.part.profile': 'Your profile',

  'profile.requests.part.other': 'Another part of your account',
  'profile.requests.partStatus.pending': 'In progress',
  'profile.requests.partStatus.done': 'Done',
  'profile.requests.partStatus.exempt': 'Refused, with a legal reason',
  'profile.requests.partStatus.held': 'Kept for a legal reason',

  'profile.person.title': 'Profile',
  'profile.person.notAvailable': 'This profile is not available to you.',
  'profile.person.detailsTitle': 'Details',
  'profile.person.noDetails': 'They have not shared any other details with you.',
  'profile.person.contactNotice': 'A contact detail is verified only where it says so.',
} as const

export type ProfileMessageKey = keyof typeof PROFILE_MESSAGES_EN_GB

export type ProfileMessages = Partial<Record<ProfileMessageKey | `profile.requests.part.${string}`, string>>

export function formatMessage(template: string, params: Record<string, string | number> = {}): string {
  return template.replace(/\{(\w+)\}/g, (match, name: string) => (name in params ? String(params[name]) : match))
}

export function resolveMessage(
  key: string,
  locale: string,
  overrides: Record<string, ProfileMessages | undefined> | undefined,
  params?: Record<string, string | number>,
): string {
  const template = overrides?.[locale]?.[key as keyof ProfileMessages]
    ?? (PROFILE_MESSAGES_EN_GB as Record<string, string>)[key]
    ?? key
  return formatMessage(template, params)
}
```

## Recruitment self-prefill binding (profile-query, target compatibility 3)

The existing trusted Nitro server function `getOwnProfile({ subjectId }): Promise<ProfileOwnView | null>` is the `profile-query` binding for Recruitment self-prefill. No new function, endpoint, scope or grant. Use the verified signed-in caller's own subject only (never a candidate identifier, guest, recruiter lookup or arbitrary subject). Request under the specific permitted prefill purpose and current disclosure constraints, not a background import. Project only display name (name, or permitted given/family names), permitted locale and email/telephone where the corresponding verified attribute is true. Do not copy unrelated attributes or disclosure settings; missing or withheld fields remain absent. Null, failure, denied or unavailable means manual entry; a candidate confirms or edits the proposed local data, and Recruitment independently validates contact verification and owns the resulting record. No Profile write or inference of authority, age, suitability or membership. Current compatibility 2 declarations remain unchanged; this is an additive target 3 binding, not a claim of installed support.
