# DMSQL **- Database Manager SQL Tool**

[中文介绍 (Chinese README)](https://github.com/dmsql123/dmsql/blob/main/README.zh-CN.md)

An all-in-one VS Code database client extension for developers, supporting **34 databases including MySQL, MariaDB, TiDB, OceanBase, PolarDB MySQL, TDSQL MySQL, GoldenDB, Oracle, PostgreSQL, CockroachDB, YugabyteDB, Greenplum, PolarDB PostgreSQL, HighGo, Vastbase, UXDB, KingbaseES, GaussDB, openGauss, SQL Server, Azure SQL, SQLite, DuckDB, ClickHouse, Doris, StarRocks, SelectDB, Dameng, Hive, Impala, Redis, Valkey, KeyDB, and Trino**. Connection management, SQL development, visual table design, result set analysis, data import/export, mock data generation, and performance monitoring—all in one place.

- **Website**: [https://dmsql.top](https://dmsql.top)
- **Feedback / Feature Requests**: Open an [Issue](https://github.com/dmsql123/dmsql/issues) on GitHub or email [service@dmsql.top](mailto:service@dmsql.top)

---

![DMSQL](https://cdn.jsdelivr.net/gh/dmsql123/dmsql@main/docs/1.png)

## Key Highlights

- **Bilingual UI (English / Chinese)**: All views and settings adapt automatically to your editor display language by default, and can be switched manually via `Dmsql: Locale`.
- **Privacy & Security**: Passwords are stored locally and encrypted with VS Code `SecretStorage` using OS/hardware-backed security.
- **Built-in MCP & Standalone MCP / CLI**: Out-of-the-box support for AI agents inside Cursor and VS Code to inspect schemas and execute SQL (see [MCP Integration](https://dmsql.top/docs/mcp)). Also includes the `dmsql` CLI and dual-mode stdio MCP (see [Standalone MCP & CLI](https://dmsql.top/docs/standalone-mcp-cli)) for external clients such as **Claude Code**, **Codex**, **Antigravity**, and **Claude Desktop**—automatically forwarding through the editor when open, and **connecting directly to databases even after the editor is closed**. Credentials are isolated across processes in a local `AES-256-GCM` Vault, read-only by default with MCP `elicitation` write confirmation, and never exposed in MCP responses or config files.
- **Visual Table Designer**: Create and alter table schemas visually with graphical configuration for columns, data types, primary keys, auto-increment, indexes, foreign keys, and DDL diff preview.
- **Smart Mock Data Generator**: Generate realistic test data locally with semantic-aware Faker rules (42+ built-in semantic types), or connect OpenAI/DeepSeek-compatible APIs for AI-powered data generation.
- **Advanced Result Grid**: Built on AG Grid with row/column transpose, Pivot Mode, cell/row deep inspector, DBeaver-style selection, and inline editing with persistence.
- **Data Migration & Import/Export**: Export to CSV, Excel (xlsx), JSON, and SQL scripts; extract across databases/tables or batch-import local files with smart column mapping and primary-key conflict handling.
- **Live Monitoring & SQL Audit History**: Real-time active Session Monitor with one-click Kill connection; full SQL execution history with search, filtering, and one-click reuse.
- **Safety Guardrails & Keep-Alive**: Read-only connection protection blocks write SQL; red high-risk confirmation dialogs guard `DROP`, `TRUNCATE`, and `DELETE`/`UPDATE` without `WHERE`; scheduled heartbeats prevent idle disconnects.
- **Session Monitor (Monitoring View)**: Inspect all active database sessions and processes in real time—showing Client IP, User, Database, Command, execution duration, and full SQL—with one-click session termination (Kill).
- **SQL Execution History (History View)**: Records every executed SQL statement along with duration, affected rows, and status; filter by connection, time range, or keyword, then copy or re-run in the editor.

---

## Quick Start

1. Click the **DMSQL** icon in the Activity Bar to open the Database Explorer.
2. Click **+ New Connection** (or run `DMSQL: New Connection` from the Command Palette), choose a target database type, and complete the setup wizard.
3. Expand the connection node in the tree to connect automatically. Organize connections into folders and browse **Connection → Database/Schema → Tables / Views / Procedures / Functions / Events**.
4. Open or create a `.sql` file, select the statements to execute (or run the whole file if nothing is selected), and click the ▶ icon in the top-right editor toolbar or press `Ctrl+Enter` / `Cmd+Enter`.
5. Results appear in a split Result View pane; right-click any table or view node to preview data, design table structure visually, generate mock data, or import/export data.

---

## Database Explorer

- **Full Object Tree**: Connection → Database/Schema → Tables / Views / Procedures / Functions / Events → Columns (with PK/comment badges) / Indexes / Foreign Keys.
- **Folders & Filtering**: Organize connections into Folder Groups, search and incrementally filter nodes by name, and view live child object counts.
- **Rich Context Menu Actions**:
  - **Connection Node**: Connect, Disconnect, Set as Active Connection, Edit/Duplicate Connection, Copy Connection String, Move to Folder, Create Database, View History, Filter Nodes.
  - **Database Node**: New SQL File, Backup Database, Restore Database, Batch Export Table Metadata, Drop Database.
  - **Table/View Node**: View Data (Preview), Table Info, View DDL, **Create/Edit Table Schema**, **Generate Mock Data**, Import/Export Data, **Generate SQL Scripts** (`SELECT` / `INSERT` / `UPDATE` / `DELETE` / `DDL`), Truncate/Drop Table.
  - **Procedure/Function/Event Node**: View Definition SQL, Generate Run SQL, Enable/Disable Scheduled Event, Drop.

---

## Visual Table Designer

- **Visual Create & Alter Table**: Edit column names, data types, length/precision, nullable flags, default values, and column comments in a grid.
- **Primary Keys & Auto-Increment**: Toggle single or composite primary keys and auto-increment properties with one click.
- **Index Management (Indexes)**: Add, edit, or delete single-column and composite indexes supporting Primary, Unique, Normal, and FullText index types.
- **Foreign Key Constraints (Foreign Keys)**: Visually configure parent-child foreign key relationships along with `ON DELETE` / `ON UPDATE` cascade rules (`CASCADE`, `SET NULL`, `RESTRICT`, `NO ACTION`).
- **DDL Preview & Execution**: Automatically diffs your changes to generate accurate `CREATE TABLE` or `ALTER TABLE` statements for confirmation before execution.

---

## SQL Editor & Smart Assistance

- **Execution & Splitting**: Press `Ctrl+Enter` / `Cmd+Enter` to run the current statement or selection, intelligently splitting multiple SQL statements with support for running in a dedicated new sub-tab.
- **CodeLens Action Bar**: Displays interactive `Run` / `Connection` / `Database` actions directly above each SQL statement.
- **Schema Auto-Completion**: Local intelligent autocomplete for table names, view names, and columns powered by the active connection's metadata.
- **Auto Keyword Uppercasing**: Typing `select` automatically turns into `SELECT`, with dialect-standard uppercase completion suggestions.
- **SQL Formatting**: Press `Ctrl+Alt+F` / `Cmd+Alt+F` to format SQL cleanly with dialect-aware support for MySQL, Oracle PL/SQL, PostgreSQL, and SQLite.
- **Statement Highlighting**: Subtle background highlighting dynamically tracks the SQL block around your cursor.
- **Dangerous SQL Interception**: Prompts a prominent red confirmation dialog before running `DROP`, `TRUNCATE`, or `DELETE` / `UPDATE` statements without a `WHERE` clause.
- **Read-Only Connection Protection**: Connections marked as read-only automatically block any `INSERT`, `UPDATE`, `DELETE`, or `DDL` write operations.

---

## Result View

- **High-Performance Grid**: Supports sorting, multi-column filtering, auto-fit column widths, physical server-side pagination (`pageSize`), and on-demand lazy loading.
- **Inline Editing & Persistence**: Double-click cells to edit, insert rows, or delete rows; commit precisely by primary key or by full-row comparison when no primary key exists (with safety warnings).
- **Cell / Row Deep Inspector**: Open a dedicated modal inspector with formatted viewing for long text, JSON, BLOB, and other large fields.
- **Data Transpose**: Press `Tab` to transpose rows and columns, including transposing a selected cell range.
- **Pivot Mode**: Group by columns and compute aggregations (`count` / `sum` / `avg` / `min` / `max`).
- **Column Management Sidebar**: Toggle column visibility and drag-and-drop to reorder columns dynamically.
- **Multiple Result Tabs**: Executing multiple SQL statements displays each result set in its own sub-tab.
- **Copy & Export**: Copy selected cells as TSV (explicitly marking `[NULL]`), or export directly to CSV, Excel (xlsx), JSON, or SQL scripts.
- **Custom Themes**: Customize header, row background, text, and gridline colors—or follow your current editor theme automatically.

![DMSQL](https://cdn.jsdelivr.net/gh/dmsql123/dmsql@main/docs/4.png)

---

## Data Import & Cross-Database Migration

- **Multi-Format Local File Import**: Import CSV, XLSX, JSON, and SQL files with automatic header detection.
- **Cross-Database / Cross-Table Transfer**: Select any table from an existing connection as the data source and stream it cleanly into a target table.
- **Smart Column Mapping**: Automatically fuzzy-matches source and target columns (ignoring case, underscores, and spaces), with manual mapping overrides.
- **Conflict Handling Strategies**: Choose between Abort on Error, Skip Duplicates, or Replace/Overwrite, complete with pre-import conflict checks, live progress, and summary stats.

---

## Smart Mock Data Generator

![DMSQL](https://cdn.jsdelivr.net/gh/dmsql123/dmsql@main/docs/2.png)

- **Semantic Inference & Faker Rules**: Automatically matches column names and types to 42+ built-in semantic generators (names, ID numbers, phone numbers, companies, addresses, IP addresses, amounts, dates, etc.).
- **Custom Mapping Rules**: Configure fixed column-name-to-semantic mappings in VS Code `settings.json`.
- **AI Generation Mode**: Connect any OpenAI-compatible API endpoint to generate complex, domain-accurate test datasets via LLMs.

---

**Feedback / Feature Requests**: Open an [Issue](https://github.com/dmsql123/dmsql/issues) on GitHub or email [service@dmsql.top](mailto:service@dmsql.top)
