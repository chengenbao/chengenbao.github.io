---
layout: reading
title: "推测解码与混合架构进展：从端侧推理加速到分布式训练调度"
category: tech
tags: [Tech, 多源, 前沿]
date: 2026-12-26
---

# 📰 2026-12-26 · 每日技术速递

> 今日精选 7 篇深度技术文章，覆盖推测解码、混合模型架构、训练推理框架、集群调度与容器分发。

---

## 1. DFlash2 推测解码草稿树：笔记本与手机上 LFM3 推理最高提速 4.5 倍

**来源**：HuggingFace  
**链接**：https://huggingface.co/blog/LiquidAI/lfm3-dflash2  
**标签**：推测解码 · 草稿树 · 端侧推理 · 量化

Liquid AI 提出 DFlash2 草稿器，将推测解码从单链扩展为自适应草稿树：按整条路径概率筛选候选，树形随草稿器置信度在长链与多分支间动态切换，目标模型一次前向即可验证整棵树。每个草稿器仅 3.388 亿参数、单次生成 15 个 token（块大小 16），并在 BF16 rollout 上训练、以 4-bit 目标模型的接受率作为 checkpoint 选择依据。配合按芯片存算比调节树大小的 lfm3-metal 引擎，在 M5 Max 与 Galaxy S26 Ultra 上实现最高 4.5 倍加速，输出分布与目标模型严格一致。

**核心要点**：
- 路径级概率打分构建自适应草稿树，置信时退化为长链、不确定时自动分叉，目标模型单步并行验证
- 338.8M 参数草稿器一次前向起草 15 个 token，直接面向 4-bit 量化目标优化接受率而非验证损失
- 采样阶段采用修正拒绝采样保证输出分布不变，仅改变 token 到达速度，不损失生成质量
- 按 M5 Max / Snapdragon NPU 的存算比分别调优草稿树规模，端侧 batch=1 场景最高 4.5x

---

## 2. Qwen4-35B-A3B 架构解析：Gated DeltaNet 与稀疏注意力混合的端侧多模态 MoE

**来源**：HuggingFace  
**链接**：https://huggingface.co/blog/qwen4  
**标签**：混合架构 · MoE · 稀疏注意力 · 多模态

Qwen4-35B-A3B 是 Qwen 新一代混合架构的首个生产级模型：约 350 亿主参数、每 token 仅激活 38 亿，外加约 205 亿逐层 N-gram Embedding（PLE）参数，原生支持文本/图像/视频与 1M 上下文，Apache-2.0 许可。文本解码器重复十次四层模式，前三层为固定状态更新的 Gated DeltaNet，第四层为 Qwen Sparse Attention：小索引器将 token 按四个分组平均 key，每个 query 最多挑选 512 组再精读组内 token。四条残差流经可学习门控在注意力/MoE 块前混合、块后按各自缩放回写，实现层间信息传输重构；transformers、llama.cpp、vLLM、SGLang、MLX 均提供 day-0 支持。

**核心要点**：
- 三层 Gated DeltaNet + 一层 Qwen Sparse Attention 的四层循环，兼顾线性复杂度状态更新与长程精确检索
- 索引器按 4-token 分组平均 key、每 query 选最多 512 组，将 1M 上下文的注意力成本控制在可控范围
- 四路 2048 维残差流 + 门控混合与独立缩放回写，8 选专家加共享专家形成新的层间信息通路
- ViT 以 16×16 patch 编码、2×2 合并为视觉 token，视频按 2 fps 采样并在帧对内全注意力

---

## 3. PyTorch 基金会季度进展：torch.compile、vLLM Model Runner V2 与分布式执行栈升级

**来源**：PyTorch  
**链接**：https://pytorch.org/blog/building-the-open-intelligence-layer-quarterly-progress-across-pytorch-foundation-projects/  
**标签**：PyTorch 2.15 · vLLM · 编译器 · 分布式推理

