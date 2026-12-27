<p align="center">
  <img src="assets/banner.svg" alt="Hi, I'm qixianchuan" width="100%" />
</p>

<div align="center">

### 👋 About Me

> 你好，我是 **qixianchuan** —— 一名写了十余年 Java 的系统架构师。白天把存量系统拆成能独立演进的服务、把数据口径钉死，夜里把 LLM 和 Agent 从「能跑」推向「能上线」。热爱可维护的代码、可回退的变更，以及一切能用测试证明的交付质量。

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Agent / RAG](https://img.shields.io/badge/LLM_%7C_Agent_%7C_RAG-10B981?style=flat-square&logo=openai&logoColor=white)
![DM8 / Oracle](https://img.shields.io/badge/DM8_%7C_Oracle_%7C_CDC-6366F1?style=flat-square&logo=database&logoColor=white)
![CKS](https://img.shields.io/badge/CKS-Certified-326CE5?style=flat-square&logo=cncf&logoColor=white)

[ Technical Focus ](#technical-focus) · [ Selected Work ](#selected-work) · [ Certifications ](#certifications) · [ Open Source ](#open-source) · [ 中文版 ](#中文)

</div>

---

## 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=qixianchuan&show_icons=true&hide_border=true&theme=tokyonight&include_all_commits=true&count_private=true&title_color=34d399&icon_color=10b981&text_color=cbd5e1&bg_color=0d1117" alt="GitHub Stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=qixianchuan&layout=compact&hide_border=true&theme=tokyonight&title_color=34d399&text_color=cbd5e1&bg_color=0d1117" alt="Top Languages" />
</p>
<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=qixianchuan&theme=tokyonight&hide_border=true&ring=10b981&fire=f59e0b&currStreakNum=34d399&sideNums=cbd5e1&sideLabels=94a3b8&dates=94a3b8&background=0d1117" alt="GitHub Streak" />
</p>

### 🏅 Highlights & Certifications

| 数字速览 | 认证与资质 |
|---|---|
| `10+` 年企业级系统研发与架构 · `20` 人团队带领 · `5,785` 个单元测试全绿 · `57.4 MB` 免 JDK 原生包 · `47–70 ms` 冷启动 · `2,000 req/s × 10 s` 网关压测 | 系统架构设计师（软考高级）· 数据库系统工程师（软考中级）· 系统集成项目管理工程师（软考中级）· PMP · CDGA / CDGP · CKS |

---

## 🚀 Technical Focus

- **Enterprise Architecture**: splitting complex domains into services that evolve independently, without letting distributed complexity become the tax. Java / Spring Boot / Spring Cloud Alibaba / WebFlux / Netty, with pragmatic trade-offs across concurrency, JVM tuning, distributed consistency, and service governance
- **AI Application Engineering**: taking LLMs from "it works" to "it runs in production" — unified provider abstraction and dynamic routing to avoid vendor lock-in, hybrid retrieval (BM25 + pgvector + RRF + reranking) and AgenticRAG / GraphRAG for answer reliability, and state machines, HITL, and cost guardrails to bound operational risk
- **Data Governance & Platform Migration**: data problems are rarely a tooling gap; they are unowned definitions, quality, and lineage. I build measurable governance loops from asset catalogs and metadata to dimensional modeling, and turn heterogeneous migrations (Oracle / MySQL / PostgreSQL / OpenGauss / DM8) and CDC streams from "migrated" into "verified", column by column
- **Large-Scale Batch Processing**: the hard part of high-volume batch jobs is not speed — it is resuming precisely after failure. Configuration-driven engines, staged async pipelines, and Outbox consistency, paired with idempotency, percentile diagnostics, and index lifecycle management for tens-of-millions-row tables, keep throughput and recoverability in balance
- **Cloud Native & Security**: putting workloads on Kubernetes is easy; keeping isolation, least privilege, and observability intact while shipping fast is not. Drawing on CKA / CKS practice, I fold container security, application security, and supply-chain trust gates into the delivery path rather than bolting them on afterward

## 🛠️ Selected Work

Putting LLMs into production is rarely about making the first API call work. The hard part is standing up multi-tenant isolation, predictable costs, and operational resilience at the same time. I led the architecture and core engineering of three enterprise AI systems — an AI platform for model access and retrieval, a coding agent for engineering teams, and an evaluation flywheel that continuously scores the other two and evolves their rules. Across their backends, 5,785 unit tests stay green, so repeated architectural refactors remain reversible.

An AI assistant for developers lives or dies on trust: long-running agents must not drift, and every change must be auditable. I built an autonomous agent loop from scratch in pure Java, with MCP tool integration, isolated sub-agents, and six lifecycle hooks that make approvals, circuit breakers, and checkpoint rollbacks composable. GraalVM Native Image turns it into a JDK-free binary (57.4 MB, 47–70 ms cold start) that drops onto developer machines and build nodes alike.

In legacy core systems, the real battles are the ones where downtime and silent data drift are unacceptable — large-table loads, index lifecycles, and financial-grade consistency across heterogeneous databases. I designed index-lifecycle and parallel post-load backfill pipelines, and a paired-reconciliation harness that pins differences column by column, with gateway load tests holding steady at 2,000 req/s × 10 s. The goal is always the same: turn high-risk changes into orchestrated, reversible, verifiable engineering.

## 🎖️ Certifications

- System Architect (Senior, Soft Exam) · Database Systems Engineer (Intermediate) · Information Systems Project Management Engineer (Intermediate)
- PMP · Project Management Professional
- CDGA / CDGP · DAMA Certified Data Management Professional (Associate / Expert)
- CKS · Certified Kubernetes Security Specialist

## 🌱 Open Source

- **[j-claude-code](https://github.com/qixianchuan/j-claude-code)**: a terminal AI coding assistant written in pure Java, with an autonomous agent loop, MCP integration, isolated sub-agents, lifecycle hooks, and GraalVM Native Image
- **[frontend-kagebunshin](https://github.com/qixianchuan/frontend-kagebunshin)**: mirrors the look and content of public web pages into a local runtime, with multi-page capture, asset replay, and dual-viewport verification

## 📮 Contact

Open to discussions on architecture design, data governance, and enterprise AI delivery via GitHub Issues or direct messages.

> Diligence in study, neglect in play; reflection in thought, ruin in idleness.

---

<a id="中文"></a>

## 🇨🇳 中文简介

Java 后端与系统架构工程师，十余年企业级系统研发、架构设计与交付经验。长期致力于企业存量系统的架构演进、数据治理与云原生安全，曾带领 20 人技术团队交付多个省级平台。关注工程可维护性、数据安全与可度量的交付质量，持续探索大模型与智能体技术在企业场景中的工程化落地。

### 技术专长

- **企业级架构**：把复杂业务拆成能独立演进的服务，又不让分布式本身成为负担。熟悉 Java / Spring Boot / Spring Cloud Alibaba / WebFlux / Netty，在并发、JVM 调优、分布式一致性与服务治理之间按业务代价做取舍
- **AI 应用工程**：把大模型从「能跑」做到「能上线」——以统一的 Provider 抽象与动态路由摆脱厂商绑定，用混合检索（BM25 + pgvector + RRF + 重排）与 AgenticRAG / GraphRAG 提升答案可靠性，再以图状态机、HITL 与成本护栏兜住生产风险
- **数据治理与信创迁移**：数据问题往往不是缺工具，而是口径、质量与血缘没人负责。从资产盘点、元数据到维度建模建立可度量的治理闭环；在 Oracle / MySQL / PostgreSQL / OpenGauss / 达梦 DM8 的异构迁移与 CDC 同步中，用成对一致性核对把「迁完了」变成「对得上」
- **大规模批处理**：海量跑批的难点不在算得快，而在失败后能精确地接着跑。以配置化核算内核、分阶段异步流水线与 Outbox 保事务一致性，配合幂等、分位耗时诊断与千万级大表索引生命周期管理，让吞吐与可恢复性兼得
- **云原生与安全**：把系统交给 K8s 不难，难的是在权限、隔离与可观测性都到位之后依然易于交付。结合 CKA / CKS 实践，把容器安全、应用安全与供应链信任门控做进部署链路，而不是事后补丁

### 工程实践

把大模型带进企业，难的从来不是调通第一个 API，而是让它在多租户隔离、成本可控与生产级稳定之间同时站得住。我主导过三个企业级 AI 系统的架构与核心研发——AI 平台负责模型接入与知识检索，编程助手把 Agent 带进研发流水线，评估飞轮则持续给前两者打分、推动规则进化；三套后端累计 5,785 个单元测试全绿，让反复重构始终有底气。

写给工程师用的 AI 助手，成败在于「信任」：长任务不能跑飞，每次改动都要有据可查。我用纯 Java 从零搭起自主 Agent 循环，配上 MCP 工具接入、子代理隔离与六类生命周期 Hooks，把审批、熔断和检查点回退做成可插拔的护栏；再用 GraalVM 编译成免 JDK 的原生可执行文件（57.4 MB、热启动 47–70 ms），让团队开发机和构建节点随手就能分发。

而在存量核心系统里，真正的硬仗是「不能停、不能错」：千万级大表的装载与索引，异构数据库迁移中的账务级一致性。我设计过索引生命周期与灌后并行回填链路，用成对核对尺子把差异逐列钉死，把数据网关压到 2,000 次/秒 × 10 秒依然平稳——让高风险变更变成可编排、可回退、可验证的工程动作。

### 专业认证

- 系统架构设计师（软考高级）· 数据库系统工程师（软考中级）· 系统集成项目管理工程师（软考中级）
- PMP · 项目管理专业人士
- CDGA / CDGP · DAMA 数据治理工程师 / 专家
- CKS · Kubernetes 安全专家

### 开源项目

- **[j-claude-code](https://github.com/qixianchuan/j-claude-code)**：纯 Java 终端 AI 编程助手，自主 Agent 循环、MCP 协议、子代理与生命周期 Hooks、GraalVM 原生编译
- **[frontend-kagebunshin](https://github.com/qixianchuan/frontend-kagebunshin)**：前端影分身之术，将公开网页样式与内容镜像到本地运行，支持多页采集、素材回放与双视口校验

### 联系

欢迎通过 GitHub Issue 或私信就架构设计、数据治理与企业 AI 落地展开交流。

> 业精于勤荒于嬉，行成于思毁于随。

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=qixianchuan&label=PROFILE%20VIEWS&color=10b981&style=flat-square" alt="Profile Views" />
</p>
