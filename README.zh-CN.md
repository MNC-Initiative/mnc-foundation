# MNC Initiative

[English](README.md) · **简体中文**

**Minecraft-Native Computing｜一个独立、开放的研究计划**

MNC Initiative 探索如何利用 Minecraft 自身的游戏机制构建计算、信息处理与工程系统，并研究：如果不只是把传统计算机搬进游戏，而是从计算基底本身出发设计，能够形成哪些计算模型、算法与体系结构？

> **项目状态：** 早期研究计划。本文档中的定义、范围、治理安排和技术分类均为工作草案，欢迎社区讨论与修订。

## 使命

记录、形式化研究、实验并推进基于 Minecraft 机制的计算系统，同时区分直接移植到游戏中的传统设计、针对游戏机制进行适配的设计，以及从 Minecraft 原生机制出发设计的算法与架构。

我们希望连接红石工程师、技术 Minecraft 玩家、程序员、计算机体系结构爱好者和研究者，共同建立可复现的实验、可复用的工具与共享技术知识。

## 研究范围

MNC 关注通过 Minecraft 机制对信息进行处理、存储、传输、调度或变换的系统。

主要研究方向包括：

- **信号与逻辑计算：** 红石信号、比较器、多级信号、算术、逻辑与电路。
- **状态与存储计算：** 方块状态、容器、物品状态、存储器、寄存器及有状态系统。
- **事件计算：** 方块更新、计划刻、准连接（QC）、更新顺序及事件驱动系统。
- **空间与机械计算：** 三维拓扑、路由、移动结构、活塞及空间编码过程。
- **计算机体系结构与 EDA：** 处理器、加速器、存储系统、编译器、综合、布局、布线与验证。
- **原生算法与 AI：** 围绕 Minecraft 机制设计的算法，包括但不限于机器学习。
- **应用系统：** 自动化、物流、工厂、技术装置及具有明确计算或信息处理功能的分布式控制系统。

普通作品和大型工程也欢迎在社区展示。但若将一个项目作为**研究成果**发布，应同时说明研究问题、方法、证据、局限性和复现信息。

## 工作方法分类

以下 T1–T4 是 MNC 提出的工作分类草案，并非既有的学术标准，也不是对项目质量的排名。

| 等级 | 类型 | 定义 |
|---|---|---|
| T1 | 直接移植 | 将传统算法或体系结构以较少的计算模型改动复现到 Minecraft 中。 |
| T2 | 计算基底适配 | 保留原有任务或核心计算模型，但重新设计实现方式，以利用 Minecraft 的机制。 |
| T3 | 原生算法 | 直接围绕 Minecraft 原生运算与动态机制定义算法或计算模型。 |
| T4 | 范式发现 | 通过方法、工具或智能体，从 Minecraft 规则中搜索新的计算原语、算法或体系结构。 |

一个项目可以同时包含多个等级。分类对象应是具体方法或项目阶段，而不是给某个人或团队永久贴标签。

## 研究原则

1. **可复现：** 尽可能公开游戏版本、版本类型、服务端与软件环境、设置、蓝图或世界存档、测试向量和测量方法。
2. **来源清晰：** 区分原创贡献、前人工作、改编设计和未经验证的主张。
3. **公平比较：** 在任务可比的前提下，报告准确率、延迟、吞吐量、占地、资源消耗及环境条件。
4. **尊重版本差异：** 区分原版机制、Mod、插件、服务端优化、快照版本和特定版本漏洞。
5. **避免夸大：** 没有充分证据时，不宣称首创、世界纪录或独立验证。
6. **开放协作：** 欢迎批评、复现、改进和负面实验结果。

## 如何参与

- 阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。
- 查看 [TAXONOMY.md](TAXONOMY.md) 和 [ROADMAP.md](ROADMAP.md)。
- 通过 GitHub Issue 提交研究提案、问题、复现实验或相关资料。
- 通过 Pull Request 提交文档、代码、实验和修订。

## 当前状态

本仓库是 MNC Initiative 的初始基础文件库。目前它不是正式学术学会、标准组织、大学课程项目或注册非营利组织。

在相关蓝图、测试向量、日志、环境信息和独立复现材料归档之前，具体项目的性能数据应标记为项目方报告的数据，而非独立验证结果。

## 独立性与商标声明

MNC Initiative 是独立的社区研究计划，与 Mojang Studios 或 Microsoft 没有隶属、认可或赞助关系。Minecraft 是 Microsoft Corporation 的商标。本文对 Minecraft 的提及仅用于描述研究环境，不表示官方关联或认可。

## 许可证与贡献政策

