# MNC Initiative

[English](README.md) · [简体中文](README.zh-CN.md)

**Minecraft-Native Computing — an independent, open research initiative**

MNC Initiative explores how computation, information processing, and engineered systems can be built from the native mechanics of Minecraft—and what can be learned by designing for a computational substrate rather than simply porting conventional computers into a game.

> **Status:** Early-stage research initiative. Definitions, scope, governance, and technical classifications in this repository are provisional and open to review.

## Mission

To document, formalize, experiment with, and advance computational systems based on Minecraft mechanics, while distinguishing native approaches from conventional designs ported or adapted to the game.

We bring together builders, redstone engineers, programmers, computer-architecture enthusiasts, and researchers to create reproducible experiments, reusable tools, and shared technical knowledge.

## What belongs here?

MNC focuses on systems that meaningfully process, store, transmit, schedule, or transform information through Minecraft mechanics.

Research areas include:

- **Signal and logic computing:** redstone signals, comparators, multi-level signals, arithmetic, logic, and circuits.
- **State and memory computing:** block states, containers, item state, storage, registers, and stateful systems.
- **Event computing:** block updates, scheduled ticks, quasi-connectivity, update order, and event-driven systems.
- **Spatial and mechanical computing:** topology, routing, moving structures, pistons, and spatially encoded processes.
- **Computing architecture and EDA:** processors, accelerators, memory systems, compilers, placement, routing, and verification.
- **Native algorithms and AI:** algorithms designed around Minecraft mechanics, including—but not limited to—machine learning.
- **Applied systems:** automation, logistics, factories, technical contraptions, and distributed control where computation is a meaningful part of the design.

Ordinary builds and impressive machines are welcome in community showcases. A project presented as **research** should additionally state its question, method, evidence, limitations, and reproducibility information.

## A working classification of implementation approaches

This is a proposed MNC taxonomy, not an established academic standard:

| Level | Approach | Description |
|---|---|---|
| T1 | Direct port | Conventional algorithms or architectures are reproduced in Minecraft. |
| T2 | Substrate adaptation | Conventional computational models are adapted to exploit Minecraft mechanics. |
| T3 | Native algorithm | The algorithm or computational model is designed around Minecraft's native operations and dynamics. |
| T4 | Paradigm discovery | Methods or agents search for new computational primitives, algorithms, or architectures from the substrate's rules. |

A project may contain several levels. These labels describe a project's methods, not its quality or importance.

## Research principles

1. **Reproducibility:** publish version, edition, server/software environment, settings, build files or world downloads where possible, test vectors, and measurement procedures.
2. **Clear provenance:** distinguish original contributions, prior work, adaptations, and unverified claims.
3. **Fair comparisons:** compare equivalent tasks and report accuracy, latency, throughput, footprint, resource use, and environmental conditions as applicable.
4. **Version awareness:** distinguish vanilla mechanics from mods, plugins, server optimizations, snapshots, and version-specific exploits.
5. **No inflated claims:** do not call a result first, world-record, or independently verified without adequate evidence.
6. **Open collaboration:** welcome criticism, replication, improvements, and negative results.

## Getting involved

- Read [CONTRIBUTING.md](CONTRIBUTING.md).
- Review [TAXONOMY.md](TAXONOMY.md) and [ROADMAP.md](ROADMAP.md).
- Open an Issue for a proposal, question, replication, or research lead.
- Submit a Pull Request for documentation, code, experiments, or corrections.

## Current status

This repository is the initial foundation for the MNC Initiative. It does not yet represent a formal academic society, standards body, university program, or registered nonprofit.

Project-specific performance claims should be treated as project-reported until the relevant schematics, test vectors, logs, environment details, and independent replications are archived.

## Independence and trademark notice

MNC Initiative is an independent community research project. It is not affiliated with, endorsed by, or sponsored by Mojang Studios or Microsoft. Minecraft is a trademark of Microsoft Corporation. Any use of the Minecraft name is descriptive and does not imply official affiliation.

## Policies and contribution

- [LICENSE](LICENSE) and [LICENSE-DECISION.md](LICENSE-DECISION.md) — CC BY-SA 4.0 scope and exclusions
- [LICENSE.zh-CN.md](LICENSE.zh-CN.md) — Chinese license summary
- [CONTRIBUTION_POLICY.md](CONTRIBUTION_POLICY.md) — No-CLA and contributor rights
- [AI_CONTRIBUTION_POLICY.md](AI_CONTRIBUTION_POLICY.md) — AI-assisted contributions
- [CONTRIBUTION_POLICY.md](CONTRIBUTION_POLICY.md) — No-CLA and contributor rights
- [docs/templates/EXPERIMENT_REPORT_TEMPLATE.md](docs/templates/EXPERIMENT_REPORT_TEMPLATE.md) — experiment report template
- [docs/templates/RESEARCH_PROPOSAL_TEMPLATE.md](docs/templates/RESEARCH_PROPOSAL_TEMPLATE.md) — research proposal template
- [DCO](DCO) — official DCO 1.1 text for future DCO-enabled software repositories

## Repository map

- [ORG_PROFILE_DRAFT.md](ORG_PROFILE_DRAFT.md) — copy-ready GitHub organization profile
- [LABELS.md](LABELS.md) — suggested issue labels

Chinese translations are available for the core documents: MANIFESTO.zh-CN.md, CHARTER.zh-CN.md, TAXONOMY.zh-CN.md, GOVERNANCE.zh-CN.md, CONTRIBUTING.zh-CN.md, CODE_OF_CONDUCT.zh-CN.md, AUTHORSHIP.zh-CN.md, ROADMAP.zh-CN.md, RELATED_WORK.zh-CN.md, LICENSE-DECISION.zh-CN.md, CONTRIBUTION_POLICY.zh-CN.md, and AI_CONTRIBUTION_POLICY.zh-CN.md.


- [MANIFESTO.md](MANIFESTO.md) — purpose and principles
- [CHARTER.md](CHARTER.md) — provisional governance
- [TAXONOMY.md](TAXONOMY.md) — research areas and T1–T4 classification
- [RELATED_WORK.md](RELATED_WORK.md) — starter bibliography and prior-art notes
- [ROADMAP.md](ROADMAP.md) — initial development plan
- [GOVERNANCE.md](GOVERNANCE.md) — roles and decision-making
- [CONTRIBUTING.md](CONTRIBUTING.md) — how to participate
- [AUTHORSHIP.md](AUTHORSHIP.md) — attribution and authorship principles
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) — community expectations
- [CONTRIBUTION_POLICY.md](CONTRIBUTION_POLICY.md) — contributor rights and No-CLA policy
- [AI_CONTRIBUTION_POLICY.md](AI_CONTRIBUTION_POLICY.md) — AI contribution rules
- [LICENSE-DECISION.md](LICENSE-DECISION.md) — licensing scope and exclusions
- [LICENSE](LICENSE) — CC BY-SA 4.0 notice

---

*The initiative is young. Its scope and standards should be improved through evidence, transparent discussion, and contributions from the wider technical Minecraft community.*
