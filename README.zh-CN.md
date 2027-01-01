# DMSQL **- Database Manager SQL Tool**

[English](./README.md)

DMSQL 是面向 VS Code 及兼容编辑器（Cursor、Windsurf、Trae、Antigravity 等）的数据库客户端扩展。连接管理、SQL 编辑、结果分析、可视化查询、数据流编排、结构与数据对比、备份还原以及 MCP 接入，都可以在编辑器内完成。

- **官网**：[https://dmsql.top](https://dmsql.top)
- **使用文档**：[https://dmsql.top/docs](https://dmsql.top/docs?lang=zh)
- **问题反馈 / 功能需求**：请到 GitHub 提交 [Issue](https://github.com/dmsql123/dmsql/issues) 或发送邮件至 [service@dmsql.top](mailto:service@dmsql.top)

---

![DMSQL](https://cdn.jsdelivr.net/gh/dmsql123/dmsql@main/docs/overview.png)

## 支持的数据源

| 类别 | 数据源 |
| :--- | :--- |
| **主流关系型** | MySQL、MariaDB、TiDB、OceanBase、PolarDB MySQL、TDSQL MySQL、GoldenDB、Oracle、PostgreSQL、CockroachDB、YugabyteDB、Greenplum、PolarDB PostgreSQL、SQL Server、Azure SQL、SQLite |
| **信创数据库** | 达梦 (Dameng)、人大金仓 (KingbaseES)、GaussDB、openGauss、瀚高 (HighGo)、海量 (Vastbase)、优炫 (UXDB) |
| **分析型数仓** | ClickHouse、Apache Doris、StarRocks、SelectDB、DuckDB |
| **大数据查询** | Apache Hive、Apache Impala、Trino |
| **KV 缓存** | Redis、Valkey、KeyDB |
| **文档型** | MongoDB |
| **本地数据文件** | Parquet、CSV、JSON、Excel、Arrow、Avro |

---

## 核心亮点

- **中英双语**：界面默认跟随编辑器语言，也可通过 `dmsql.locale` 固定为中文或英文。
- **凭据本地存储**：密码保存在 VS Code SecretStorage 中并由操作系统加密，不会写入配置文件。
- **数据安全与脱敏**：只读连接禁止写入；执行 `DROP`、`TRUNCATE`、无 `WHERE` 的 `DELETE` / `UPDATE` 及可选的交互式 DDL 拦截前会弹出确认或直接阻止；生产环境标签提供色条提示与写操作二次确认。支持 [**数据脱敏规则中心**](https://dmsql.top/docs/%E6%95%B0%E6%8D%AE%E8%84%B1%E6%95%8F%E8%A7%84%E5%88%99%E4%B8%AD%E5%BF%83)（列级规则、敏感列自动扫描与 16 类内置 PII 检测器）及 [**AI 与 MCP 安全护栏**](https://dmsql.top/docs/AI%E4%B8%8EMCP%E5%AE%89%E5%85%A8%E6%8A%A4%E6%A0%8F)，统一作用于 AI/MCP、数据流、导出与结果网格。
- **数据库备份与还原**：内置统一可视化备份还原工作台，提供 SQL 逻辑模式，并支持通过 [**原生备份与还原**](https://dmsql.top/docs/%E5%8E%9F%E7%94%9F%E5%A4%87%E4%BB%BD%E4%B8%8E%E8%BF%98%E5%8E%9F) 对接 MySQL、PostgreSQL、达梦及对应兼容库的原生命令行工具。
- **会话监控与 SQL 历史**：查看当前活动会话（含 PostgreSQL `blocked_by` 阻塞会话列），支持终止指定会话；历史执行记录可搜索、筛选并重新打开。
- **导入导出**：支持导出为 CSV、Excel、JSON、JSON Pretty、SQL `INSERT`、Markdown、HTML、XML 八种格式，大结果按页流式拉取；支持本地文件导入及跨库抽取，自动列映射并处理主键冲突（报错、跳过或覆盖）。
- **模拟数据生成**：基于列名语义使用 Faker 本地生成测试数据（43 种内置语义类型），也可通过 `dmsql.ai.providerMode` 接入 AI 协议生成更贴近业务的样例数据。

---

## 可视化查询构建器、数据流与 ERD

### 可视化查询构建器（Query Builder）

将表拖入画布并连线配置关联，勾选字段、添加条件、子查询、CTE 与 `UNION` 分支，实时生成 SQL。支持跨层画布搜索定位、自然语言转查询、直接运行或保存为视图。详见 [**可视化查询构建器**](https://dmsql.top/docs/%E5%8F%AF%E8%A7%86%E5%8C%96%E6%9F%A5%E8%AF%A2%E6%9E%84%E5%BB%BA%E5%99%A8)。

![Visual Query Builder](https://cdn.jsdelivr.net/gh/dmsql123/dmsql@main/docs/query-builder.png)

### 可视化数据流（Data Flow）

以 `.dmsflow` 编排多步骤 SQL 工作流，自动解析 SQL 静态表级血缘（含逗号连表）、支持完整表名折叠与按需 Tooltip、画布全局搜索与定位。同时支持跨库数据传输、DuckDB 转换、质量门禁、本地命令、子流程编排及 `dmsql flow run` 命令行无头执行。详见 [**可视化数据流**](https://dmsql.top/docs/%E5%8F%AF%E8%A7%86%E5%8C%96%E6%95%B0%E6%8D%AE%E6%B5%81) 与 [**Data Flow 高级节点**](https://dmsql.top/docs/DataFlow%E9%AB%98%E7%BA%A7%E8%8A%82%E7%82%B9)。

![Visual Data Flow](https://cdn.jsdelivr.net/gh/dmsql123/dmsql@main/docs/data-flow.png?v=2)

### 实体关系图（ERD）

以只读关系图展示表结构、主键、外键与表间关联。无物理外键的库可按列名规则推断连线，支持局部范围联动、画布搜索与列行高亮，并可将选中表直接发送至查询构建器。详见 [**实体关系图 (ERD)**](https://dmsql.top/docs/%E5%AE%9E%E4%BD%93%E5%85%B3%E7%B3%BB%E5%9B%BE)。

![Schema ERD](https://cdn.jsdelivr.net/gh/dmsql123/dmsql@main/docs/erd.png)

### 在 Markdown 文档中直接运行 SQL（LiteMD 联动）

配合我们推出的**永久免费** Markdown 实时预览编辑器 [**LiteMD**](https://marketplace.visualstudio.com/items?itemName=dmsql.litemd)（兼容 Obsidian & Typora 语法，纯本地运行、无账号、无遥测），你可以直接在 `.md` 学习笔记、排障手册或测试文档的 SQL 代码块中绑定 DMSQL 连接并点击 `▶ Run` 运行，结果直接呈现在 DMSQL 结果面板中，无需来回切换文件。详见 [**Markdown 中运行 SQL**](https://dmsql.top/docs/Markdown%E4%B8%AD%E8%BF%90%E8%A1%8CSQL)。

![Run SQL in Markdown with LiteMD and DMSQL](https://cdn.jsdelivr.net/gh/dmsql123/litemd@main/docs/dmsql-integration.png)

---

## 对比、同步与全局搜索

- [**结构对比与同步**](https://dmsql.top/docs/%E7%BB%93%E6%9E%84%E5%AF%B9%E6%AF%94%E4%B8%8E%E5%90%8C%E6%AD%A5)：对比两个库的表、列、索引、外键与视图。内置跨方言同义写法归一化与标准类型词典，支持左侧多维检索、上下可拖拽分割线与单侧 DDL 复制，并按依赖顺序生成迁移脚本。
- [**数据对比与同步**](https://dmsql.top/docs/%E6%95%B0%E6%8D%AE%E5%AF%B9%E6%AF%94%E4%B8%8E%E5%90%8C%E6%AD%A5)：支持内存哈希与流式归并双引擎，对比两张表或两个查询结果的新增、缺失与修改行，生成同步 DML；也可在本地对跨库结果集执行 Join 或 Union。
- [**跨表全局数据搜索**](https://dmsql.top/docs/%E8%B7%A8%E8%A1%A8%E5%85%A8%E5%B1%80%E6%95%B0%E6%8D%AE%E6%90%9C%E7%B4%A2)：已知订单号、手机号或 ID 而不确定所属表时，可在多张表中并行搜索并流式返回命中记录，支持跳过大表、超时控制与随时中止。

![Schema Compare & Sync](https://cdn.jsdelivr.net/gh/dmsql123/dmsql@main/docs/schema-compare.png)

---

## MCP 与独立 CLI

当前窗口内的对话工具可以直接复用已保存的连接，无需另行配置 `mcp.json`，也不用在对话中粘贴密码。

- **先查结构再写 SQL**：支持检索库表、列、索引与执行计划（`dmsql_search_schema`、`dmsql_explain_query`），减少列名错误。
- **默认只读**：默认开放查询、抽样与执行计划；写操作需单独开启并逐次确认，只读连接禁止写入。
- **凭据隔离**：返回内容不包含密码、密钥与连接串，并限制返回行数、查询超时与字段长度。
- **独立模式**：**Claude Code**、**Codex**、**Antigravity** 和 **Claude Desktop** 可通过 `dmsql` CLI 与独立 MCP 复用同一批连接。编辑器打开时经由编辑器转发，关闭后直接连接数据库。

详见 [**MCP 支持**](https://dmsql.top/docs/MCP)、[**AI 与 MCP 安全护栏**](https://dmsql.top/docs/AI%E4%B8%8EMCP%E5%AE%89%E5%85%A8%E6%8A%A4%E6%A0%8F) 与 [**独立 MCP 与 CLI**](https://dmsql.top/docs/%E7%8B%AC%E7%AB%8BMCP%E4%B8%8ECLI)。

---

## 日常开发与分析体验

- **SQL 编辑器与执行**：支持多方言切分、Oracle / 达梦 / SQL Server / OceanBase Oracle 匿名块直接执行、自动补全（含中文注释/拼音联想与 `SELECT *` 展开）、5 种格式化风格、自定义列注释与执行计划分析（Explain & Analyze）。详见 [**SQL 执行与交互**](https://dmsql.top/docs/sql%E6%89%A7%E8%A1%8C%E4%B8%8E%E4%BA%A4%E4%BA%92) 与 [**解释与分析**](https://dmsql.top/docs/explain-analyze?lang=zh)。
- **结果面板与表格工具**：支持翻页/滚动追加、[**多结果集并排对照**](https://dmsql.top/docs/%E5%A4%9A%E7%BB%93%E6%9E%9C%E9%9B%86%E5%B9%B6%E6%8E%92%E5%AF%B9%E7%85%A7)、[**实时数据追踪**](https://dmsql.top/docs/%E5%AE%9E%E6%97%B6%E6%95%B0%E6%8D%AE%E8%BF%BD%E8%B8%AA)、[**隐藏空列**](https://dmsql.top/docs/%E4%B8%80%E9%94%AE%E9%9A%90%E8%97%8F%E7%A9%BA%E5%88%97)、弹出式行明细面板、事务回写与无主键匹配列弹窗、连续选列与底栏选区统计、SQL `WHERE` 过滤池、转置与数据透视、以及可视化网格配色自定义。详见 [**网格交互与排版**](https://dmsql.top/docs/%E7%BD%91%E6%A0%BC%E4%BA%A4%E4%BA%92%E4%B8%8E%E6%8E%92%E7%89%88)。
- **数据库浏览器与表结构设计**：左侧四级对象树支持文件夹分组、名称筛选、大库懒加载、异步行数与 Redis Key 前缀搜索；图形化表设计器支持字段、主键、自增、索引（含复合索引调序）与外键编辑，执行前预览 DDL。详见 [**数据库浏览器**](https://dmsql.top/docs/%E6%95%B0%E6%8D%AE%E5%BA%93%E6%B5%8F%E8%A7%88%E5%99%A8) 与 [**可视化表设计**](https://dmsql.top/docs/%E5%8F%AF%E8%A7%86%E5%8C%96%E8%A1%A8%E8%AE%BE%E8%AE%A1)。

---

## 快速开始

1. 点击左侧活动栏的 **DMSQL** 图标，打开数据库浏览器。
2. 点击 **+ 新建连接**（或在命令面板执行 `DMSQL: 新建连接`），选择数据源并填写连接信息。
3. 展开连接即可自动连接，按 **连接 → 数据库/Schema → 表/视图/存储过程/函数/定时任务** 逐级浏览。
4. 在 `.sql` 文件中选中语句后按 `Ctrl+Enter` / `Cmd+Enter`（或点击右上角 ▶）执行；结果在结果面板中查看、编辑或导出。

---

完整配置项说明见 [**配置项导览**](https://dmsql.top/docs/%E9%85%8D%E7%BD%AE%E9%A1%B9%E5%AF%BC%E8%A7%88) · 问题反馈请提交 [**GitHub Issue**](https://github.com/dmsql123/dmsql/issues) 或发邮件至 [**service@dmsql.top**](mailto:service@dmsql.top)
