---
layout: reading
title: "INT4 解码内核、无损推测解码与 HLS 编译器演化"
category: tech
tags: [Tech, 多源, 前沿]
date: 2027-01-01
---

# 📰 2027-01-01 · 每日技术速递

> 今日精选 6 篇深度技术文章，覆盖 INT4 KV Cache 解码内核、无损推测解码、稀疏线性注意力状态卸载、计算-状态解耦服务、AMX 双精度线性代数与 HLS 编译器演化。

---

## 1. WaveFit：面向混合长度 batches 的波次感知 INT4 KV Cache 解码注意力内核

**来源**：arXiv cs.DC  
**链接**：https://arxiv.org/abs/2612.48034  
**标签**：INT4 量化 · KV Cache · Decode Attention · GPU 内核 · 推理加速

KV Cache 4-bit 量化虽能大幅降低解码阶段的显存带宽压力，但在长短序列混排的大 batch 中，现有注意力内核常把线程块限制在单一执行波次内，导致长序列并行度不足、短序列结束后 GPU 大量空闲。WaveFit 通过更小的线程块把 NVIDIA H200 上的并发块数翻倍，并引入波次感知的 split 选择策略，按序列长度动态分配线程块，同时预测额外并行收益是否超过新增波次与归约开销。在 94 组混合长度大 batch 上，内核中位加速达 2.87x（对比 FOSCAR），有效 KV 带宽由 1.56 提升至 3.89 TB/s；接入 vLLM 后端到端吞吐提升 1.65–1.85x。

**核心要点**：
- 小线程块设计使 H200 上可并发执行的 block 数量翻倍，缓解长短序列混排时的波次尾部空闲。
- 波次感知 split 选择按序列长度分配并行度，并建模额外波次与归约成本，贡献了主要性能收益（累计加速从 1.10x 提到 2.62x）。
- 94 组混合 batch 上中位内核加速 2.87x，有效 KV 带宽 3.89 TB/s，vLLM 中长上下文场景吞吐提升 1.65–1.85x。

---

## 2. GGUFlash：面向量化 GGUF 模型的严格无损推测解码 CUDA 引擎

**来源**：arXiv cs.DC  
**链接**：https://arxiv.org/abs/2612.48743  
**标签**：GGUF 量化 · 推测解码 · CUDA · INT8 Tensor Core · MoE

GGUF 量化checkpoint 广泛用于开源大模型部署，但单流自回归解码受限于逐 token 的权重读取带宽。推测解码可分摊该成本，然而在 Gated DeltaNet 混合架构与 MoE 上，并行多行验证会改变浮点归约顺序，并在草稿被拒绝时破坏原位循环状态，导致输出被静默篡改。GGUFlash 是一个开源 CUDA 推理引擎，结合加载期 INT8 Tensor Core 权重重排、行不变归约、位置键控采样以及 tape-and-fold 循环状态回滚，在 H100 上相比基础实现加速 2.96–6.21x，且保证 100% token 完全一致。

**核心要点**：
- 指出混合架构上并行验证带来的浮点归约漂移与循环状态污染，是推测解码“看似加速、实则改输出”的隐性正确性问题。
- 以行不变归约、位置键控采样与 tape-and-fold 状态回滚实现严格无损验证，覆盖 Dense、Gated DeltaNet 混合及 MoE 架构。
- 加载期 INT8 Tensor Core 权重重排在 H100 上带来 2.96–6.21x 加速、长 prompt prefill 2.0–3.8x 提升，输出与基线逐 token 相同。

---

## 3. GhostCake：把循环状态卸载到主机内存以释放 GPU 解码并发

**来源**：arXiv cs.DC  
**链接**：https://arxiv.org/abs/2612.47987  
**标签**：稀疏线性注意力 · 状态卸载 · 编译优化 · LLM Serving · GPU/CPU 协同

稀疏线性注意力以每请求 GB 级的 Sparse Delta Memory（SDM）换取长上下文召回能力，但每 token 仅触碰少量状态行，且会原地修改旧行——这与 append-only KV Cache 的卸载假设截然不同。GhostCake 提出一套服务系统与编译器，把部分状态留在 GPU、其余放在锁页主机内存中：所有请求共享同一解码步，由 pinned CPU 线程就地更新主机行，并在延迟写回前返回输出依赖。编译器直接从模型编译后的 GPU kernel 推导 CPU 拆分更新逻辑，保证跨层级的 bit 级一致输出。在消费级 GPU 上，大模型吞吐达全 GPU 解码的 4.5x，严格 token 延迟目标下的排队 goodput 提升 7.55x。

**核心要点**：
- 针对稀疏线性注意力“原地改写、每 token 少量行访问”的特征重新设计主机内存卸载，而非套用 KV Cache 方案。
- 编译器从 GPU kernel 自动派生 CPU 侧拆分更新，配合先返回依赖、后延迟写回，实现跨内存层级的 bit 级精确复现。
- 消费级 GPU 上大模型达 4.5x、小模型 2.2x 吞吐，队列 goodput 最高提升 7.55x。

---

## 4. GenNova：计算与状态解耦的多轮 LLM 服务架构

**来源**：arXiv cs.DC  
**链接**：https://arxiv.org/abs/2612.47964  
**标签**：计算状态解耦 · 多轮 Serving · Ascend · 图捕获 · vLLM/SGLang 对比