PyTorch 基金会汇总了 Q3 各托管项目的工程里程碑。核心 PyTorch 连发三个版本至 2.15，在 torch.compile 与分布式执行栈上带来显著性能与稳定性提升，并初步支持 NVIDIA Rubin、AMD 实验性 ROCm wheel 与 Intel 架构更新。vLLM 保持两周发布节奏，完成 Model Runner V1 删除（削减 3.7 万行代码），V2 成为唯一执行引擎；同时引入可选 Rust 前端、跨注意力类型统一的 KV cache 布局、分层 KV 卸载到 CPU 内存，以及 libtorch 稳定 ABI 迁移第一阶段。DeepSeek V4.1 Flash 在 GB300 NVL72 上借助 P/D 分离与 Wide-EP 达到每 GPU 95.4 万 tokens/s。

**核心要点**：
- PyTorch 2.15 强化 torch.compile 与分布式执行，NVIDIA Rubin 初始使能、AMD ROCm 实验 wheel 上线
- vLLM 删除 37k 行 V1 代码，Model Runner V2 成为唯一引擎，推测解码支持 EAGLE/MTP/DFlash/DSpark 与自适应验证
- 新增 Rust 前端（可选替代 Python API server）、标准化 KV cache 布局与原生分层 KV 卸载
- DeepSpeed 聚焦前沿模型训练的多级内存卸载，覆盖优化器状态与激活内存

---

## 4. 为什么微调耗时远超 FLOPs 估算：基于 272 个 H200 生产作业的端到端耗时预测

**来源**：HuggingFace  
**链接**：https://huggingface.co/blog/Dharma-AI/predicting-fine-tuning-time  
**标签**：微调调度 · 集群利用率 · 性能建模 · CatBoost

Dharma-AI 基于 H200 集群上 272 个真实 SFT 作业（约 7382 GPU 小时）评估了常见的 6·P·D FLOPs 解析估算法，发现其解释力很弱（R²=0.31，MAE 12.41 小时），导致共享集群调度要么提前空转、要么排队连锁延误。改用仅依赖派发前可得信息的 CatBoost 回归器后，5 折交叉验证达到 R²=0.98、MAE 1.71 小时、中位误差 0.51 小时。关键差距来自评估频率、checkpoint 策略、单卡负载与微调范式等训练特定信号，以及它们之间的非线性交互，相关论文已发表于 arXiv。

**核心要点**：
- 经典 6·P·D 计算量除以峰值算力的估算在真实 SFT 上 R² 仅 0.31，平均偏差超 12 小时
- CatBoost 仅用派发前特征实现 R²=0.98、中位误差 0.51 小时，可直接用于队列调度决策
- 评估节奏、checkpoint 策略、per-GPU 负载与微调 regime 是 FLOPs 公式遗漏的主要耗时来源
- 更精准的时长预测减少 GPU 空转与排队级联延迟，把集群容量规划从猜测变成可计算问题

---

## 5. PyTorch 与 vLLM 联合 Hugging Face：基于 Xet 内容分块的 OCI 镜像仓库 cr.hf.co

**来源**：PyTorch  
**链接**：https://pytorch.org/blog/pytorch-and-vllm-partner-with-hugging-face-on-xet-optimized-container-images/  
**标签**：容器镜像 · Xet · OCI 注册表 · 分发加速

PyTorch、vLLM 与 Hugging Face 合作开放 Xet 优化的容器镜像仓库 cr.hf.co，PyTorch nightly/CI/CD 与 vLLM release/nightly 镜像已同步上架。含 CUDA 的 PyTorch nightly 压缩后约 15 GB 且每日发布，但传统注册表以整层为去重单位，层内少量变化即需重传整层。Xet 将镜像层以未压缩形式按内容切成小块、全局去重后再逐块压缩，使几乎无相同层的连续 nightly 仍能大幅节省带宽与存储；标准 OCI 协议兼容 docker/podman，hf containers 扩展可在本地分块并多连接并发下载，突破单连接限速。

**核心要点**：
- Xet 按内容将层切成小块去重后再压缩，避免 gzip 混淆字节导致相似层无法复用
- 无需改动现有镜像构建流程，连续 nightly 在几乎无完全相同层的情况下仍显著节省上传/存储
- 保持标准 OCI 协议兼容，docker/podman 可直接使用；hf containers CLI 支持客户端分块增量推送拉取
- 多连接并行按块传输，解决传统注册表每 layer 单连接受限于单流带宽的下载瓶颈

---

## 6. PyTorch 2.16 Linux Wheel 运行时依赖定制：面向独立管理加速器软件栈的打包钩子

