<div align="center">

# wohuishuo

**Computer Science @ Beijing Institute of Technology (BIT) · 北京理工大学计算机学院**  
**Multi-Agent Engineering · Full-Stack & Android Systems · Formal Verification & Algorithmic Optimization**

[简体中文](#-研究与工程方向) · [English Overview](#english-overview) · [Foundry (MIT)](https://github.com/wohuishuo/agentic-engineering-foundry) · [Hyper-Harness (MIT)](https://github.com/wohuishuo/codex-hyper-harness) · [星落 Xingluo v2.1](https://github.com/wohuishuo/xingluo/releases/latest) · [Hanzo SDK PR #61](https://github.com/hanzoai/python-sdk/pull/61)

</div>

---

## 🧭 研究与工程方向

计算机科学与技术专业本科，实践覆盖 **AI 智能体自进化与评测基础设施、高可靠后端与 Android 原生系统、算法工程与形式化验证（Lean 4）**。在科研、开源与跨端项目中主要负责**系统架构设计、契约与不变量定义、确定性工程护栏（Harness / Fitness Guards）以及端到端实测验收**。

---

## 🚀 公开项目与开源贡献（Public Portfolio，按最新活跃倒序）

| 项目 / 仓库 | 定位与核心特点 | 技术栈 | 入口与交付物 |
|---|---|---|---|
| [**xingluo**](https://github.com/wohuishuo/xingluo) | **星落 Android 9+ 超轻量全能下载器（`v2.1.0`）**：纯 Java + OkHttp + R8 瘦身至 **`0.80 MB (837 KB)`**，全清晰度自选、多线程断点续传、HLS/FLV 录制、纯 Java BitTorrent 与浏览器插件联动 | Pure Java, OkHttp 4.12, MediaMuxer, R8 | [APK v2.1.0](https://github.com/wohuishuo/xingluo/releases/latest) · [English](https://github.com/wohuishuo/xingluo/blob/main/README.en.md) |
| [**tide-archive-godot**](https://github.com/wohuishuo/tide-archive-godot) | **潮痕档案 `v4.0`**：Godot 4 中文 2D 离线 CoC 7e 调查视觉小说游戏（8 案 468 场景、XLSX 人物卡与小说导入、自研 `SmoothScroll` 与后台预解码 `p95 = 16.76 ms`） | Godot 4, GDScript, Shaders, Python | [项目说明](https://github.com/wohuishuo/tide-archive-godot#readme) |
| [**agentic-engineering-foundry**](https://github.com/wohuishuo/agentic-engineering-foundry) | **多代理软件工程工坊（MIT）**：任务/规范单一权威源、AIMD 动态并发、本地单锁与二分合并、静态架构适应度守卫（`F-01..F-06`）与无头 Android 模拟器验收闭环 | Python, OpenSpec, Beads, Gradle, ADB | [6 篇实战复盘](https://github.com/wohuishuo/agentic-engineering-foundry/blob/main/blog/00-from-codex-to-foundry.md) · [一键脚手架](https://github.com/wohuishuo/agentic-engineering-foundry/blob/main/templates/init_foundry.py) |
| [**codex-hyper-harness**](https://github.com/wohuishuo/codex-hyper-harness) | **分层多代理编排框架（MIT）**：零 Token 确定性监工、4 级模型路由、防队头阻塞构建队列、SHA-256 防篡改守卫、SQLite 任务看板与真实产物台账 | Python, TOML, SQLite | [架构深解](https://github.com/wohuishuo/codex-hyper-harness/blob/main/docs/ARCHITECTURE.md) · [中文说明](https://github.com/wohuishuo/codex-hyper-harness/blob/main/README.zh-CN.md) |
| [**Hanzo Python SDK**](https://github.com/hanzoai/python-sdk) | **外部开源社区贡献**：修复示例 API Schema 漂移，补全同步/异步 SSE 流式接口及工具调用分片组装传输测试（`+1,560 / -74`，13 文件） | Python, SSE, pytest | [已合并 PR #61](https://github.com/hanzoai/python-sdk/pull/61) |
| [**mips-cpu-lab**](https://github.com/wohuishuo/mips-cpu-lab) | **MIPS CPU 与 FPGA 硬件实验场**：单周期 SoC 通过 XC7A35T 实板验证，五级流水线 / CP0 异常 / 两路写回 Cache 联合仿真，附浏览器中英交互工坊 | Verilog, SystemVerilog, Python, JS/SVG | [在线交互工坊](https://wohuishuo.github.io/mips-cpu-lab/lab/?lang=zh) · [English](https://github.com/wohuishuo/mips-cpu-lab/blob/main/README.en.md) |
| [**personal-proxy-setup**](https://github.com/wohuishuo/personal-proxy-setup) | **可复现多协议容器化网络路由实验场（MIT）**：9 入口 7 端口部署、最小权限容器、无断流热重载、精准原子回滚与自动化故障切换测试 | Docker Compose, Mihomo, Caddy, Python | [中文指南](https://github.com/wohuishuo/personal-proxy-setup/blob/main/README.zh-CN.md) · [测试证据](https://github.com/wohuishuo/personal-proxy-setup/blob/main/docs/evidence.md) |
| [**user-center-team-project**](https://github.com/wohuishuo/user-center-team-project) | **全栈账户中心参考实现 + 工程书**：JWT 无状态鉴权、RBAC、Redis 缓存、Docker Compose 一键全栈与 VitePress 在线工程书 | Java 21, Spring Boot 3.3, React 19, MySQL 8, Redis 7 | [在线工程书](https://wohuishuo.github.io/user-center-team-project/) |
| [**spring-android-reading-demo**](https://github.com/wohuishuo/spring-android-reading-demo) | **Spring Boot 多服务 + Android 阅读器教学归档**：整合早期 5 个服务端/移动端示例、RabbitMQ 事件流、Grounded RAG 原文问答与 PRD/ADR 文档 | Spring Boot 3, Kotlin Compose, RabbitMQ, RAG | [Archived Demo](https://github.com/wohuishuo/spring-android-reading-demo#readme) |

> 另有多项在研/竞赛与大型应用仓库处于私有状态（本科毕业设计科研平台、全栈跨端阅读平台主仓、UCup/昇腾算法优化仓等），下文均按实测口径交代核心工程结果与验证边界。公开仓库代码与提交统计见 [metrics.md](metrics.md)。

---

## ⚡ 工程实证与研究亮点（Selected Engineering & Research Highlights）

### 1. 自主代码演化与大模型评测系统（本科毕设科研 · 私有研究仓）
- **核心问题**：冻结参数大模型在无在线标准答案的流式代码生成中，普遍面临单题失忆、测试自证串谋、跨题负迁移以及科学计算库沙箱死锁。
- **工程与方法落地**：构建双智能体角色物理隔离与双库自进化框架（`Evo-Code-Harness` / `FPOE v2.0`），实现只读公共契约剥壳、单题保底交卷（显式标注 `UNRESOLVED`）与硬证据写库双闸门分离、基于单线程 `Zygote + memfd + cgroup v2` 的 139 科学计算库零死锁沙箱、AST 静态传递内联零外依单文件打包、`symtable` 精确作用域去重与 `private_shim` 零断链合并。
- **实测与形式化验证**：在 `Qwen2.5-Coder-7B-Instruct` 多卡真机集群（A100 / L4 / Blackwell）上按严格 `50:50` 前半在线学习 / 后半冻结评测协议完成 **62 批完结 GPU 实验、累计 `84,630` 条去重轨迹**（覆盖 `MBPP+ / HumanEval+ / BigCodeBench`），在同等或更低 Token 预算下相对直出基线与多篇代表性文献基线取得统计显著提升（Exact McNemar 检验），并配套编写 **零 `sorry` Lean 4 形式化边界定理**与残差光谱断层扫描验证。

### 2. 算法竞赛、形式化证明与 NPU 长上下文推理优化（2026-12）
- **UCup 2026 冬季挑战赛（LDPC / 16-QAM 量子启发受限译码）**：在严格满足 $O(N)$ 节点内存、$T \le 50$ 步、$B \le 6$ 轨迹与零硬比特翻转四条赛规的前提下，构建 C++20 运行时 AVX2/FMA 四算子残差闭合求解器（16-QAM Potts 逆几何 → 50 层辛 TAP/Chebyshev → 图拟阵 MRSF+FWHT → 锁弱两阶段 MMT-ISD + Gray-MAP）。实战定位并根治了线上批大小扩张引发的队列饥饿、MMT 7,128× 碰撞爆炸与 ISD 弱列泄漏等 12 类工程陷阱，官方合规榜单达 **第 94 名（`2,324,292`）**；同步编写 **142 份 Lean 4 文件、1,028 条定理（0 `sorry`）** 形式化界定规则权利上限。
- **昇腾 A3 NPU 推理优化（`Qwen3.6-35B-A3B-w8a8` / `vllm-ascend`）**：面向 20 会话、494 请求、峰值上下文 `208K` 的长上下文多轮负载，修复 MTP 投机解码探测与 ACLGraph 捕获对齐，实机 494/494 请求零错误将端到端耗时由 **`6,036.8 s` 压缩至 `4,933.2 s`**（`GSM8K 90.45%`）；在后续版本中主动审计并剔除 4 项高风险运行时猴子补丁，改以模型加载阶段干净 buffer 补丁确保推理语义与上游严格一致。

### 3. 多代理软件工程治理框架与大型全栈平台实战（[Foundry](https://github.com/wohuishuo/agentic-engineering-foundry) · [Hyper-Harness](https://github.com/wohuishuo/codex-hyper-harness)）
- **开源工程基础设施**：提炼出两套互补的 MIT 开源多代理编排底座——`Foundry` 解决大型存量仓库并发修改的脑裂与假绿问题（任务/规范权威分离、自适应 AIMD 云端并发配合本地构建/模拟器严格单锁、$O(k\log N)$ 投机二分合并、自动化架构适应度守卫 `F-01..F-06` 与无记忆独立审计代理）；`Hyper-Harness` 解决多线程并发冲刺的空转烧额与队列死锁问题（Tier-0 零 Token 确定性监工、4 级模型路由、防队头阻塞构建队列、SHA-256 防篡改与真实产物台账）。
- **大型跨端阅读平台全栈实证（私有主仓）**：在 Kotlin/Compose 客户端 + Java 21/Spring Boot/PostgreSQL 18.6/Temporal 服务端（去重实测 **96.6 万行有效代码，其中测试代码 47.8 万行**）上完成本地全栈收口：
  - **后端强一致性**：章节解锁/交易与任务受理采用 PostgreSQL 事务级咨询锁、命令回执与 Outbox 单事务共提交；免费作品换版实现单事务零空窗切换；Temporal 异步 PDF 解析在强杀 Worker、丢回执、重启服务三类故障注入下均保持严格单版本发布；数据库局部索引与执行计划调优将目标查询 P95 由 `52.4 → 26.4 ms` 及 `42.2 → 0.32 ms`。
  - **Android 并发与真机验证**：修复 20 线程封面并发写回竞态与 320 页 PDF 强停位置恢复；针对 AGP 9 热守护进程丢 ADB 端口导致测试误报 `0 tests` 的缺陷，改用 `adb am instrument` 直跑器并结合 11 屏无头模拟器视觉门控（冷启 `4,900 ms → 2,866 ms`），跑通 **7,772 项 JVM 单测、96 套模拟器测试套件与 29 套 PostgreSQL 集成套件**。

### 4. 轻量化原生开源软件、社区 PR、游戏引擎与硬件验证
- **[星落 Xingluo `v2.1.0`](https://github.com/wohuishuo/xingluo)**：无广告、无重型原生 SO 库，采用 Pure Java + OkHttp 4.12 + R8 深度压缩，将 Android 9+ 全能下载器安装包从 `4.45 MB` 压至 **`0.80 MB (837 KB)`**；支持下载前全清晰度自选、抖音登录态 1080p+ 多码率与图文、1–8 线程 Range 断点续传、AES-128 HLS/FLV 无损 MP4 封装、纯 Java BitTorrent（`BEP-0019`）、Pixiv 画师批量抓取与手机浏览器插件联动，内置本地 `MiniHttpServer` 支撑 **`86/86` 单元测试全绿**。
- **[Hanzo Python SDK PR #61](https://github.com/hanzoai/python-sdk/pull/61)**（外部已合并，`+1,560 / -74`）：修复官方示例字段漂移，为聊天接口补齐同步/异步 SSE 流式封装，并补充流式内容与工具调用分片组装的传输层测试。
- **[潮痕档案 `v4.0`](https://github.com/wohuishuo/tide-archive-godot)** & **[MIPS CPU Lab](https://github.com/wohuishuo/mips-cpu-lab)**：Godot 4 离线调查游戏落地 CoC 7e 完整规则引擎、8 部原创案件（468 场景）、自研 `SmoothScroll` 与多线程 JPG 预解码（720×1280 基准 **`p95 = 16.76 ms`**）；硬件侧完成 Verilog 单周期 SoC 的 **XC7A35T FPGA 实板验证**、五级流水线/两路写回 Cache 黄金模型联合仿真及浏览器在线交互工坊。

---

<a id="english-overview"></a>

## 🌐 English Overview (For Advisors, Researchers & Recruiters)

Computer Science undergraduate at **Beijing Institute of Technology (BIT)**. My engineering and research work sits at the intersection of **Multi-Agent Software Engineering & Automated Evaluation**, **Android & JVM Full-Stack Systems**, and **Algorithmic Optimization & Formal Verification (Lean 4)**.

Across projects, I act as the **systems architect, guardrail designer, and final verifier**—translating open-ended problems into explicit contracts, deterministic test/verification harnesses, and reproducible end-to-end benchmarks.

### Selected Highlights
- **Autonomous Code Co-Evolution & LLM Evaluation (Undergraduate Thesis · Private)**: Designed a frozen-weight, oracle-free streaming code-evolution platform (`Evo-Code-Harness` / `FPOE v2.0`) featuring read-only public contract extraction, decoupled submission (`Gate-1` with explicit `UNRESOLVED`) vs. memory admission (`Gate-2`), a deadlock-free 139-library `Zygote + memfd + cgroup v2` sandbox, AST transitive single-file bundling, and zero-`sorry` Lean 4 soundness bounds. Evaluated across **62 completed multi-GPU batches (`84,630` deduplicated trajectories)** on `Qwen2.5-Coder-7B-Instruct` (`MBPP+ / HumanEval+ / BigCodeBench`) under strict 50:50 online-learn / frozen-eval locks.
- **Competitive Optimization, Formal Verification & NPU Inference (2026-12)**:
  - *UCup 2026 Winter LDPC/16-QAM Challenge*: Built a strictly compliant C++20 AVX2/FMA 4-operator solver under $O(N)$ node-memory and zero-bit-flip constraints (resolving 12 documented failure traps including live queue starvation and MMT collision blowups), achieving **Rank #94 (`2,324,292`)** on the official compliant leaderboard alongside **142 Lean 4 files (`1,028` theorems, `0 sorry`)** formalizing contest rights ceilings.
  - *Ascend A3 NPU Long-Context Inference (`Qwen3.6-35B-A3B`)*: Tuned `vllm-ascend` MTP speculative decoding and KV/Mamba cache alignment, cutting 20-session / 494-request (`208K` peak context) wall time from **`6,036.8 s` to `4,933.2 s`** with 0 errors and **`90.45%` GSM8K**, then audited and removed 4 risky runtime monkey-patches in favor of a clean load-time buffer patch.
- **Multi-Agent Engineering Infrastructure & Full-Stack Delivery ([Foundry](https://github.com/wohuishuo/agentic-engineering-foundry) · [Hyper-Harness](https://github.com/wohuishuo/codex-hyper-harness))**: Open-sourced two MIT orchestration frameworks (single-authority Beads/OpenSpec governance, adaptive AIMD concurrency with single-locked local builds/emulators, $O(k\log N)$ speculative merge bisect, static architecture fitness guards `F-01..F-06`, zero-token Tier-0 supervision, and SHA-256 anti-tamper guards). Proven on a cross-platform reading platform (`966k` measured LOC across Kotlin/Compose, Java 21/Spring Boot, PostgreSQL 18.6, and Temporal—nearly half of it tests), closing **7,772 JVM unit tests, 96 emulator suites, 29 PostgreSQL integration suites**, and an 11-screen visual gate (`4,900 ms → 2,866 ms` cold start).
- **Lean Open-Source Engineering, Games & Hardware**:
  - **[Xingluo `v2.1.0`](https://github.com/wohuishuo/xingluo)**: Pure-Java + OkHttp + R8 Android 9+ downloader shrunk to **`0.80 MB (837 KB)`** with zero native `.so` bloat—supporting resolution picking, multi-threaded Range downloads, AES-128 HLS/FLV muxing via `MediaMuxer`, pure-Java BitTorrent (`BEP-0019`), browser extension bridge, and **`86/86` passing unit tests**.
  - **[Hanzo Python SDK PR #61](https://github.com/hanzoai/python-sdk/pull/61)** (merged, `+1,560 / -74`): Fixed example schema drift, added sync/async SSE streaming helpers, and added transport/tool-call assembly tests.
  - **[Tide Archive `v4.0`](https://github.com/wohuishuo/tide-archive-godot)** (Godot 4 offline CoC 7e investigation game, 8 cases / 468 scenes, `p95 = 16.76 ms`) and **[MIPS CPU Lab](https://github.com/wohuishuo/mips-cpu-lab)** (XC7A35T FPGA-verified single-cycle SoC, 5-stage pipeline/cache co-simulation, and interactive bilingual web visualizer).