- [LICENSE](LICENSE) 和 [LICENSE.zh-CN.md](LICENSE.zh-CN.md) — CC BY-SA 4.0 许可证说明
- [LICENSE-DECISION.zh-CN.md](LICENSE-DECISION.zh-CN.md) — 授权范围与排除项
- [CONTRIBUTION_POLICY.zh-CN.md](CONTRIBUTION_POLICY.zh-CN.md) — No-CLA 与贡献者权利
- [AI_CONTRIBUTION_POLICY.zh-CN.md](AI_CONTRIBUTION_POLICY.zh-CN.md) — AI 辅助贡献规则
- [docs/templates/EXPERIMENT_REPORT_TEMPLATE.zh-CN.md](docs/templates/EXPERIMENT_REPORT_TEMPLATE.zh-CN.md) — 实验报告模板
- [docs/templates/RESEARCH_PROPOSAL_TEMPLATE.zh-CN.md](docs/templates/RESEARCH_PROPOSAL_TEMPLATE.zh-CN.md) — 研究提案模板
- [DCO](DCO) — 未来启用 DCO 的软件仓库使用的官方 DCO 1.1 文本

## 许可证与贡献政策

- [LICENSE](LICENSE) 和 [LICENSE-DECISION.zh-CN.md](LICENSE-DECISION.zh-CN.md) — CC BY-SA 4.0 范围与排除项
- [CONTRIBUTION_POLICY.zh-CN.md](CONTRIBUTION_POLICY.zh-CN.md) — No-CLA 与贡献者权利
- [AI_CONTRIBUTION_POLICY.zh-CN.md](AI_CONTRIBUTION_POLICY.zh-CN.md) — AI 辅助贡献规则
- [DCO](DCO) — 未来启用 DCO 的软件仓库使用的官方 DCO 1.1 文本

## 仓库导航

- [ORG_PROFILE_DRAFT.md](ORG_PROFILE_DRAFT.md) — GitHub 组织主页文案草案
- [LABELS.md](LABELS.md) — 建议使用的 Issue 标签

- [MANIFESTO.md](MANIFESTO.md) — 研究宣言与原则
- [CHARTER.md](CHARTER.md) — 创立章程（草案）
- [TAXONOMY.md](TAXONOMY.md) — 研究方向与 T1–T4 分类
- [RELATED_WORK.md](RELATED_WORK.md) — 前人研究与参考资料
- [ROADMAP.md](ROADMAP.md) — 初步发展路线
- [GOVERNANCE.md](GOVERNANCE.md) — 角色与决策机制
- [CONTRIBUTING.zh-CN.md](CONTRIBUTING.zh-CN.md) — 参与和贡献方式
- [AUTHORSHIP.zh-CN.md](AUTHORSHIP.zh-CN.md) — 署名与贡献归属原则
- [CODE_OF_CONDUCT.zh-CN.md](CODE_OF_CONDUCT.zh-CN.md) — 社区行为规范
- [CONTRIBUTING.zh-CN.md](CONTRIBUTING.zh-CN.md) — 贡献指南
- [CHARTER.zh-CN.md](CHARTER.zh-CN.md) — 创立章程
- [MANIFESTO.zh-CN.md](MANIFESTO.zh-CN.md) — 研究宣言
- [TAXONOMY.zh-CN.md](TAXONOMY.zh-CN.md) — 研究分类
- [GOVERNANCE.zh-CN.md](GOVERNANCE.zh-CN.md) — 组织治理
- [AUTHORSHIP.zh-CN.md](AUTHORSHIP.zh-CN.md) — 署名政策
- [ROADMAP.zh-CN.md](ROADMAP.zh-CN.md) — 发展路线
- [RELATED_WORK.zh-CN.md](RELATED_WORK.zh-CN.md) — 前人研究目录
- [MANIFESTO.zh-CN.md](MANIFESTO.zh-CN.md) — 研究宣言
- [CHARTER.zh-CN.md](CHARTER.zh-CN.md) — 创立章程
- [TAXONOMY.zh-CN.md](TAXONOMY.zh-CN.md) — 研究分类
- [GOVERNANCE.zh-CN.md](GOVERNANCE.zh-CN.md) — 组织治理
- [ROADMAP.zh-CN.md](ROADMAP.zh-CN.md) — 发展路线
- [RELATED_WORK.zh-CN.md](RELATED_WORK.zh-CN.md) — 前人研究目录

---

*MNC 仍处于早期阶段。我们希望通过证据、透明讨论和技术 Minecraft 社区的共同贡献，持续完善研究范围、术语与标准。*
