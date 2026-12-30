---
layout: reading
title: "每日技术速递：量化、推测解码、KV 缓存与 GPU 运行时"
category: tech
tags: [Tech, 多源, 前沿]
date: 2026-12-30
---

# 📰 2026-12-30 · 每日技术速递

> 今日精选 7 篇深度技术文章，覆盖 大模型量化、推测解码、KV 缓存管理与分布式服务、GPU 内核与 CUDA 用户态运行时。

---

## 1. 从原子竞争到 100 倍加速：重构 AMD GPU 上的 PyTorch index_select 反向传播

**来源**：PyTorch  
**链接**：https://pytorch.org/blog/from-atomic-contention-to-100x-speedups-redesigning-pytorchs-index_select-backward-on-amd-gpus/  
**标签**：PyTorch · AMD GPU · 原子操作 · 梯度归约 · 推荐系统

推荐模型批次中大量重复的用户/物品 ID 去重后，index_select 反向传播退化为高度倾斜的 scatter-add，多个线程争抢同一内存地址执行原子加法，造成严重性能瓶颈。Meta 与 AMD 贡献者在 AMD Instinct MI300X/MI350X 上将直接原子 scatter-add 替换为挂在 index_add_ 之下的排序分块归约策略，彻底消除热点竞争。该路径在合格调用上实现 5.6x–6.7x 几何平均加速，峰值延迟加速最高达 119x（MI300X）与 100x（MI350X）。

**核心要点**：
- 重复 ID 去重后反向传播需要对同一唯一行累加多个梯度，stock 内核的逐元素 atomic add 在偏斜分布下争用剧烈
- 新实现以排序 + 分块归约替代直接原子 scatter-add，并接入 index_add_ 底层路径，保持上游接口兼容
- 在 MI300X/MI350X 上峰值加速 119x/100x，合格调用几何平均加速 5.6x–6.7x
- 对嵌入层与推荐训练等重复索引密集场景收益最显著

---

## 2. MXpand(4,6)：从微缩放格式中再榨出一比特精度

**来源**：cs.LG  
**链接**：http://arxiv.org/abs/2612.45276v1  
**标签**：量化 · MXFP4 · MXFP6 · LLM 推理 · AMD MI355X

低精度权重格式能降低 LLM 服务显存并加速计算，但精度下降会损害模型质量。论文提出 MXpand(4,6)，利用 AMD Instinct MI355X 上 MXFP4 与 MXFP6 算术峰值吞吐相同、以及权重组的 E8M0 scale 只用到部分取值范围这两个机会，借用一个可用 scale bit 在 FP6 格点上切换两套 4-bit 码本，保持 4.25 BPV 的紧凑存储，解包后用原生 MXFP6 算术执行。在 MI355X 上使 Llama 3.1 405B 单卡运行成为可能，并发 1 时输出吞吐达到优化后双卡 FP8 参考的 1.74 倍。

**核心要点**：
- 用 scale 中空闲比特选择源自 FP6 格点的两套 4-bit 码本，在不增加存储的前提下扩展可表达码字
- 4-bit 索引解包为 FP6 操作数后用原生 MXFP6 算术执行，兼顾低精度吞吐与模型质量
- 提供 tile-local 与 decode-once 两种解包策略，适配不同矩阵乘复用模式
- GPTQ 量化六个 Llama3/Qwen3 模型时，相对 MXFP4 将 BF16 精度恢复率从 97.6% 提到 98.2%

---

## 3. LEND：超长上下文推测解码只需一个「读者」

**来源**：cs.CL  
**链接**：http://arxiv.org/abs/2612.45079v1  
**标签**：推测解码 · 长上下文 · KV Cache · 注意力头 · SGLang

推测解码用小 drafter 预测多个 token，由目标模型一次校验；超长输入下 drafter 关注全量输入需要长上下文训练且 KV 缓存持续增长，滑动窗口又会丢失早先文本。作者发现目标模型中存在一组注意力头，在从 4K 到 1M token 的生成过程中主要关注包含答案的句子。据此提出 LEND（learn near, borrow far）：draft 层只关注最近 token，并通过冻结拷贝的这组头借用目标模型的 KV 缓存读取远端上下文。仅在 4K 以内训练的并行 drafter 即可处理最长 1M token、KV 缓存大小固定。

**核心要点**：
- 发现目标模型的一组注意力头可作为「远程读者」，在 4K–1M 范围内持续定位答案所在句子
- draft 层近端自注意力 + 冻结头借用目标 KV 缓存，无需长上下文训练且缓存大小恒定
- Qwen3.5-4B 上 LendSpark 在 32K–1M 的 20 组长输入集平均接受 4.91 token/step，DSpark 仅 1.87
- 在 SGLang 中 32K–1M 区间解码速度达到目标模型单独的 3.1–3.4 倍

---

## 4. DSparse：为并行推测解码引入长上下文 KV 稀疏检索

**来源**：cs.LG  
**链接**：http://arxiv.org/abs/2612.45354v1  
**标签**：推测解码 · KV 检索 · 注意力头 · 长上下文 · 并行 drafting

并行推测 drafter 依赖目标模型隐藏状态一次前向产出多个候选 token，但长序列下缓存并关注全部隐藏状态开销巨大，限制在本地窗口又会把后续复现的早期段落排除在外。论文发现少量目标注意力头倾向于关注后续 token 与待续写内容匹配的位置，且该信号在起草前即可获得。DSparse 离线挑选四个这样的头定位连续 KV 片段，并对齐旋转位置编码，使每层 draft 在局部上下文之外每轮最多再关注 32 条检索条目。

