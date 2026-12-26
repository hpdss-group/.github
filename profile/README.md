<div align="center">

# CAS-ICT HPDSS Group

**High-Performance Data Systems and Software**  
**高性能数据系统与软件课题组**

[English](#english) · [中文](#中文) · [OpenSDC](https://github.com/opensdc-org)

</div>

---

## English

We are the High-Performance Data Systems and Software (HPDSS) Group at the Institute of Computing Technology, Chinese Academy of Sciences (CAS-ICT). We build system software for large-scale AI training and inference. In distributed training, we develop collective communication libraries, measure the impact of compression, and diagnose communication slowdowns and hangs. In LLM serving, we reduce the cost of moving KV caches. We also develop scientific data compression software through OpenSDC. In parallel, we explore quantum-supercomputing convergence, building compression-centric quantum circuit simulators.

### Collective Communication for Distributed Training

| Project | Role | Description |
| --- | --- | --- |
| [**COCCL**](https://github.com/hpdss-group/COCCL) | Communication library | A collective communication library that combines compression and precision control to reduce data movement during distributed training. PPoPP 2026; MegaCC, SC 2026. |
| [**CC-Bench**](https://github.com/hpdss-group/CC-Bench) | Benchmark | A benchmark suite for evaluating compression in collective communication across HPC and AI workloads. |

**Ports:** [R-COCCL](https://github.com/HYGON-AI/R-COCCL-das) is the ROCm/HIP port of COCCL for Hygon DCUs, open-sourced in the HYGON-AI community of the HYGON Industry Ecological Cooperation Organization (HIECO) as part of Hygon's AI computing software stack; its compression codec plugins are maintained in [coccl-codecs-dcu](https://github.com/hpdss-group/coccl-codecs-dcu).


### Fault Diagnosis and Recovery for Distributed Training

When a rank in a large training job slows down, hangs, or fails, CCL-D pinpoints the ranks involved and ExaFT brings the job back — diagnosis and recovery as one pipeline.

| Project | Role | Description |
| --- | --- | --- |
| [**CCL-D**](https://github.com/hpdss-group/CCL-D) | Fault diagnosis | Detects slow or stalled collectives and identifies the ranks involved. Experimental NCCL and RCCL implementations. [PPoPP 2026 Best Paper Nominee](https://ppopp26.sigplan.org/details/PPoPP-2026-papers/19/CCL-D-A-High-Precision-Diagnostic-System-for-Slow-and-Hang-Anomalies-in-Large-Scale-). |
| [**ExaFT**](https://github.com/hpdss-group/ExaFT) | Fault recovery | Recovers distributed training after a rank failure — checkpoint restart, bypass, or migration to a spare device — transparent to the training framework. DCU/RCCL implementation for Megatron-LM jobs. |

**Ports:** [ExaFT-das](https://github.com/HYGON-AI/ExaFT-das), the Hygon DCU port of ExaFT, is open-sourced in the HYGON-AI community of the HYGON Industry Ecological Cooperation Organization (HIECO) as part of Hygon's AI computing software stack.

### KV Cache Compression for LLM Serving

| Project | Role | Description |
| --- | --- | --- |
| [**KVServe**](https://github.com/hpdss-group/KVServe) | Serving framework | A service-aware KV cache compression framework that reduces transfer bandwidth requirements between prefill and decode workers in disaggregated LLM serving. SIGCOMM 2026. |
| [**KVCompBench**](https://github.com/hpdss-group/KVCompBench) | Benchmark | Lossless KV cache compression benchmark with preprocessing auto-selection and an [interactive online report](https://hpdss-group.github.io/KVCompBench/). |

**Ports:** [KVServe-das](https://github.com/HYGON-AI/KVServe-das), the Hygon DCU port of KVServe with SGLang integration, is open-sourced in the HYGON-AI community of the HYGON Industry Ecological Cooperation Organization (HIECO) as part of Hygon's AI computing software stack.

### Other ML Systems Projects

| Project | Role | Description |
| --- | --- | --- |
| [**ENEC**](https://github.com/hpdss-group/ENEC) | Model weight compression | Lossless compression of AI model weights optimized for Ascend NPUs, reducing the volume of weight data transferred during inference. ISCA 2026. |
| [**ElasticMM**](https://github.com/hpdss-group/ElasticMM) | Multimodal serving system | An elastic serving system for multimodal LLMs that decouples inference stages and adapts resource allocation to requests with different modality mixes. |

### Quantum-Supercomputing Convergence

| Project | Role | Description |
| --- | --- | --- |
| [**CompQSim**](https://github.com/hpdss-group/CompQSim) | Quantum circuit simulator | A compression-centric quantum circuit simulator, applying the group's data compression techniques to large-scale quantum circuit simulation. |

### Other Projects

| Project | Role | Description |
| --- | --- | --- |
| [**DNA-HDMT**](https://github.com/hpdss-group/DNA-HDMT) | DNA data storage | Code and data for hierarchical DNA movable-type (HDMT) storage, including digital encoding, demand-guided movable-type preparation, robotic and acoustic transfer, recognition, and file reconstruction. |

### Scientific Data Compression

Our flagship scientific data compression systems are developed and released through [**OpenSDC**](https://github.com/opensdc-org), an open community for scientific data compression:

| Project | Role | Description |
| --- | --- | --- |
| [**Falcons**](https://github.com/opensdc-org/Falcons) | Lossy compressor | Error-bounded lossy compression for parallel scientific applications. PPoPP 2027. Deployed on Sugon OneScience. |
| [**PhotonZip**](https://github.com/opensdc-org/PhotonZip) | Light-source data compression | Compression software for light-source (synchrotron) data. NPC 2026. Deployed at the National High Energy Physics Science Data Center, supporting HEPS. |
| [**ClustraComp**](https://github.com/opensdc-org/ClustraComp) | Lossless storage compression | Groups similar file chunks before lossless compression with LZ4 or Zstandard. NPC 2026. |

Our scientific data compression software is available through [**OpenSDC**](https://github.com/opensdc-org), an open community for scientific data compression.

[**OpenSDC website**](https://opensdc-org.github.io/) · [Benchmark and leaderboard](https://opensdc-org.github.io/benchmark/) · [Research survey](https://opensdc-org.github.io/survey/)

---

## 中文

我们是中国科学院计算技术研究所高性能数据系统与软件课题组（HPDSS），致力于研发支撑大规模 AI 训练与推理的高效基础软件。在分布式训练中，我们开发集合通信库，评测压缩对通信性能的影响，并诊断通信变慢或挂起的原因。在大模型推理中，我们通过压缩 KV 缓存降低传输开销。课题组也通过 OpenSDC 开发和推广科学数据压缩软件。同时，课题组探索量超融合，研发以压缩为核心的量子电路模拟器。

### 分布式训练中的集合通信

| 项目 | 类型 | 简介 |
| --- | --- | --- |
| [**COCCL**](https://github.com/hpdss-group/COCCL) | 通信库 | 将压缩与精度控制融入集合通信，减少分布式训练中的数据传输量。PPoPP 2026；MegaCC，SC 2026。 |
| [**CC-Bench**](https://github.com/hpdss-group/CC-Bench) | 基准评测 | 面向高性能计算和 AI 工作负载，评估在集合通信中使用压缩的效果。 |

**移植：**[R-COCCL](https://github.com/HYGON-AI/R-COCCL-das) 是 COCCL 面向海光 DCU 的 ROCm/HIP 移植，已开源至海光光合社区（HYGON-AI），纳入海光智算软件栈；其通信压缩编解码插件维护在 [coccl-codecs-dcu](https://github.com/hpdss-group/coccl-codecs-dcu)。


### 分布式训练故障诊断与恢复

大规模训练作业中某个 rank 变慢、挂起或故障时，CCL-D 定位相关进程，ExaFT 让作业恢复继续——诊断与恢复形成一条完整链路。

| 项目 | 类型 | 简介 |
| --- | --- | --- |
| [**CCL-D**](https://github.com/hpdss-group/CCL-D) | 故障诊断 | 检测集合通信变慢或挂起，并定位相关进程（rank）。仓库提供基于 NCCL 和 RCCL 的实验实现。获 [PPoPP 2026 最佳论文奖提名](https://ppopp26.sigplan.org/details/PPoPP-2026-papers/19/CCL-D-A-High-Precision-Diagnostic-System-for-Slow-and-Hang-Anomalies-in-Large-Scale-)。 |
| [**ExaFT**](https://github.com/hpdss-group/ExaFT) | 故障恢复 | 容错集合通信框架：rank 故障后不丢整单地恢复训练——从 checkpoint 重启、移除故障副本继续，或迁移到备用设备——恢复对训练框架透明。面向 DCU/RCCL 的实现，集成 Megatron-LM。 |

**移植：**[ExaFT-das](https://github.com/HYGON-AI/ExaFT-das) 是 ExaFT 面向海光 DCU 的适配版本，已开源至海光光合社区（HYGON-AI），纳入海光智算软件栈。

### 大模型推理 KV 缓存压缩

| 项目 | 类型 | 简介 |
| --- | --- | --- |
| [**KVServe**](https://github.com/hpdss-group/KVServe) | 推理系统框架 | 面向预填充与解码分离的大模型推理服务，按服务需求压缩 KV 缓存，降低两阶段之间的数据传输带宽需求。发表于 SIGCOMM 2026。 |
| [**KVCompBench**](https://github.com/hpdss-group/KVCompBench) | 基准评测 | KV 缓存无损压缩评测基准，含预处理自动配置优选与[在线交互报告](https://hpdss-group.github.io/KVCompBench/)。 |

**移植：**[KVServe-das](https://github.com/HYGON-AI/KVServe-das) 是 KVServe 面向海光 DCU 的适配版本，集成 SGLang，已开源至海光光合社区（HYGON-AI），纳入海光智算软件栈。

### 其他机器学习系统项目

| 项目 | 类型 | 简介 |
| --- | --- | --- |
| [**ENEC**](https://github.com/hpdss-group/ENEC) | 模型权重压缩 | 面向昇腾 NPU 优化的模型权重无损压缩技术，可减少推理过程中的权重传输量。发表于 ISCA 2026。 |
| [**ElasticMM**](https://github.com/hpdss-group/ElasticMM) | 多模态推理系统 | 解耦多模态大模型的推理阶段，根据不同模态的请求动态分配资源。 |

### 量超融合

| 项目 | 类型 | 简介 |
| --- | --- | --- |
| [**CompQSim**](https://github.com/hpdss-group/CompQSim) | 量子电路模拟器 | 以压缩为核心的量子电路模拟器，将课题组的数据压缩技术用于大规模量子电路模拟。 |

### 其他项目

| 项目 | 类型 | 简介 |
| --- | --- | --- |
| [**DNA-HDMT**](https://github.com/hpdss-group/DNA-HDMT) | DNA 数据存储 | 分层 DNA 活字（HDMT）存储的代码与数据，涵盖数字编码、按需活字制备、机器人与声学转移、识别与文件重建。 |

### 科学数据压缩

课题组的旗舰科学数据压缩系统通过 [**OpenSDC 开放科学数据压缩社区**](https://github.com/opensdc-org) 开发与发布：

| 项目 | 类型 | 简介 |
| --- | --- | --- |
| [**Falcons**](https://github.com/opensdc-org/Falcons) | 有损压缩器 | 面向并行科学应用的误差可控有损压缩。PPoPP 2027。已落地曙光 OneScience 平台。 |
| [**PhotonZip**](https://github.com/opensdc-org/PhotonZip) | 光源数据压缩 | 面向光源（同步辐射）数据的压缩软件。NPC 2026。已落地国家高能物理科学数据中心，支撑 HEPS 光源数据管理。 |
| [**ClustraComp**](https://github.com/opensdc-org/ClustraComp) | 无损存储压缩 | 将相似文件块分组后用 LZ4 或 Zstandard 做无损压缩。NPC 2026。 |

课题组的科学数据压缩软件可在 [**OpenSDC 开放科学数据压缩社区**](https://github.com/opensdc-org) 获取。

[**OpenSDC 官网**](https://opensdc-org.github.io/) · [评测与榜单](https://opensdc-org.github.io/benchmark/) · [研究综述](https://opensdc-org.github.io/survey/)
