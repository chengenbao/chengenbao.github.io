---
layout: reading
title: "异构数值一致性、扩散模型少步采样与 KV Cache 复用前沿"
category: tech
tags: [Tech, 多源, 前沿]
date: 2026-12-29
---

# 📰 2026-12-29 · 每日技术速递

> 今日精选 6 篇深度技术文章，覆盖异构计算数值一致性、扩散语言模型推理加速、KV Cache 复用、循环 Transformer 权重编程、稀疏网络理论与 PyTorch 构建工具链。

---

## 1. NumericBridge：大规模缓解 GPU 与 NPU 技术栈间的数值差异

**来源**：arXiv cs.LG  
**链接**：https://arxiv.org/abs/2612.41334v1  
**标签**：GPU/NPU · 数值一致性 · 分布式训练 · AI基础设施

将大语言模型在既有 GPU 与 NPU 技术栈之间迁移时，预测结果与参数更新都可能发生变化。NumericBridge 是一个开源框架，面向推理、监督微调和强化学习全流程，用于诊断与缓解跨硬件栈的数值差异；配合自然语言请求驱动的 Agent，可自动化复现、定位并修复跨软件版本的数值不一致问题，显著降低 AI 基础设施工程师的排障成本。

**核心要点**：
- 覆盖推理、SFT 与 RL 三类场景下的 GPU/NPU 数值偏差诊断与缓解
- 以单一自然语言请求驱动 Agent 自动复现、定位并修复差异
- 开源框架，降低缺乏 NPU 经验团队的异构迁移门槛

---

## 2. CDLM-Solver：连续扩散语言模型 16 步生成千 token

**来源**：arXiv cs.LG  
**链接**：https://arxiv.org/abs/2612.41338v1  
**标签**：扩散语言模型 · 推理加速 · 采样器 · 少步生成

连续扩散语言模型（CDLM）通过迭代去噪实现并行文本生成，推理时通常依靠概率流 ODE 采样。即便积分足够精确，模型低估 token 间依赖时仍会产出彼此不兼容的组合。CDLM-Solver 提出免训练采样器，通过外推模型预测的变化方向，在大幅减少函数评估次数（NFE）的同时显著提升生成质量，仅 16 步即可生成 1000 个 token。

**核心要点**：
- 免训练采样器，直接作用于已有预训练 CDLM，无需重新训练
- 通过外推预测变化修正 token 依赖性，缓解并行解码的不一致
- 将千 token 生成压缩至 16 步，大幅降低 NFE 与推理延迟

---

## 3. Good Readers Can Be Poor Writers：循环语言模型中的 KV Cache 复用

**来源**：arXiv cs.LG  
**链接**：https://arxiv.org/abs/2612.41143v1  
**标签**：KV Cache · 循环Transformer · 推理优化 · 缓存策略

循环 Transformer 在每个 token 上跨 R 次 pass 复用层，每次 pass 都写入新的键值（KV）。由于每轮读取历史 KV 并传递隐状态，即便被丢弃的 pass 也会改变后续写入，使「读缓存」与「写缓存」的能力相互耦合。在冻结的 Ouro 与 ARLoop 上分离两类角色后，研究发现强读取策略未必是强写入策略，且将一方的写入与另一方的读取组合可同时超越两者。

**核心要点**：
- 揭示循环模型中 KV 读取能力与 KV 写入能力解耦的现象
- Ouro-1.4B 上 1133 策略在他人缓存上领先 4.4 分，自建缓存时落后 8.0 分
- 读写策略交叉配对可优于任一单一策略，为 KV 复用与缓存设计提供新思路

---

## 4. Looped Weight-Space Programming：LLM 直接编写循环 Transformer 权重

**来源**：arXiv cs.LG  
**链接**：https://arxiv.org/abs/2612.41432v1  
**标签**：权重生成 · 循环Transformer · 算法推理 · 模型架构

大语言模型解释算法远强于用文本逐步执行算法。本文让 LLM 把算法的单步逻辑直接写入一个网络块的权重，再由循环 Transformer 按输入长度反复执行该块，称为 looped weight-space programming。在 Maze-Hard 上，仅 20K 权重的「写入式」Transformer 解决 100% 测试迷宫，而同一架构用梯度下降训练为 0%，即便加宽 16 倍并投入更多算力仍为 0%。

**核心要点**：
- 将算法单步逻辑编译进权重，通过循环复用实现长程算法推理
- Maze-Hard 上 20K 权重达到 100% 成功率，梯度训练同架构为 0%
- 展示权重空间直接编程相对梯度优化在特定算法任务上的数量级优势

---

## 5. 因子分解式扩展器稀疏 ReLU 网络的通用逼近与深度分离

**来源**：arXiv cs.LG  
**链接**：https://arxiv.org/abs/2612.41170v1  
**标签**：稀疏网络 · 扩展图 · 通用逼近 · 深度分离

在稠密 ReLU 网络的最小宽度下，子网络能稀疏到何种程度仍保持通用逼近能力？扩展图因常数度即可在对数深度内连通任意输入输出而成为自然候选。研究通过重复固定连接掩码构建稀疏架构，给出其通用逼近条件与深度分离结果，从理论上刻画了稀疏性与表达能力之间的边界。

**核心要点**：
- 以扩展图掩码构造固定稀疏模式的 ReLU 网络
- 证明在最小宽度约束下的通用逼近能力
- 给出稀疏网络与稠密网络之间的深度分离结论

---

## 6. PyTorch Linux Wheel 定制：面向托管软件栈的构建实践

**来源**：PyTorch  
**链接**：https://pytorch.org/blog/customizing-pytorch-linux-wheels-for-managed-software-stacks/  
**标签**：PyTorch · Wheel构建 · CUDA · 编译工具链

PyTorch 官方博客介绍如何针对托管软件栈定制 Linux Wheel 包，涵盖编译工具链、依赖与运行时环境的适配方法，帮助平台团队在受管 CUDA/驱动与内部库版本下稳定构建与分发 PyTorch，减少因底层软件栈差异带来的兼容性与部署问题。

**核心要点**：
- 面向托管软件栈的 PyTorch Linux Wheel 定制流程与配置要点
- 涉及编译工具链、CUDA/依赖版本对齐与运行时适配
- 为内部平台维护自有 PyTorch 发行版提供可复用工程实践

---

## 📊 今日速览

| # | 标题摘要 | 来源 | 方向 |
|---|---------|------|------|
| 1 | NumericBridge：大规模缓解 GPU 与 NPU 技术栈间的数值差异 | arXiv cs.LG | 异构计算 / 数值一致性 |
| 2 | CDLM-Solver：连续扩散语言模型 16 步生成千 token | arXiv cs.LG | 推理加速 / 采样算法 |
| 3 | Good Readers Can Be Poor Writers：循环语言模型中的 KV Cache 复用 | arXiv cs.LG | 推理优化 / KV Cache |
| 4 | Looped Weight-Space Programming：LLM 直接编写循环 Transformer 权重 | arXiv cs.LG | 模型架构 / 权重编程 |
| 5 | 因子分解式扩展器稀疏 ReLU 网络的通用逼近与深度分离 | arXiv cs.LG | 理论 / 稀疏架构 |
| 6 | PyTorch Linux Wheel 定制：面向托管软件栈的构建实践 | PyTorch | 编译器 / 构建系统 |

---

*自动生成 · 2026-12-29 · jeffinchen daily tech reading list*