**核心要点**：
- 利用目标模型少量注意力头的前瞻信号，在起草前从已有 KV 缓存中定位相关远端片段
- 对齐 RoPE 旋转位置后，将检索到的连续 KV 段与本地隐藏状态共同送入 draft 层，每轮最多 32 条
- 跨三个目标模型、六个长上下文与 agentic 基准，贪心平均接受长度较 DFlash 2 提升 14.9%–21.2%
- 单请求解码加速 11.5%–19.2%，匹配续写仅出现在本地窗口外时收益最大

---

## 5. KV 缓存抖动：多智能体 LLM 服务的负载控制

**来源**：cs.OS  
**链接**：http://arxiv.org/abs/2612.45137v1  
**标签**：vLLM · KV Cache · 多智能体服务 · 准入控制 · 抢占

Agentic 流量一年内从少数变为 LLM 平台多数 token 消耗：一个用户请求由 planner、并行 worker 与最终聚合调用组成，vLLM 将每次调用的注意力 KV 存入 GPU 显存，KV 耗尽时抢占运行中调用并稍后重算，拖慢最终聚合。论文指出关键在于「任务在哪里等待」——在途任务占用 KV 且最终调用还需更多空间，而在客户端等待的任务不占显存。基于对未修改 vLLM 的四类控制旋钮的对比，提出 Cardea，依据 KV 缓存容量与单任务 KV 占用上限控制在途任务数。

**核心要点**：
- 对比按调用优先级调度与准入控制，指出多 agent 最终调用必须等待所有 worker 的结构差异
- Cardea 在不修改 vLLM 的前提下，按 KV 容量与任务 KV 足迹限制在途任务数量
- 突发到达、2 GiB KV 缓存下，八个负载种子的全延迟目标达成率平均提升 20.5 个百分点
- vLLM 抢占次数下降 97%，在途任务在引擎内停留时间最多减少 39%

---

## 6. Rivus：HBM 不够用？以本地 GPU 速度服务远端 CPU KV 缓存

**来源**：cs.OS  
**链接**：http://arxiv.org/abs/2612.40458v1  
**标签**：分布式 KV 缓存 · RDMA · PagedAttention · Prefill · TTFT

Rivus 是一个分布式 KV 缓存框架，让存放在远端 CPU 内存的 KV 缓存以接近本地 GPU 的速度被访问。其数据面具备三项能力：消除 PagedAttention 导致的 RDMA 传输碎片、将逐层远端传输与 prefill 计算重叠、最小化对 GPU 前向执行的干扰。当全部 KV 缓存都放在远端 CPU 而非本地 HBM 时，在 16K–128K 前缀与 2K–8K 扩展上达到本地 GPU 性能的 95.4%–99.7%。控制面则在计算重叠窗口内以刚好能按时完成的最小带宽调度集群内并发传输。

**核心要点**：
- 针对 PagedAttention 的离散块消除 RDMA 传输碎片，并让逐层远端传输与 prefill 重叠
- 按最小按时带宽在重叠窗口内调度 KV 加载/卸载与 prefill-to-decode 传输，降低对前向的干扰
- 全量远端 CPU KV 下达到本地 GPU 95.4%–99.7% 性能（16K–128K 前缀、66.7%–98.5% 命中率）
- 在 GLM-5.3、DeepSeek-V4-Pro、Llama 4 Maverick 上相对 Mooncake/LMCache/FlexKV，TTFT 最多降 19.9 倍、prefill 吞吐最多升 3.13 倍

---

## 7. Mini Runtime：独立实现 NVIDIA GPU 用户态运行时的机制与实践

**来源**：cs.OS  
**链接**：http://arxiv.org/abs/2612.44301v1  
**标签**：CUDA · NVIDIA RM · GPU 驱动 · GPFIFO · Blackwell

闭源 CUDA 库封装了显存分配、数据传输、stream 与 event 等高层 API，而 open-gpu-kernel-modules 与 open-gpu-doc 只描述了 NVIDIA Resource Manager（RM）接口与 GPU 命令格式的部分内容，并未说明用户态运行时如何建立 channel 并提交 GPU 工作。作者结合公开内核驱动源码、硬件文档及 Ampere/Blackwell 实测，给出端到端的 channel 提交模型，覆盖 RM 对象依赖、RM 句柄与 CPU/GPU 虚拟地址关系、GPFIFO 队列与 doorbell 交互、引擎绑定与同步。据此实现不依赖闭源 CUDA 库的 Mini Runtime。

**核心要点**：
- 建立 RM 对象依赖、句柄与虚实地址映射、GPFIFO/doorbell 交互的完整 channel 提交模型
- 仅通过 nvidia.ko 的公开 RM ioctl ABI 实现资源初始化、命令提交、信号量同步与 Inline DMA/Copy Engine 传输
- 在 RTX 3060（Ampere）上完成资源初始化与通道命令提交，在 RTX 5060（Blackwell）上加载 cubin、构造 QMD 5.0 描述符并启动 kernel
- Blackwell 上未修改 CUDA 程序的计算结果与 libcuda 一致，代码开源于 github.com/DeepGPU/minirt

---

## 📊 今日速览

| # | 标题摘要 | 来源 | 方向 |
|---|---------|------|------|
| 1 | 从原子竞争到 100 倍加速 | PyTorch | GPU/CUDA |
| 2 | MXpand(4,6) | cs.LG | 量化与推理加速 |
| 3 | LEND | cs.CL | 推理加速 |
| 4 | DSparse | cs.LG | 推理加速 |
| 5 | KV 缓存抖动 | cs.OS | 系统与 OS 内核 |
| 6 | Rivus | cs.OS | 分布式推理系统 |
| 7 | Mini Runtime | cs.OS | GPU/CUDA 与系统内核 |

---

*自动生成 · 2026-12-30 · jeffinchen daily tech reading list*

