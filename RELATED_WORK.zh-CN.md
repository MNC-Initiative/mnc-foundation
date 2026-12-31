# 前人研究目录（初始版）

[English](RELATED_WORK.md) · **简体中文**

**目的：** 记录相关前人工作，确保 MNC 在其基础上继续发展并尊重原创贡献者。

**状态：** 初始目录，并非系统性文献综述。正式引用前应核对原始来源。以下描述保持简要，不重复未经独立核实的性能指标或优先权主张。

## Minecraft 计算与 EDA

### PERSHING
研究在 Minecraft 中自动进行数字电路布局与布线。

- 论文：https://www.ocf.berkeley.edu/~qmn/assets/nguyen_pershing_2016.pdf
- 相关性：较早将传统逻辑网表与 Minecraft 自动电路布局联系起来的工作。

### DEWEY
研究改进 Minecraft 红石电路的自动布局与布线。

- 论文：https://sigtbd.csail.mit.edu/pubs/2018/sigtbd18-paper-3.pdf
- 相关性：Minecraft EDA 和物理设计方面的前人工作。

## Minecraft 神经网络与 AI

### Yannic Kilcher — Minecraft Neural Network
- 仓库：https://github.com/yk/minecraft-neural-network
- 相关性：模拟红石神经网络实验，包括与训练相关的机制。引用具体细节前应检查仓库记录的版本和环境。

### StochasticNet
- 仓库：https://github.com/leamoon/StochasticNet
- 相关性：在 Minecraft 中采用随机计算实现卷积神经网络。

### MattBatWings — Redstone Neural Network
- 视频：https://www.youtube.com/watch?v=DQ0lCm0J3PM
- 相关性：将训练后的神经网络数字识别流程部署到红石中。准确率和运行时间应视为作者报告数据，除非得到独立复现。

### CraftGPT
- 仓库：https://github.com/sammyuri/craftgpt
- 相关性：在 Minecraft 中实现小型 Transformer 语言模型，可用于研究量化推理、模型部署和大型红石计算。

## 相关计算理论

以下不是 Minecraft 项目，而是相关理论基础。

### 非传统计算
- Stepney, Susan. “Programming Unconventional Computers”（2012）。
- https://www.mdpi.com/1099-4300/14/10/1939
- 相关性：传统计算机之外的编程模型和计算基底。

### 计算模型与基底协同设计
- Stepney, Susan. “Co-designing the computational model and the computing substrate”（2019）。
- 相关性：根据计算基底的自然行为设计算法和体系结构。正式引用前应核对出版记录和完整引用信息。

### 热带几何与神经网络
- “The Tropical Geometry of Deep Neural Networks”（ICML 2018）。
- https://proceedings.mlr.press/v80/zhang18i.html
- 相关性：分段线性神经网络与热带几何之间的数学联系。

## 如何扩展本目录

每个新增条目应记录：

- 原始标题和创作者；
- 发表或发布日期；
- 原始论文、仓库、视频或世界存档；
- Minecraft 版本类型和版本号；
- 计算是在原版、Mod、插件环境中进行，还是由外部软件模拟；
- 哪些计算在游戏内完成，哪些训练或准备工作在外部完成；
- 主要贡献和局限性；
- 是否得到独立复现；
- 核对日期。

不要因为本目录没有某项工作，就推断它是原创。任何首创或优先权主张都需要系统性前人研究检索。

**语言说明：** 本中文版本为英文前人研究目录的非正式翻译。
