---
layout: reading
title: "推理加速 · 调度 · 检索增强 · 大模型训练"
category: tech
tags: [Tech, 多源, 前沿]
date: 2026-11-29
---

# 📰 2026-11-29 · 每日技术速递

> 今日精选 7 篇深度技术文章，覆盖 推理加速 · 调度 · 检索增强 · 大模型训练。

---

## 1. Tencent Open-Sources DFly2: Speculative Decoding That Reuses the Target’s Sparse KV Cache

**来源**：MarkTechPost
**链接**：https://www.marktechpost.com/2026/11/26/tencent-dfly2-speculative-decoding-sparse-models/
**标签**：推理加速 · 注意力机制 · LLM · 模型压缩

Tencent open-sourced DFly2, a speculative decoding drafter for sparse-attention LLMs. Each draft layer reuses the target's KV cache and top-k indexer picks, adding no draft KV memory and lifting 64K serving throughput by up to 81%. The post Tencent Open-Sources DFly2: Speculative Decoding That Reuses the Target&#8217;s Sparse KV Cache appeared first on Ma...

**核心要点**：
- Tencent open-sourced DFly2, a speculative decoding drafter for sparse-attention LLMs.
- Each draft layer reuses the target's KV cache and top-k indexer picks, adding no draft KV memory and lifting 64K serving throughput by up to 81%.
- The post Tencent Open-Sources DFly2: Speculative Decoding That Reuses the Target&#8217;s Sparse KV Cache appeared first on MarkTechPost .


---

## 2. Meet Facebook’s Your Algorithm: How Meta Turns Plain-Language Preferences Into Ranking

**来源**：MarkTechPost
**链接**：https://www.marktechpost.com/2026/11/24/meta-facebook-your-algorithm-llm-recommendations/
**标签**：大模型训练 · LLM · 检索增强

Meta's engineering team explains how Facebook's Your Algorithm turns plain-language interests into ranking signals for Feed and Reels, using LLM validation, 4 retrieval sources, layered filtering and a fine-tuned LLM reranker. The post Meet Facebook&#8217;s Your Algorithm: How Meta Turns Plain-Language Preferences Into Ranking appeared first on MarkTechPo...

**核心要点**：
- Meta's engineering team explains how Facebook's Your Algorithm turns plain-language interests into ranking signals for F
- Meta's engineering team explains how Facebook's Your Algorithm turns plain-language interests into ranking signals for F
- Meta's engineering team explains how Facebook's Your Algorithm turns plain-language interests into ranking signals for F


---

## 3. Taking Trainium3 to the Track: Generating Videos with LTX-2.5

**来源**：HuggingFace
**链接**：https://huggingface.co/blog/video-trainium3
**标签**：大模型训练 · 操作系统内核

本文来自 HuggingFace，介绍了相关工作的最新进展。

**核心要点**：
- 
- 
- 


---

## 4. ByteDance Researchers Open-Sources Laminar, an Async Reinforcement Learning RL Post-Training Framework

**来源**：MarkTechPost
**链接**：https://www.marktechpost.com/2026/11/24/bytedance-seed-laminar-async-rl-post-training-framework/
**标签**：大模型训练

Laminar is an open-source asynchronous RL post-training framework from HKU and ByteDance Seed researchers. It decouples rollout, training and weight sync, and lifted Qwen3-Coder-30B-A3B to 52.2% on SWE-bench Verified. The post ByteDance Researchers Open-Sources Laminar, an Async Reinforcement Learning RL Post-Training Framework appeared first on MarkTechP...

**核心要点**：
- Laminar is an open-source asynchronous RL post-training framework from HKU and ByteDance Seed researchers.
- It decouples rollout, training and weight sync, and lifted Qwen3-Coder-30B-A3B to 52.2% on SWE-bench Verified.
- The post ByteDance Researchers Open-Sources Laminar, an Async Reinforcement Learning RL Post-Training Framework appeared first on MarkTechPost .


---

## 5. Z AI Releases GLM-5.4: A 750B Loop Transformer That Runs 28 Layers Twice

