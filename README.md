<div align="center">

# wohuishuo

**Computer Science @ Beijing Institute of Technology (BIT) · 北京理工大学计算机学院**  
**From Silicon to Agentic Systems · 从指令集与硬件到多代理软件工程**

[简体中文](#-研究与工程方向) · [English Overview](#english-overview) · [Agentic Engineering Foundry](https://github.com/wohuishuo/agentic-engineering-foundry) · [MIPS CPU Lab](https://wohuishuo.github.io/mips-cpu-lab/lab/?lang=zh) · [星落 Xingluo v2.0](https://github.com/wohuishuo/xingluo/releases/latest)

</div>

---

## 🧭 研究与工程方向

计算机科学与技术专业本科，工程实践横跨 **多代理软件工程与架构治理（Multi-Agent SE）、全栈与 Android 原生系统（Kotlin / Java / Spring Boot）、算法优化与形式化验证（Lean 4），以及计算机体系结构与 FPGA（Verilog / MIPS）**。在个人与开源项目中负责架构设计、模块边界切分、工程护栏编写与端到端实测验收。

---

## 🚀 核心公开项目（Public Portfolio）

| 仓库 | 领域与定位 | 核心技术栈 | 入口与交付物 |
|---|---|---|---|
| [**agentic-engineering-foundry**](https://github.com/wohuishuo/agentic-engineering-foundry) | **多代理软件工程工坊（MIT）**：三权分立治理、无上限 AIMD 并发调度、`F-01..F-06` 适应度守卫、无头 Android 模拟器闭环与 9 技能架构套件 | Python, OpenSpec, Beads, Kotlin/Gradle, ADB | [6 篇实战博客](https://github.com/wohuishuo/agentic-engineering-foundry/blob/main/blog/00-from-codex-to-foundry.md) · [一键脚手架](https://github.com/wohuishuo/agentic-engineering-foundry/blob/main/templates/init_foundry.py) |
| [**codex-hyper-harness**](https://github.com/wohuishuo/codex-hyper-harness) | **分层多代理编排框架**：零 Token 确定性监工、执行完整性校验、防队头阻塞构建队列与 SQLite 任务看板 | Python, TOML, SQLite | [架构深解](https://github.com/wohuishuo/codex-hyper-harness/blob/main/docs/ARCHITECTURE.md) · [中文说明](https://github.com/wohuishuo/codex-hyper-harness/blob/main/README.zh-CN.md) |
| [**algo-arena-knowledge**](https://github.com/wohuishuo/algo-arena-knowledge) | **算法工程与形式化验证知识库**：组合启发式模板、Lean 4 证明框架、对抗性 Fuzzing 与基准防作弊脚手架 | Python, Lean 4 | [中文说明](https://github.com/wohuishuo/algo-arena-knowledge/blob/main/README.zh-CN.md) |
| [**mips-cpu-lab**](https://github.com/wohuishuo/mips-cpu-lab) | **MIPS CPU 硬件实验与教学工坊**：单周期 FPGA 实测 SoC、五级流水线、CP0 精确异常、两路 Cache 与 Web 可视化台 | Verilog, Vivado, XC7A35T, Web | [在线交互演示](https://wohuishuo.github.io/mips-cpu-lab/lab/?lang=zh) · [Release v0.1.1](https://github.com/wohuishuo/mips-cpu-lab/releases/tag/v0.1.1) |
| [**xingluo**](https://github.com/wohuishuo/xingluo) | **星落 Android 9+ 原生轻量全能下载器**：纯 Java + OkHttp（`4.45 MB`），多线程分片、HLS/FLV 录制、BitTorrent 与网络诊断 | Pure Java, OkHttp 4.12, Android MediaMuxer | [APK v2.0.0 发布](https://github.com/wohuishuo/xingluo/releases/latest) · [English](https://github.com/wohuishuo/xingluo/blob/main/README.en.md) |
| [**user-center-team-project**](https://github.com/wohuishuo/user-center-team-project) | **用户中心 · 全栈实现 + 软件工程实战书**：JWT 无状态鉴权、RBAC、Redis 缓存与 Docker 一键全栈 | Java 21, Spring Boot 3.3, React 19, MySQL 8, Redis 7 | [在线网页书](https://wohuishuo.github.io/user-center-team-project/) |
| [**personal-proxy-setup**](https://github.com/wohuishuo/personal-proxy-setup) | **可复现多协议容器化网络路由实验场**：Docker Compose 部署、多协议对比评测、故障切换与运维手册 | Docker Compose, Mihomo, Shell/Python | [架构与测试文档](https://github.com/wohuishuo/personal-proxy-setup/blob/main/docs/architecture.md) |
| [**spring-android-reading-demo**](https://github.com/wohuishuo/spring-android-reading-demo) | **Spring Boot 微服务 + Android 阅读器教学示范归档**：整合早期 5 个服务端/移动端示例与 Grounded RAG 原文问答 | Spring Boot 3, Kotlin Compose, RabbitMQ, RAG | Archived Teaching Demo |

---

## 🛠️ 代表性实证成果（Verified Engineering Highlights）

### 1. 大规模存量系统治理与多代理工程流水线（[Foundry](https://github.com/wohuishuo/agentic-engineering-foundry) & BookRealm / Yano）
- **确定性架构守卫**：对 `14,313` 个全仓路径完成建档去重，将过时设计文档清仓归档；建立 `F-01..F-06` 静态适应度函数（涵盖 25 个 Room 数据库登出清理、UI 主题 Token、死代码隔离与测试诚实度），连续 **36 轮空上下文 Watchdog 巡检实现 0 违规**。
- **自适应 AIMD 高并发与真机闭环**：云端动态并发从 `16` 连续 14 波全绿爬坡至 `150`（局部 Gradle / Android 模拟器严格保持 `Max=1` 单锁）；完成全量 `7,772` 项 JVM 单元测试、11 屏深层视觉门控（冷启耗时从 `4,900 ms` 降至 `2,866 ms`），并自研绕开 AGP 9 热守护进程 ADB 端口丢失缺陷的 `am instrument` 直跑器，**9 小时内净推动 `+93` 项任务正式结单（实现本机 P1 叶子任务 100% 清零）**。
- **高可靠后端契约验证**：Spring Boot 章节解锁接口将积分扣减、权限写入与回执纳入单事务保证幂等重试；Temporal 异步解析工作流在强杀进程、丢弃回包与重启调度三类故障注入下均保持严格单版本发布。

<p align="center">
  <img src="assets/bookrealm-retry.svg" alt="书域章节解锁事务与幂等重试流程" width="760"/>
</p>

### 2. MIPS CPU 设计与 FPGA 实板验证（[mips-cpu-lab](https://github.com/wohuishuo/mips-cpu-lab)）
- **单周期与 FPGA 实测**：支持 44 条普通指令（2,113 项协同校验），在 EES-338（Xilinx Artix-7 `XC7A35T`）实板上以 `10 MHz` 跑通（`2,858` LUT、`1,865` FF、时序收敛 DRC `0`），串口实测 12 次 RAM 存储与控制指令零误码。
- **流水线与存储层次**：五级流水线在三种存储等待模式下分别通过 494 次退休轨迹逐项比对及 13 次精确异常处理；CP0 与两路组相联 Cache（391 次退休 / 8,192 字后备存储）通过联合仿真，并独立构建公开[交互式 CPU Web 实验台](https://wohuishuo.github.io/mips-cpu-lab/lab/?lang=zh)。

### 3. 星落 · 4.45 MB 纯 Java Android 全能下载器（[xingluo](https://github.com/wohuishuo/xingluo) `v2.0.0`）
- **极致体积与协议全覆盖**：无需重型 C/C++ SO 库，仅 **4.45 MB** 集成 HTTP Range 多线程断点续传、HLS (`m3u8` + AES-128) 与 HTTP-FLV 直播 `MediaMuxer` 封装、纯 Java BitTorrent（含 WebSeed BEP-0019）、Pixiv 画师批量过滤及移动端浏览器插件联动。
- **可验证质量与画质链路修复**：内置本地 `MiniHttpServer` 支撑 **`84/84` 单元测试全绿**；定位并修复多段下载回退丢失分辨率偏好的缺陷，在 Android 16 模拟器同样本实测验证保存画质由 **`640×360` 恢复至 `1280×720`**。

<p align="center">
  <img src="assets/xingluo-resolution.svg" alt="星落画质偏好修复前后对比：640x360 到 1280x720" width="760"/>
</p>

---

<a id="english-overview"></a>

## 🌐 English Overview (For Advisors, Researchers & Recruiters)

Computer Science undergraduate at **Beijing Institute of Technology (BIT)**. My engineering work spans **Multi-Agent Software Engineering & Automated Governance**, **Android & JVM Full-Stack Systems**, **Algorithmic Optimization & Formal Verification (Lean 4)**, and **FPGA / Computer Architecture (MIPS & Verilog)**.

Across personal projects and open-source work, I serve as the **systems architect and final verifier**—defining architectural invariants, decomposition strategies, automated fitness functions, and hardware/emulator test gates.

### Selected Highlights
- **[Agentic Engineering Foundry (MIT)](https://github.com/wohuishuo/agentic-engineering-foundry)**: Built a reproducible multi-agent software engineering harness combining three-tool authority separation (*Beads + OpenSpec + Plane*), uncapped AIMD parallel wave scaling (`16 → 150` across 14 clean waves under strict `gradleMax=1 / emulatorMax=1` single-locks), configurable static architecture fitness functions (`F-01..F-06`, 0 violations across 36 audit cycles), and an empty-context watchdog. Engineered a custom `adb am instrument` runner bypassing an AGP 9 warm-daemon `ANDROID_ADB_SERVER_PORT` bug, closing **+93 tasks in 9 hours** (100% of locally verifiable P1 leaf tasks) alongside **7,772 JVM tests** and an 11-screen headless emulator visual gate.
- **[MIPS CPU Lab (Verilog / XC7A35T FPGA)](https://github.com/wohuishuo/mips-cpu-lab)**: Implemented and verified a MIPS single-cycle SoC (`44` instructions, `2,113` checks, `2,858 LUT / 1,865 FF` on `XC7A35T` at `10 MHz`), a 5-stage pipeline with `CP0` precise exceptions (`494` instruction retirements verified across 3 memory wait profiles), a 2-way set-associative cache (`8,192` backing words co-simulated), and an interactive [web hardware visualizer](https://wohuishuo.github.io/mips-cpu-lab/lab/?lang=en).
- **[Xingluo v2.0.0 (4.45 MB Pure-Java Android Downloader)](https://github.com/wohuishuo/xingluo)**: Architected an ad-free, `4.45 MB` Android 9+ (`targetSdk 35`) media/network engine using Pure Java + OkHttp 4.12, featuring Range multi-threading, AES-128 HLS/FLV muxing via Android `MediaMuxer`, pure-Java BitTorrent (`BEP-0019`), mobile WebExtension bridge, network diagnostics, and `84/84` deterministic unit tests.
- **[Full-Stack Reference Systems](https://github.com/wohuishuo/user-center-team-project)** & **[Algo Arena Knowledge](https://github.com/wohuishuo/algo-arena-knowledge)**: End-to-end Java 21 / Spring Boot 3.3 / React 19 / MySQL 8 / Redis 7 reference platform with a live [VitePress engineering book](https://wohuishuo.github.io/user-center-team-project/), plus Lean 4 formal proof templates, adversarial fuzzers, and combinatorial optimization kernels.
