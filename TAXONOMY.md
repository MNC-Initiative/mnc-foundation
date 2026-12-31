# MNC Research Taxonomy

[English](TAXONOMY.md) · [简体中文](TAXONOMY.zh-CN.md)

**Status:** Working taxonomy v0.1. This is a proposed classification for the initiative, not an established academic standard.

## 1. Research domains

### A. Signal and Logic Computing
Redstone signal strengths, signal propagation, comparators, logic, arithmetic, multi-level encoding, timing, and circuit design.

### B. State and Memory Computing
Block states, inventories, containers, item state, registers, memory abstractions, persistence, and read/write behavior.

### C. Event Computing
Block updates, scheduled ticks, update order, quasi-connectivity, BUD/CUD behavior, event propagation, and event-driven computation.

### D. Spatial and Mechanical Computing
Three-dimensional topology, routing, moving structures, piston mechanisms, mechanical state transitions, spatially encoded information, and reconfigurable structures.

### E. Communication and Distributed Systems
Signal transport, wireless mechanisms, inter-module protocols, synchronization, distributed control, and cross-region communication.

### F. Computing Architecture and EDA
ALUs, CPUs, accelerators, memory hierarchies, dataflow, systolic arrays, compilers, synthesis, placement, routing, timing analysis, and verification.

### G. Native Algorithms and AI
Algorithms designed around Minecraft mechanics; morphological, max-plus, lattice-based, event-driven, or other substrate-aware models; machine learning and AI hardware.

### H. Automation and Applied Systems
Factories, logistics, item routing, scheduling, control systems, technical contraptions, and other applied systems where computation or information processing is a meaningful design element.

## 2. Development approach classification

The following T1–T4 labels describe how a project relates to its computational substrate. They are not a ranking of quality.

| Label | Name | Definition |
|---|---|---|
| T1 | Direct port | Conventional algorithms or architectures are reproduced in Minecraft with limited changes to their computational model. |
| T2 | Substrate adaptation | The task or core model is retained, but implementation is redesigned to exploit Minecraft mechanics. |
| T3 | Native algorithm | The algorithm or computational model is defined around operations and dynamics native to Minecraft. |
| T4 | Paradigm discovery | A method, tool, or agent searches for new computational primitives, algorithms, or architectures from the substrate's rules. |

A project can contain T1, T2, T3, and T4 components. Classify individual contributions or project stages rather than assigning a permanent label to a person or team.

## 3. Evidence labels

To prevent overclaiming, reports should use explicit evidence labels:

- **Concept:** proposed but not yet implemented.
- **Simulated:** tested in a software model.
- **In-game tested:** tested in a Minecraft instance; environment must be stated.
- **Vanilla verified:** tested in an identified unmodified game environment.
- **Modded verified:** tested with named mods, plugins, or server modifications.
- **Replicated:** independently reproduced by another party using published artifacts.
- **Deprecated / version-specific:** no longer supported or dependent on a specified version or exploit.

## 4. What qualifies as an MNC research project?

A project is a strong fit when it meaningfully studies or implements one or more of:

- computation or decision-making;
- information representation, storage, or transmission;
- event or resource scheduling;
- computational architecture;
- algorithms based on Minecraft mechanics;
- automated design, testing, or verification of computational systems.

A large or impressive build may be an MNC application or showcase without being novel research. The distinction should be made respectfully and transparently.

## 5. Reporting template

Every substantial project should document:

1. Research question and intended function.
2. Minecraft edition and exact version.
3. Vanilla, modded, plugin, or server environment.
4. Computational model and assumptions.
5. Build schematic, world download, source code, or construction instructions where shareable.
6. Test vectors and expected outputs.
7. Measurement procedure and boundaries.
8. Results, limitations, and known failure cases.
9. Related work and attribution.
10. Reproduction instructions.
