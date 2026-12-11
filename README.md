<div align="center">

# wohuishuo

**Computer Science @ Beijing Institute of Technology (BIT) · 北京理工大学计算机学院**  
**Multi-Agent Engineering · Full-Stack & Android Systems · Formal Verification & Algorithmic Optimization**

[简体中文](#-研究与工程方向) · [English Overview](#english-overview) · [Foundry (MIT)](https://github.com/wohuishuo/agentic-engineering-foundry) · [Hyper-Harness (MIT)](https://github.com/wohuishuo/codex-hyper-harness) · [Hanzo SDK PR #61](https://github.com/hanzoai/python-sdk/pull/61) · [星落 Xingluo v2.1](https://github.com/wohuishuo/xingluo/releases/latest)

</div>

---

## 🧭 研究与工程方向

计算机科学与技术专业本科，实践覆盖 **AI 智能体自进化与评测基础设施、高可靠后端与 Android 原生系统、算法工程与形式化验证（Lean 4）**。在科研、开源与跨端项目中主要负责**系统架构设计、契约与不变量定义、确定性工程护栏（Harness / Fitness Guards）以及端到端实测验收**。

---

## 🔬 核心科研、算法与旗舰工程（Flagship Research, Algorithms & Systems · Private，按含金量排序）

> 以下为核心科研、大型全栈平台与高难算法竞赛主仓，当前为 `Private`（链接已预留，视阶段逐步整理开源；公开仓库统计见 [metrics.md](metrics.md)）。

| 仓库（预留链接） | 状态 | 方向与核心内容 | 技术栈与实测规模 |
|---|---|---|---|
| [**evo-code-harness**](https://github.com/wohuishuo/evo-code-harness) | `Private` | **本科毕业设计科研平台**：无标准答案流式代码生成双库自进化，**Arena 1 → Arena 22** 连续迭代至 **Evo-Unified** 六轴正交算子代数，附学术进化树 v6（`1,625` 节点/`3,511` 边）、跨谱系关系图（`1,300` 节点/`1,816` 边）与全宇宙问题-解图谱 | Python, vLLM, Lean 4 (`0 sorry`), Docker/cgroup · `50.5k` 核心代码 · **84,630 实机 GPU 轨迹** |
| [**bookrealm-platform**](https://github.com/wohuishuo/bookrealm-platform) | `Private` | **Yano / BookRealm 全栈跨端阅读平台**：Wave 1→41 本地全栈基本收口，后端强一致事务/Outbox/Temporal/PG 18.6 + Android Compose 离线阅读、并发竞态修复与 11 屏视觉门控 | Kotlin, Java 21, Spring Boot, PostgreSQL 18.6, Temporal · **966k 有效代码**（测试 `478k`） |
| [**ucup-2026-winter-qaia-ldpc**](https://github.com/wohuishuo/ucup-2026-winter-qaia-ldpc) | `Private` | **UCup 2026 LDPC/16-QAM 求解与形式化证明**：非受限边腔体算法探索达 **`2,453,920`**（赛中长期位居前 4 区间），严格合规纯 $O(N)$ 四算子路线达 **`~2,250,000` 级**（`~2,256,574`），含 12 类工程陷阱复盘与演化树工作台 | C++20 AVX2/FMA, **Lean 4 (`142` 文件 / `1,028` 定理 `0 sorry`)**, Python · `84.8k` 行 |
| [**arena-self-evolver**](https://github.com/wohuishuo/arena-self-evolver) | `Private` | **FPOE v2.0 自主算法自进化引擎**：三同层智能库 ($C \times T \times F$)、$F$-检验残差光谱断层扫描、三层盲测 AOE-EM、14 臂双域受控矩阵与八大经典工程守卫 | Python, C++, HTML · `17.7k` 行 · `46/46` pytest · `F-01..F-07` 全绿 |
| [**city-scavenger-godot**](https://github.com/wohuishuo/city-scavenger-godot) | `Private` | **Roblox → Godot 跨引擎拾荒游戏体系**：419 项领域规则逐项迁移、命令重放日志存档、全状态指纹 HUD 缓存与 Vulkan 桌面帧时间优化（`4.73 → 1.95 ms`） | Luau, GDScript, Python · **256k 净代码**（Roblox `180k` + Godot 净增 `76.7k`） |
| [**cc-video-pipeline**](https://github.com/wohuishuo/cc-video-pipeline) | `Private` | **多语言视频分析与自动化制作工作台**：参考视频拆解 Skill、Whisper/NLLB/DeepSeek/Qwen TTS/FFmpeg 流水线、SQLite DAG 租约调度与 231 项恢复测试 | Python, FFmpeg, SQLite, JS/TS · `54.6k` 行 |
| [**algo-arena-knowledge**](https://github.com/wohuishuo/algo-arena-knowledge) | `Private` | **算法工程与形式化验证知识库**：组合启发式、稀疏线性/LDPC、Lean 4 证明模板、对抗性 Fuzzing、反例库与 PII 自动脱敏知识沉淀 CLI | Python, Lean 4 |

---

## 🚀 公开开源项目与社区贡献（Open-Source Portfolio & Contributions · Public，按含金量排序）

| 项目 / 仓库 | 定位与核心特点 | 技术栈 | 入口与交付物 |
|---|---|---|---|
| [**agentic-engineering-foundry**](https://github.com/wohuishuo/agentic-engineering-foundry) | **多代理软件工程工坊（MIT）**：任务/规范单一权威源、AIMD 动态并发、本地单锁与二分合并、静态架构适应度守卫（`F-01..F-06`）与无头 Android 模拟器验收闭环 | Python, OpenSpec, Beads, Gradle, ADB | [6 篇实战复盘](https://github.com/wohuishuo/agentic-engineering-foundry/blob/main/blog/00-from-codex-to-foundry.md) · [一键脚手架](https://github.com/wohuishuo/agentic-engineering-foundry/blob/main/templates/init_foundry.py) |
| [**codex-hyper-harness**](https://github.com/wohuishuo/codex-hyper-harness) | **分层多代理编排框架（MIT）**：零 Token 确定性监工、4 级模型路由、防队头阻塞构建队列、SHA-256 防篡改守卫、SQLite 任务看板与真实产物台账 | Python, TOML, SQLite | [架构深解](https://github.com/wohuishuo/codex-hyper-harness/blob/main/docs/ARCHITECTURE.md) · [中文说明](https://github.com/wohuishuo/codex-hyper-harness/blob/main/README.zh-CN.md) |
| [**Hanzo Python SDK**](https://github.com/hanzoai/python-sdk) | **外部开源社区贡献**：修复示例 API Schema 漂移，补全同步/异步 SSE 流式接口及工具调用分片组装传输测试（`+1,560 / -74`，13 文件） | Python, SSE, pytest | [已合并 PR #61](https://github.com/hanzoai/python-sdk/pull/61) |
| [**xingluo**](https://github.com/wohuishuo/xingluo) | **星落 Android 9+ 超轻量全能下载器（`v2.1.0`）**：纯 Java + OkHttp + R8 瘦身至 **`0.80 MB (837 KB)`**，全清晰度自选、多线程断点续传、HLS/FLV 录制、纯 Java BitTorrent 与浏览器插件联动（`86/86` 单测） | Pure Java, OkHttp 4.12, MediaMuxer, R8 | [APK v2.1.0](https://github.com/wohuishuo/xingluo/releases/latest) · [English](https://github.com/wohuishuo/xingluo/blob/main/README.en.md) |
| [**mips-cpu-lab**](https://github.com/wohuishuo/mips-cpu-lab) | **MIPS CPU 与 FPGA 硬件实验场**：单周期 SoC 通过 XC7A35T 实板验证，五级流水线 / CP0 异常 / 两路写回 Cache 联合仿真，附浏览器中英交互工坊 | Verilog, SystemVerilog, Python, JS/SVG | [在线交互工坊](https://wohuishuo.github.io/mips-cpu-lab/lab/?lang=zh) · [English](https://github.com/wohuishuo/mips-cpu-lab/blob/main/README.en.md) |
| [**tide-archive-godot**](https://github.com/wohuishuo/tide-archive-godot) | **潮痕档案 `v4.0`**：Godot 4 中文 2D 离线 CoC 7e 调查视觉小说游戏（8 案 468 场景、XLSX 人物卡与小说导入、自研 `SmoothScroll` 与后台预解码 `p95 = 16.76 ms`） | Godot 4, GDScript, Shaders, Python | [项目说明](https://github.com/wohuishuo/tide-archive-godot#readme) |
| [**personal-proxy-setup**](https://github.com/wohuishuo/personal-proxy-setup) | **可复现多协议容器化网络路由实验场（MIT）**：9 入口 7 端口部署、最小权限容器、无断流热重载、精准原子回滚与自动化故障切换测试 | Docker Compose, Mihomo, Caddy, Python | [中文指南](https://github.com/wohuishuo/personal-proxy-setup/blob/main/README.zh-CN.md) · [测试证据](https://github.com/wohuishuo/personal-proxy-setup/blob/main/docs/evidence.md) |
| [**user-center-team-project**](https://github.com/wohuishuo/user-center-team-project) | **全栈账户中心参考实现 + 工程书**：JWT 无状态鉴权、RBAC、Redis 缓存、Docker Compose 一键全栈与 VitePress 在线工程书 | Java 21, Spring Boot 3.3, React 19, MySQL 8, Redis 7 | [在线工程书](https://wohuishuo.github.io/user-center-team-project/) |
| [**spring-android-reading-demo**](https://github.com/wohuishuo/spring-android-reading-demo) | **Spring Boot 多服务 + Android 阅读器教学归档**：整合早期 5 个服务端/移动端示例、RabbitMQ 事件流、Grounded RAG 原文问答与 PRD/ADR 文档 | Spring Boot 3, Kotlin Compose, RabbitMQ, RAG | [Archived Demo](https://github.com/wohuishuo/spring-android-reading-demo#readme) |

---

## ⚡ 工程实证与研究亮点（Selected Engineering & Research Highlights）

### 1. 自主代码演化与大模型评测系统（本科毕设科研 · [`evo-code-harness`](https://github.com/wohuishuo/evo-code-harness) / [`arena-self-evolver`](https://github.com/wohuishuo/arena-self-evolver)）
- **核心问题**：冻结参数大模型在无在线标准答案的流式代码生成中，普遍面临单题失忆、测试自证串谋、跨题负迁移以及科学计算库沙箱死锁。
- **从 Arena 1→22 演进到统一算子与进化图谱**：
  - 工程落地双智能体角色物理隔离与双库自进化框架（`Evo-Code-Harness` / `FPOE v2.0`），实现只读公共契约剥壳、单题保底交卷（显式标注 `UNRESOLVED`）与硬证据写库双闸门分离、单线程 `Zygote + memfd + cgroup v2` 139 库零死锁沙箱、AST 静态传递内联零外依单文件打包、`symtable` 精确作用域去重与 `private_shim` 零断链合并。
  - 在 `Qwen2.5-Coder-7B-Instruct` 多卡真机集群（A100 / L4 / Blackwell）上历经 **Arena 1 → Arena 22** 连续逆向因果迭代，按严格 `50:50` 前半在线学习 / 后半冻结评测协议完成 **62 批完结 GPU 实验、累计 `84,630` 条去重轨迹**（`MBPP+ / HumanEval+ / BigCodeBench`），在同等或更低 Token 预算下相对基线与多篇代表性文献取得统计显著提升（Exact McNemar 检验）。
  - 进一步抽象升维至**第一性原理统一算子层（`Evo-Unified`）**：建立六轴正交算子代数（30 个方法同层坐标 + 18,000 组合交互推演器）与 **零 `sorry` Lean 4 形式化边界定理**；并构建完整的**学术进化树 v6（1,625 节点 / 3,511 边）**、**跨谱系关系图（1,300 节点 / 1,816 边，打通 6 大谱系 15/15 组合）**与**全宇宙“问题—解—解的新问题”演化图谱（1,050+ 核心节点 / 224 篇实核文献）**。

### 2. 算法竞赛、形式化证明与 NPU 长上下文推理优化（[`ucup-2026-winter-qaia-ldpc`](https://github.com/wohuishuo/ucup-2026-winter-qaia-ldpc)）
- **UCup 2026 冬季挑战赛（LDPC / 16-QAM 量子启发受限译码）**：围绕不同约束与算法路线开展系统性求解与物理归因——非受限边腔体 BP + 局部搜算法探索最高实测达 **`2,453,920`**（赛中曾长期位居榜单前 4 区间，后按严苛赛规界定为非合规对照并用于量化分解物理鸿沟）；在严格满足 $O(N)$ 节点内存、$T \le 50$ 步、$B \le 6$ 轨迹与零硬比特翻转四条赛规的约束下，构建 C++20 运行时 AVX2/FMA 四算子残差闭合求解器，定位并根治了线上队列饥饿、MMT 7,128× 碰撞爆炸与 ISD 弱列泄漏等 12 类工程陷阱，取得 **`~2,250,000` 级合规成绩**（Wave 3 `2,249,122` / KKT 修复生产版 `~2,256,574`，多分支合规最高 `2,324,292`）。同步编写 **142 份 Lean 4 文件、1,028 条定理（0 `sorry`）** 形式化界定规则权利上限，并输出交互式演化树与递归问题-解法关系图。
- **昇腾 A3 NPU 推理优化（`Qwen3.6-35B-A3B-w8a8` / `vllm-ascend`）**：面向 20 会话、494 请求、峰值上下文 `208K` 的长上下文多轮负载，修复 MTP 投机解码探测与 ACLGraph 捕获对齐，实机 494/494 请求零错误将端到端耗时由 **`6,036.8 s` 压缩至 `4,933.2 s`**（`GSM8K 90.45%`）；在后续版本中主动审计并剔除 4 项高风险运行时猴子补丁，改以模型加载阶段干净 buffer 补丁确保推理语义与上游严格一致。

### 3. 多代理软件工程治理框架与大型全栈平台实战（[`bookrealm-platform`](https://github.com/wohuishuo/bookrealm-platform) · [Foundry](https://github.com/wohuishuo/agentic-engineering-foundry) · [Hyper-Harness](https://github.com/wohuishuo/codex-hyper-harness)）
- **开源工程基础设施**：提炼出两套互补的 MIT 开源多代理编排底座——`Foundry` 解决大型存量仓库并发修改的脑裂与假绿问题（任务/规范权威分离、自适应 AIMD 云端并发配合本地构建/模拟器严格单锁、$O(k\log N)$ 投机二分合并、自动化架构适应度守卫 `F-01..F-06` 与无记忆独立审计代理）；`Hyper-Harness` 解决多线程并发冲刺的空转烧额与队列死锁问题（Tier-0 零 Token 确定性监工、4 级模型路由、防队头阻塞构建队列、SHA-256 防篡改与真实产物台账）。
- **大型跨端阅读平台全栈实证（`bookrealm-platform`）**：在 Kotlin/Compose 客户端 + Java 21/Spring Boot/PostgreSQL 18.6/Temporal 服务端（去重实测 **96.6 万行有效代码，其中测试代码 47.8 万行**）上完成 Wave 1→41 本地全栈收口：
  - **后端强一致性**：章节解锁/交易与任务受理采用 PostgreSQL 事务级咨询锁、命令回执与 Outbox 单事务共提交；免费作品换版实现单事务零空窗切换；Temporal 异步 PDF 解析在强杀 Worker、丢回执、重启服务三类故障注入下均保持严格单版本发布；数据库局部索引与执行计划调优将目标查询 P95 由 `52.4 → 26.4 ms` 及 `42.2 → 0.32 ms`。
  - **Android 并发与真机验证**：修复 20 线程封面并发写回竞态与 320 页 PDF 强停位置恢复；针对 AGP 9 热守护进程丢 ADB 端口导致测试误报 `0 tests` 的缺陷，改用 `adb am instrument` 直跑器并结合 11 屏无头模拟器视觉门控（冷启 `4,900 ms → 2,866 ms`），跑通 **7,772 项 JVM 单测、96 套模拟器测试套件与 29 套 PostgreSQL 集成套件**。

### 4. 轻量化原生开源软件、社区 PR、游戏引擎与硬件验证
- **[星落 Xingluo `v2.1.0`](https://github.com/wohuishuo/xingluo)**：无广告、无重型原生 SO 库，采用 Pure Java + OkHttp 4.12 + R8 深度压缩，将 Android 9+ 全能下载器安装包从 `4.45 MB` 压至 **`0.80 MB (837 KB)`**；支持下载前全清晰度自选、抖音登录态 1080p+ 多码率与图文、1–8 线程 Range 断点续传、AES-128 HLS/FLV 无损 MP4 封装、纯 Java BitTorrent（`BEP-0019`）、Pixiv 画师批量抓取与手机浏览器插件联动，内置本地 `MiniHttpServer` 支撑 **`86/86` 单元测试全绿**。
- **[Hanzo Python SDK PR #61](https://github.com/hanzoai/python-sdk/pull/61)**（外部已合并，`+1,560 / -74`）：修复官方示例字段漂移，为聊天接口补齐同步/异步 SSE 流式封装，并补充流式内容与工具调用分片组装的传输层测试。
- **[MIPS CPU Lab](https://github.com/wohuishuo/mips-cpu-lab)** & **[潮痕档案 `v4.0`](https://github.com/wohuishuo/tide-archive-godot)**：硬件侧完成 Verilog 单周期 SoC 的 **XC7A35T FPGA 实板验证**、五级流水线/两路写回 Cache 黄金模型联合仿真及浏览器在线交互工坊；Godot 4 离线调查游戏落地 CoC 7e 完整规则引擎、8 部原创案件（468 场景）、自研 `SmoothScroll` 与多线程 JPG 预解码（720×1280 基准 **`p95 = 16.76 ms`**）。

---

<a id="english-overview"></a>

## 🌐 English Overview (For Advisors, Researchers & Recruiters)

Computer Science undergraduate at **Beijing Institute of Technology (BIT)**. My work sits at the intersection of **Self-Evolving AI Agents & Evaluation Infrastructure**, **High-Reliability Backend & Native Android Systems**, and **Algorithmic Optimization & Formal Verification (Lean 4)**.

Across research, open-source, and full-stack projects, I operate as the **systems architect, contract/guardrail designer, and final verifier**—turning open-ended problems into explicit invariants, deterministic engineering harnesses, and reproducible end-to-end benchmarks.

---

### 🔬 Flagship Research, Algorithms & Systems (Private · Ranked by Impact)

> These flagship research, large-scale system, and competitive optimization repositories are currently `Private` (direct links are reserved for future public release; public-repo code metrics are tracked in [metrics.md](metrics.md)).

| Repository (Reserved Link) | Visibility | Focus & Verified Engineering Scope | Stack & Audited Scale |
|---|---|---|---|
| [**evo-code-harness**](https://github.com/wohuishuo/evo-code-harness) | `Private` | **Undergraduate Thesis Platform**: Oracle-free streaming code co-evolution across **Arena 1 → Arena 22**, unified into the **Evo-Unified** 6-axis orthogonal operator algebra with Academic Evolution Tree v6 (`1,625` nodes / `3,511` edges), Cross-Lineage Graph (`1,300` nodes / `1,816` edges) & Universal Problem-Solution Atlas | Python, vLLM, Lean 4 (`0 sorry`), Docker/cgroup · `50.5k` core LOC · **84,630 live GPU trajectories** |
| [**bookrealm-platform**](https://github.com/wohuishuo/bookrealm-platform) | `Private` | **Yano / BookRealm Cross-Platform Reading System**: Local full-stack closure across Wave 1→41—strongly consistent backend (transactions, Outbox, Temporal, PG 18.6) + Compose Android offline reader, concurrency fixes & 11-screen visual gate | Kotlin, Java 21, Spring Boot, PostgreSQL 18.6, Temporal · **966k audited LOC** (`478k` tests) |
| [**ucup-2026-winter-qaia-ldpc**](https://github.com/wohuishuo/ucup-2026-winter-qaia-ldpc) | `Private` | **UCup 2026 LDPC/16-QAM Optimization & Formal Proofs**: Unconstrained cavity-BP exploration reached **`2,453,920`** (holding top-4 territory during the contest); strictly compliant $O(N)$ 4-operator solver achieved **`~2,250,000`-class scores** (`~2,256,574`), with 12 documented failure traps & interactive evolution workbench | C++20 AVX2/FMA, **Lean 4 (`142` files / `1,028` theorems, `0 sorry`)**, Python · `84.8k` LOC |
| [**arena-self-evolver**](https://github.com/wohuishuo/arena-self-evolver) | `Private` | **FPOE v2.0 Autonomous Algorithm Discovery Engine**: 3 co-level pluggable repositories ($C \times T \times F$), $F$-calibrated spectral residual tomography, 3-layer blind AOE-EM arbiter, 14-arm dual-domain controlled matrix & executable engineering guardrails | Python, C++, HTML · `17.7k` LOC · `46/46` pytest · `F-01..F-07` pass |
| [**city-scavenger-godot**](https://github.com/wohuishuo/city-scavenger-godot) | `Private` | **Roblox → Godot Cross-Engine Survival Game**: 419-module parity port preserving domain architecture, command-replay save logs, full-state HUD caching & Vulkan frame-time reduction (`4.73 → 1.95 ms`) | Luau, GDScript, Python · **256k net LOC** (Roblox `180k` + Godot net `76.7k`) |
| [**cc-video-pipeline**](https://github.com/wohuishuo/cc-video-pipeline) | `Private` | **Multilingual Video Analysis & Production Workbench**: Reference breakdown Skills, Whisper/NLLB/DeepSeek/Qwen TTS/FFmpeg pipeline, SQLite DAG lease control & 231 recovery tests | Python, FFmpeg, SQLite, JS/TS · `54.6k` LOC |
| [**algo-arena-knowledge**](https://github.com/wohuishuo/algo-arena-knowledge) | `Private` | **Algorithmic Engineering & Formal Verification Knowledge Base**: Combinatorial heuristics, sparse linear/LDPC playbooks, Lean 4 proof templates, adversarial fuzzers, verified counterexamples & PII-scrubbed ingestion CLI | Python, Lean 4 |

---

### 🚀 Open-Source Portfolio & Contributions (Public · Ranked by Impact)

| Repository | Positioning & Key Engineering Features | Stack | Links & Deliverables |
|---|---|---|---|
| [**agentic-engineering-foundry**](https://github.com/wohuishuo/agentic-engineering-foundry) | **Multi-Agent Software Engineering Foundry (MIT)**: Single-authority task/spec governance (`Beads + OpenSpec + Plane`), adaptive AIMD concurrency with single-locked local builds/emulators, $O(k\log N)$ speculative merge bisect, static architecture fitness guards (`F-01..F-06`) & headless Android verification | Python, OpenSpec, Beads, Gradle, ADB | [English Overview](https://github.com/wohuishuo/agentic-engineering-foundry/blob/main/README.en.md) · [Bootstrap CLI](https://github.com/wohuishuo/agentic-engineering-foundry/blob/main/templates/init_foundry.py) |
| [**codex-hyper-harness**](https://github.com/wohuishuo/codex-hyper-harness) | **Tiered Multi-Agent Orchestration Framework (MIT)**: Zero-token deterministic Tier-0 supervisor, 4-tier model routing, anti-HOL priority build queue, SHA-256 anti-tamper guard, SQLite Mission Board & artifact-grounded Reality Ledger | Python, TOML, SQLite | [Architecture](https://github.com/wohuishuo/codex-hyper-harness/blob/main/docs/ARCHITECTURE.md) · [README (EN)](https://github.com/wohuishuo/codex-hyper-harness/blob/main/README.md) |
| [**Hanzo Python SDK**](https://github.com/hanzoai/python-sdk) | **External Open-Source Contribution**: Fixed API schema drift across official examples, added sync/async SSE streaming helpers, and built transport/tool-call assembly pytest coverage (`+1,560 / -74`, 13 files) | Python, SSE, pytest | [Merged PR #61](https://github.com/hanzoai/python-sdk/pull/61) |
| [**xingluo**](https://github.com/wohuishuo/xingluo) | **Ultra-Lean Android 9+ Media Downloader (`v2.1.0`)**: Pure Java + OkHttp + R8 shrunk to **`0.80 MB (837 KB)`** with zero heavy native `.so` bloat; pre-download resolution picker, multi-threaded Range resume, AES-128 HLS/FLV muxing, pure-Java BitTorrent & browser extension bridge (`86/86` tests) | Pure Java, OkHttp 4.12, MediaMuxer, R8 | [APK v2.1.0](https://github.com/wohuishuo/xingluo/releases/latest) · [README (EN)](https://github.com/wohuishuo/xingluo/blob/main/README.en.md) |
| [**mips-cpu-lab**](https://github.com/wohuishuo/mips-cpu-lab) | **MIPS CPU & FPGA Hardware Lab**: Single-cycle SoC verified on XC7A35T FPGA board, 5-stage pipeline / CP0 exceptions / 2-way write-back cache co-simulated against a Python golden reference model, plus a bilingual interactive web visualizer | Verilog, SystemVerilog, Python, JS/SVG | [Interactive Lab](https://wohuishuo.github.io/mips-cpu-lab/lab/?lang=en) · [README (EN)](https://github.com/wohuishuo/mips-cpu-lab/blob/main/README.en.md) |
| [**tide-archive-godot**](https://github.com/wohuishuo/tide-archive-godot) | **Tide Archive `v4.0`**: Offline 2D CoC 7e investigation & visual novel game built with Godot 4 (8 original cases / 468 scenes, XLSX character-sheet & novel importer, custom `SmoothScroll` + `WorkerThreadPool` JPG pre-decoding at **`p95 = 16.76 ms`**) | Godot 4, GDScript, Shaders, Python | [Overview](https://github.com/wohuishuo/tide-archive-godot#readme) |
| [**personal-proxy-setup**](https://github.com/wohuishuo/personal-proxy-setup) | **Reproducible Multi-Protocol Containerized Routing Lab (MIT)**: 9 proxy entries across 7 public ports, least-privilege non-root containers, zero-drop config reload, atomic rollback & automated failover checks | Docker Compose, Mihomo, Caddy, Python | [README (EN)](https://github.com/wohuishuo/personal-proxy-setup/blob/main/README.md) · [Test Evidence](https://github.com/wohuishuo/personal-proxy-setup/blob/main/docs/evidence.md) |
| [**user-center-team-project**](https://github.com/wohuishuo/user-center-team-project) | **Full-Stack Identity & User Center + Engineering Book**: Stateless JWT auth, RBAC, Redis caching, 4-container Docker Compose stack & published VitePress engineering book | Java 21, Spring Boot 3.3, React 19, MySQL 8, Redis 7 | [Engineering Book](https://wohuishuo.github.io/user-center-team-project/) |
| [**spring-android-reading-demo**](https://github.com/wohuishuo/spring-android-reading-demo) | **Spring Boot Multi-Service + Android Reading Platform (Archived Demo)**: Consolidated early 5-component teaching architecture with RabbitMQ event fanout, grounded RAG Q&A & full PRD/ADR documentation | Spring Boot 3, Kotlin Compose, RabbitMQ, RAG | [README (EN)](https://github.com/wohuishuo/spring-android-reading-demo/blob/main/README.en.md) |

---

### ⚡ Selected Engineering & Research Highlights

#### 1. Autonomous Code Co-Evolution, Unified Operator Algebra & Evolution Graphs ([`evo-code-harness`](https://github.com/wohuishuo/evo-code-harness) · [`arena-self-evolver`](https://github.com/wohuishuo/arena-self-evolver))
- **Problem**: Under frozen model weights and zero online ground-truth oracles, streaming code-generation agents suffer from single-task amnesia, coder–tester self-collusion, cross-task negative transfer, and scientific-library sandbox deadlocks.
- **Arena 1 → Arena 22 → `Evo-Unified` & Graph Atlas**:
  - Engineered a physically isolated dual-agent & dual-repository co-evolution harness (`Evo-Code-Harness` / `FPOE v2.0`) with deterministic read-only public contract extraction, decoupled submission (`Gate-1` explicitly marking `UNRESOLVED` without dropping tasks from the denominator) vs. memory admission (`Gate-2`), a deadlock-free 139-library sandbox (`single-thread Zygote + memfd + cgroup v2`), AST transitive single-file bundling, `symtable` scope-safe deduplication (`F-05`), and zero-breakage `private_shim` merges.
  - Iterated systematically across **Arena 1 → Arena 22** on multi-GPU clusters (A100 / L4 / Blackwell) running `Qwen2.5-Coder-7B-Instruct` under strict 50:50 online-`LEARN` / frozen-`EVAL` SHA-256 locks, completing **62 GPU batches (`84,630` deduplicated trajectories)** across `MBPP+`, `HumanEval+`, and `BigCodeBench`—outperforming direct generation and 11 published baselines at equal or lower token budgets (verified via Exact McNemar tests).
  - Elevated empirical iterations into a **First-Principles 6-Axis Orthogonal Operator Algebra (`Evo-Unified`)** aligning 30 baselines, literature methods, and custom engines in a shared coordinate space (with an 18,000-combination interactive explorer and **zero-`sorry` Lean 4 soundness theorems**), backed by an **Academic Evolution Tree v6 (`1,625` nodes / `3,511` edges)**, a **Cross-Lineage Synthesis Graph (`1,300` nodes / `1,816` edges, 15/15 lineage pairs)**, and a **Universal Problem-Solution Atlas (`1,050+` core nodes / 224 API-verified citations)**.

#### 2. Competitive Algorithms, Formal Proofs & NPU Long-Context Inference ([`ucup-2026-winter-qaia-ldpc`](https://github.com/wohuishuo/ucup-2026-winter-qaia-ldpc))
- **UCup 2026 Winter Challenge (LDPC / 16-QAM Quantum-Inspired Decoding)**: Systematically mapped performance across distinct algorithmic regimes and rule boundaries—an unconstrained cavity-BP + local-search exploration reached **`2,453,920`** (holding top-4 territory during the contest before being separated as a non-compliant physical baseline to quantify the edge-memory gap), while a strictly compliant C++20 AVX2/FMA 4-operator solver adhering to $O(N)$ node-only state, $T \le 50$, $B \le 6$, and zero hard bit-flipping (resolving 12 documented failure traps including live $B=500$ queue starvation, a 7,128× MMT collision blowup, and ISD weak-column leakage) achieved **`~2,250,000`-class compliant scores** (`2,249,122` Wave 3 / `~2,256,574` Wave 3B, up to `2,324,292` across compliant branches). Authored **142 Lean 4 files (`1,028` theorems, `0 sorry`)** formalizing the contest rights ceiling alongside an interactive evolution-tree workbench.
- **Ascend A3 NPU Inference Optimization (`Qwen3.6-35B-A3B-w8a8` / `vllm-ascend`)**: Targeted a 20-session, 494-request, `208K`-peak-context workload on dual-DIE Ascend A3; fixed MTP speculative-decoding detection and ACLGraph capture alignment, cutting live wall time from **`6,036.8 s` to `4,933.2 s`** with 494/494 HTTP 200 and **`90.45%` GSM8K**. In the subsequent audit iteration, proactively deleted 4 risky runtime monkey-patches in favor of a clean load-time buffer patch (`0001-resident-gamma.patch`) preserving strict upstream semantics.

#### 3. Multi-Agent Engineering Infrastructure & Large-Scale Full-Stack Delivery ([`bookrealm-platform`](https://github.com/wohuishuo/bookrealm-platform) · [Foundry](https://github.com/wohuishuo/agentic-engineering-foundry) · [Hyper-Harness](https://github.com/wohuishuo/codex-hyper-harness))
- **Open-Source Orchestration Frameworks (MIT)**: Extracted two complementary harnesses from production-scale sprints—`Foundry` eliminates split-brain state and false-green checks on large codebases via single-authority `Beads + OpenSpec` governance, adaptive AIMD cloud concurrency paired with strict local `gradleMax=1 / emulatorMax=1` single-locks, $O(k\log N)$ speculative merge bisect, static architecture fitness guards (`F-01..F-06`), and a stateless empty-context auditor; `Hyper-Harness` prevents empty-prose loops and compile deadlocks across 10+ autonomous threads via a zero-token Tier-0 Python supervisor, 4-tier model routing, an anti-HOL build queue, SHA-256 anti-tamper guards, and an artifact-grounded Reality Ledger.
- **Cross-Platform Reading System Proof Point (`bookrealm-platform`)**: Brought a **966k-LOC** (478k test LOC) Kotlin/Compose + Java 21/Spring Boot/PostgreSQL 18.6/Temporal platform to local full-stack closure across Wave 1→41:
  - *Backend Reliability & Performance*: Single-transaction PostgreSQL advisory locks, idempotent command receipts, and transactional Outbox; zero-gap atomic publication replacement; Temporal PDF workflows proven strictly single-publish across worker-kill, lost-receipt, and server-restart fault injections; targeted SQL indexing and plan tuning cutting local P95 latency from `52.4 → 26.4 ms` and `42.2 → 0.32 ms`.
  - *Android Concurrency & Verification*: Fixed a 20-thread `StateFlow` cover-cache race and 320-page PDF process-death anchor restoration; built a direct `adb am instrument` runner bypassing an AGP 9 warm-daemon ADB-port bug (`0 tests` false stall) and an 11-screen headless visual gate (`4,900 ms → 2,866 ms` cold start), passing **7,772 JVM unit tests, 96 emulator suites, and 29 PostgreSQL 18.6 integration suites**.

#### 4. Lean Native Open-Source Software, Community PRs, Games & Hardware
- **[Xingluo `v2.1.0`](https://github.com/wohuishuo/xingluo)**: Ad-free Android 9+ media/network downloader built in Pure Java + OkHttp 4.12 + R8—shrunk from `4.45 MB` to **`0.80 MB (837 KB)`** without heavy C/C++ `.so` runtimes. Supports pre-download resolution picking, authenticated 1080p+ multi-bitrate & photo-album extraction, 1–8 thread HTTP Range resume, AES-128 HLS & HTTP-FLV lossless MP4 muxing via `MediaMuxer`, pure-Java BitTorrent (`BEP-0019`), Pixiv batch filtering, mobile WebExtension/Userscript bridge, and **`86/86` passing unit tests** backed by a local `MiniHttpServer`.
- **[Hanzo Python SDK PR #61](https://github.com/hanzoai/python-sdk/pull/61)** *(merged, `+1,560 / -74`)*: Resolved API schema drift across official examples, added synchronous and asynchronous SSE streaming helpers, and contributed transport tests validating streamed content and incremental tool-call assembly.
- **[MIPS CPU Lab](https://github.com/wohuishuo/mips-cpu-lab)** & **[Tide Archive `v4.0`](https://github.com/wohuishuo/tide-archive-godot)**: Built a Verilog MIPS CPU lab featuring XC7A35T **FPGA board verification**, 5-stage pipeline & 2-way cache co-simulation, and an interactive bilingual browser visualizer; shipped a Godot 4 offline CoC 7e investigation game (8 original cases / 468 scenes, custom inertial `SmoothScroll` & background JPG pre-decoding at **`p95 = 16.76 ms`**).
