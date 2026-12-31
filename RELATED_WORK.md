# Related Work — Starter Catalogue

[English](RELATED_WORK.md) · [简体中文](RELATED_WORK.zh-CN.md)

**Purpose:** Record relevant prior work so MNC can build on it accurately and credit original creators.

**Status:** Starter list, not a systematic literature review. Entries should be checked against original sources before being cited in formal publications. Descriptions below are deliberately brief; project metrics and priority claims are not repeated unless independently documented.

## Minecraft computing and EDA

### PERSHING
Research on automated placement and routing of digital circuits in Minecraft.

- Paper: https://www.ocf.berkeley.edu/~qmn/assets/nguyen_pershing_2016.pdf
- Relevance: early work connecting conventional logic netlists and automated Minecraft circuit layout.

### DEWEY
Research on improving automated redstone circuit layout and routing.

- Paper: https://sigtbd.csail.mit.edu/pubs/2018/sigtbd18-paper-3.pdf
- Relevance: prior art for Minecraft-oriented EDA and physical design.

## Neural networks and AI in Minecraft

### Yannic Kilcher — Minecraft Neural Network
- Repository: https://github.com/yk/minecraft-neural-network
- Relevance: analog redstone neural-network experiments, including training-related mechanisms. Study the repository and its documented version/environment before making detailed claims.

### StochasticNet
- Repository: https://github.com/leamoon/StochasticNet
- Relevance: stochastic-computing approach to a convolutional neural network in Minecraft.

### MattBatWings — Redstone Neural Network
- Video: https://www.youtube.com/watch?v=DQ0lCm0J3PM
- Relevance: a redstone implementation of a trained neural-network digit-recognition pipeline. Treat reported accuracy and runtime as author-reported unless independently reproduced.

### CraftGPT
- Repository: https://github.com/sammyuri/craftgpt
- Relevance: a Minecraft implementation of a small Transformer-based language model. Useful prior art for quantized inference, model deployment, and large-scale redstone computing.

## Related computational theory

These are not Minecraft projects, but they provide relevant theoretical foundations.

### Unconventional computing
- Stepney, Susan. “Programming Unconventional Computers” (2012).
- https://www.mdpi.com/1099-4300/14/10/1939
- Relevance: programming models and computational substrates beyond conventional computers.

### Substrate and model co-design
- Stepney, Susan. “Co-designing the computational model and the computing substrate” (2019).
- Relevance: a useful framing for designing algorithms and architectures around a substrate's natural behavior. Verify the publication record and exact citation details before formal use.

### Tropical geometry and neural networks
- “The Tropical Geometry of Deep Neural Networks” (ICML 2018).
- https://proceedings.mlr.press/v80/zhang18i.html
- Relevance: mathematical connections between piecewise-linear neural networks and tropical geometry.

## How to extend this catalogue

For every new entry, record:

- Original title and creator(s).
- Publication or release date.
- Original paper, repository, video, or world download.
- Minecraft edition and version.
- Whether computation is vanilla, modded, plugin-assisted, or externally simulated.
- What is computed in-game versus trained or prepared externally.
- Main contribution and limitations.
- Whether the result has been independently replicated.
- Date the entry was checked.

Do not infer novelty from absence in this starter list. A systematic prior-art review is required before making priority or first-of-its-kind claims.
