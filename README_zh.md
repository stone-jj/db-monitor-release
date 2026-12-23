<p align="center">
<a href="https://dbmonitor.online/"><img src="/documents/images/favicon.svg" alt="banner" width="200px"></a>
</p>

<p align="center">
<b>轻量级数据库性能监控工具</b>
</p>

---

## DbMonitor

[DbMonitor](https://dbmonitor.online) 是一款轻量级的数据库性能监控工具。它能实时洞察数据库的系统负载，包括：按等待事件排序的顶级SQL、顶级等待事件、活跃会话详情、会话阻塞分析，并通过图形化界面直观展示各项性能指标。

以下是 DbMonitor 的功能概览。欲了解更多详情，请访问我们的[官方文档](https://dbmonitor.online/docs/)。

<table>
  <tr>
      <td width="50%" align="center"><b>仪表板</b></td>
      <td width="50%" align="center"><b>活动负载信息</b></td>
  </tr>
  <tr>
     <td><img src="/documents/images/dashboard_zh.png" alt="仪表板"/></td>
     <td><img src="/documents/images/activity_load_info_zh.png" alt="活动负载信息"/></td>
  </tr>
  <tr>
      <td width="50%" align="center"><b>顶级SQL监控</b></td>
      <td width="50%" align="center"><b>SQL调优</b></td>
  </tr>
  <tr>
     <td><img src="/documents/images/active_sql_zh.png" alt="顶级SQL监控"/></td>
     <td><img src="/documents/images/sql_tuning_zh.png" alt="SQL调优"/></td>
  </tr>
  <tr>
      <td width="50%" align="center"><b>AWR报表</b></td>
      <td width="50%" align="center"><b>自定义AI</b></td>
  </tr>
  <tr>
     <td><img src="/documents/images/awr_report_zh.png" alt="AWR报表"/></td>
     <td><img src="/documents/images/custome_ai_zh.png" alt="自定义AI"/></td>
  </tr>
</table>

## 功能特性

<details open>
  <summary><b>🕸 总览</b></summary>
  DbMonitor 是一款轻量级的数据库性能监控工具。它能够实时监控系统负载，通过图形化界面清晰地展示等待事件，帮助您快速定位性能瓶颈。您可以监控顶级SQL、等待事件、活跃会话和会话阻塞等关键指标。此外，它还支持查看和分析SQL执行计划、管理AWR快照，并能集成各大语言模型（LLM）为您提供智能化的调优建议。 <a href="https://dbmonitor.online/docs/">了解更多</a>。
  </details>

<details open>
  <summary><b>🔗 快照</b></summary>
  系统提供灵活的快照功能，您可以轻松创建基于任意时间段（精确到分钟）的性能快照，便于在不同时间维度下对比和分析系统指标。
  </details>

<details open>
  <summary><b>🚀 SQL调优</b></summary>
  提供详细的 SQL 执行计划展示与分析功能，并结合智能分析引擎，为您提供切实可行的调优建议。 <a href="https://dbmonitor.online/docs/">了解更多</a>。
  </details>

<details open>
  <summary><b>🤖 AWR报表</b></summary>
  您可以在图形化界面中轻松创建和管理 AWR 快照，无需编写复杂的 SQL 或命令行。同时，系统能够集成您选择的大语言模型，对 AWR 报告进行深度分析并提供专业的性能优化建议。 <a href="https://dbmonitor.online/docs/">了解更多</a>。
</details>

<details open>
  <summary><b>🧠 自定义AI</b></summary>
  系统内置了对多种主流大语言模型（LLM）的接口支持。您只需简单配置模型的API地址和密钥，即可获得强大的AI辅助分析能力，提升问题诊断和优化的效率。 <a href="https://dbmonitor.online/docs/">了解更多</a>。
</details>
  
## 版本历史

### v4.0.0 — 2026年12月

- 升级到 JDK 25、Spring Boot 4.2.1 与 Spring Cloud 2026.0.1
- JSON 处理迁移到 Jackson 3（`tools.jackson`）
- 适配 Spring Boot 4 下的 Hibernate 7、Spring Security 7、MyBatis-Plus、dynamic-datasource、Druid 与 Springdoc
- 通过移除未使用依赖和清理 native 元数据，将 GraalVM native 镜像从约 304 MB 降到约 259 MB
- 修复 Hibernate 7 native 反射元数据，并验证 health、验证码与登录接口
- 使用 Electron 45.8.2 重新构建桌面端，Windows 安装包约 203 MB，内置 v4.0.0 native 后端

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
