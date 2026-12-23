# Resources

> **In short:** every external resource Profile relies on, each at the revision reviewed. *Normative* entries bind the implementation; *Informative* entries do not. Live software dependencies follow `master` (ADR-0008) and are declared in `package.json`.

## Governing architecture

Normative. Reviewed at `nuxt-layers/architecture` commit `f17a00b5c792dfda059711dbb61f9261a4d5f35d`. A pending change to Profile's design (verification delivery through a send port) is proposed in that repository and is reflected in [CONTRACT.md](CONTRACT.md).

| Entry | Governs | Verified reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/f17a00b5c792dfda059711dbb61f9261a4d5f35d/AGENTS.md) |
| Development protocol | Development method and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/f17a00b5c792dfda059711dbb61f9261a4d5f35d/CONTRIBUTING.md) |
| Declaration schemas | Manifest, infrastructure and toolchain shapes | [README.md](https://github.com/nuxt-layers/architecture/blob/f17a00b5c792dfda059711dbb61f9261a4d5f35d/schemas/README.md) |
| Profile conceptual design | The approved design this contract specifies | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/f17a00b5c792dfda059711dbb61f9261a4d5f35d/docs/capabilities/profile/capability-record.md) |
| Artefact definition | What a complete artefact is | [artefact-definition.md](https://github.com/nuxt-layers/architecture/blob/f17a00b5c792dfda059711dbb61f9261a4d5f35d/docs/artefact-definition.md) |
| Engineering standard | Specification, test and delivery practice | [engineering-standard.md](https://github.com/nuxt-layers/architecture/blob/f17a00b5c792dfda059711dbb61f9261a4d5f35d/docs/standards/engineering-standard.md) |
| Capability standard | Public surface, ports and procedures | [capability-standard.md](https://github.com/nuxt-layers/architecture/blob/f17a00b5c792dfda059711dbb61f9261a4d5f35d/docs/standards/capability-standard.md) |
| Nuxt layer standard | Layer layout and composition | [nuxt-layer-standard.md](https://github.com/nuxt-layers/architecture/blob/f17a00b5c792dfda059711dbb61f9261a4d5f35d/docs/standards/nuxt-layer-standard.md) |
| Security standard | Security baseline | [security-standard.md](https://github.com/nuxt-layers/architecture/blob/f17a00b5c792dfda059711dbb61f9261a4d5f35d/docs/standards/security-standard.md) |
| Privacy standard | Personal-data handling | [privacy-standard.md](https://github.com/nuxt-layers/architecture/blob/f17a00b5c792dfda059711dbb61f9261a4d5f35d/docs/standards/privacy-standard.md) |
| Presentation standard | Optional pages and components | [presentation-standard.md](https://github.com/nuxt-layers/architecture/blob/f17a00b5c792dfda059711dbb61f9261a4d5f35d/docs/standards/presentation-standard.md) |
| Identity and access standard | Caller, assurance and permissions | [identity-and-access-standard.md](https://github.com/nuxt-layers/architecture/blob/f17a00b5c792dfda059711dbb61f9261a4d5f35d/docs/standards/identity-and-access-standard.md) |
| Information architecture | Shared identifiers, events, errors and idempotency | [information.md](https://github.com/nuxt-layers/architecture/blob/f17a00b5c792dfda059711dbb61f9261a4d5f35d/docs/architecture/information.md) |
| Persistence | Capability-owned schemas and roles | [persistence.md](https://github.com/nuxt-layers/architecture/blob/f17a00b5c792dfda059711dbb61f9261a4d5f35d/docs/architecture/persistence.md) |
| ADR-0001 | Capability repositories and composition | [ADR-0001-capability-repositories-and-composition-shells.md](https://github.com/nuxt-layers/architecture/blob/f17a00b5c792dfda059711dbb61f9261a4d5f35d/docs/decisions/ADR-0001-capability-repositories-and-composition-shells.md) |
| ADR-0002 | Host-supplied persistence | [ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md](https://github.com/nuxt-layers/architecture/blob/f17a00b5c792dfda059711dbb61f9261a4d5f35d/docs/decisions/ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md) |
| ADR-0006 | Data-store security | [ADR-0006-polyglot-persistence-and-data-store-security.md](https://github.com/nuxt-layers/architecture/blob/f17a00b5c792dfda059711dbb61f9261a4d5f35d/docs/decisions/ADR-0006-polyglot-persistence-and-data-store-security.md) |
| ADR-0008 | Dependencies follow `master`; releases suspended | [ADR-0008-independent-layer-delivery.md](https://github.com/nuxt-layers/architecture/blob/f17a00b5c792dfda059711dbb61f9261a4d5f35d/docs/decisions/ADR-0008-independent-layer-delivery.md) |
| ADR-0010 | Documentation rules | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/f17a00b5c792dfda059711dbb61f9261a4d5f35d/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0011 | Content, help and internationalisation | [ADR-0011-content-rich-text-help-and-internationalisation.md](https://github.com/nuxt-layers/architecture/blob/f17a00b5c792dfda059711dbb61f9261a4d5f35d/docs/decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) |
| ADR-0012 | `CONTRACT.md`, shared shapes, dependencies and minimal host | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/f17a00b5c792dfda059711dbb61f9261a4d5f35d/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Toolchain | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/f17a00b5c792dfda059711dbb61f9261a4d5f35d/docs/decisions/ADR-0013-development-toolchain-baseline.md) |
| ADR-0022 | Shared information and cohesive domains | [ADR-0022-cohesive-domain-architecture-and-shared-information.md](https://github.com/nuxt-layers/architecture/blob/f17a00b5c792dfda059711dbb61f9261a4d5f35d/docs/decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md) |
| Infrastructure contract | Environment connections and acceptance gates | [CONTRACT.md](https://github.com/nuxt-layers/infrastructure/blob/b1930758332ebd8cdfda102c0ce9ac4182496ffb/CONTRACT.md) |

## Shared repository resources

| Entry | Provides | Verified reference |
|---|---|---|
| Shared repository resources | Common instructions, Git, editor and Node configuration and the toolchain catalogue | [docs](https://github.com/nuxt-layers-test/development-tools/tree/7c6d160bf069d82a63b19903e1a210ab32dafced49ee3bd29082014108c8cd69/docs) |

`CLAUDE.md` carries the heading proposed for its template in a pending Development Tools change, which this repository's documentation check requires.

## Required capabilities

Normative where Profile depends on the package (Clock); otherwise the provider contracts the host's adapters are reconciled with.

| Document | Why Profile relies on it | Reference |
|---|---|---|
| Clock contract | Every time Profile keeps, judges or shows; `ClockPort` | [CONTRACT.md](https://github.com/nuxt-layers/clock/blob/edc70238941b3e11bbed9a6b4e33441f80c2b362/CONTRACT.md) |
| Identity contract | Disclosure context, member listing and directory events | [CONTRACT.md](https://github.com/nuxt-layers/identity/blob/7cfb0d0bc6ebb824575827798e5507f4a511db57/CONTRACT.md) |
| Authentication contract | Signed-in principal, assurance and the send shape | [CONTRACT.md](https://github.com/nuxt-layers/authentication/blob/89af881802f06a67ba62cc1a63446ddcad4b1524/CONTRACT.md) |
| Authorisation contract | Access decisions | [CONTRACT.md](https://github.com/nuxt-layers/authorisation/blob/188c252eddef4b7499a7019735e4455fe76b39f9/CONTRACT.md) |
| IAM Integration contract | Suite composition and rights coordination | [CONTRACT.md](https://github.com/nuxt-layers/iam-integration/blob/04684eb88fc6c14b7aff3a9ffd5ef364a31d6fe2/CONTRACT.md) |
| Audit contract | Evidence admission | [CONTRACT.md](https://github.com/nuxt-layers/audit/blob/c1dab896a14efafb3c7f747282385da8ad81a463/CONTRACT.md) |
| Error Normalisation contract | Source error catalogue | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/0f9b3c3eb33f63113232e470ea3c896a07037191/CONTRACT.md) |
| Message Queue contract | Durable event custody | [CONTRACT.md](https://github.com/nuxt-layers/message-queue/blob/e349056a683ad1b62d886b8df493d9063ec9e97f/CONTRACT.md) |
| Scheduler contract | Task execution | [CONTRACT.md](https://github.com/nuxt-layers/scheduler/blob/db0ba7bd497f354d316842d9ca5fe9f278e2f3c3/CONTRACT.md) |
| Theme Manager contract | Semantic presentation vocabulary | [CONTRACT.md](https://github.com/nuxt-layers/theme-manager/blob/0decbacb1c8566ab4e1f9d0b784a27bf4c47115e/CONTRACT.md) |

## IAM suite processes (`nuxt-layers/iam-integration`)

Reviewed at commit `fa2b93329e4a3799812a07022b909af38f65d577` (2026-11-08).

| Document | Why Profile relies on it |
|---|---|
| [IAM suite architecture](https://github.com/nuxt-layers/iam-integration/blob/fa2b93329e4a3799812a07022b909af38f65d577/docs/architecture.md) | §1 Profile as the only source of personal data; §7 the shared clock; §8 retention and disposal |
| [Joining and leaving](https://github.com/nuxt-layers/iam-integration/blob/fa2b93329e4a3799812a07022b909af38f65d577/docs/processes/joining-and-leaving.md) | The departure data policy |
| [Data-subject requests](https://github.com/nuxt-layers/iam-integration/blob/fa2b93329e4a3799812a07022b909af38f65d577/docs/processes/data-subject-requests.md) | Requests, parts and legal holds that Profile records |
| [Account closure](https://github.com/nuxt-layers/iam-integration/blob/fa2b93329e4a3799812a07022b909af38f65d577/docs/processes/account-closure.md) | Erasure follows closure |
| [Group deletion](https://github.com/nuxt-layers/iam-integration/blob/fa2b93329e4a3799812a07022b909af38f65d577/docs/processes/group-deletion.md) | Disposal of a deleted group's departures |
| [Retention](https://github.com/nuxt-layers/iam-integration/blob/fa2b93329e4a3799812a07022b909af38f65d577/docs/processes/retention.md) | Retention of events, requests and holds |

## Standards and technical references

| Entry | Status | Reference |
|---|---|---|
| RFC 9562 (UUID) | Normative | [rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9562) |
| RFC 3339 (instants) | Normative | [rfc-editor.org](https://www.rfc-editor.org/rfc/rfc3339) |
| BCP 47 (language tags) | Normative | [rfc-editor.org](https://www.rfc-editor.org/info/bcp47) |
| OpenID Connect Core 1.0, standard claims | Normative | [openid.net](https://openid.net/specs/openid-connect-core-1_0.html) |
| UTS #39 (safe names) | Normative for version 2 | [unicode.org](https://www.unicode.org/reports/tr39/) |
| ITU-T E.164 (telephone numbers) | Normative | [itu.int](https://www.itu.int/rec/T-REC-E.164) |
| NIST SP 800-63B (assurance levels) | Normative | [pages.nist.gov](https://pages.nist.gov/800-63-4/sp800-63b.html) |
| OWASP ASVS 5.0 | Normative through the security standard | [owasp.org](https://owasp.org/www-project-application-security-verification-standard/) |
| WCAG 2.2 | Normative for presentation | [w3.org](https://www.w3.org/TR/WCAG22/) |
| UK GDPR and Data Protection Act 2018 | Normative as qualified by the controller | [legislation.gov.uk](https://www.legislation.gov.uk/ukpga/2018/12/contents) |
| ICO individual rights guidance | Informative | [ico.org.uk](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/individual-rights/) |
| Nuxt layers | Informative | [nuxt.com](https://nuxt.com/docs/getting-started/layers) |
| PostgreSQL 18 row security and roles | Informative | [postgresql.org](https://www.postgresql.org/docs/18/index.html) |

## Version 2 references (`nuxt-layers/architecture-rules`)

Informative: the version 2 documents under `docs/` were written against these. The current architecture above supersedes them. Reviewed at commit `3436b1cc2a33401a7c3f08d5bc9ee9fe11ea93d2` (2026-11-08).

| Document | Why Profile relies on it |
|---|---|
| [Layer Standard](https://github.com/nuxt-layers/architecture-rules/blob/3436b1cc2a33401a7c3f08d5bc9ee9fe11ea93d2/docs/layer-standard.md) | Repository layout, public surface, manifest, consumption on `master`; §5 requires an owning capability (`clock` for dates and times) instead of reimplementing it |
| [Catalogue](https://github.com/nuxt-layers/architecture-rules/blob/3436b1cc2a33401a7c3f08d5bc9ee9fe11ea93d2/docs/catalogue.md) | Profile's one-line responsibility and its neighbours' |
| [Security](https://github.com/nuxt-layers/architecture-rules/blob/3436b1cc2a33401a7c3f08d5bc9ee9fe11ea93d2/docs/security.md) | Security baseline and data-store controls the threat model follows (replaces the Data Store Security Standard v0.1) |
| [Privacy](https://github.com/nuxt-layers/architecture-rules/blob/3436b1cc2a33401a7c3f08d5bc9ee9fe11ea93d2/docs/privacy.md) | Personal-data rules and the storage register (§5) |
| [Presentation](https://github.com/nuxt-layers/architecture-rules/blob/3436b1cc2a33401a7c3f08d5bc9ee9fe11ea93d2/docs/presentation.md) | Rules for the optional default pages |
| [ADR-0001 — Capability repositories and composition shells](https://github.com/nuxt-layers/architecture-rules/blob/3436b1cc2a33401a7c3f08d5bc9ee9fe11ea93d2/docs/decisions/ADR-0001-capability-repositories-and-composition-shells.md) | Profile as its own capability repository |
| [ADR-0002 — Composition-supplied persistence and capability-owned schemas](https://github.com/nuxt-layers/architecture-rules/blob/3436b1cc2a33401a7c3f08d5bc9ee9fe11ea93d2/docs/decisions/ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md) | The host supplies the pool; Profile owns its schema and fails closed |
| [ADR-0003 — Group model and identity first](https://github.com/nuxt-layers/architecture-rules/blob/3436b1cc2a33401a7c3f08d5bc9ee9fe11ea93d2/docs/decisions/ADR-0003-group-model-and-identity-first.md) | Groups and memberships are Identity's |
| [ADR-0004 — Documentation placement](https://github.com/nuxt-layers/architecture-rules/blob/3436b1cc2a33401a7c3f08d5bc9ee9fe11ea93d2/docs/decisions/ADR-0004-documentation-placement.md) | Which documents live here, and external links only in this file |
| [ADR-0005 — Identity and Access Management suite](https://github.com/nuxt-layers/architecture-rules/blob/3436b1cc2a33401a7c3f08d5bc9ee9fe11ea93d2/docs/decisions/ADR-0005-iam-suite.md) | Profile's place in the IAM suite |
| [ADR-0006 — Polyglot persistence and data-store security](https://github.com/nuxt-layers/architecture-rules/blob/3436b1cc2a33401a7c3f08d5bc9ee9fe11ea93d2/docs/decisions/ADR-0006-polyglot-persistence-and-data-store-security.md) | Runtime and owner roles; §6 places sign-in identifiers in Authentication |
| [ADR-0008 — Independent layer delivery](https://github.com/nuxt-layers/architecture-rules/blob/3436b1cc2a33401a7c3f08d5bc9ee9fe11ea93d2/docs/decisions/ADR-0008-independent-layer-delivery.md) | Dependencies follow `master`; formal releases and tags are suspended |
| [ADR-0009 — Headless capability layers](https://github.com/nuxt-layers/architecture-rules/blob/3436b1cc2a33401a7c3f08d5bc9ee9fe11ea93d2/docs/decisions/ADR-0009-headless-capability-layers.md) | The optional presentation part and the headless surface |
| [ADR-0010 — Documentation style](https://github.com/nuxt-layers/architecture-rules/blob/3436b1cc2a33401a7c3f08d5bc9ee9fe11ea93d2/docs/decisions/ADR-0010-documentation-style.md) | Root files, *In short* lines, British spelling |
| [ADR-0011 — Shared rich text and configurable copy](https://github.com/nuxt-layers/architecture-rules/blob/3436b1cc2a33401a7c3f08d5bc9ee9fe11ea93d2/docs/decisions/ADR-0011-shared-rich-text-and-configurable-copy.md) | Configurable message catalogue for the pages |
| [ADR-0012 — Trivial composition](https://github.com/nuxt-layers/architecture-rules/blob/3436b1cc2a33401a7c3f08d5bc9ee9fe11ea93d2/docs/decisions/ADR-0012-trivial-composition.md) | `CONTRACT.md`, the shared port shapes and `examples/minimal-host` |
| [ADR-0013 — Development toolchain baseline](https://github.com/nuxt-layers/architecture-rules/blob/3436b1cc2a33401a7c3f08d5bc9ee9fe11ea93d2/docs/decisions/ADR-0013-development-toolchain-baseline.md) | pnpm, Node.js and pinned CI actions |
