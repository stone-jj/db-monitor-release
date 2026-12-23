<p align="center">
<a href="https://dbmonitor.online/"><img src="/documents/images/favicon.svg" alt="banner" width="200px"></a>
</p>

<p align="center">
<b>A Lightweight Multi-Database Monitoring Tool with an AI Assistant</b>
</p>

---

## DbMonitor

[DbMonitor](https://dbmonitor.online) is a lightweight multi-database performance monitoring and diagnostics desktop tool. It provides one control plane for Oracle, MySQL, PostgreSQL, and OceanBase — real-time insights into system load, top SQL sorted by wait events, active session details, session blocking analysis, and much more, all visualized through an intuitive graphical interface. A built-in AI assistant, powered by the large language model of your choice, helps you diagnose issues and tune SQL in plain language.

**v4.0.0 introduces Free and Pro editions.** The Free edition is free forever and includes three monitored connections, basic monitoring, basic AI Assistant chat with your own model provider, alerts, and basic AWR report views. The Pro edition is a one-time purchase per machine (US$99, with one year of updates and maintenance included) that unlocks unlimited connections, advanced AI, deep AWR/ADDM diagnostics, advanced inspections, capacity insights, SQL plan history, and extended retention. See [License & Purchase](https://dbmonitor.online/docs/license) for the full comparison and pricing.

Below is an overview of DbMonitor's features. For more details, please visit our [official documentation](https://dbmonitor.online/docs/).

| | |
|---|---|
| **Fleet Overview** | **Multi-DB Connections** |
| ![Fleet Overview](/documents/images/product-overview-en.png) | ![Multi-DB Connections](/documents/images/product-connections-en.png) |
| **Live Activity** | **Risk Center** |
| ![Live Activity](/documents/images/product-live-activity-en.png) | ![Risk Center](/documents/images/product-risk-center-en.png) |
| **Daily Inspection** | **SQL Workspace** |
| ![Daily Inspection](/documents/images/product-inspection-en.png) | ![SQL Workspace](/documents/images/product-sql-workspace-en.png) |
| **AWR Report** | **AI Assistant** |
| ![AWR Report](/documents/images/product-awr-en.png) | ![AI Assistant](/documents/images/product-ai-en.png) |

## Features

<details open>
  <summary><b>🕸 Overview</b></summary>
  DbMonitor is a lightweight multi-database performance monitoring tool. It monitors Oracle, MySQL, PostgreSQL, and OceanBase in real time and clearly displays wait events through a graphical interface, helping you quickly identify performance bottlenecks. You can monitor key metrics such as top SQL, wait events, active sessions, and session blocking. Additionally, it supports viewing and analyzing SQL execution plans, managing AWR snapshots, and integrating with major Large Language Models (LLMs) to provide intelligent tuning recommendations. <a href="https://dbmonitor.online/docs/overview">Learn more</a>.
  </details>

<details open>
  <summary><b>🗄 Multi-Database Management</b></summary>
  Connect Oracle, MySQL, PostgreSQL, and OceanBase instances into a single unified view from <b>System Management → Connect Database</b>. When you connect a new database, the required driver is automatically detected and downloaded — no manual setup. Health status and key metrics use a uniform format across every engine. The Free edition allows up to 3 active monitored connections; Pro removes the limit. <a href="https://dbmonitor.online/docs/dashboard">Learn more</a>.
  </details>

<details open>
  <summary><b>⚡ Live Activity</b></summary>
  A real-time troubleshooting workbench for the selected instance: summary metrics for active sessions, blocked sessions, long transactions, temp and undo pressure, and long operations; tabs for <b>Sessions</b>, <b>Blocking</b>, <b>Temp &amp; Undo</b>, and <b>Long Ops</b>; filters, search, column show/hide, sorting, row details, auto-refresh (5s/15s/30s), and session termination. <a href="https://dbmonitor.online/docs/live-activity">Learn more</a>.
  </details>

<details open>
  <summary><b>🛡 Risk Center</b></summary>
  A unified triage inbox combining alerts, findings, changes, and risk radar. Filter by database, time range, status, severity (P0/P1/P2), engine, environment, group, and search; include resolved or snoozed items. Open the detail drawer for evidence, affected SQL, and (Pro) an AI remediation plan, then acknowledge, resolve, ignore, or snooze. <a href="https://dbmonitor.online/docs/risk-center">Learn more</a>.
  </details>

<details open>
  <summary><b>✅ Daily Inspection &amp; Health Insights</b></summary>
  Run an on-demand health inspection, review the result and export it (PDF export is Pro), and configure score profiles, bindings, coverage, and scheduled inspections on Pro. Health &amp; Insights adds Health Topology (primary/standby, Data Guard), Capacity Planning (Pro), and SQL Insights (Pro). <a href="https://dbmonitor.online/docs/inspection">Learn more</a>.
  </details>

<details open>
  <summary><b>🧰 SQL Workspace &amp; Tuning</b></summary>
  Open a SQL ID from its detail link or the SQL ID search box and review SQL Text, History, Execution Plan, Objects, ASH Samples, Profiles &amp; Baselines (Pro), Bind Variables (metadata only), Sessions, and Tuning. Run the SQL Tuning Advisor (DBMS_SQLTUNE) procedure and view the tuning report on Free; Pro adds plan history and regression, plan advisor, Profiles &amp; Baselines, and Force Match. <a href="https://dbmonitor.online/docs/sql-workspace">Learn more</a>.
  </details>

<details open>
  <summary><b>🚀 AWR &amp; ADDM Diagnostics</b></summary>
  Manage Oracle AWR snapshots through the graphical interface — create/delete snapshots, generate a report from a start/end snapshot pair and instance number, and compare baselines. Free includes the snapshot list and basic AWR HTML/text report view; Pro adds AI Analysis, deep AWR diagnostics (report import, root-cause graph, evidence graph, ASH attribution, finding evidence, ADDM analysis, trends/export), the Performance Diagnostics page, declarative rule engine, ML anomaly scoring, and AWR settings/rule packs. MySQL InnoDB status is available as a basic view on Free. <a href="https://dbmonitor.online/docs/awr">Learn more</a>.
  </details>

<details open>
  <summary><b>🧠 AI Assistant</b></summary>
  The system has built-in support for various mainstream Large Language Model (LLM) interfaces. Simply configure the model's API address, key, and model in <b>System Settings → Custom AI</b> to use the AI Assistant. <b>Basic AI Assistant chat is included in Free</b> — multi-turn conversations, streaming replies, suggested questions, and model selection. <b>Pro adds advanced AI</b>: AI Investigation ("Investigate"), AI remediation plans on findings/signals, AI Knowledge Base, assistant SQL execution and privileged SQL approvals, AI chat report export, AI tuning, AWR AI analysis, InnoDB AI analysis, and extended AI usage features. Local/private models are preferred by default for full AWR analysis, and public providers receive only L0-sanitized evidence. <a href="https://dbmonitor.online/docs/ai-assistant">Learn more</a>.
  </details>

## Free vs Pro

| | Free | Pro |
|---|---|---|
| **Price** | US$0 forever | **US$99 one-time per machine** (includes 1 year of updates and maintenance; optional US$39/year renewal) |
| **Monitored connections** | 3 active | Unlimited |
| **Alert rules & channels** | Up to 5 rules; email/Webhook | Unlimited rules; SMS; maintenance windows; failure retry; long alert history |
| **AI** | Basic AI Assistant chat (your own provider/key, multi-turn, streaming, suggested questions, model selection) | Advanced AI: AI Investigation, AI remediation plans, AI Knowledge Base, assistant SQL execution/privileged SQL approvals, chat report export, AI tuning, AWR/InnoDB AI analysis |
| **Diagnostics** | Basic monitoring, AWR snapshot list and basic report view, basic InnoDB status, manual single health check and basic inspection, SQL detail/read-only query/execution plan, Tuning Advisor procedure call | AWR/ADDM deep diagnostics, declarative rule engine, ML anomaly scoring, SQL plan history/regression, Profiles & Baselines, Force Match, capacity insights, advanced inspections, report subscriptions, custom metrics, multi-user RBAC and audit log |
| **Retention** | Raw 3d · SQL stats 7d · 1-min rollup 30d · 1-h rollup 180d · analysis/audit/alerts 30d | Raw 7d · SQL stats 14d · 1-min rollup 90d · 1-h rollup 365d · analysis/audit/alerts 365d |

One Pro license covers one running machine and unlimited monitored connections on that machine. See [License & Purchase](https://dbmonitor.online/docs/license) for the full feature matrix, purchase steps, activation, and FAQ.

## Release History

### v4.0.0 — December 2026

- **Free and Pro editions** with signed offline License activation and online activation by license key + email
- **Live Activity workbench**: real-time session, blocking, temp/undo, and long-operation analysis with filters, row details, auto-refresh, and session kill
- **Risk Center**: unified findings, incidents, alerts, changes, and risk radar with severity triage, lifecycle actions, evidence, and AI remediation plans
- **Daily Inspection**: on-demand inspections with scores, coverage analysis, scheduled inspections, and PDF reports
- **Health & Insights**: health topology (primary/standby, Data Guard), capacity planning, and SQL repository insights
- **SQL Workspace**: SQL text, history, execution plan, objects, ASH samples, bind metadata, sessions, tuning report, plan history/regression, profiles and baselines
- **AWR/ADDM diagnostics**: report import, root-cause and evidence graphs, ASH attribution, ADDM analysis, trends/export, Performance Diagnostics, declarative rule engine, and ML anomaly scoring
- **AI assistant**: conversation UI with a Free basic chat (multi-turn, streaming, suggested questions, model selector), plus Pro advanced AI — AI Investigation, AI remediation plans, AI Knowledge Base, assistant SQL execution/privileged SQL approvals, chat report export, AI tuning, AWR/InnoDB AI analysis; local/private model preference and L0 sanitization for public providers
- **Platform**: JDK 25, Spring Boot 4.2.1, Spring Cloud 2026.0.1, Jackson 3 migration, GraalVM native image reduced from ~304 MB to ~259 MB, Electron 45.8.2 desktop app; download artifacts include SHA-256 checksums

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
