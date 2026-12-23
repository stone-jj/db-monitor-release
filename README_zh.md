<p align="center">
<a href="https://dbmonitor.online/"><img src="/documents/images/favicon.svg" alt="banner" width="200px"></a>
</p>

<p align="center">
<b>多数据库性能监控与诊断桌面工具，内置 AI 助手</b>
</p>

---

## DbMonitor

[DbMonitor](https://dbmonitor.online) 是一款轻量级的多数据库性能监控与诊断工具。它为 Oracle、MySQL、PostgreSQL、OceanBase 提供统一的控制台：实时洞察系统负载，包括按等待事件排序的顶级 SQL、顶级等待事件、活跃会话详情、会话阻塞分析，并通过图形化界面直观展示各项性能指标。内置的 AI 助手可接入你选择的大语言模型，用自然语言帮助你诊断问题、调优 SQL。

自 v4.0.0 起，DbMonitor 提供 **免费版（Free）** 与 **专业版（Pro）** 两个版本：免费版可永久免费使用（含 AI 助手基础对话），专业版按机器一次性买断，解锁不限连接、深度诊断、高级 AI、巡检增强与多用户等高级能力。完整对比与价格请查看 [License 与购买](https://dbmonitor.online/docs/zh/license)。

## 核心功能

- **实时排障**：在一个工作台查看活跃会话、阻塞关系、长事务、临时/回滚空间与长操作，支持会话详情、终止会话（Kill）和自动刷新。
- **风险中心**：统一汇总告警、发现与 Radar、变更事件，按严重度（P0/P1/P2）分级，支持查看证据、事件经过、相关发现与建议 SQL；告警收件箱集中处理告警。
- **日常巡检**：手动或定时执行健康检查，输出评分与巡检报告，支持评分设置、巡检覆盖分析与 PDF 报告（Pro）。
- **健康与洞察**：健康拓扑展示主备角色与同步状态；容量规划提供容量预测与增长分析（Pro）；SQL 洞察展示新 SQL、Top 变化等（Pro）。
- **SQL 工作区**：围绕 SQL ID 聚合 SQL 文本、执行历史、执行计划、等待历史、对象、ASH 样本、绑定变量、会话与调优；支持只读查询与 SQL Tuning Advisor。
- **AWR / ADDM 诊断**：Oracle 专属。支持 AWR 快照管理、AWR 报告生成与 HTML/Text 查看、基线对比；Pro 提供报告导入、根因图、证据图、ASH 归因、诊断发现、ADDM 分析、趋势/导出与性能诊断页。
- **AI 助手**：接入主流大语言模型或本地/私有模型。免费版提供 AI 助手基础对话（在“系统设置 → 自定义 AI”配置自己的模型/API Key，多轮会话、流式回答、推荐问题、模型选择）；专业版提供高级 AI，包括 AI 调查（Investigate）、发现/信号上的 AI 修复方案、AI 知识库、助手内 SQL 执行/高权限 SQL 审批、AI 对话报告导出、AI 调优、AWR AI 分析与 InnoDB AI 分析等。进行高级 AI 分析时，默认本地/私有模型可接收完整 AWR，公网模型仅发送 L0 脱敏证据。
- **多库支持**：统一管理 Oracle、MySQL、PostgreSQL、OceanBase，首次连接新数据库类型时自动识别并下载所需 JDBC 驱动。
- **告警与系统设置**：告警规则、通知渠道、维护窗口、告警历史；仪表盘与自定义指标、驱动模板、AWR 设置、巡检设置、用户与权限管理等。

## 产品截图

| | |
|---|---|
| **全局总览** | **多数据库连接** |
| ![全局总览](/documents/images/product-overview.png) | ![多数据库连接](/documents/images/product-connections.png) |
| **实时排障** | **风险中心** |
| ![实时排障](/documents/images/product-live-activity.png) | ![风险中心](/documents/images/product-risk-center.png) |
| **日常巡检** | **SQL 工作区** |
| ![日常巡检](/documents/images/product-inspection.png) | ![SQL 工作区](/documents/images/product-sql-workspace.png) |
| **AWR 报表** | **AI 助手** |
| ![AWR 报表](/documents/images/product-awr.png) | ![AI 助手](/documents/images/product-ai.png) |

## 免费版与专业版

| | 免费版 Free | 专业版 Pro |
|---|---|---|
| 价格 | US$0，永久免费 | US$99 一次性买断（每台机器），含 1 年更新与维护；可选续费 US$39/年 |
| 监控连接 | 最多 3 个活跃监控连接 | 不限连接数（一个 License 对应一台运行机器） |
| 告警 | 最多 5 条基础规则，邮件/Webhook 渠道，告警收件箱 | 不限规则数、短信渠道、维护窗口、失败重试、长期告警历史 |
| 深度诊断 | 基础监控、基础 AWR HTML/Text 报告、基础 InnoDB 状态 | AWR/ADDM 深度诊断、声明式规则引擎、ML 异常评分 |
| AI | AI 助手基础对话（自带模型/API Key：多轮会话、流式回答、推荐问题、模型选择、AI 源配置） | 高级 AI：AI 调查（Investigate）、发现/信号上的 AI 修复方案、AI 知识库、助手内 SQL 执行/高权限 SQL 审批、AI 对话报告导出、AI 调优、AWR AI 分析、InnoDB AI 分析等 |
| 巡检 | 手动单次健康检查与基础巡检页面 | 定时巡检、评分/覆盖分析、PDF 巡检报告 |
| SQL | SQL 详情、只读查询、执行计划查看、SQL Tuning Advisor 调用与报告查看 | 执行计划历史与回归、Profiles & Baselines、强制匹配、计划 Advisor |
| 洞察 | 基础图表 | 容量预测、洞察/趋势、风险雷达、容量建议、SQL 仓库洞察 |
| 用户与安全 | 单本地管理员 | 多用户、角色权限、审计日志 |
| 数据保留 | 原始快照 3 天、SQL 统计 7 天、1 分钟汇总 30 天、1 小时汇总 180 天、分析与审计/告警历史/通知 30 天 | 原始快照 7 天、SQL 统计 14 天、1 分钟汇总 90 天、1 小时汇总 365 天、分析与审计/告警历史/通知 365 天 |

> 不续费仍可永久使用已购版本，续费仅用于解锁后续新功能与升级支持。详见 [License 与购买](https://dbmonitor.online/docs/zh/license)。

## 版本历史

### v4.0.0 — 2026年12月

- **免费版 / 专业版**：新增 Free 与 Pro 双版本，支持离线签名 License（机器码 + 导入签名 License）与在线激活
- **实时排障工作台**：活跃会话、阻塞、长事务、临时/回滚空间、长操作统一视图，支持终止会话与自动刷新
- **风险中心**：统一发现/事件与告警收件箱，按 P0/P1/P2 分级，展示证据、事件经过、相关发现与建议 SQL
- **日常巡检**：手动/定时巡检、健康评分、评分设置、巡检覆盖分析、基础导出与 PDF 巡检报告
- **健康与洞察**：健康拓扑（主备、Data Guard、延迟）、容量规划、SQL 洞察
- **SQL 工作区与调优**：SQL 详情、执行历史、执行计划与等待历史、Profiles & Baselines、计划历史与回归、SQL Tuning Advisor
- **AWR / ADDM 深度诊断**：报告导入、根因图、证据图、ASH 归因、诊断发现、ADDM 分析、性能诊断页；声明式规则引擎与 ML 异常评分
- **AI 助手**：新增内置 AI 助手；免费版提供基础对话（配置自己的模型/API Key，多轮会话、流式回答、推荐问题、模型选择）；专业版提供 AI 调查、发现/信号上的 AI 修复方案、AI 知识库、助手内 SQL 执行/高权限 SQL 审批、AI 对话报告导出、AI 调优、AWR AI 分析与 InnoDB AI 分析等高级能力，并支持公网模型 L0 脱敏
- **平台升级**：JDK 25、Spring Boot 4.2.1、Spring Cloud 2026.0.1、Jackson 3；GraalVM native 镜像体积由约 304MB 降至约 259MB；Electron 45.8.2 桌面端；下载产物附带 SHA-256 校验值

### v3.0.0 — 2026年8月

- 多数据库监控：支持 Oracle、MySQL、PostgreSQL、OceanBase，动态 JDBC 驱动自动检测与下载
- 配置化指标采集引擎（`MetricCollectionEngine`）、Flyway 种子化指标模板与 Metrics Admin 自定义管理
- 统一告警系统：多连接/多维度规则、持续时长条件、多级阈值、恢复条件、邮件/Webhook/短信通知、告警历史与告警中心
- RBAC 用户/角色/权限与审计日志；基于数据库的混合国际化，支持 6 种语言
- 扩展 Oracle/MySQL 诊断、SQL 调优与 AI 助手

### v2.0.0 — 2025年8月

- 全新 Vue 3 + Pinia + Element Plus Web 界面，通过 Electron 桌面外壳交付
- Spring Boot 3.5 后端：JWT 登录/验证码、刷新 Token、Token 缓存、数据库用户管理与 Flyway 迁移
- 集成 Spring AI、AI 供应商切换、AI 助手与 AWR 报告接口
- Native Image/AOT 反射配置、Quartz 邮件任务与 RPM/DEB 安装包

### v1.x — 2024年2月 – 2025年1月

- **v1.0.0（2024年2月）**：Oracle 桌面监控工具 OraMonitor 预览版——活动负载/会话、Top SQL、等待事件、阻塞/高开销 SQL、SQL 调优与快照对比
- **v1.0.1（2024年3月）**：进度条与按钮显示修复
- **v1.0.2（2025年1月）**：JCEF/ADDM 改进、国际化、SQLite WAL/批量优化、注册激活、OAuth2 与 Swing UI 优化
