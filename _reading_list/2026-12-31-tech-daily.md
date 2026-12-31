---
layout: reading
title: "GPU 内核、MoE 推理与推测解码前沿"
category: tech
tags: [Tech, 多源, 前沿]
date: 2026-12-31
---

# 📰 2026-12-31 · 每日技术速递

> 今日精选 7 篇深度技术文章，覆盖 GPU 内核优化、MoE 推理与压缩、推测解码、强化学习后训练。

---

## 1. AMD MI350X 上用 TLX 内核加速 Muse Spark Open 解码

**来源**：PyTorch  
**链接**：https://pytorch.org/blog/faster-muse-spark-open-decoding-on-amd-mi350x-with-tlx-kernels/  
**标签**：GPU内核 · MoE推理 · 量化 · 推理加速

Meta 与 AMD 联合展示了在 8 张 AMD MI350X（TP8/EP8）上服务 816B 参数、约 42B 激活的 MXFP4 MoE 模型 Muse Spark Open 的内核级优化。团队以 SGLang 1.0.0 的 ROCm 配方为基线，将大部分 GPU 内核替换为基于 Triton 的硬件原生扩展 TLX 所实现的版本，在 batch size 1–64 区间把每 token 输出延迟（TPOT）降低 19%–61%，其中 batch size 1 时降幅达 61%。该工作说明针对特定加速器与低比特量化格式定制内核，仍是大规模 MoE 解码提速的关键路径。

**核心要点**：
- 基线为 SGLang 1.0.0 + TP8/EP8， serving amd/Muse-Spark-Open-816B-A42B-Quark-MXFP4 检查点
- 用 TLX（Meta 的 Triton 硬件原生扩展）重写大部分 GPU kernel，而非改动模型或调度层
- batch size 1–64 下 TPOT 相对基线降低 19%–61%，小 batch 收益最显著

---

## 2. 180B 参数跑在 32GB 内存上：用 Transformers 把 MoE 专家流式加载到极限

**来源**：HuggingFace  
**链接**：https://huggingface.co/blog/moe-expert-streaming  
**标签**：MoE推理 · 专家卸载 · 内存优化 · SSD流式

文章探讨如何在仅有 32GB 内存的本地机器上，用 Transformers 运行总参数约 180B 的 Qwen3.8-Flash-Next MoE 模型。核心做法是将约 121GB 的专家权重按需从 SSD 流式加载（experts_offload），配合 CPU/GPU 协同调度，使 token 生成吞吐达到专用引擎 Strata 的 94% 左右（差距约 6%）。这为消费级硬件上部署超大稀疏模型提供了无需昂贵显存堆叠的可行工程方案。

**核心要点**：
- Qwen3.8-Flash-Next 专家权重约 121GB，远超 32GB Mac 的物理内存
- 通过 experts_offload 从 SSD 按需流式加载专家，避免一次性驻留全部权重
- token 生成性能与 Strata 相差约 6%，验证了纯 Transformers 路径的可用性

---

## 3. 在单张 RTX PRO 6000 上爬山法调优 Inkling 2 Mini 推理

**来源**：HuggingFace  
**链接**：https://huggingface.co/blog/inkling-2-mini-inference-hillclimb  
**标签**：推理调优 · 循环MoE · 推测解码 · 量化

针对 26B 总参数、3B 激活、1M 上下文的循环式 MoE 模型 Inkling 2 Mini（24 层物理层，中间 12 层重复三次，等效 48 层），文章在单张 RTX PRO 6000 上系统性地逐项调参以榨取推理吞吐。模型检查点采用 NVFP4 与 MXFP8 混合量化，并自带 DSpark drafter 用于推测解码；作者记录了吞吐停在约 190 tok/s 的瓶颈、无效尝试以及 vLLM/SGLang 的基准测试陷阱。是一份面向真实部署的推理性能工程实录。

**核心要点**：
- 循环 MoE 结构：24 个物理层，中间 12 层执行 3 次，token 实际经过 48 层
- 混合 NVFP4/MXFP8 量化权重 + 内置 DSpark 推测解码 drafter
- 单卡吞吐约 190 tok/s 即遇到瓶颈，并总结 vLLM/SGLang 评测注意事项

---

## 4. HOPE：用高阶专家协同关系指导 MoE 专家剪枝

**来源**：HuggingFace  
**链接**：https://huggingface.co/blog/amazon/higher-order-pruning-experts  
**标签**：MoE压缩 · 专家剪枝 · 高阶交互 · 显存优化

Amazon 团队指出 MoE 模型的显存瓶颈主要来自常驻的专家 MLP——例如 Qwen3.5-122B 的 48 层中每层 256 个专家，占约 250GB 参数内存的 95%，而每个 token 每层仅激活 8 个。提出的 HOPE（Higher-Order Pruning of Experts）不按单个专家的重要性独立打分，而是识别专家之间的高阶协作/配对关系，按集合剪除冗余专家，在不重新训练、不引入动态加载延迟的前提下压缩模型。

