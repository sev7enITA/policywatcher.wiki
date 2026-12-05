![PolicyWatcher logo and an illustrated comparison of an earlier and a later policy](https://raw.githubusercontent.com/sev7enITA/policywatcher/main/docs/media/github/policywatcher-comparison.png)

## PolicyWatcher documentation

Follow a published policy change back to its source, trace how the stable scanner collected it, or set up a local copy with sample data.

[Open PolicyWatcher in English](https://policywatcher.online/?lang=en) · [Apri PolicyWatcher in italiano](https://policywatcher.online/?lang=it) · [Local quickstart](https://github.com/sev7enITA/policywatcher/blob/main/QUICKSTART.md)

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

### Releases and research history

The public site uses the stable scanner. Engine 6 runs in a separate experimental channel. Its [[Validation and Release Status]] page records which checks were performed and which questions remain open.

[[Release Notes]] · [[Roadmap]] · [[Workflow Consistency Audit]] · [[PolicyAsCode MVP]] · [Dated homepage checkpoints](https://github.com/sev7enITA/policywatcher/wiki/Home-checkpoint-archive) · [Engine 6 video walkthrough](https://github.com/sev7enITA/policywatcher/wiki/Engine-6-Preview#video-walkthrough-1-december-2026)

*Artwork: PolicyWatcher / Fabrizio Degni.*
