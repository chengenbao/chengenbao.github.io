---
layout: reading
title: "Transformer · 大模型训练 · 推理加速 · MoE"
category: tech
tags: [Tech, 多源, 前沿]
date: 2026-11-29
---

# 📰 2026-11-29 · 每日技术速递

> 今日精选 7 篇深度技术文章，覆盖 Transformer · 大模型训练 · 推理加速 · MoE。

---

## 1. Tencent Open-Sources DFly2: Speculative Decoding That Reuses the Target’s Sparse KV Cache

**来源**：MarkTechPost
**链接**：https://www.marktechpost.com/2026/11/26/tencent-dfly2-speculative-decoding-sparse-models/
**标签**：推理加速 · 注意力机制 · LLM · 模型压缩

Tencent open-sourced DFly2, a speculative decoding drafter for sparse-attention LLMs. Each draft layer reuses the target's KV cache and top-k indexer picks, adding no draft KV memory and lifting 64K serving throughput by up to 81%. The post Tencent Open-Sources DFly2: Speculative Decoding That Reuses the Target’s Sparse KV Cache appeared first on MarkTech...

**核心要点**：
- Tencent open-sourced DFly2, a speculative decoding drafter for sparse-attention LLMs.
- Each draft layer reuses the target's KV cache and top-k indexer picks, adding no draft KV memory and lifting 64K serving throughput by up to 81%.
- The post Tencent Open-Sources DFly2: Speculative Decoding That Reuses the Target’s Sparse KV Cache appeared first on MarkTechPost .


---

## 2. Training a 1T-Parameter MoE on EU public infrastructure with PyTorch and TorchTitan

**来源**：PyTorch
**链接**：https://pytorch.org/blog/training-a-1t-parameter-moe-on-eu-public-infrastructure-with-pytorch-and-torchtitan/
**标签**：大模型训练 · MoE · 检索增强 · 调度

TL;DR Scaling pretraining for a ~1-trillion-parameter Mixture-of-Experts (MoE) model on shared, public infrastructure was previously considered unfeasible due to unique architectural and interconnect bottlenecks. However, by leveraging the fine-grained flexibility... The post Training a 1T-Parameter MoE on EU public infrastructure with PyTorch and TorchTi...

**核心要点**：
- TL;DR Scaling pretraining for a ~1-trillion-parameter Mixture-of-Experts (MoE) model on shared, public infrastructure was previously considered unfeasible due to unique architectural and interconnect bottlenecks.
- However, by leveraging the fine-grained flexibility...
- The post Training a 1T-Parameter MoE on EU public infrastructure with PyTorch and TorchTitan appeared first on PyTorch .


---

## 3. vLLM Singapore Meetup: Faster Prefill, Agent-Written Kernels and the Road to Vera Rubin

**来源**：PyTorch
**链接**：https://pytorch.org/blog/vllm-singapore-meetup-faster-prefill-agent-written-kernels-and-the-road-to-vera-rubin/
**标签**：推理加速 · 编译器 · 分布式训练 · LLM

TL;DR At the Singapore vLLM meetup, engineers from Inferact, NVIDIA, and Alibaba Cloud showcased how the community is advancing open source AI inference through pipeline parallelism optimizations, agent-written kernels, real-time... The post vLLM Singapore Meetup: Faster Prefill, Agent-Written Kernels and the Road to Vera Rubin appeared first on PyTorch .

**核心要点**：
- TL;DR At the Singapore vLLM meetup, engineers from Inferact, NVIDIA, and Alibaba Cloud showcased how the community is ad
- TL;DR At the Singapore vLLM meetup, engineers from Inferact, NVIDIA, and Alibaba Cloud showcased how the community is ad
- TL;DR At the Singapore vLLM meetup, engineers from Inferact, NVIDIA, and Alibaba Cloud showcased how the community is ad


---

## 4. 180B Parameters, 32GB of RAM: Pushing MoE Inference to the Limit with Transformers

**来源**：HuggingFace
**链接**：https://huggingface.co/blog/moe-expert-streaming
**标签**：推理加速 · Transformer · MoE

