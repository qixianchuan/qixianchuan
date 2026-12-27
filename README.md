# qixianchuan

Java 后端与系统架构工程师，十余年企业级系统研发、架构设计与交付经验。长期致力于企业存量系统的架构演进、数据治理与云原生安全，曾带领 20 人技术团队交付多个省级平台。关注工程可维护性、数据安全与可度量的交付质量，持续探索大模型与智能体技术在企业场景中的工程化落地。

## 技术专长

- **企业级架构**：Java / Spring Boot / Spring Cloud Alibaba / WebFlux / Netty；并发编程、JVM 调优、分布式一致性、微服务治理与性能优化
- **AI 应用工程**：LLM Provider 抽象与多模型动态路由、Function Calling 与 MCP 协议、RAG 混合检索（BM25 + pgvector + RRF + 重排）、AgenticRAG / GraphRAG、Agent 图状态机与 HITL、DAG 工作流、Guardrails 与成本治理
- **数据治理与信创迁移**：数据资产盘点、元数据与数据质量、维度建模；异构数据库（Oracle / MySQL / PostgreSQL / OpenGauss / 达梦 DM8）迁移方案、CDC 实时同步与成对一致性核对
- **大规模批处理**：配置化批量核算、分阶段异步流水线与 Outbox 事务一致性、幂等设计与分位耗时诊断；千万级大表索引生命周期与灌后并行回填
- **云原生与安全**：Kubernetes（CKA / CKS）、容器化交付、可观测性（SkyWalking / Prometheus）、应用安全与供应链信任门控

## 工程实践

把大模型带进企业，难的从来不是调通第一个 API，而是让它在多租户隔离、成本可控与生产级稳定之间同时站得住。我主导过三个企业级 AI 系统的架构与核心研发——AI 平台负责模型接入与知识检索，编程助手把 Agent 带进研发流水线，评估飞轮则持续给前两者打分、推动规则进化；三套后端累计 5,785 个单元测试全绿，让反复重构始终有底气。

写给工程师用的 AI 助手，成败在于「信任」：长任务不能跑飞，每次改动都要有据可查。我用纯 Java 从零搭起自主 Agent 循环，配上 MCP 工具接入、子代理隔离与六类生命周期 Hooks，把审批、熔断和检查点回退做成可插拔的护栏；再用 GraalVM 编译成免 JDK 的原生可执行文件（57.4 MB、热启动 47–70 ms），让团队开发机和构建节点随手就能分发。

而在存量核心系统里，真正的硬仗是「不能停、不能错」：千万级大表的装载与索引，异构数据库迁移中的账务级一致性。我设计过索引生命周期与灌后并行回填链路，用成对核对尺子把差异逐列钉死，把数据网关压到 2,000 次/秒 × 10 秒依然平稳——让高风险变更变成可编排、可回退、可验证的工程动作。

## 专业认证

- 系统架构设计师（软考高级）· 数据库系统工程师（软考中级）· 系统集成项目管理工程师（软考中级）
- PMP · 项目管理专业人士
- CDGA / CDGP · DAMA 数据治理工程师 / 专家
- CKS · Kubernetes 安全专家

## 开源项目

