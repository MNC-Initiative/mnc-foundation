# MNC Initiative Manifesto

[English](MANIFESTO.md) · [简体中文](MANIFESTO.zh-CN.md)

## Minecraft as a computational substrate

Minecraft is usually treated as a game in which players build machines. MNC Initiative takes a complementary view: Minecraft is also a rule-governed computational environment with state, signals, events, spatial relationships, storage mechanisms, and execution constraints.

The central question is not only:

> How can a conventional computer or algorithm be reproduced in Minecraft?

It is also:

> What kinds of computation are natural in Minecraft, and what algorithms and architectures become possible when we design around those mechanics from the beginning?

## What we mean by Minecraft-Native Computing

**Minecraft-Native Computing** is a proposed research framing for the study and engineering of computational systems that use Minecraft's own mechanics as an essential part of their computational substrate.

A system may use one or more of the following:

- signal strengths and signal propagation;
- block and entity state;
- inventories and other stateful game objects;
- block updates and scheduled events;
- spatial topology and mechanical movement;
- chunk and simulation scheduling;
- interactions among these mechanisms.

The term does not imply that every Minecraft build is a new computing paradigm. It identifies a research perspective: study the substrate, formalize its behavior, and design computational models that fit it.

## Three complementary modes of work

1. **Porting:** bring an existing algorithm or architecture into Minecraft.
2. **Substrate-aware adaptation:** preserve the task or computational model while changing the implementation to exploit Minecraft mechanics.
3. **Native design:** define algorithms and architectures from the operations and dynamics available in Minecraft.

All three are legitimate engineering activities. Native design is not automatically superior; claims of advantage must be demonstrated against fair baselines.

## Principles

### 1. Understand the substrate
Document the exact game version, edition, mechanics, update rules, and execution environment before making performance claims.

### 2. Separate model from implementation
Specify what a system computes independently of how its Minecraft build implements it.

### 3. Measure, do not merely demonstrate
A video is useful evidence of behavior, but rigorous claims also need test vectors, measurement methods, environment details, and reproducible artifacts.

### 4. Preserve prior art
Credit original creators, distinguish rediscovery from new work, and record the provenance of ideas and designs.

### 5. Treat failures as results
Document failed designs, edge cases, version incompatibilities, and negative results.

### 6. Keep the work portable where possible
Separate Minecraft-specific backends from reusable mathematics, algorithms, simulators, compilers, and optimization tools.

### 7. Welcome multiple disciplines
MNC is not limited to neural networks. It includes logic, computer architecture, memory, communication, event systems, automation, mechanical systems, and computational design.

## What MNC is not

MNC is not:

- an official Mojang or Microsoft project;
- a claim of ownership over Minecraft or its mechanics;
- a claim that all prior Minecraft computing work belongs to this initiative;
- a promise that Minecraft-specific discoveries will automatically transfer to semiconductor hardware;
- a requirement that every contribution be academically novel.

## Long-term ambition

Build an open, reproducible body of knowledge: computational models, reference designs, benchmarks, software tools, experimental archives, and a community capable of creating and independently validating new Minecraft-based computational systems.