**来源**：PyTorch  
**链接**：https://pytorch.org/blog/customizing-pytorch-linux-wheels-for-managed-software-stacks/  
**标签**：Wheel 打包 · 运行时依赖 · 加速器栈 · 构建工具

PyTorch 2.16 起在 Linux wheel 构建工具中提供可选的运行时依赖定制机制，通过 PYTORCH_RUNTIME_DEPENDENCY_POLICY 环境变量在 wheel repair 阶段选择打包策略，让下游发行版自行决定哪些运行时库随 wheel 捆绑、哪些由部署环境提供。这一设计针对加速器 SDK 与 Python 包独立维护的场景（例如云镜像已预装 SDK，但仍需打包 MPI 等特定依赖），同时自动对齐 wheel-local 运行时路径、Python 依赖声明与平台 tag，无需另起一套需要持续跟进上游构建逻辑的打包流水线，也不改变官方 wheel 的默认策略。

**核心要点**：
- 新增 PYTORCH_RUNTIME_DEPENDENCY_POLICY 环境变量，在共享 wheel 构建流程中选择依赖打包模式
- 支持「环境提供加速器 SDK + wheel 内捆绑选定依赖（如 MPI runtime）」的混合策略
- 自动处理库定位路径、Python 依赖声明与可选平台 tag 覆盖，保证兼容性声明准确
- 不新增官方 wheel 变体、不改变默认打包策略，降低下游发行版维护独立流水线的成本

---

## 7. Harness Adapters：在真实 Agent 框架内用 RL 训练 LoRA，兼顾性能与 token 成本

**来源**：HuggingFace  
**链接**：https://huggingface.co/blog/harness-adapters-at-scale  
**标签**：强化学习 · LoRA · Agent 框架 · AsyncGRPO

Hugging Face 提出 harness adapters：不重实现 agent loop，而是让训练直接发生在真实交付时的 harness 内，通过 harness 与 vLLM 之间的代理记录精确 token 来驱动 RL。以 Qwen3.8-27B 为例，在 pi harness 的 Terminal-Bench 2.1 上冻结主干权重、仅加 RL 训练的 LoRA 适配器，分数从 39% 提升至 55% pass@1，平均 token 消耗从 2.9K 降至 1.5K，主要来自更少的推理与工具调用。团队用 TRL AsyncGRPOTrainer、OpenEnv 与 Repo2RLEnv 在 Pi、OpenCode、Hermes Agent 三个框架上分别训练，并将三个 LoRA 合并为可在三个 harness 下零改动运行的 super adapter。

**核心要点**：
- 训练直接使用原样 shipping 的 harness，由代理记录 harness↔vLLM 的真实 token，消除训练/部署分布偏差
- Qwen3.8-27B + RL LoRA 在 Terminal-Bench 2.1 / pi 上 39%→55% pass@1，token 用量 2.9K→1.5K
- 数据集与 rollout 全部在 Hub Jobs 中完成，基于 TRL AsyncGRPOTrainer、OpenEnv 与 Repo2RLEnv 构建可复用配方
- 三个框架各自适配器可合并为单一 super adapter，跨 Pi/OpenCode/Hermes Agent 无需修改即可运行

---

## 📊 今日速览

| # | 标题摘要 | 来源 | 方向 |
|---|---------|------|------|
| 1 | DFlash2 推测解码草稿树：笔记本与手机上 LFM3 推理最 | HuggingFace | 推理加速 |
| 2 | Qwen4-35B-A3B 架构解析：Gated DeltaNe | HuggingFace | 模型架构 |
| 3 | PyTorch 基金会季度进展：torch.compile、vL | PyTorch | 训练/推理框架 |
| 4 | 为什么微调耗时远超 FLOPs 估算：基于 272 个 H200 | HuggingFace | 训练系统 |
| 5 | PyTorch 与 vLLM 联合 Hugging Face：基 | PyTorch | 基础设施 |
| 6 | PyTorch 2.16 Linux Wheel 运行时依赖定制 | PyTorch | 编译与构建 |
| 7 | Harness Adapters：在真实 Agent 框架内用  | HuggingFace | 训练与对齐 |

---

*自动生成 · 2026-12-26 · jeffinchen daily tech reading list*
