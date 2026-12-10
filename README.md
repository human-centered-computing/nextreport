# NextReport

**NextLife module.**

**Read in:** [English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

![NextReport: Prepares privacy-aware reports](assets/module-cover.webp)

## Role in NextLife

Reports approved findings while protecting private details.

### Scope and safeguards

Use authorized sources and identify the reporting period and limits. Publish only approved information, at a level suitable for its audience.

## Related modules

- [NextAgora](https://github.com/human-centered-computing/nextagora/blob/main/README.md) · Open place to debate, test and improve ideas before planning.
- [NextAudit](https://github.com/human-centered-computing/nextaudit/blob/main/README.md) · Independently checks evidence and exact revisions; it does not decide approvals.
- [NextResult](https://github.com/human-centered-computing/nextresult/blob/main/README.md) · Assesses benefits and harms to people using feedback and other evidence.

## Existing documentation

> This private repository is initialized from the Framework specification. Implementation, release and operational readiness require separate review. The original Framework material and history are preserved.
>
> [Source specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextReport/README.md) · [Planning and analysis](https://github.com/human-centered-computing/nextroadmap/tree/main/NextReport)

> **Localization standard:** English is the canonical, default and fallback language; German, Turkish and Arabic are required selectable translations. Existing additional languages may be retained. See [HCC policy](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design).

## Module relationships

![NextReport: Prepares privacy-aware reports. Approved summaries.](assets/module-relationships.en.svg)

## Repository and module dependencies

- **Independent product repository:** [NextReport](https://github.com/human-centered-computing/nextreport)
- [Framework repository catalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.md)

**Related modules and repositories (design references; not proof of runtime integration):**

- [NextView](https://github.com/human-centered-computing/nextview) · [Framework specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextView/README.md)
- [NextData](https://github.com/human-centered-computing/nextdata) · [Framework specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextData/README.md)
- [NextResult](https://github.com/human-centered-computing/nextresult) · [Framework specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextResult/README.md)
- [NextAudit](https://github.com/human-centered-computing/nextaudit) · [Framework specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextAudit/README.md)

## Purpose

NextReport is the NextLife application workspace for operational reports, analytics outputs, and exportable summaries.

## Design and acceptance criteria (proposed)

Specify report provenance, time ranges, permissions and uncertainty. Operational metrics alone do not establish human benefit; link impact evaluation to NextResult.

## Architecture

Application-specific configuration, interfaces, and integrations belong here. Shared open-source Core components should remain independently versioned and be referenced through the central [Core catalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md), rather than copied into this module.

## Existing work

The personal NextLife repository contains an [existing NextReport app workspace](https://github.com/muratdelen/NextLife/tree/main/apps/NextReport). It is a reference for later assessment and migration; **its source code and configuration have not been copied here**. Review dependencies, licenses, privacy, and secrets before any migration.

**Status:** Documentation scaffold only; this repository does not yet contain the migrated application implementation.
