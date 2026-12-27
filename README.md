# qixianchuan

Hi there 👋

我是一名 Java 后端与系统架构方向的工程师，写代码十余年。长期聚焦企业存量系统的架构演进、数据治理与云原生落地，曾管理 20 人技术团队、交付多个省级平台；日常仍写代码、做设计，习惯从「能不能稳定交付上线」反推技术方案，而不是追新概念。

## 我在做什么

- **Java / 后端架构**：Spring Boot、Spring Cloud / Alibaba、Gateway、WebFlux、MyBatis、Netty；并发与多线程、JVM 调优、源码级定位
- **AI / LLM 工程**：LLM Provider 抽象与多模型动态路由、Function Calling 与 MCP 协议、RAG 混合检索（BM25 + pgvector + RRF + 重排）/ AgenticRAG / GraphRAG、Agent 图状态机与 HITL、DAG 工作流、Guardrails 与成本护栏
- **数据治理与信创迁移**：数据资产盘点、元数据与数据质量、维度建模；异构数据库迁移（Oracle / MySQL / PostgreSQL / OpenGauss / 达梦 DM8）、CDC 实时同步与成对一致性核对
- **大规模批处理与一致性架构**：配置化批量核算内核、分阶段异步流水线与 Outbox、幂等与分位耗时诊断；千万级大表索引生命周期与灌后并行回填
- **云原生与安全**：Kubernetes（CKA / CKS）、Docker、Jenkins、SkyWalking、SonarQube；容器安全加固、应用安全与可观测性
- **正在补的方向**：把企业存量 Java 系统接入 AI 应用（Spring AI / LangChain4J / RAG 知识库），探索架构师视角下的 AI 工程化落地

## 工程实践（脱敏摘录）

- 主导三个企业级 AI 系统（AI 平台、AI 编程助手、评估与学习飞轮）的架构与核心研发，覆盖多租户隔离、动态模型路由、成本硬护栏与 K8s 生产部署；三后端仓库累计 **5,785 个单元测试全绿**
- AI 编程助手以纯 Java 实现自主 Agent 循环、MCP 协议接入与六类生命周期 Hooks，GraalVM 原生编译产物 **57.4 MB、热启动 47–70 ms**，累计 **2,916 个自动化测试**、覆盖率 **89.5%**
- 负责大规模账务类批处理与异构数据库信创迁移总体方案，设计大表索引生命周期与灌后并行回填链路，建立成对核对尺子体系；数据网关压测 **2,000 次/秒 × 10 秒**正常
- 知识沉淀：三个 Markdown 知识仓累计 **1,174 篇技术文档**，配套知识图谱、导航门户与自动化体检脚本

## 认证

- 软考高级 · 系统架构设计师
- 软考中级 · 数据库系统工程师
- 软考中级 · 系统集成项目管理工程师
- PMP · 项目管理专业人士资格认证
- CDGA · 数据治理工程师 / CDGP · 数据治理专家
- CKS · Certified Kubernetes Security Specialist

## 开源项目

- **[frontend-kagebunshin](https://github.com/qixianchuan/frontend-kagebunshin)**：前端影分身之术，将公开网页样式与内容镜像到本地运行，支持多页采集、素材回放与双视口校验
- **[windows-player](https://github.com/qixianchuan/windows-player)**：Windows 本地视频播放器，C++20 + Qt(QML) + FFmpeg 自研解码、音视频同步与 GPU 渲染内核，支持硬解、弹幕、媒体库与片段导出，持续迭代至 R100
- **[android-player](https://github.com/qixianchuan/android-player)**：通用 Android 视频播放器，Kotlin + Media3/ijkplayer/Cast 三内核，本地与网络流播放、字幕、滤镜、画中画与投屏，已迭代至 R80

## 交流

欢迎通过 GitHub Issue 或私信交流：Java 架构演进、数据治理落地、企业 AI 应用交付。

> 业精于勤荒于嬉，行成于思毁于随。
