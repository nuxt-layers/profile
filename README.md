# profile

Nuxt foundation layer (currently built on Nuxt 4) for the personal data that describes a person: what is held, who may see it, and how it is corrected, exported, anonymised or erased, under the person's control.

Part of the `nuxt-layers` Identity and Access Management (IAM) suite, with `authentication`, `identity`, `authorisation` and `iam-integration`.

[CONTRACT.md](CONTRACT.md), with the approved conceptual design ([resources](RESOURCES.md)), is the canonical record: hosts compose from it and the code is built from it.

## Status

| | |
|---|---|
| Implemented on `master` | Contract version 2, which the next development rounds rebuild from [CONTRACT.md](CONTRACT.md) |
| Specified, not implemented | Version 3 target: all of [CONTRACT.md](CONTRACT.md). Items marked **[3]** are new in version 3 (preferences and contextual disclosure, group member name search, import, this source's part of rights cases, account-claim assistance, measures and protected operator endpoints) |
| Releases and acceptance | No formal releases; no independent or integrated acceptance claimed |

## Install

```bash
pnpm add "@nuxt-layers/profile@git+https://github.com/nuxt-layers/profile.git#master"
```

Needs Node.js 26.13 or later, `nuxt` ^4.6.0 and PostgreSQL 16 (18 for version 3). It brings Clock with it. The host supplies a database, a key wrapper and a directory's disclosure context, and for the endpoints a signed-in subject: see [Install](CONTRACT.md#install) and `examples/minimal-host`.

## Owns

- The personal data that describes a person: names, contact details and personal preferences, keyed by an opaque identifier from the host's directory.
- What each context may see (fellow group members, the tenant, nobody), under the person's control.
- Applying each group's departure data policy (`keep-name`, `pseudonymise`, `anonymise`) to how a leaver is shown, and the leaver's right to anonymisation.
- The person's requests for access, restriction, correction and erasure: Profile's own part, and in version 2 also tracking the parts the host declares.
- Anonymisation by unlinking: deleting the record that links an identifier to a person, so other capabilities' data never needs rewriting.

## Never owns

| Not here | Owned by |
|---|---|
| Credentials and sign-in identifiers (including a sign-in email address) | The host's sign-in service |
| Identities, groups, tenants and memberships | The host's directory |
| Roles, grants and access decisions | The host's access decisions |
| Domain records (they hold identifiers, never names) | Domain capabilities |

Profile may hold the same email address as a sign-in identifier held by the host's sign-in service, as an independent contact detail. Changing one does not change the other unless the person asks for both, and erasure covers both.

## Interfaces

| Direction | Interface | Purpose |
|---|---|---|
| Consumes from the host's directory | Disclosure-context port | The viewer's relationship to each person, the person's standing, and the group's departure data policy |
| Consumes from the host's directory | Commands `provisionProfileRecord`, `recordProfileDeparture`, `closeProfileSubject`, `recordProfilePause`, `recordProfileGroupRenamed`, `disposeProfileGroup` | Create the record, keep how a leaver is shown, erase on closure, settle request parts, dispose of a group's part |
| Consumes from the host | Request-part declaration (`requestParts`) | The parts of data-subject requests beside Profile's own |
| Consumes from the host | Key-wrapping port | Wraps each person's data key with a versioned host key (KMS, HSM, vault) |
| Provides to domain capabilities | `lookupProfileDisplayNames` | Names for up to 200 identifiers, as the viewer may see them |
| Provides to the person | Own record, disclosure settings, departure anonymity, export | `/api/profile/*` endpoints, `useProfile()` and the default pages |
| Provides to hosts' pages | `ProfilePersonName` | A person's name as the viewer may see it, for any page of the host's that names people |
| Publishes | `profile.created`, `profile.changed`, `profile.departure-anonymised`, `profile.anonymised` | Identifiers, attribute names and codes only |

## Documentation

- [Contract](CONTRACT.md): everything a host or consumer may call, and what a substitute must do
- [Contributing](CONTRIBUTING.md) and [agent instructions](AGENTS.md)
- [Version 2 specification](docs/contracts.md): maintainer notes on the code being replaced; not canonical
- [Threat model](docs/threat-model.md): control register and gaps
- [Storage register](STORAGE-REGISTER.md), [design decisions](docs/design-decisions.md), [plan](PLAN.md) and [changelog](CHANGELOG.md)
- [Resources](RESOURCES.md): the governing documents, provider contracts and standards, at the revisions reviewed
- Declarations: [capability](capability.json), [infrastructure](infrastructure-requirements.json) and [toolchain](toolchain.json)

## Commands

Development uses Node.js 26 and pnpm 12 through Corepack (`corepack enable`). Contributors and agents follow [AGENTS.md](AGENTS.md) on when checks are run.

- `pnpm install`, then `pnpm dev:prepare`
- `pnpm check`: typecheck and tests. The PostgreSQL suite needs `PROFILE_TEST_DATABASE_URL` (admin URL of a local, disposable PostgreSQL 16); it skips locally without it and fails in CI
- `pnpm build:playground`: proves the layer composes in a host
- `pnpm build:minimal-host`, then `pnpm smoke:minimal-host`: builds [`examples/minimal-host`](examples/minimal-host/server/plugins/profile.ts), the smallest host composing Profile alone, and checks it answers against a disposable database (needs `PROFILE_TEST_DATABASE_URL`). `pnpm check` holds it to ADR-0012's 50-line budget
- `pnpm test:e2e`: the default pages in a browser with axe. Needs `PROFILE_TEST_DATABASE_URL`; locally set `PLAYWRIGHT_CHROMIUM_EXECUTABLE` if Playwright's own browser is not installed

## Documentation checks

`python3 scripts/check_markdown.py` checks headings, *In short* lines under `docs/`, local links, and that external links appear only in `RESOURCES.md`, pinned to a tag or commit.