**来源**：MarkTechPost
**链接**：https://www.marktechpost.com/2026/11/23/zai-glm-5-4-loop-transformer/
**标签**：Transformer · 调度

Z.ai released GLM-5.4, its first Loop Transformer flagship. The 750B-scale model runs 28 GLM-5 layers twice for deeper reasoning, with API access and open weights planned after safety work. The post Z AI Releases GLM-5.4: A 750B Loop Transformer That Runs 28 Layers Twice appeared first on MarkTechPost .

**核心要点**：
- Z.ai released GLM-5.4, its first Loop Transformer flagship.
- The 750B-scale model runs 28 GLM-5 layers twice for deeper reasoning, with API access and open weights planned after safety work.
- The post Z AI Releases GLM-5.4: A 750B Loop Transformer That Runs 28 Layers Twice appeared first on MarkTechPost .


---

## 6. Ant Group Releases LingSante-3.1-flash: An Open-Weight MoE Model with 560B Total Parameters and 25B Activations per Token

**来源**：MarkTechPost
**链接**：https://www.marktechpost.com/2026/11/28/ant-group-lingsante-3-1-flash-open-source-medical-ai/
**标签**：MoE

Ant Group's Afu team open-sourced LingSante-3.1-flash, a 560B-parameter MoE medical AI model with 25B active parameters, a 1M-token context and an MIT license. It ranks first among open models on InclusionMed. The post Ant Group Releases LingSante-3.1-flash: An Open-Weight MoE Model with 560B Total Parameters and 25B Activations per Token appeared first o...

**核心要点**：
- Ant Group's Afu team open-sourced LingSante-3.1-flash, a 560B-parameter MoE medical AI model with 25B active parameters, a 1M-token context and an MIT license.
- It ranks first among open models on InclusionMed.
- The post Ant Group Releases LingSante-3.1-flash: An Open-Weight MoE Model with 560B Total Parameters and 25B Activations per Token appeared first on MarkTechPost .


---

## 7. Sakana AI Releases Namazu Small, a 30B Model Built on Nemotron 3 Nano

**来源**：MarkTechPost
**链接**：https://www.marktechpost.com/2026/11/26/sakana-ai-namazu-small-30b-nemotron-3-nano/
**标签**：检索增强

Sakana AI released Sakana Namazu Small, a 30B-A3B reasoning model built on NVIDIA Nemotron 3 Nano. It averages 60.1 across 25 benchmarks, ahead of the 120B Nemotron 3 Super at 56.2. The post Sakana AI Releases Namazu Small, a 30B Model Built on Nemotron 3 Nano appeared first on MarkTechPost .

**核心要点**：
- Sakana AI released Sakana Namazu Small, a 30B-A3B reasoning model built on NVIDIA Nemotron 3 Nano.
- It averages 60.1 across 25 benchmarks, ahead of the 120B Nemotron 3 Super at 56.2.
- The post Sakana AI Releases Namazu Small, a 30B Model Built on Nemotron 3 Nano appeared first on MarkTechPost .


---

## 📊 今日速览

| # | 标题摘要 | 来源 | 方向 |
|---|---------|------|------|
| 1 | Tencent Open-Sources DFly2: Speculative  | MarkTechPost | 推理加速/注意力机制 |
| 2 | Meet Facebook’s Your Algorithm: How Meta | MarkTechPost | 大模型训练/LLM |
| 3 | Taking Trainium3 to the Track: Generatin | HuggingFace | 大模型训练/操作系统内核 |
| 4 | ByteDance Researchers Open-Sources Lamin | MarkTechPost | 大模型训练 |
| 5 | Z AI Releases GLM-5.4: A 750B Loop Trans | MarkTechPost | Transformer/调度 |
| 6 | Ant Group Releases LingSante-3.1-flash:  | MarkTechPost | MoE |
| 7 | Sakana AI Releases Namazu Small, a 30B M | MarkTechPost | 检索增强 |

---

*自动生成 · 2026-11-29 · jeffinchen daily tech reading list*
