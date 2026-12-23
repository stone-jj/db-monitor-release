<p align="center">
<a href="https://dbmonitor.online/"><img src="/documents/images/favicon.svg" alt="banner" width="200px"></a>
</p>

<p align="center">
<b>A Lightweight Database Performance Monitoring Tool</b>
</p>

---

## DbMonitor

[DbMonitor](https://dbmonitor.online) is a lightweight database performance monitoring tool. It provides real-time insights into the database system load, including top SQL sorted by wait events, top wait events, active session details, and session blocking analysis, all visualized through an intuitive graphical interface.

Below is an overview of DbMonitor's features. For more details, please visit our [official documentation](https://dbmonitor.online/docs/).

<table>
  <tr>
      <td width="50%" align="center"><b>Dashboard</b></td>
      <td width="50%" align="center"><b>Active Load Info</b></td>
  </tr>
  <tr>
     <td><img src="/documents/images/dashboard.png" alt="Dashboard"/></td>
     <td><img src="/documents/images/activity_load_info.png" alt="Active Load Info"/></td>
  </tr>
  <tr>
      <td width="50%" align="center"><b>Top SQL Monitoring</b></td>
      <td width="50%" align="center"><b>SQL Tuning</b></td>
  </tr>
  <tr>
     <td><img src="/documents/images/active_sql.png" alt="Top SQL Monitoring"/></td>
     <td><img src="/documents/images/sql_tuning.png" alt="SQL Tuning"/></td>
  </tr>
  <tr>
      <td width="50%" align="center"><b>AWR Report</b></td>
      <td width="50%" align="center"><b>Custom AI</b></td>
  </tr>
  <tr>
     <td><img src="/documents/images/awr_report.png" alt="AWR Report"/></td>
     <td><img src="/documents/images/custome_ai.png" alt="Custom AI"/></td>
  </tr>
</table>

## Features

<details open>
  <summary><b>🕸 Overview</b></summary>
  DbMonitor is a lightweight database performance monitoring tool. It monitors system load in real-time and clearly displays wait events through a graphical interface, helping you quickly identify performance bottlenecks. You can monitor key metrics such as top SQL, wait events, active sessions, and session blocking. Additionally, it supports viewing and analyzing SQL execution plans, managing AWR snapshots, and integrating with major Large Language Models (LLMs) to provide intelligent tuning recommendations. <a href="https://dbmonitor.online/docs/">Learn more</a>.
  </details>

<details open>
  <summary><b>🔗 Snapshots</b></summary>
  The system offers a flexible snapshot feature, allowing you to easily create performance snapshots for any time period (down to the minute), making it convenient to compare and analyze system metrics across different time dimensions.
  </details>

<details open>
  <summary><b>🚀 SQL Tuning</b></summary>
  Provides detailed display and analysis of SQL execution plans, combined with an intelligent analysis engine, to offer practical and effective tuning advice. <a href="https://dbmonitor.online/docs/">Learn more</a>.
  </details>

<details open>
  <summary><b>🤖 AWR Reports</b></summary>
  You can easily create and manage AWR snapshots through the graphical interface, without needing to write complex SQL or command-line statements. The system can also integrate with your chosen Large Language Model to perform in-depth analysis of AWR reports and provide professional performance optimization suggestions. <a href="https://dbmonitor.online/docs/">Learn more</a>.
</details>

<details open>
  <summary><b>🧠 Custom AI</b></summary>
  The system has built-in support for various mainstream Large Language Model (LLM) interfaces. Simply configure the model's API address and key to gain powerful AI-assisted analysis capabilities, improving the efficiency of problem diagnosis and optimization. <a href="https://dbmonitor.online/docs/">Learn more</a>.
</details>
  
## Release History

### v4.0.0 — December 2026

- Upgraded to JDK 25, Spring Boot 4.2.1 and Spring Cloud 2026.0.1
- Migrated JSON processing to Jackson 3 (`tools.jackson`)
- Adapted Hibernate 7, Spring Security 7, MyBatis-Plus, dynamic-datasource, Druid and Springdoc to Spring Boot 4
- Reduced the GraalVM native image from ~304 MB to ~259 MB by removing unused dependencies and cleaning native metadata
- Fixed Hibernate 7 native reflection metadata and verified health, captcha and login APIs
- Rebuilt the Electron desktop app with Electron 45.8.2; the Windows installer is ~203 MB with the v4.0.0 native backend embedded

### v3.0.0 — August 2026

- Multi-database monitoring: Oracle, MySQL, PostgreSQL and OceanBase with dynamic JDBC driver detection and download
- Config-driven metric collection engine (`MetricCollectionEngine`), Flyway-seeded metric templates and Metrics Admin customization
- Unified alerting: multi-connection and multi-dimension rules, sustained conditions, multi-level severity, recovery conditions, email/Webhook/SMS channels, alert history and inbox
- RBAC users/roles/permissions with audit log; hybrid database-backed i18n with six languages
- Expanded Oracle/MySQL diagnostics, SQL tuning and AI assistant

### v2.0.0 — August 2025

- New Vue 3 + Pinia + Element Plus web UI delivered through an Electron desktop shell
- Spring Boot 3.5 backend with JWT login/captcha, refresh token, token cache, database user management and Flyway migrations
- Spring AI integration, AI provider switching, AI assistant and AWR report APIs
- Native-image/AOT reflection tuning, Quartz email tasks and RPM/DEB packaging

### v1.x — February 2024 – January 2025

- **v1.0.0 (Feb 2024)**: preview release of the Oracle desktop monitor (OraMonitor) — active load/sessions, Top SQL, wait events, blocking/expensive SQL, SQL tuning and snapshot comparison
- **v1.0.1 (Mar 2024)**: progress bar and button display fixes
- **v1.0.2 (Jan 2025)**: JCEF/ADDM improvements, i18n, SQLite WAL/batch optimization, registration/activation, OAuth2 and Swing UI optimizations