本文来自 HuggingFace，介绍了 180B Parameters, 32GB of RAM: Pushing MoE Inference to the Limit with Transformers 的相关技术进展。

**核心要点**：
- 本文来自 HuggingFace，聚焦 180B Parameters, 32GB of RAM: Pushing MoE Inference to the Limit with Transformers 方向的技术进展。
- 建议点击链接阅读原文，了解具体实现细节与实验结论。
- 适合关注前沿系统优化与工程实践的研发场景。


---

## 5. Meet Facebook’s Your Algorithm: How Meta Turns Plain-Language Preferences Into Ranking

**来源**：MarkTechPost
**链接**：https://www.marktechpost.com/2026/11/24/meta-facebook-your-algorithm-llm-recommendations/
**标签**：大模型训练 · LLM · 检索增强

Meta's engineering team explains how Facebook's Your Algorithm turns plain-language interests into ranking signals for Feed and Reels, using LLM validation, 4 retrieval sources, layered filtering and a fine-tuned LLM reranker. The post Meet Facebook’s Your Algorithm: How Meta Turns Plain-Language Preferences Into Ranking appeared first on MarkTechPost .

**核心要点**：
- Meta's engineering team explains how Facebook's Your Algorithm turns plain-language interests into ranking signals for F
- Meta's engineering team explains how Facebook's Your Algorithm turns plain-language interests into ranking signals for F
- Meta's engineering team explains how Facebook's Your Algorithm turns plain-language interests into ranking signals for F


---

## 6. Building on Nemotron 3.5 Parse: Open Data, Fine-Tuning, and Faster Inference

**来源**：HuggingFace
**链接**：https://huggingface.co/blog/nvidia/building-on-nemotron-35-parse-open-data-fine-tunin
**标签**：大模型训练 · 推理加速

本文来自 HuggingFace，介绍了 Building on Nemotron 3.5 Parse: Open Data, Fine-Tuning, and Faster Inference 的相关技术进展。

**核心要点**：
- 本文来自 HuggingFace，聚焦 Building on Nemotron 3.5 Parse: Open Data, Fine-Tuning, and Faster Inference 方向的技术进展。
- 建议点击链接阅读原文，了解具体实现细节与实验结论。
- 适合关注前沿系统优化与工程实践的研发场景。


---

## 7. DaisyRose-27B: Pushing the Frontier of Post-Training Efficiency

**来源**：HuggingFace
**链接**：https://huggingface.co/blog/RadixArk/daisyrose-27b-pushing-the-frontier-of-post-trainin
**标签**：大模型训练

本文来自 HuggingFace，介绍了 DaisyRose-27B: Pushing the Frontier of Post-Training Efficiency 的相关技术进展。

**核心要点**：
- 本文来自 HuggingFace，聚焦 DaisyRose-27B: Pushing the Frontier of Post-Training Efficiency 方向的技术进展。
- 建议点击链接阅读原文，了解具体实现细节与实验结论。
- 适合关注前沿系统优化与工程实践的研发场景。


---

## 📊 今日速览

| # | 标题摘要 | 来源 | 方向 |
|---|---------|------|------|
| 1 | Tencent Open-Sources DFly2: Speculative  | MarkTechPost | 推理加速/注意力机制 |
| 2 | Training a 1T-Parameter MoE on EU public | PyTorch | 大模型训练/MoE |
| 3 | vLLM Singapore Meetup: Faster Prefill, A | PyTorch | 推理加速/编译器 |
| 4 | 180B Parameters, 32GB of RAM: Pushing Mo | HuggingFace | 推理加速/Transformer |
| 5 | Meet Facebook’s Your Algorithm: How Meta | MarkTechPost | 大模型训练/LLM |
| 6 | Building on Nemotron 3.5 Parse: Open Dat | HuggingFace | 大模型训练/推理加速 |
| 7 | DaisyRose-27B: Pushing the Frontier of P | HuggingFace | 大模型训练 |

---

*自动生成 · 2026-11-29 · jeffinchen daily tech reading list*
