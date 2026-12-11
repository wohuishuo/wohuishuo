<div align="center">

# wohuishuo

**Computer Science @ Beijing Institute of Technology (BIT) · 北京理工大学计算机学院**  
**Multi-Agent Systems · LLM Evaluation · Backend & Android Engineering · Formal Verification**

[简体中文](#-方向与工程重点) · [English](#english-overview) · [Foundry](https://github.com/wohuishuo/agentic-engineering-foundry) · [Hyper-Harness](https://github.com/wohuishuo/codex-hyper-harness) · [Hanzo SDK PR #61](https://github.com/hanzoai/python-sdk/pull/61) · [Xingluo](https://github.com/wohuishuo/xingluo)

</div>

---

## 🧭 方向与工程重点

北京理工大学计算机科学与技术本科在读（2027 届）。主要关注 **多智能体代码生成与自动化评测、后端分布式可靠性、Android 原生工程、高性能算法与 Lean 4 形式化验证**。在项目中负责架构拆解、约束定义、执行沙箱设计与最终验收。

---

## 🔬 核心科研与工程项目（Private · 按工程重量级排序）

> 以下为毕业设计、大型应用与竞赛主仓，当前为 `Private`（链接保留，视阶段整理开源；公开仓库代码统计见 [metrics.md](metrics.md)）。

| 仓库 | 状态 | 解决的核心问题与做法 | 技术栈 |
|---|---|---|---|
| [**evo-code-harness**](https://github.com/wohuishuo/evo-code-harness) | `Private` | **本科毕业设计**：针对无标准答案代码生成中“模型自写测试自证通过”、错题污染后续任务与科学库沙箱死锁问题，物理隔离编码与盲测 Agent，构建单线程 `Zygote + memfd + cgroup v2` 离线沙箱与 AST 单文件内联打包；在多卡 `Qwen2.5-Coder-7B` 上对照 11 篇主流基线验证效果，并用 Lean 4 形式化证明零样例不可识别性与硬契约防退化边界 | Python, vLLM, Lean 4, cgroup |
| [**bookrealm-platform**](https://github.com/wohuishuo/bookrealm-platform) | `Private` | **BookRealm 跨端阅读平台**：后端通过 PostgreSQL 咨询锁 + Outbox 实现章节交易幂等与免费作品零空窗换版，用 Temporal 隔离 PDF 解析子进程并通过崩溃/丢回执/重启恢复演练；Android 端修复 20 线程并发写回丢图竞态、320 页 PDF 强停恢复与模拟器直跑链路，冷启动由 `4.9 s` 降至 `2.87 s` | Java 21, Spring Boot, PostgreSQL, Temporal, Kotlin Compose |
| [**ucup-2026-winter-qaia-ldpc**](https://github.com/wohuishuo/ucup-2026-winter-qaia-ldpc) | `Private` | **UCup 2026 LDPC/16-QAM 译码**：C++20 AVX2 多阶段求解器，排查修复了批大小扩张时的队列饥饿（`9.76 → 3.15 s`）与数千倍哈希碰撞减速；探索分支赛中曾长期位居前 4（`2,453,920`），严格满足内存 $O(N)$ 与零硬翻转赛规的合规分支达 `2,250,000+`；用 Lean 4 对规则边界与算子合法空间做形式化校验 | C++20 (AVX2), Lean 4, Python |
| **Inkling 2 Mini 安全与可解释性研究** *(本地研究仓)* | `Private` | **26.4B Looped-MoE 过度拒绝机制研究**：A100-80GB 全 48 逻辑层线性探针（定位良性误拒在 Loop 3 攀升至 AUROC `0.851`、真安全可分 `0.973`）与 7 组循环条件 LoRA / FiLM 消融（等参数下 `L3` 良性误拒显著低于 `L1` 且保持 96.4% 有害拒绝） | PyTorch, LoRA, FiLM, A100 |
| [**arena-self-evolver**](https://github.com/wohuishuo/arena-self-evolver) | `Private` | **通用算法自进化实验框架**：将上下文总线、盲测裁判与算子库解耦，利用统计残差检验区分确定性结构规律与随机噪声，在两类异构优化问题上对照验证多机制协同增益 | Python, C++ |
| [**city-scavenger-godot**](https://github.com/wohuishuo/city-scavenger-godot) | `Private` | **Roblox → Godot 跨引擎游戏移植**：保持领域规则与引擎解耦，实现日志重放与哈希链坏尾恢复存档、全状态 HUD 缓存与地块合批绘制，Vulkan 桌面帧时间由 `4.73` 降至 `1.95 ms` | Luau, GDScript, Python |
| [**cc-video-pipeline**](https://github.com/wohuishuo/cc-video-pipeline) | `Private` | **多语言视频自动化工作台**：集成 Whisper / NLLB / DeepSeek / Qwen TTS / FFmpeg，以控制端独占 SQLite 租约与代次令牌防过期进程覆写，支持 GPU 并发门控与失败阶段精确续跑 | Python, FFmpeg, SQLite |
| [**algo-arena-knowledge**](https://github.com/wohuishuo/algo-arena-knowledge) | `Private` | **算法工程与形式化验证模板库**：沉淀组合启发式、稀疏线性求解、Lean 4 规约框架、对抗性 Fuzzing 与泛化退化反例 | Python, Lean 4 |

---

## 🚀 公开项目与开源贡献（Public · 按工程含金量排序）

| 仓库 | 内容与亮点 | 技术栈 | 入口 |
|---|---|---|---|
| [**agentic-engineering-foundry**](https://github.com/wohuishuo/agentic-engineering-foundry) | 多代理软件工程脚手架（MIT）：分离任务权威与规范文档，通过动态并发限流 + 本地构建单锁、二分错误隔离、静态架构检查与清空记忆的独立审计，解决多 Agent 改大仓库时的抢锁与跑偏问题 | Python, OpenSpec, Beads, Gradle, ADB | [实战复盘](https://github.com/wohuishuo/agentic-engineering-foundry/blob/main/blog/00-from-codex-to-foundry.md) · [脚手架](https://github.com/wohuishuo/agentic-engineering-foundry/blob/main/templates/init_foundry.py) |
| [**codex-hyper-harness**](https://github.com/wohuishuo/codex-hyper-harness) | 分层多代理编排工具（MIT）：用零 Token 确定性脚本负责状态巡检、优先级构建队列与配置防篡改，按任务难度分级路由模型，减少空话空转与编译阻塞 | Python, TOML, SQLite | [架构说明](https://github.com/wohuishuo/codex-hyper-harness/blob/main/docs/ARCHITECTURE.md) · [中文](https://github.com/wohuishuo/codex-hyper-harness/blob/main/README.zh-CN.md) |
| [**Hanzo Python SDK**](https://github.com/hanzoai/python-sdk) | 外部开源贡献：修复官方示例与线上 API 字段不一致，补充同步/异步 SSE 流式接口与流式工具调用分片组装的传输层测试 | Python, SSE, pytest | [已合并 PR #61](https://github.com/hanzoai/python-sdk/pull/61) |
| [**xingluo**](https://github.com/wohuishuo/xingluo) | Android 9+ 纯 Java 媒体下载引擎（`v2.1.0`）：无重型原生 `.so` 依赖，经 R8 压缩至 `0.80 MB`，支持多线程 Range 断点续传、AES-128 HLS/FLV 封装与 BitTorrent，内置本地 HTTP 服务模拟弱网、链接过期与画质回退验证 | Pure Java, OkHttp, MediaMuxer, R8 | [Release v2.1.0](https://github.com/wohuishuo/xingluo/releases/latest) · [EN](https://github.com/wohuishuo/xingluo/blob/main/README.en.md) |
| [**mips-cpu-lab**](https://github.com/wohuishuo/mips-cpu-lab) | MIPS CPU 与 FPGA 实验：Verilog 实现单周期与五级流水线 CPU、CP0 异常与两路写回 Cache，用 Python 黄金模型逐周期比对并在 XC7A35T FPGA 实板验证，附在线交互演示 | Verilog, SystemVerilog, Python, JS/SVG | [在线工坊](https://wohuishuo.github.io/mips-cpu-lab/lab/?lang=zh) · [EN](https://github.com/wohuishuo/mips-cpu-lab/blob/main/README.en.md) |
| [**tide-archive-godot**](https://github.com/wohuishuo/tide-archive-godot) | Godot 4 离线调查游戏（`v4.0`）：数据驱动规则引擎、Excel 人物卡与本地文档导入、自定义惯性滚动与后台线程 JPG 预解码（720×1280 实测 `p95 = 16.76 ms`） | Godot 4, GDScript, Shaders, Python | [README](https://github.com/wohuishuo/tide-archive-godot#readme) |
| [**personal-proxy-setup**](https://github.com/wohuishuo/personal-proxy-setup) | 容器化多协议路由实验场（MIT）：双内网非 root 隔离测试、配置无断流热重载、启动失败自动回退维护前版本与丢包故障切换演练 | Docker Compose, Mihomo, Caddy, Python | [中文](https://github.com/wohuishuo/personal-proxy-setup/blob/main/README.zh-CN.md) · [证据](https://github.com/wohuishuo/personal-proxy-setup/blob/main/docs/evidence.md) |
| [**user-center-team-project**](https://github.com/wohuishuo/user-center-team-project) | 全栈账户中心参考实现与工程书：JWT 鉴权、RBAC、Redis 缓存与 Docker Compose 一键启动 | Java 21, Spring Boot 3.3, React 19, MySQL 8, Redis 7 | [在线工程书](https://wohuishuo.github.io/user-center-team-project/) |
| [**spring-android-reading-demo**](https://github.com/wohuishuo/spring-android-reading-demo) | 早期 Spring Boot 多服务 + Android Compose + RabbitMQ + RAG 阅读器教学归档 | Spring Boot 3, Kotlin Compose, RabbitMQ, RAG | [Archived Demo](https://github.com/wohuishuo/spring-android-reading-demo#readme) |

---

## 🔍 解决过的具体工程问题

- **科学库沙箱死锁与盲测隔离（[`evo-code-harness`](https://github.com/wohuishuo/evo-code-harness)）**：在 139 个科学计算库环境下直接 `fork` 触发 OpenBLAS 锁死锁与匿名管道写满阻塞；改用单线程 `Zygote + memfd + cgroup v2` 隔离沙箱、AST 静态内联打包与编测物理隔离，同时用 Lean 4 证明了零样例不可识别性与分层棘轮防退化边界。
- **高负载队列饥饿与 NPU 推理语义审计（[`ucup-2026-winter-qaia-ldpc`](https://github.com/wohuishuo/ucup-2026-winter-qaia-ldpc) & 昇腾 A3）**：在 UCup 译码中排查出批大小从 100 扩至 500 时未收敛帧占满预算引发的队列饥饿（单题耗时 `9.76 → 3.15 s`）与参数耦合导致的数千倍碰撞减速，并用 Lean 4 明确了规则边界；在昇腾 A3 35B MoE 长上下文（208K）推理优化中，将 494 请求耗时由 `6,037 s` 压至 `4,933 s`（`GSM8K 90.45%`），并审计移除了 4 处存在语义风险的激进运行时补丁。
- **事务幂等、并发竞态与测试假绿治理（[`bookrealm-platform`](https://github.com/wohuishuo/bookrealm-platform) · [Foundry](https://github.com/wohuishuo/agentic-engineering-foundry)）**：后端用 PostgreSQL 咨询锁 + Outbox 实现章节交易幂等和免费作品零空窗换版，Temporal 异步解析通过强杀进程/丢回执/重启三类演练，索引与执行计划优化将 P95 由 `52.4 → 26.4 ms` 与 `42.2 → 0.32 ms`；Android 端复现并修复了 20 线程 `StateFlow` 写回覆盖竞态，绕过 AGP 9 模拟器 ADB 端口丢失缺陷直跑仪器测试，冷启由 `4.9 s` 降至 `2.87 s`。
- **上游社区修复与硬件实板验证（[Hanzo PR #61](https://github.com/hanzoai/python-sdk/pull/61) · [MIPS](https://github.com/wohuishuo/mips-cpu-lab) · [Xingluo](https://github.com/wohuishuo/xingluo)）**：在 Hanzo Python SDK 合并 PR #61 补全 SSE 流式接口与分片组装测试；Verilog 实现 MIPS CPU 并在 XC7A35T FPGA 实板验证；在纯 Java Android 下载引擎中用本地 HTTP 服务复现并修复了多段回退丢画质的问题（720p 不再误落回 360p）。

---

<a id="english-overview"></a>

## 🌐 English Overview

CS undergraduate at **Beijing Institute of Technology (BIT, Class of 2027)**. My engineering work centers on **Multi-Agent Code Generation & Evaluation**, **Backend Reliability & Native Android**, and **Algorithmic Optimization & Formal Verification (Lean 4)**. Across projects, I focus on architecture decomposition, isolated execution sandboxes, automated guardrails, and reproducible verification.

### 🔬 Core Research & Large Systems (Private · Ranked by Impact)

> Currently `Private` (links reserved for future release; public repository stats in [metrics.md](metrics.md)).

| Repository | Visibility | Problem & Engineering Approach | Stack |
|---|---|---|---|
| [**evo-code-harness**](https://github.com/wohuishuo/evo-code-harness) | `Private` | **Undergraduate Thesis**: Prevents coder–tester self-collusion, negative memory transfer, and 139-library `fork` deadlocks in oracle-free code generation via physically isolated agents, a single-thread `Zygote + memfd + cgroup v2` sandbox, AST single-file bundling, multi-GPU evaluation against 11 baselines on `Qwen2.5-Coder-7B`, and Lean 4 monotonicity proofs | Python, vLLM, Lean 4, cgroup |
| [**bookrealm-platform**](https://github.com/wohuishuo/bookrealm-platform) | `Private` | **BookRealm Cross-Platform Reading System**: Single-transaction PostgreSQL advisory locks + Outbox for idempotent billing and zero-gap publication swaps, crash-tested Temporal PDF workflows, SQL P95 tuning (`52.4 → 26.4 ms`, `42.2 → 0.32 ms`); Android 20-thread `StateFlow` race fix, 320-page PDF process-death restore & cold start cut from `4.9 s` to `2.87 s` | Java 21, Spring Boot, PostgreSQL, Temporal, Kotlin Compose |
| [**ucup-2026-winter-qaia-ldpc**](https://github.com/wohuishuo/ucup-2026-winter-qaia-ldpc) | `Private` | **UCup 2026 LDPC/16-QAM Decoding**: C++20 AVX2 multi-stage solver fixing batch-scaling queue starvation (`9.76 → 3.15 s`) and a 7,000× hash-collision slowdown; exploratory branch held top-4 territory mid-contest (`2,453,920`), strictly compliant $O(N)$ branch reached `2,250,000+`, with Lean 4 formalization checking rule boundaries | C++20 (AVX2), Lean 4, Python |
| **Inkling 2 Mini Looped-MoE Safety Study** *(Local Research)* | `Private` | **26.4B Looped-MoE Over-Refusal Interpretability & Calibration**: A100-80GB 48-logical-layer linear probing (localizing benign over-refusal surge in Loop 3, peak AUROC `0.851`, true safety separable at `0.973`) and 7-subset Loop-Conditioned LoRA / FiLM ablations (`L3` cuts benign refusals sharply vs. parameter-matched `L1` at 96.4% unsafe refusal) | PyTorch, LoRA, FiLM, A100 |
| [**arena-self-evolver**](https://github.com/wohuishuo/arena-self-evolver) | `Private` | **Algorithm Self-Evolution Framework**: Decouples context, blind referee, and operator repositories, using statistical residual testing to separate structural laws from random noise across two distinct optimization domains | Python, C++ |
| [**city-scavenger-godot**](https://github.com/wohuishuo/city-scavenger-godot) | `Private` | **Roblox → Godot Cross-Engine Port**: Preserved domain rules across engines with command-replay + hash-chain save recovery, full-state HUD caching, and chunked rendering (`4.73 → 1.95 ms` Vulkan frame time) | Luau, GDScript, Python |
| [**cc-video-pipeline**](https://github.com/wohuishuo/cc-video-pipeline) | `Private` | **Multilingual Video Workbench**: Whisper / NLLB / DeepSeek / Qwen TTS / FFmpeg pipeline coordinated by single-writer SQLite leases and generation tokens to prevent stale worker overwrites, with GPU gating and resumable stages | Python, FFmpeg, SQLite |
| [**algo-arena-knowledge**](https://github.com/wohuishuo/algo-arena-knowledge) | `Private` | **Algorithmic & Formal Verification Templates**: Reusable combinatorial heuristics, sparse linear solvers, Lean 4 specification templates, adversarial fuzzers & verified counterexamples | Python, Lean 4 |

### 🚀 Open-Source Portfolio & Contributions (Public · Ranked by Impact)

| Repository | Summary | Stack | Links |
|---|---|---|---|
| [**agentic-engineering-foundry**](https://github.com/wohuishuo/agentic-engineering-foundry) | Multi-agent SE harness (MIT): separates task authority from specs, pairs adaptive concurrency with single-locked local builds, bisect merge isolation, static architecture guards & stateless diff auditing | Python, OpenSpec, Beads, Gradle, ADB | [Overview (EN)](https://github.com/wohuishuo/agentic-engineering-foundry/blob/main/README.en.md) · [CLI](https://github.com/wohuishuo/agentic-engineering-foundry/blob/main/templates/init_foundry.py) |
| [**codex-hyper-harness**](https://github.com/wohuishuo/codex-hyper-harness) | Tiered multi-agent orchestrator (MIT): deterministic zero-token supervisor for stall recovery, priority build queues, SHA-256 config tamper protection & tiered model routing | Python, TOML, SQLite | [Architecture](https://github.com/wohuishuo/codex-hyper-harness/blob/main/docs/ARCHITECTURE.md) · [README](https://github.com/wohuishuo/codex-hyper-harness/blob/main/README.md) |
| [**Hanzo Python SDK**](https://github.com/hanzoai/python-sdk) | External open-source PR: fixed example API schema drift, added sync/async SSE streaming helpers & transport tests verifying streamed tool-call assembly | Python, SSE, pytest | [Merged PR #61](https://github.com/hanzoai/python-sdk/pull/61) |
| [**xingluo**](https://github.com/wohuishuo/xingluo) | Pure-Java Android 9+ media engine (`v2.1.0`): zero heavy native `.so` libraries, R8-shrunk to `0.80 MB`, supporting multi-threaded Range resume, AES-128 HLS/FLV muxing & BitTorrent, verified against a local mock HTTP server for link expiry and resolution fallback | Pure Java, OkHttp, MediaMuxer, R8 | [Release v2.1.0](https://github.com/wohuishuo/xingluo/releases/latest) · [EN](https://github.com/wohuishuo/xingluo/blob/main/README.en.md) |
| [**mips-cpu-lab**](https://github.com/wohuishuo/mips-cpu-lab) | Verilog MIPS CPU & FPGA lab: single-cycle SoC verified on XC7A35T board, 5-stage pipeline & 2-way write-back cache co-simulated cycle-by-cycle against a Python golden model + interactive web lab | Verilog, SystemVerilog, Python, JS/SVG | [Interactive Lab](https://wohuishuo.github.io/mips-cpu-lab/lab/?lang=en) · [EN](https://github.com/wohuishuo/mips-cpu-lab/blob/main/README.en.md) |
| [**tide-archive-godot**](https://github.com/wohuishuo/tide-archive-godot) | Offline Godot 4 investigation game (`v4.0`): data-driven rules engine, Excel sheet & document importer, custom inertial scrolling & background JPG pre-decoding (`p95 = 16.76 ms`) | Godot 4, GDScript, Shaders, Python | [README](https://github.com/wohuishuo/tide-archive-godot#readme) |
| [**personal-proxy-setup**](https://github.com/wohuishuo/personal-proxy-setup) | Containerized multi-protocol routing lab (MIT): dual-network non-root isolation, zero-drop config reload, automatic rollback to pre-maintenance version on startup failure & packet-loss failover checks | Docker Compose, Mihomo, Caddy, Python | [README](https://github.com/wohuishuo/personal-proxy-setup/blob/main/README.md) · [Evidence](https://github.com/wohuishuo/personal-proxy-setup/blob/main/docs/evidence.md) |
| [**user-center-team-project**](https://github.com/wohuishuo/user-center-team-project) | Full-stack identity reference + VitePress engineering book: JWT, RBAC, Redis cache & Docker Compose | Java 21, Spring Boot 3.3, React 19, MySQL 8, Redis 7 | [Book](https://wohuishuo.github.io/user-center-team-project/) |
| [**spring-android-reading-demo**](https://github.com/wohuishuo/spring-android-reading-demo) | Archived early teaching demo: Spring Boot microservices, Compose client, RabbitMQ events & RAG Q&A | Spring Boot 3, Kotlin Compose, RabbitMQ, RAG | [README (EN)](https://github.com/wohuishuo/spring-android-reading-demo/blob/main/README.en.md) |

### 🔍 Specific Engineering Problems Solved

- **Scientific-Library Sandbox Deadlocks & Blind Testing ([`evo-code-harness`](https://github.com/wohuishuo/evo-code-harness))**: Eliminated OpenBLAS mutex deadlocks and pipe stalls when running 139 Python libraries via a single-thread `Zygote + memfd + cgroup v2` sandbox, AST transitive single-file bundling, and zero-source blind testing; proved unanchored non-identifiability and non-regressive hard-contract selection in Lean 4.
- **Batch Queue Starvation & NPU Inference Patch Auditing ([`ucup-2026-winter-qaia-ldpc`](https://github.com/wohuishuo/ucup-2026-winter-qaia-ldpc) & Ascend A3)**: Diagnosed queue starvation when live batch size scaled from 100 to 500 (`9.76 → 3.15 s` after rate-gated throttling) and a 7,000× hash-collision slowdown in C++20 AVX2 LDPC decoding, using Lean 4 to verify rule boundaries; on Ascend A3 35B MoE (`208K` context) inference, cut 494-request wall time from `6,037 s` to `4,933 s` (`90.45%` GSM8K) and audited out 4 semantically risky runtime patches.
- **Transactional Consistency, Concurrency Races & False-Green Tests ([`bookrealm-platform`](https://github.com/wohuishuo/bookrealm-platform) · [Foundry](https://github.com/wohuishuo/agentic-engineering-foundry))**: Used PostgreSQL advisory locks + Outbox for idempotent billing and zero-gap swaps, verified Temporal PDF recovery across worker-kill/lost-receipt/restart faults, and cut SQL P95 latency (`52.4 → 26.4 ms`, `42.2 → 0.32 ms`); reproduced and fixed a 20-thread Android `StateFlow` overwrite race, bypassed an AGP 9 emulator ADB-port drop via direct instrumentation, and reduced cold start from `4.9 s` to `2.87 s`.
- **Upstream Open Source & Hardware Verification ([Hanzo PR #61](https://github.com/hanzoai/python-sdk/pull/61) · [MIPS](https://github.com/wohuishuo/mips-cpu-lab) · [Xingluo](https://github.com/wohuishuo/xingluo))**: Merged PR #61 adding SSE streaming and tool-call assembly tests to Hanzo Python SDK; verified a Verilog MIPS CPU on an XC7A35T FPGA board; reproduced and fixed resolution fallback loss (720p falling back to 360p) using an embedded local HTTP test server.
