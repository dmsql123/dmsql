# DMSQL **- Database Manager SQL Tool**

[中文介绍 (Chinese README)](https://github.com/dmsql123/dmsql/blob/main/README.zh-CN.md)

DMSQL is a database client extension for VS Code and compatible editors (Cursor, Windsurf, Trae, Antigravity, and more). Manage connections, edit SQL, analyze results, build visual queries and data flows, compare schemas and data, back up databases, and connect MCP agents without leaving your editor.

- **Website**: [https://dmsql.top](https://dmsql.top)
- **Documentation**: [https://dmsql.top/docs](https://dmsql.top/docs?lang=en)
- **Feedback / Feature Requests**: Open an [Issue](https://github.com/dmsql123/dmsql/issues) on GitHub or email [service@dmsql.top](mailto:service@dmsql.top)

---

![DMSQL](https://cdn.jsdelivr.net/gh/dmsql123/dmsql@main/docs/overview.png)

## Supported Databases

| Category | Databases |
| :--- | :--- |
| **Relational** | MySQL, MariaDB, TiDB, OceanBase, PolarDB MySQL, TDSQL MySQL, GoldenDB, Oracle, PostgreSQL, CockroachDB, YugabyteDB, Greenplum, PolarDB PostgreSQL, SQL Server, Azure SQL, SQLite |
| **Xinchuang (China Enterprise)** | Dameng, KingbaseES, GaussDB, openGauss, HighGo, Vastbase, UXDB |
| **Analytical / OLAP** | ClickHouse, Apache Doris, StarRocks, SelectDB, DuckDB |
| **Big Data Query** | Apache Hive, Apache Impala, Trino |
| **KV Stores** | Redis, Valkey, KeyDB |
| **Document** | MongoDB |
| **Local Data Files** | Parquet, CSV, JSON, Excel, Arrow, Avro |

---

## Key Highlights

- **English and Chinese**: The UI follows your editor language by default, or can be fixed to English or Chinese via `dmsql.locale`.
- **Local credential storage**: Passwords are stored in VS Code SecretStorage and encrypted by the operating system rather than written to settings files.
- **Data security & masking**: Read-only connections block writes; `DROP`, `TRUNCATE`, `DELETE` / `UPDATE` without `WHERE`, and optional interactive DDL checks require confirmation or can be blocked; production environment tags add clear visual indicators and extra write confirmation. Includes [**Data Masking Center**](https://dmsql.top/docs/data-masking) (column rules, automatic sensitive-column scanning, and 16 built-in PII detectors) and [**AI & MCP Guardrails**](https://dmsql.top/docs/mcp-guardrails) applied across AI/MCP, Data Flow, exports, and result grids.
- **Database backup & restore**: Unified backup and restore workbench with built-in SQL mode and [**Native Backup & Restore**](https://dmsql.top/docs/native-backup) integration for MySQL, PostgreSQL, Dameng, and compatible native CLI tools.
- **Session monitor & SQL history**: View active sessions (including PostgreSQL `blocked_by` blockers), terminate selected sessions, and search or reopen previously executed SQL statements.
- **Import & export**: Export results in 8 formats (CSV, Excel, JSON, JSON Pretty, SQL `INSERT`, Markdown, HTML, XML) with paginated streaming for large sets. Import from local files or copy tables across connections with automatic column mapping and conflict handling (error, skip, or overwrite).
- **Mock data generator**: Generate local test data from column semantics using Faker (43 built-in semantic types), or configure an AI provider via `dmsql.ai.providerMode` for domain-specific sample data.

---

## Visual Query Builder, Data Flow & ERD

### Visual Query Builder

Drag tables onto a canvas, configure joins, select columns, build filters, subqueries, CTEs, and `UNION` branches while SQL is generated live. Supports cross-layer canvas search, AI natural-language conversion, direct execution, and saving as a view. See [**Visual Query Builder**](https://dmsql.top/docs/visual-query-builder).

![Visual Query Builder](https://cdn.jsdelivr.net/gh/dmsql123/dmsql@main/docs/query-builder.png)

### Visual Data Flow

Orchestrate multi-step SQL workflows (`.dmsflow`) with static table lineage (including comma joins), full table name folding with tooltips, and canvas search. Also supports cross-database transfers, DuckDB transforms, quality gates, local commands, sub-flows, and headless `dmsql flow run` CLI execution. See [**Visual Data Flow**](https://dmsql.top/docs/data-flow) and [**Data Flow Advanced**](https://dmsql.top/docs/data-flow-pro).

![Visual Data Flow](https://cdn.jsdelivr.net/gh/dmsql123/dmsql@main/docs/data-flow.png?v=2)

### Entity Relationship Diagram (ERD)

Visualize tables, primary keys, foreign keys, and relationships in a read-only diagram. Infer missing relations from column names with configurable matching rules, scope graphs dynamically, search tables/columns/comments with row highlighting, and send selected tables to the Query Builder. See [**Schema ERD**](https://dmsql.top/docs/schema-erd).

![Schema ERD](https://cdn.jsdelivr.net/gh/dmsql123/dmsql@main/docs/erd.png)

### Run SQL Directly in Markdown (LiteMD Integration)

Pair DMSQL with [**LiteMD**](https://marketplace.visualstudio.com/items?itemName=dmsql.litemd) — our **forever-free** Markdown live-preview editor compatible with Obsidian & Typora syntax (local-only, no account, no telemetry). Bind DMSQL connections and click `▶ Run` directly inside `.md` study notes, runbooks, or test checklists, with results rendered straight in DMSQL's result panel. See [**Run SQL in Markdown**](https://dmsql.top/docs/run-sql-in-markdown).

![Run SQL in Markdown with LiteMD and DMSQL](https://cdn.jsdelivr.net/gh/dmsql123/litemd@main/docs/dmsql-integration.png)

---

## Compare, Sync & Global Search

- [**Schema Compare & Sync**](https://dmsql.top/docs/schema-compare): Compare tables, columns, indexes, foreign keys, and views across two databases. Includes cross-dialect synonym normalization backed by a standard type dictionary, multi-dimensional object filtering, resizable diff panes, single-side DDL copy, and dependency-ordered migration scripts.
- [**Data Compare & Sync**](https://dmsql.top/docs/data-compare): Compare tables or query results using in-memory hash or streaming merge engines to identify added, missing, and changed rows, generate sync DML, or join/union cross-database result sets locally.
- [**Cross-Table Data Search**](https://dmsql.top/docs/data-search): Locate an order number, phone number, or ID across multiple tables simultaneously with streaming matches, configurable timeouts, and large-table skipping.

![Schema Compare & Sync](https://cdn.jsdelivr.net/gh/dmsql123/dmsql@main/docs/schema-compare.png)

---

## MCP & Standalone CLI

Agents in the current window can reuse your saved connections without maintaining a separate `mcp.json` or pasting passwords into chat.

- **Schema-first lookup**: Agents inspect databases, tables, columns, indexes, and execution plans (`dmsql_search_schema`, `dmsql_explain_query`) before generating SQL.
- **Read-only by default**: Queries, sampling, and explain plans are enabled by default. Writes require explicit opt-in and confirmation per operation, while read-only connections disallow writes.
- **Credential isolation**: Responses omit passwords, keys, and connection strings. Row counts, timeouts, and field lengths are bounded.
- **Standalone mode**: **Claude Code**, **Codex**, **Antigravity**, and **Claude Desktop** share the same saved connections via the `dmsql` CLI and standalone MCP server. Requests route through the editor when open, or connect directly when closed.

See [**MCP Support**](https://dmsql.top/docs/mcp), [**AI & MCP Guardrails**](https://dmsql.top/docs/mcp-guardrails), and [**Standalone MCP & CLI**](https://dmsql.top/docs/standalone-mcp-cli).

---

## Daily Development & Analysis

- **SQL Editor & Execution**: Multi-dialect statement splitting, anonymous `BEGIN ... END` blocks on Oracle / Dameng / SQL Server / OceanBase Oracle mode, IntelliSense (with Chinese comments/pinyin matching and `SELECT *` expansion), 5 formatting styles, custom column comments, and Explain & Analyze. See [**Execution & Interaction**](https://dmsql.top/docs/sql-execution) and [**Explain & Analyze**](https://dmsql.top/docs/explain-analyze?lang=en).
- **Result Panel & Grid Tools**: Paging/continuous append, [**Result Split View**](https://dmsql.top/docs/result-split-view), [**Live Tail**](https://dmsql.top/docs/live-tail), [**Hide Empty Columns**](https://dmsql.top/docs/hide-empty-columns), popup row detail panel, transactional inline editing with match-column dialog for tables without primary keys, range column selection with live footer stats, SQL `WHERE` filter pool, transpose/pivot, and customizable grid themes. See [**Grid Interaction & Layout**](https://dmsql.top/docs/grid-interaction-layout).
- **Database Explorer & Table Designer**: 4-level object tree with folders, filtering, lazy loading, async row counts, and Redis key prefix search; visual table designer for columns, primary keys, auto-increment, indexes (with composite column reordering), and foreign keys with DDL preview before applying. See [**Database Explorer**](https://dmsql.top/docs/database-explorer) and [**Visual Table Designer**](https://dmsql.top/docs/visual-table-designer).

---

## Quick Start

1. Click the **DMSQL** icon in the Activity Bar to open the Database Explorer.
2. Click **+ New Connection** (or run `DMSQL: New Connection` from the Command Palette), choose a database, and fill in the connection details.
3. Expand the connection to connect, then browse **Connection → Database/Schema → Tables / Views / Procedures / Functions / Events**.
4. Select SQL statements in a `.sql` file and press `Ctrl+Enter` / `Cmd+Enter` (or click ▶ in the top-right) to run them. View, edit, or export results in the Result View.

---

Full configuration reference: [**Configuration Guide**](https://dmsql.top/docs/configuration-guide) · Feedback & bugs: [**GitHub Issues**](https://github.com/dmsql123/dmsql/issues) or [**service@dmsql.top**](mailto:service@dmsql.top)
