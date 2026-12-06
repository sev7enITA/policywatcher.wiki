## PolicyWatcher documentation

**SonarQube Cloud** [![Quality Gate status on main](https://sonarcloud.io/api/project_badges/measure?project=sev7enITA_policywatcher&metric=alert_status)](https://sonarcloud.io/dashboard?id=sev7enITA_policywatcher)

**Targeted coverage** [![Codecov coverage for measured modules on main](https://codecov.io/gh/sev7enITA/policywatcher/branch/main/graph/badge.svg)](https://app.codecov.io/gh/sev7enITA/policywatcher/tree/main)

[![OpenSSF Best Practices self-assessment](https://www.bestpractices.dev/projects/13465/badge)](https://www.bestpractices.dev/projects/13465) [![OpenSSF OSPS Baseline status](https://www.bestpractices.dev/projects/13465/baseline)](https://www.bestpractices.dev/en/projects/13465/baseline-1) [![OpenSSF Scorecard score](https://api.scorecard.dev/projects/github.com/sev7enITA/policywatcher/badge)](https://scorecard.dev/viewer/?uri=github.com/sev7enITA/policywatcher)

![PolicyWatcher logo and an illustrated comparison of an earlier and a later policy](https://raw.githubusercontent.com/sev7enITA/policywatcher/main/docs/media/github/policywatcher-comparison.png)

Follow a published policy change back to its source, trace how the stable scanner collected it, or set up a local copy with sample data.

[Open PolicyWatcher in English](https://policywatcher.online/?lang=en) · [Apri PolicyWatcher in italiano](https://policywatcher.online/?lang=it) · [Local quickstart](https://github.com/sev7enITA/policywatcher/blob/main/QUICKSTART.md)

**GitHub Actions**

[![GitHub Actions build and test workflow](https://github.com/sev7enITA/policywatcher/actions/workflows/quality.yml/badge.svg?branch=main)](https://github.com/sev7enITA/policywatcher/actions/workflows/quality.yml) [![CodeQL analysis](https://github.com/sev7enITA/policywatcher/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/sev7enITA/policywatcher/actions/workflows/codeql.yml) [![Targeted reliability coverage workflow](https://github.com/sev7enITA/policywatcher/actions/workflows/coverage.yml/badge.svg?branch=main)](https://github.com/sev7enITA/policywatcher/actions/workflows/coverage.yml) [![Pull request controls](https://github.com/sev7enITA/policywatcher/actions/workflows/pr-controls.yml/badge.svg?event=pull_request)](https://github.com/sev7enITA/policywatcher/actions/workflows/pr-controls.yml)

[![Client compatibility](https://github.com/sev7enITA/policywatcher/actions/workflows/client-compatibility.yml/badge.svg?branch=main)](https://github.com/sev7enITA/policywatcher/actions/workflows/client-compatibility.yml) [![Local demo smoke](https://github.com/sev7enITA/policywatcher/actions/workflows/local-demo.yml/badge.svg)](https://github.com/sev7enITA/policywatcher/actions/workflows/local-demo.yml) [![OpenSSF Scorecard workflow](https://github.com/sev7enITA/policywatcher/actions/workflows/scorecard.yml/badge.svg?branch=main)](https://github.com/sev7enITA/policywatcher/actions/workflows/scorecard.yml) [![SonarQube analysis workflow](https://github.com/sev7enITA/policywatcher/actions/workflows/sonar.yml/badge.svg?branch=main)](https://github.com/sev7enITA/policywatcher/actions/workflows/sonar.yml)

**Project and releases**

[![Live demo policywatcher.online](https://img.shields.io/badge/Live%20demo-policywatcher.online-6366f1)](https://policywatcher.online) [![Repository licence](https://img.shields.io/github/license/sev7enITA/policywatcher?label=license)](https://github.com/sev7enITA/policywatcher/blob/main/LICENSE) [![Web package version](https://img.shields.io/github/package-json/v/sev7enITA/policywatcher?label=web)](https://github.com/sev7enITA/policywatcher/blob/main/CHANGELOG.md) [![Browser extension version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsev7enITA%2Fpolicywatcher%2Fmain%2Fbrowser-extension%2Fmanifest.json&query=%24.version_name&label=Browser%20extension&color=b45309)](https://github.com/sev7enITA/policywatcher/blob/main/browser-extension/manifest.json)

[![Next.js version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsev7enITA%2Fpolicywatcher%2Fmain%2Fpackage.json&query=%24.dependencies.next&label=Next.js&color=222222)](https://github.com/sev7enITA/policywatcher/blob/main/package.json) [![React version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsev7enITA%2Fpolicywatcher%2Fmain%2Fpackage.json&query=%24.dependencies.react&label=React&color=087ea4)](https://github.com/sev7enITA/policywatcher/blob/main/package.json) [![TypeScript version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsev7enITA%2Fpolicywatcher%2Fmain%2Fpackage-lock.json&query=%24.packages%5B%27node_modules%2Ftypescript%27%5D.version&label=TypeScript&color=3178c6)](https://github.com/sev7enITA/policywatcher/blob/main/package-lock.json) [![Gemini 2.5 Flash](https://img.shields.io/badge/Gemini-2.5%20Flash-4285f4)](https://github.com/sev7enITA/policywatcher/blob/main/src/lib/gemini.ts)

[SonarQube metrics](#sonarqube-metrics) · [Badges to work towards](#badges-to-work-towards)

### Read a change

Start in [Policy Briefing](https://policywatcher.online/briefing?lang=en) and select a service or topic. Open a published comparison, read both versions of the passage and follow the publisher’s link. The [[Confidence Methodology]] explains how to interpret the evidence when coverage is incomplete.

### Find a guide

| Your task | Guides |
| --- | --- |
| Understand what the public service covers | [[Project Overview]] · [Dashboard user guide](https://github.com/sev7enITA/policywatcher/blob/main/docs/native-dashboard-user-guide.md) · [[Browser Extension Beta]] |
| Trace a record from source to publication | [[Policy Ingestion Pipeline]] · [[Source Completeness Controls]] · [[Dataset QA]] |
| Build against the service | [[System Architecture]] · [[API Reference]] · [Contributing](https://github.com/sev7enITA/policywatcher/blob/main/CONTRIBUTING.md) |
| Run a deployment or administer access | [[Deployment Guide]] · [[VPS Services]] · [[Admin Console]] · [[Security Model]] |
| Evaluate the private research preview | [[Engine 6 Preview]] · [[Workflow Atlas Publication]] · [[Independent Expected Content Inventory]] |

### How to trace the evidence

```mermaid
flowchart TD
    change["Published comparison"] --> passage["Read the changed passage"]
    passage --> versions["Compare earlier and later versions"]
    versions --> source["Open the publisher’s source"]
    versions --> limits["Inspect scope, dates and confidence"]
```

For the scanner’s side of this journey, open [[Policy Ingestion Pipeline]]. For architecture diagrams and the interactive research atlas, open [[Workflow Atlas Publication]]. [Atlas in English](https://policywatcher.online/research/engine-workflow-20261122/index.html) · [Atlante in italiano](https://policywatcher.online/research/engine-workflow-20261122/index-it.html)

## SonarQube metrics

The Quality Gate evaluates new code on `main`. These badges describe the overall code analysed by SonarQube. Coverage reflects the files included in the coverage analysis.

[![Reliability](https://sonarcloud.io/api/project_badges/measure?project=sev7enITA_policywatcher&metric=reliability_rating)](https://sonarcloud.io/component_measures?id=sev7enITA_policywatcher&metric=reliability_rating&view=list) [![Security](https://sonarcloud.io/api/project_badges/measure?project=sev7enITA_policywatcher&metric=security_rating)](https://sonarcloud.io/component_measures?id=sev7enITA_policywatcher&metric=security_rating&view=list) [![Maintainability](https://sonarcloud.io/api/project_badges/measure?project=sev7enITA_policywatcher&metric=sqale_rating)](https://sonarcloud.io/component_measures?id=sev7enITA_policywatcher&metric=sqale_rating&view=list) [![Coverage](https://sonarcloud.io/api/project_badges/measure?project=sev7enITA_policywatcher&metric=coverage)](https://sonarcloud.io/component_measures?id=sev7enITA_policywatcher&metric=coverage&view=list) [![Duplicated lines](https://sonarcloud.io/api/project_badges/measure?project=sev7enITA_policywatcher&metric=duplicated_lines_density)](https://sonarcloud.io/component_measures?id=sev7enITA_policywatcher&metric=duplicated_lines_density&view=list)

[![Bugs](https://sonarcloud.io/api/project_badges/measure?project=sev7enITA_policywatcher&metric=bugs)](https://sonarcloud.io/component_measures?id=sev7enITA_policywatcher&metric=bugs&view=list) [![Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=sev7enITA_policywatcher&metric=vulnerabilities)](https://sonarcloud.io/component_measures?id=sev7enITA_policywatcher&metric=vulnerabilities&view=list) [![Code smells](https://sonarcloud.io/api/project_badges/measure?project=sev7enITA_policywatcher&metric=code_smells)](https://sonarcloud.io/component_measures?id=sev7enITA_policywatcher&metric=code_smells&view=list) [![Technical debt](https://sonarcloud.io/api/project_badges/measure?project=sev7enITA_policywatcher&metric=sqale_index)](https://sonarcloud.io/component_measures?id=sev7enITA_policywatcher&metric=sqale_index&view=list) [![Lines of code](https://sonarcloud.io/api/project_badges/measure?project=sev7enITA_policywatcher&metric=ncloc)](https://sonarcloud.io/component_measures?id=sev7enITA_policywatcher&metric=ncloc&view=list)

## Badges to work towards

[OpenSSF evidence and open requirements](https://github.com/sev7enITA/policywatcher/blob/main/docs/openssf-assessment.md)

| Target | Next step for PolicyWatcher |
| --- | --- |
| [OpenSSF Best Practices Silver](https://www.bestpractices.dev/en/projects/13465/silver) | The six software packages in [v5.6.0](https://github.com/sev7enITA/policywatcher/releases/tag/v5.6.0) have verified release signatures. Follow the [remaining Silver criteria](https://github.com/sev7enITA/policywatcher/blob/main/docs/openssf-silver-required.md). |
| [OpenSSF Best Practices Gold](https://www.bestpractices.dev/en/projects/13465/gold) | Record independent contributions and reviews. Extend the repeatable extension build check to other release channels. |

### Releases and research history

The public site uses the stable scanner. Engine 6 runs in a separate experimental channel. Its [[Validation and Release Status]] page records which checks were performed and which questions remain open.

[[Release Notes]] · [[Roadmap]] · [[Workflow Consistency Audit]] · [[PolicyAsCode MVP]] · [Dated homepage checkpoints](https://github.com/sev7enITA/policywatcher/wiki/Home-checkpoint-archive) · [Engine 6 video walkthrough](https://github.com/sev7enITA/policywatcher/wiki/Engine-6-Preview#video-walkthrough-1-december-2026)

*Artwork: PolicyWatcher / Fabrizio Degni.*