**核心要点**：
- Qwen3.5-122B 专家 MLP 占约 95% 参数内存，单层 256 专家仅激活 8 个
- HOPE 基于专家间的高阶组合关系确定 prune-set，而非逐专家独立重要性排序
- 静态剪枝避免动态 offload 的延迟，且无需重新训练

---

## 5. DaisyRose-27B：以 144 张 H200、18 天冲刺后训练效率

**来源**：HuggingFace  
**链接**：https://huggingface.co/blog/RadixArk/daisyrose-27b-pushing-the-frontier-of-post-trainin  
**标签**：强化学习 · 后训练 · 长程Agent · 训练效率

RadixArk 基于 Qwen3.8-27B 使用 Miles 强化学习框架训练出 DaisyRose-27B，聚焦长程 agent 任务。仅用 1200 条精挑任务、144 张 H200 GPU、18 天，就把 Terminal-Bench 4.1 的 pass@1 从 5.6% 提升至 12.0%；训练会话最长达 1M token，并借助 harness summarization 跨多条轨迹延展上下文。模型保持原架构与 256K 上下文，权重以 BF16/FP8/NVFP4 开放，并推荐搭配 SGLang + DSpark 推测解码部署。

**核心要点**：
- 训练配置：1200 条精策长程任务、144×H200、18 天，Miles RL 后端
- Terminal-Bench 4.1 pass@1 由 5.6% 提升到 12.0%，并带来推理/编码等泛化收益
- 会话最长 1M token，通过 harness summarization 拼接多条轨迹；提供 BF16/FP8/NVFP4 检查点

---

## 6. DSpine2：用混合线性-稀疏上下文与逐层传播扩展推测解码

**来源**：arXiv cs.CL  
**链接**：https://arxiv.org/abs/2612.42290  
**标签**：推测解码 · 混合注意力 · 并行验证 · 服务架构

面向同时结合滑动窗口/稀疏注意力缓存与固定大小循环线性状态的新一代混合基础模型，论文指出并行块推测解码存在两大瓶颈：显存侧，独立的 SWA draft 缓存增加服务开销、妨碍 PD 分离，且在远距离可检索 token 上性能骤降；协同侧，并行 draft 槽位缺乏 trunk 内交互。DSpine2 提出复用目标模型缓存并结合逐层传播机制来协调 draft 与验证，在混合架构上实现可扩展的块级推测解码。

**核心要点**：
- 混合模型 = 稀疏/窗口注意力缓存 + 固定大小循环线性状态
- 独立 SWA draft 缓存带来显存开销、破坏 prefill-decode 分离，远距检索退化明显
- DSpine2 通过共享缓存与 layer-wise propagation 改善多槽并行草稿的协同

---

## 7. 重访循环 Transformer 的推测解码：通用并行 drafter 反而最快

**来源**：arXiv cs.CL  
**链接**：https://arxiv.org/abs/2612.41996  
**标签**：推测解码 · 循环Transformer · 解码加速 · 基准评测

循环 Transformer 重复复用共享层，在最终 pass 之前就会暴露 tentative 预测，直觉上非常适合 loop-aware 的早Draft与验证重叠。作者在多个模型家族、数学与代码任务及不同服务负载下，系统对比了 4 种通用方法与 5 种 loop-aware 基线，结果反直觉：所有测试场景中速度最快的都是最初为常规 Transformer 设计的训练式并行 drafter，即便在重复文本密集的任务上也是如此；逐 token 起草的流水线受顺序依赖限制，高接受率也难以转化为加速。

**核心要点**：
- 对比 4 种通用推测解码方法与 5 种 loop-aware 基线，覆盖数学/代码与服务负载
- 训练式并行 drafter 在所有设置中最快，甚至优于专为循环结构设计的方法
- 逐 token 串行起草受顺序依赖制约，接受率高也不等于端到端加速

---

## 📊 今日速览

| # | 标题摘要 | 来源 | 方向 |
|---|---------|------|------|
| 1 | AMD MI350X 上用 TLX 内核加速 Muse Spark Open 解码 | PyTorch | GPU内核 / MoE推理 |
| 2 | 180B 参数跑在 32GB 内存上：用 Transformers 把 MoE 专家流式加载到极限 | HuggingFace | MoE推理 / 卸载 |
| 3 | 在单张 RTX PRO 6000 上爬山法调优 Inkling 2 Mini 推理 | HuggingFace | 推理调优 / 循环MoE |
| 4 | HOPE：用高阶专家协同关系指导 MoE 专家剪枝 | HuggingFace | MoE压缩 / 剪枝 |
| 5 | DaisyRose-27B：以 144 张 H200、18 天冲刺后训练效率 | HuggingFace | RL后训练 |
| 6 | DSpine2：用混合线性-稀疏上下文与逐层传播扩展推测解码 | arXiv cs.CL | 推测解码 / 混合架构 |
| 7 | 重访循环 Transformer 的推测解码：通用并行 drafter 反而最快 | arXiv cs.CL | 推测解码 / 循环Transformer |

---

*自动生成 · 2026-12-31 · jeffinchen daily tech reading list*

