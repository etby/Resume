# 高博 · AI 应用 / 全栈工程师（远程）

11 年研发经验｜远程全职 / 兼职 / 项目制｜UTC+8 异步协作友好

电话 / 微信：18294306003 ｜ 邮箱：etby.org@gmail.com ｜ GitHub：[github.com/etby](https://github.com/etby)

## 个人定位

11 年一线工程经验，历经 **Android 架构与基础库（5 年）→ 百万 DAU 服务端容器化与性能优化（KOOK）→ 独立全栈与 AI Agent 工程化**。既经历过平台百倍增长期的容量与稳定性考验，也能独立完成商业系统从领域建模、前后端与支付落地到基础设施自动化的全链路交付。

习惯文档先行、契约驱动与 Issue / PR 异步协作，可深度融入分布式研发团队（全职），也可按里程碑独立承接 AI 落地、产品 0→1 交付或服务端改造（兼职 / 项目制）。

## 核心能力

- **AI 应用与 Agent 工程**
  - **MCP 与工具安全边界**：基于 Spring AI / Python FastMCP 开发业务级与知识库级 MCP Server，落地读写分离、高风险操作「提案—人工审批」（Human-in-the-Loop）、幂等与乐观锁校验及调用限流。
  - **RAG 与知识检索**：Python + ChromaDB + Obsidian 构建常驻 RAG 服务（Streamable HTTP），支持跨机语义检索、全文搜索、排他写锁与异步增量索引。
  - **多 Agent 编排与工作台**：基于插件化 Agent 底座（DeepSeek Harness / Cordis）开发扩展插件与技能体系，搭建多 Agent 分工、隔离测试与 PR 审阅闭环；具备本地 LLM（vLLM）部署与长上下文并发压测经验。
- **全栈与商业系统交付**
  - **后端与契约**：Java 21 / Spring Boot 3.5、PostgreSQL 16、MySQL、Redis、MongoDB，具备 Go / PHP 服务端与实时语音（mediasoup）生产治理经验；Flyway 迁移、OpenAPI 契约自动生成 TypeScript SDK、Nx Monorepo。
  - **前端与多端**：TypeScript / Node.js、Next.js 15 / React 19、Tailwind CSS、Taro 微信小程序、Flutter；Android 出身，熟悉 Kotlin / Java 客户端架构与基础库研发。
  - **支付与账务建模**：微信支付多商户接入（JSAPI / 小程序 / Native 下单与回调）、交易与资金账单解析及日结对账；商品库存批次、配方成本、交易单据与 Beancount 复式账本自动化。
- **基础设施与 DevOps / SRE**
  - **容器与编排**：Docker、Kubernetes（生产级 K8s / K3s）、Helm、高并发服务容器化改造、性能调优与容量评估、CI/CD（GitHub Actions / Jenkins / GitLab CI）。
  - **自动化运维与网络**：Linux、Ansible（IaC 批量管理多节点）、Nginx / HAProxy、systemd、Tailscale 与自建 DERP 中继、内网统一镜像源（apt / npm / docker）、Rust 轻量服务与终端工具（Ratatui）。

## 工作经历

| 时间 | 单位 / 岗位 | 核心职责与产出 |
| --- | --- | --- |
| 2023.07 – 至今 | 小博工作室 / 独立开发者 · 创始人 / 全栈与 AI 技术负责人 | 自建 AI 多智能体工作台与 RAG 基础设施；运营实体业务并自研全栈交易、支付对账与复式账本系统 |
| 2021.01 – 2023.06 | 北京逍遥一下技术有限公司（KOOK / 原开黑啦）· 全栈工程师 | 主导 K8s 服务端容器化与性能优化（PHP / Go / Redis / MongoDB / mediasoup），支撑平台 DAU 由万级增长至百万级 |
| 2019.08 – 2020.12 | 小博工作室（天水天注人圣信息科技）· 创始人 / 全栈与 DevOps | 自有项目与技术外包交付；K3s 集群运维、LDAP 统一认证与 Jenkins + Harbor + GitLab CI/CD 平台 |
| 2019.02 – 2019.06 | 领创智信（ADVANCE.AI）· Android 工程师 | 出海应用 UMMA 迭代与重构、Google Play 发布、数据监控与线上问题修复 |
| 2018.05 – 2018.12 | 北京博晨技术有限公司 · Android 开发工程师 | 区块链钱包 ZipperOne：客户端架构设计、助记词与密钥导入、二进制序列化与团队面试 |
| 2017.11 – 2018.03 | 北京周同科技有限公司 · Android 开发工程师 | 短视频客户端从 0 架构设计、技术选型、跨端 API 契约制定与协作推进 |
| 2016.03 – 2017.11 | 百度音乐（太合音乐集团）· Android 研发工程师 | 百度音乐人：应用架构、播放器与数据存储框架，平均崩溃率压至 0.04% 以下，产出多款基础 SDK |
| 2015.08 – 2016.03 | 北京九天石科技有限公司 · Android 研发工程师 | 音乐社区应用「合音量」Android 客户端功能研发与版本迭代 |

## 代表项目

### AI 多智能体工作台与 RAG 知识基础设施（2024 – 至今）

- **背景**：面向个人研发与小团队协作场景，解决多仓库并行推进、知识分散以及 Agent 权限与运行环境难以复现的问题。
- **架构与实现**：
  - **插件化工作台与工具链**：基于 DeepSeek Harness（Cordis 插件体系）与 TypeScript / Node.js 构建工作台与自定义插件（如文件系统 Slash Command 发现插件 `@etby-studio/dsh-commands`、业务面板扩展），配套 Docker Compose 部署与 Rust（Ratatui）终端管理台；另以 Python 独立开发多模型 TUI Agent，内置文件/抓取工具调用与高风险操作人工确认。
  - **跨机 RAG 知识库 MCP 服务**：基于 Python + FastMCP + ChromaDB + Obsidian 实现 `streamable-http` 常驻服务，支持语义检索、全文搜索与文档读写；设计排他索引锁与异步后台索引队列，写操作即时返回且不阻塞检索。
  - **工程化协作与可复原基建**：提示词、技能、操作规范与 Ansible 节点配置全部 Git 化，落地「Issue 拆解 → Agent 隔离环境实现与自测 → PR Review 合并」异步研发流；并在本地 GPU 节点完成 vLLM 长上下文并发压测与多模型路由配置。
- **产出**：支撑单人协同多角色 Agent 并行推进后端、前端、运维与内容等多仓库交付；全套工作台与知识基础设施换机可一键复原。

### 实体商业全栈与 AI 业务中台 · 赋水（2023 – 至今）

- **背景**：为自营线下实体业务构建线上线下一体化系统，覆盖到店扫码交易、商品库存与批次、配方成本核算、会员权益、多商户微信收银与财务对账。
- **架构与实现**：
  - **Nx Monorepo 全栈架构**：后端采用 Spring Boot 3.5 / Java 21 / PostgreSQL 16（40 个 Flyway 数据库迁移），Web 管理台采用 Next.js 15 / React 19 / Tailwind CSS / shadcn/ui，C 端采用 Taro 4 微信小程序；基于 OpenAPI 契约自动生成 TypeScript SDK，消除跨端接口漂移。
  - **业务级 MCP Server**：基于 Spring AI 封装 42 个业务与微信支付 MCP 工具（31 个只读查询 + 11 个受控写操作），对高风险变更实施「提案生成 → 管理员界面审批执行」机制，对交易单据草稿支持幂等键去重与乐观锁版本冲突检测，并配套工具调用限流，让 Agent 安全参与日常查账与运营。
  - **多商户支付与财务对账**：实现多商户微信支付 SDK 池化路由（JSAPI / 小程序 / Native 下单与回调）、事件驱动权益发放与定时补发、微信交易/资金流水账单解析，并结合 Beancount 复式账本完成三主体流水归集与手续费核对。
  - **测试与发布保障**：沉淀 80+ 后端测试类与 `TestDatabaseGuard` 启动校验（强制隔离内存库、杜绝误连开发/生产库），接入 GitHub Actions 自动化验证。
- **产出**：收银、库存、单据与对账收敛至统一数据模型，线上线下共用实时库存，财务日结与多商户对账由手工核对转为自动化汇总。

### KOOK（原开黑啦）服务端容器化与性能优化（2021.01 – 2023.06）

- **背景**：实时语音社群平台 KOOK 进入高速增长期，业务后端与实时语音服务面临容量弹性、发布效率与资源利用率瓶颈。
- **技术栈**：Kubernetes、Docker、Go、PHP、Redis、MongoDB、mediasoup。
- **架构与实现**：
  - 主导业务服务端与基础设施向 Kubernetes 容器集群迁移，规范镜像构建、服务发布与弹性扩缩容流程。
  - 围绕 PHP / Go 业务服务、Redis / MongoDB 数据层及 mediasoup 实时语音服务推进性能调优、资源占用治理与容量评估，保障业务高峰期系统稳定。
- **产出**：支撑平台 DAU 由万级增长至百万级（约 100 倍）、日语音时长提升至 2 亿分钟量级期间的平稳扩容与线上可用性。

### 早期移动端架构、基础库与 DevOps 沉淀（2015.08 – 2020.12）

- **百度音乐人 & 基础 SDK（2016 – 2017）**：负责应用架构、播放器与数据存储框架，将平均崩溃率压至 0.04% 以下；独立研发 4 个跨业务基础库——`TShare`（QQ / 微信 / 微博统一分享 SDK）、`xpress`（基于 OkHttp / Okio 分段下载库）、`crm`（带重试机制的统计 SDK）与裁剪版 `zxing`。
- **多商业项目从 0 到 1（2017 – 2019）**：主导短视频客户端架构选型与跨端 API 规范、区块链钱包 ZipperOne（助记词与密钥导入、二进制序列化）以及出海应用 UMMA 重构与 Google Play 发布维护；开源注解处理器内存缓存框架 [DataCache](https://github.com/etby/DataCache)（AnnotationProcessor + JavaPoet）。
- **小博工作室研发平台（2019 – 2020）**：从零搭建并运维生产级 K3s / Kubernetes 集群、Helm 发布体系、Ansible 自动化脚本，以及基于 LDAP 统一认证的 Jenkins + Harbor + GitLab CI/CD 平台。

## 远程合作方式

- **合作形态**：远程全职 / 长期兼职 / 按里程碑交付的项目制开发或技术顾问
- **可直接承接的重点方向**：
  1. **AI 应用与 Agent 落地**：现有业务系统 MCP 化改造、RAG 知识库搭建、多 Agent 工作流编排与安全权限边界设计。
  2. **全栈产品 0 → 1 交付**：Java / TypeScript 后端、Next.js Web 管理后台、微信小程序、微信支付与对账系统。
  3. **基础设施与工程提效**：Docker / Kubernetes 容器化改造、CI/CD 流水线、Ansible 自动化运维与老系统稳定性治理。

## 教育背景

初中学历。2015 年 8 月以 Android 开发入行，11 年来通过商业项目实战持续向全栈、分布式运维与 AI 应用工程拓展。