多轮对话与工具调用场景下，服务系统既要在用户返回时保留会话历史，又要为活跃 batch 腾出设备显存。GenNova 提出 compute–state 解耦：独立调度计算与状态维护，每个 batch 等待自身状态就绪，状态副本在所有访问结束前才释放。该设计基于 Ascend 平台用捕获图、原生传输与共享状态寻址实现。同运行时配对测试中，开启 CS 解耦使 64/96 会话下的几何平均吞吐分别提升 1.33x 和 1.18x；在 27 次外部计时评测里，GenNova、vLLM、SGLang 分别有 9、9、6 次同时满足完成率与延迟目标，且 GenNova 在六个并发档位的四个模型上吞吐领先。

**核心要点**：
- 将状态生命周期从计算 batch 调度中剥离，以“batch 等状态、副本按访问引用释放”缓解显存与会话历史之间的矛盾。
- 在 Ascend 上基于捕获计算图、原生传输和共享状态寻址落地，避免额外拷贝开销。
- 同运行时吞吐几何平均提升 1.33x（64 会话）/1.18x（96 会话），联合完成与延迟达标率 9/27，优于 vLLM 与 SGLang。

---

## 5. Intel-AMX-Ozaki-FP64：用 INT8 AMX 与 Ozaki-II 分解加速 Xeon 双精度线性代数

**来源**：arXiv cs.DC  
**链接**：https://arxiv.org/abs/2612.49098  
**标签**：AMX · Ozaki-II · FP64 GEMM · CRT 重建 · CPU 内核优化

Intel Sapphire Rapids 起的 AMX 单元 INT8 吞吐是 FP64 的 64 倍，却无原生双精度支持。Ozaki-II 方案通过把 FP64 乘积分解为互素模数下的 s 个精确 INT8 乘积并用中国剩余定理恢复，理论加速可达 4x，但缩放、模约简、CRT 重建和数据搬运常抵消收益。Intel-AMX-Ozaki-FP64 用手工汇编实现融合核内循环，让 AVX-512 执行 Barrett 模约简与 AMX 乘加重叠，使中间结果保持在 INT8 并配合 cache 感知分块。双路 64 核、阶数 16k 下 DGEMM 达 12.99 TFLOPS（oneMKL 的 3.21x），ZGEMM 22.86 TFLOPS（5.05x）；结合 BF16 分解与 FP64 迭代精化，LU/Cholesky 可达 23.97/31.55 TFLOPS。

**核心要点**：
- 利用 AMX INT8 64x 于 FP64 的吞吐差，将双精度 GEMM 转为互素模数下的精确 INT8 乘积并用 CRT 无损恢复。
- 手写汇编融合循环让 AVX-512 Barrett 模约简与 AMX 矩阵乘并行，中间结果常驻 INT8，配合 cache 感知分块降低数据搬运。
- 64 核 16k 阶 DGEMM 12.99 TFLOPS（3.21x oneMKL），ZGEMM 22.86 TFLOPS（5.05x），混合精度精化下 LU 达 23.97 TFLOPS。

---

## 6. EvolveHLS：用 LLM 演化高阶综合编译器启发式并跨设计族迁移

**来源**：arXiv cs.AR  
**链接**：https://arxiv.org/abs/2612.48893  
**标签**：HLS 编译器 · LLM Agent · 蒙特卡洛树搜索 · QoR 优化 · 设计族迁移

高阶综合（HLS）编译器的分配、调度与绑定依赖人工编写的固定启发式，超参调优无法突破启发式代码本身的局限。EvolveHLS 以 Agent 流程结合蒙特卡洛树搜索，对开源编译器 PandA-Bambu 的各阶段启发式代码与超参进行仓库级演化。为避免每个设计都付出高昂 token 与计算成本，它离线构建设计族，每族只演化一个代表设计再迁移算法；未见设计仅靠原编译器一次运行即可归类，无需调优或额外 token。在 30 个 PolyBench 基准上，设计专属版本平均时延-面积成本降低 45.1%，而设计族迁移版本仅用 23.3 分钟/设计就降低 29.9%，比设计专属演化快 101x、比 OpenTuner 快约 30x。

**核心要点**：
- 把优化对象从超参提升到编译器启发式源码本身，以 Agent + MCTS 分阶段演化 PandA-Bambu 的分配/调度/绑定策略。
- 通过离线设计族划分实现算法迁移，新设计只需原编译器单次运行分类，零调优、零额外 token 开销。
- PolyBench 30 项基准：设计专属降本 45.1%，族迁移在 23.3 分钟/设计内降本 29.9%，较 OpenTuner 快约 30x。

---

## 📊 今日速览

| # | 标题摘要 | 来源 | 方向 |
|---|---------|------|------|
| 1 | WaveFit：面向混合长度 batches 的波次感知 INT4 KV Cache 解码注意力内核 | arXiv cs.DC | 量化与推理加速 |
| 2 | GGUFlash：面向量化 GGUF 模型的严格无损推测解码 CUDA 引擎 | arXiv cs.DC | 推理引擎与无损加速 |
| 3 | GhostCake：把循环状态卸载到主机内存以释放 GPU 解码并发 | arXiv cs.DC | 推理系统与内存分层 |
| 4 | GenNova：计算与状态解耦的多轮 LLM 服务架构 | arXiv cs.DC | 分布式与服务系统 |
| 5 | Intel-AMX-Ozaki-FP64：用 INT8 AMX 与 Ozaki-II 分解加速 Xeon 双精度线性代数 | arXiv cs.DC | CPU 体系结构与数值内核 |
| 6 | EvolveHLS：用 LLM 演化高阶综合编译器启发式并跨设计族迁移 | arXiv cs.AR | 编译器与硬件设计自动化 |

---

*自动生成 · 2027-01-01 · jeffinchen daily tech reading list*
