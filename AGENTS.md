# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

### Purpose and boundaries

`@nuxt-layers/profile` is the Foundation IAM capability that holds the personal data describing a person, decides what a viewer may see of it, and erases it. It is a Nuxt 4 layer: headless core, optional presentation.

- **Owns:** attributes and their provenance, disclosure choices, preferences, contact verification, departure attribution, its part of data-subject requests and legal holds, wrapped per-person keys and its events.
- **Never owns or stores:** identities, groups, memberships or standing; credentials or sign-in identifiers; permissions. Profile names no other layer in code: it states every port, command and request part in its own terms, and the host translates.
- **Contract first:** [CONTRACT.md](CONTRACT.md) and the approved conceptual design are the canonical records the code is built from; where code or another document differs, they govern. The contract is the whole version 3 target: **[3]** marks what version 2 did not have, unmarked items are the surface existing hosts use, and stored version 2 data keeps opening (its *Stored data* section). A change to public behaviour updates the contract first, in the same pull request. `capability.json` states what is implemented, not the target.
- **Test specification first:** before implementing version 3 behaviour, maintain the test specification the engineering standard requires under `docs/`, derived from the design and `CONTRACT.md`.
- **Records:** plans in [PLAN.md](PLAN.md), major changes in [CHANGELOG.md](CHANGELOG.md), storage in [STORAGE-REGISTER.md](STORAGE-REGISTER.md), controls in [docs/threat-model.md](docs/threat-model.md), version 2 maintainer notes in [docs/contracts.md](docs/contracts.md) (not canonical). External links appear only in [RESOURCES.md](RESOURCES.md), pinned to the commit reviewed. British spelling everywhere, including code and the manifest.

### Architecture rules

- **Contract code** (`contracts/`, `shared/`) imports only `zod`: no Nuxt, Vue, h3, server code, drivers, key services or other `@nuxt-layers/*` packages, Clock included. Enforced by `tests/contracts.test.ts`.
- **Public surface** is exactly what `CONTRACT.md` lists. `server/internal` (with the per-port composition registry) and `server/database` are private. `composeProfile` is the only way to compose; never re-expose per-port `provide*` functions.
- **Encryption:** every attribute value and kept departure name is encrypted with the person's own key, bound to identity and purpose, before it reaches the database; keys are stored only wrapped by the host. No plaintext in the store or logs. Keep `tests/database.test.ts` proving it.
- **Erasure** deletes record, departures and wrapped key and records the identifier as erased; nothing recreates it. Rotation re-wraps live keys only. Keep the rotation and erasure test.
- **Disclosure:** standing comes from the disclosure-context port at every lookup, never cached; hidden answers do not reveal existence; defaults are name to group, all else to nobody.
- **Endpoints** (`server/api/profile/`) take the subject only from the host's resolver, parse strict schemas through `readJson`, call server functions (never SQL) and are wrapped in `profileHandler`. Export and contact changes need a recent sign-in; lookups count against the rate limit; changes carry `expectedVersion`. `tests/http.test.ts` mounts every file. Never add an erasure endpoint. Version 2 operator functions are never endpoints; version 3 `/admin` endpoints only with the authority `CONTRACT.md` requires.
- **Time:** every date and time goes through Clock (`server/internal/clock.ts`, `useClock()`); no `Date` arithmetic, `Date.now()`, `toISOString()` or `toLocale*String()` for Profile's times. Deadlines are calendar units in `composeProfile`'s `timeZone` with `compatible` disambiguation. Recognise failures with `instanceof ClockError`. A gap in Clock is raised with Clock.
- **Events, logs, requests and holds** carry identifiers, attribute names and codes only; a request bundle is sealed with the person's key. Verification codes are stored only as keyed digests bound to the value.
- **Fail closed:** required ports have no in-memory or default substitute; loosening a default needs a documented risk treatment.

### Presentation rules

- Presentation (`presentation/`, `modules/presentation.ts`) imports only the contract (and Clock's `useClock()`), reaches the server only through `useProfile()`, never `$fetch` or `/api/`, decides nothing and offers no erasure.
- Text comes from `presentation/messages.ts` via `useProfileText()`. Style only through the SemanticPresentationTheme vocabulary (`profileClasses`); cross-role pairings go in `presentation/pairings.ts` and `docs/contracts.md`. Never weaken an axe or contrast assertion. Names are looked up in the browser only and never put in a document title.

### Development conventions

- **Toolchain:** Node.js, Corepack and pnpm versions are those in `toolchain.json`, from the Development Tools catalogue (ADR-0013). `package.json`'s `packageManager` still trails it; align them only with `toolchain sync`, when authorised. Hosts need Node.js 26.13 or later.
- **Installs:** never add a `prepare`, `postinstall` or other install script. Commit `pnpm-lock.yaml`; it never records `git@github.com`.
- **Dependencies:** Clock (runtime, extended by the layer) and Theme Manager (development) follow `master` (ADR-0008); no formal releases or tags.
- **Migrations:** never edit a released migration in `server/database/migrations.ts`.
- **Platform-agnostic:** code and tests run alike on Windows, macOS and Linux; tests comparing paths with specifiers or routes use `toPosix` (`tests/support/paths.ts`).
- **Minimal host:** `examples/minimal-host` stays within the 50-line budget; stand-ins only where another capability would answer.

### Verification

Prepare these checks; CI or the owner runs them.

| Check | Command |
|---|---|
| Types and tests | `pnpm dev:prepare`, then `pnpm check` |
| Single test file | `pnpm vitest run tests/<name>.test.ts` |
| Database and HTTP suites | set `PROFILE_TEST_DATABASE_URL` to an admin URL of a disposable local PostgreSQL; they skip locally without it and fail in CI |
| Composition | `pnpm build:playground`; `pnpm build:minimal-host`, then `pnpm smoke:minimal-host` |
| Browser and accessibility | `pnpm test:e2e` (set `PLAYWRIGHT_CHROMIUM_EXECUTABLE` if needed) |
| Documentation | `python3 scripts/check_markdown.py` |
