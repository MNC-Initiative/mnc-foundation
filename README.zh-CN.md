# MNC Initiative

[English](README.md) · **简体中文**

**Minecraft-Native Computing｜一个独立、开放的研究与工程计划。**

MNC Initiative 探索基于 Minecraft 游戏机制的计算、信息处理、计算机体系结构、自动化和工程系统。我们既研究如何在 Minecraft 中实现传统系统，也研究从 Minecraft 自身机制出发设计算法和体系结构时会出现哪些新的可能性。

> **项目状态：** 早期研究计划。研究范围、分类体系和治理安排均为临时草案，欢迎社区审阅和修订。

## 使命

围绕 Minecraft 计算与工程建立开放、可复现的知识体系，包括计算模型、算法、硬件系统、自动化、工具、基准测试和教育资源。

## 研究方向

- **信号与逻辑计算：** 红石信号、比较器、算术、逻辑和多级编码。
- **状态与存储计算：** 方块状态、物品栏、存储器、寄存器及有状态系统。
- **事件计算：** 方块更新、计划刻、准连接和事件驱动行为。
- **空间与机械计算：** 拓扑、路由、活塞、移动结构和空间编码过程。
- **通信与分布式系统：** 信号传输、同步和分布式控制。
- **计算机体系结构与 EDA：** ALU、CPU、加速器、存储系统、编译器、布局、布线和验证。
- **原生算法与 AI：** 围绕 Minecraft 机制设计的算法，包括机器学习。
- **自动化与应用系统：** 工厂、物流、控制系统，以及信息处理是重要组成部分的技术装置。

一个项目可以是有价值的工程演示，而不必声称具有学术原创性。研究报告应说明研究问题、方法、证据、局限和复现信息。

## 工作方法分类

以下分类是 MNC 提出的工作草案，不是既有学术标准，也不是质量排名。

| 等级 | 类型 | 定义 |
|---|---|---|
| T1 | 直接移植 | 将传统算法或体系结构复现到 Minecraft。 |
| T2 | 计算基底适配 | 保留任务或计算模型，但针对 Minecraft 机制调整实现方式。 |
| T3 | 原生算法 | 围绕 Minecraft 原生运算和动态机制设计算法或计算模型。 |
| T4 | 范式发现 | 从底层规则出发，搜索新的计算原语、算法或体系结构。 |

一个项目可以包含多种方法。分类对象是具体方法或项目阶段，而不是个人。

## 研究原则

1. 可复现并清楚说明测量方法。
2. 准确署名并调查前人工作。
3. 明确说明版本类型、版本号、服务端、Mod 和配置。
4. 区分概念、软件模拟、游戏内测试和独立复现。
5. 透明报告失败情况和局限。
6. 鼓励开放协作和尊重技术审查。

## 如何参与

- 阅读 [CONTRIBUTING.zh-CN.md](CONTRIBUTING.zh-CN.md) 和 [CONTRIBUTION_POLICY.zh-CN.md](CONTRIBUTION_POLICY.zh-CN.md)。
- 使用[研究提案模板](docs/templates/RESEARCH_PROPOSAL_TEMPLATE.zh-CN.md)提出项目。
- 使用[实验报告模板](docs/templates/EXPERIMENT_REPORT_TEMPLATE.zh-CN.md)记录实验。
- 通过 GitHub Issue 提交提案、问题、实验或复现报告。
- 通过 Pull Request 提交文档、代码、实验和修订。

## 核心文件

| 文件 | 用途 |
|---|---|
| [MANIFESTO.zh-CN.md](MANIFESTO.zh-CN.md) | 研究定位与原则 |
| [CHARTER.zh-CN.md](CHARTER.zh-CN.md) | 创立章程（草案） |
| [TAXONOMY.zh-CN.md](TAXONOMY.zh-CN.md) | 研究方向与 T1–T4 分类 |
| [RELATED_WORK.zh-CN.md](RELATED_WORK.zh-CN.md) | 前人研究初始目录 |
| [ROADMAP.zh-CN.md](ROADMAP.zh-CN.md) | 初步发展路线 |
| [GOVERNANCE.zh-CN.md](GOVERNANCE.zh-CN.md) | 角色与决策机制 |
| [AUTHORSHIP.zh-CN.md](AUTHORSHIP.zh-CN.md) | 署名与作者政策 |
| [CODE_OF_CONDUCT.zh-CN.md](CODE_OF_CONDUCT.zh-CN.md) | 社区行为规范 |
| [LICENSE.zh-CN.md](LICENSE.zh-CN.md) / [LICENSE-DECISION.zh-CN.md](LICENSE-DECISION.zh-CN.md) | CC BY-SA 4.0 授权说明 |
| [AI_CONTRIBUTION_POLICY.zh-CN.md](AI_CONTRIBUTION_POLICY.zh-CN.md) | AI 辅助贡献政策 |
| [ORG_PROFILE_DRAFT.md](ORG_PROFILE_DRAFT.md) | GitHub 组织主页文案草案 |
| [LABELS.md](LABELS.md) | 建议使用的 GitHub 标签 |

## 当前状态与独立性

MNC Initiative 是独立的非正式社区研究计划，目前不是注册法律实体、非营利组织、学术学会或标准机构。

本计划与 Mojang Studios 或 Microsoft 没有隶属、认可或赞助关系。Minecraft 是 Microsoft Corporation 的商标。本文对 Minecraft 的提及仅用于描述研究环境，不代表官方关联。

在相关蓝图、测试向量、环境信息、日志和独立复现材料归档之前，具体项目的性能主张应视为项目方报告的数据。

---

*MNC 仍处于早期阶段。我们希望通过证据、透明讨论和技术 Minecraft 社区的共同贡献，持续完善研究范围与标准。*