- **[frontend-kagebunshin](https://github.com/qixianchuan/frontend-kagebunshin)**：前端影分身之术，将公开网页样式与内容镜像到本地运行，支持多页采集、素材回放与双视口校验
- **[windows-player](https://github.com/qixianchuan/windows-player)**：Windows 本地视频播放器，C++20 + Qt(QML) + FFmpeg 自研解码、音视频同步与 GPU 渲染内核，支持硬解、弹幕、媒体库与片段导出，持续迭代至 R100
- **[android-player](https://github.com/qixianchuan/android-player)**：通用 Android 视频播放器，Kotlin + Media3/ijkplayer/Cast 三内核，本地与网络流播放、字幕、滤镜、画中画与投屏，已迭代至 R80

## 联系

欢迎通过 GitHub Issue 或私信就架构设计、数据治理与企业 AI 落地展开交流。

> 业精于勤荒于嬉，行成于思毁于随。

---

## English

Java backend and systems architect with over a decade of experience building, designing, and shipping enterprise systems. I work on the evolution of legacy architectures, data governance, and cloud-native security, and have led a 20-person engineering team delivering multiple province-scale platforms. I care about maintainability, data safety, and measurable delivery quality — and about turning LLMs and agents into dependable engineering in real enterprise settings.

### Technical Focus

- **Enterprise Architecture**: Java / Spring Boot / Spring Cloud Alibaba / WebFlux / Netty; concurrency, JVM tuning, distributed consistency, microservice governance, and performance engineering
- **AI Application Engineering**: LLM provider abstraction and dynamic model routing, Function Calling and MCP, hybrid RAG (BM25 + pgvector + RRF + reranking), AgenticRAG / GraphRAG, agent state machines with HITL, DAG workflows, guardrails, and cost governance
- **Data Governance & Platform Migration**: data asset catalogs, metadata and data quality, dimensional modeling; heterogeneous database migration (Oracle / MySQL / PostgreSQL / OpenGauss / DM8), CDC replication, and paired reconciliation
- **Large-Scale Batch Processing**: configuration-driven batch engines, staged async pipelines with Outbox consistency, idempotency, percentile latency diagnostics, index lifecycle management, and parallel post-load backfill for tens-of-millions-row tables
- **Cloud Native & Security**: Kubernetes (CKA / CKS), container delivery, observability (SkyWalking / Prometheus), application security, and supply-chain trust gates

### Selected Work

Putting LLMs into production is rarely about making the first API call work. The hard part is standing up multi-tenant isolation, predictable costs, and operational resilience at the same time. I led the architecture and core engineering of three enterprise AI systems — an AI platform for model access and retrieval, a coding agent for engineering teams, and an evaluation flywheel that continuously scores the other two and evolves their rules. Across their backends, 5,785 unit tests stay green, so repeated architectural refactors remain reversible.

An AI assistant for developers lives or dies on trust: long-running agents must not drift, and every change must be auditable. I built an autonomous agent loop from scratch in pure Java, with MCP tool integration, isolated sub-agents, and six lifecycle hooks that make approvals, circuit breakers, and checkpoint rollbacks composable. GraalVM Native Image turns it into a JDK-free binary (57.4 MB, 47–70 ms cold start) that drops onto developer machines and build nodes alike.

In legacy core systems, the real battles are the ones where downtime and silent data drift are unacceptable — large-table loads, index lifecycles, and financial-grade consistency across heterogeneous databases. I designed index-lifecycle and parallel post-load backfill pipelines, and a paired-reconciliation harness that pins differences column by column, with gateway load tests holding steady at 2,000 req/s × 10 s. The goal is always the same: turn high-risk changes into orchestrated, reversible, verifiable engineering.

### Certifications

- System Architect (Senior, Soft Exam) · Database Systems Engineer (Intermediate) · Information Systems Project Management Engineer (Intermediate)
- PMP · Project Management Professional
- CDGA / CDGP · DAMA Certified Data Management Professional (Associate / Expert)
- CKS · Certified Kubernetes Security Specialist

### Open Source

- **[frontend-kagebunshin](https://github.com/qixianchuan/frontend-kagebunshin)**: mirrors the look and content of public web pages into a local runtime, with multi-page capture, asset replay, and dual-viewport verification
- **[windows-player](https://github.com/qixianchuan/windows-player)**: a Windows local video player built on C++20, Qt (QML), and a hand-written FFmpeg core for decoding, A/V sync, and GPU rendering; hardware decoding, danmaku, media library, and clip export, iterated to R100
- **[android-player](https://github.com/qixianchuan/android-player)**: a general-purpose Android video player with three switchable kernels (Media3 / ijkplayer / Cast), supporting local and network streams, subtitles, filters, picture-in-picture, and casting, iterated to R80

### Contact

Open to discussions on architecture design, data governance, and enterprise AI delivery via GitHub Issues or direct messages.

> Diligence in study, neglect in play; reflection in thought, ruin in idleness.
