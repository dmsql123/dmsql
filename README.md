# DMSQL **- Database Manager SQL Tool**

[中文介绍 (Chinese README)](https://github.com/dmsql123/dmsql/blob/main/README.zh-CN.md)

DMSQL is a database client extension for VS Code. It supports 34 databases: **MySQL, MariaDB, TiDB, OceanBase, PolarDB MySQL, TDSQL MySQL, GoldenDB, Oracle, PostgreSQL, CockroachDB, YugabyteDB, Greenplum, PolarDB PostgreSQL, HighGo, Vastbase, UXDB, KingbaseES, GaussDB, openGauss, SQL Server, Azure SQL, SQLite, DuckDB, ClickHouse, Doris, StarRocks, SelectDB, Dameng, Hive, Impala, Redis, Valkey, KeyDB, and Trino**. You can manage connections, write SQL, change table structures, work with results, import and export data, generate test data, and monitor sessions without leaving the editor.

- **Website**: [https://dmsql.top](https://dmsql.top)
- **Feedback / Feature Requests**: Open an [Issue](https://github.com/dmsql123/dmsql/issues) on GitHub or email [service@dmsql.top](mailto:service@dmsql.top)

---

![DMSQL](https://cdn.jsdelivr.net/gh/dmsql123/dmsql@main/docs/1.png)

## Key Highlights

- **English and Chinese**: The UI follows your editor language by default. You can also fix it to English or Chinese with the `Dmsql: Locale` setting.
- **Passwords stay on your machine**: Passwords are kept in VS Code SecretStorage and encrypted by the operating system. They are never written to settings files.
- **Built-in MCP, with a standalone option**: Agents in Cursor and VS Code can read your schemas and run SQL (see [MCP Integration](https://dmsql.top/docs/mcp)). The `dmsql` CLI and standalone MCP server (see [Standalone MCP & CLI](https://dmsql.top/docs/standalone-mcp-cli)) also work with **Claude Code**, **Codex**, **Antigravity**, and **Claude Desktop**, even when the editor is closed.
- **Visual table design**: Create and change tables by editing columns, types, primary keys, auto-increment, indexes, and foreign keys in a form. The generated DDL is shown before anything runs.
- **Smart Mock Data Generator**: Generate test data locally from column semantics with Faker (42+ built-in semantic types), or connect your own AI provider for more realistic data.
- **Result grid**: Sort, filter, add SQL conditions, auto-refresh, edit inline with undo, transpose, and pivot. Large exports are fetched page by page instead of loading everything into memory.
- **Import and export**: Export to CSV, Excel, JSON, or SQL. Import from local files, or copy table data straight from another connection. Columns are matched by name, and primary-key conflicts can stop the import, skip the row, or overwrite it.
- **Session monitor and history**: See the sessions currently open on a database and end the ones you choose. Every SQL statement you run is recorded, searchable, and easy to reopen.
- **Safety checks**: Read-only connections cannot run writes. `DROP`, `TRUNCATE`, and `DELETE` or `UPDATE` without `WHERE` ask for confirmation first.

---

## Coming Soon

- **Visual Query Builder**: Drag tables onto a canvas, draw joins, tick columns, and add filters while the SQL is written for you. Run the query directly or save it as a view.
- **Side-by-side result sets**: When a run returns several results, stack them on one page instead of switching tabs. Each block can be resized on its own.
- **Entity Relationship Diagram (ERD)**: Draw the tables in the current database with their primary keys, foreign keys, and one-to-many links. For databases without foreign keys, relationships can be inferred from column names or drawn by hand. Selected tables can be sent straight to the Query Builder.
- **Search data across tables**: Have an order number, phone number, or user ID but don't know which table it's in? Search a set of tables at once and see matches as they come in. Large tables can be skipped, and you can stop at any time.
- **Schema compare and sync**: Compare tables, columns, indexes, foreign keys, and views between two databases. Pick the differences to apply and get a migration script in dependency order. Dropping tables or columns is never selected by default.
- **Data compare and sync**: Compare two tables or two query results to find added, missing, and changed rows, then generate statements to sync them. Results from different databases can also be joined or combined locally.
- **Live tail**: When watching a log or transaction table, only new rows are fetched. New rows are briefly highlighted and the grid scrolls to follow them. You can pause at any time, and only recent rows are kept, so memory stays flat during long sessions.
- **MCP guardrails**: Limit what an agent can do without limiting yourself. Restrict it to schema only, read-only, or specific tables. Sensitive values like phone numbers, ID numbers, and emails are masked before they reach the agent, while you still see the real data.
- **Hide empty columns**: Hide every column with no data in one step. Choose whether only NULL columns count as empty, or empty strings too. Columns you hid yourself stay hidden.

---

## Quick Start

1. Click the **DMSQL** icon in the Activity Bar to open the Database Explorer.
2. Click **+ New Connection** (or run `DMSQL: New Connection` from the Command Palette), choose a database type, and fill in the connection details.
3. Expand the connection in the tree to connect, then browse **Connection → Database/Schema → Tables / Views / Procedures / Functions / Events**.
4. Open or create a `.sql` file, select the statements to run, and press `Ctrl+Enter` / `Cmd+Enter`. You can also click ▶ in the top-right of the editor: it runs the selection, or the whole file if nothing is selected.
5. Results appear in the Result View. Right-click a table or view to preview data, edit its structure, generate mock data, or import and export.

---

## MCP

The agent in the current window can use the connections you have already saved. There's no separate `mcp.json` to set up, and you never paste passwords into the chat.

- **Checks the schema first**: The agent looks up tables, columns, and indexes before writing SQL, so it gets column names right more often.
- **Read-only by default**: Queries, sampling, and execution plans are allowed. Inserts, updates, and schema changes require write access to be turned on, and you're still asked before each one. Read-only connections can never be written to.
- **No passwords exposed**: Nothing returned to the agent contains passwords, keys, or connection strings. Row counts and field lengths are capped so a whole table never ends up in the chat.
- **Windows stay separate**: Each editor window only uses its own connections, so nothing leaks between projects.
- **Works with the editor closed**: Claude Code, Codex, Antigravity, and Claude Desktop can use the same connections. While the editor is open, requests go through it; once it's closed, the client connects directly. Credentials are stored encrypted on your machine.

More detail: [MCP](https://dmsql.top/docs/mcp) and [Standalone MCP & CLI](https://dmsql.top/docs/standalone-mcp-cli).

---

## Database Explorer

The sidebar shows everything as a tree, from connections down to columns. Connections can be grouped into folders and filtered by name. Group nodes show how many objects they contain, and columns are marked with primary keys and comments.

For tables and views, you can view data, structure, and DDL, edit the table, generate test data, and import or export. Databases can be backed up and restored. Procedures and functions show their definitions, and scheduled events can be enabled or disabled.

---

## Visual Table Designer

Create or change tables without writing `ALTER` by hand. Columns, types, primary keys, auto-increment, indexes, and foreign keys are all edited in one grid, and foreign keys can be set up with their on-delete and on-update behavior.

Before saving, the DDL to be run is listed, and nothing runs until you confirm.

---

## Result View

Data, query results, execution plans, and history all open in the Result View, each on its own page. When you run several statements at once, each result gets its own page.

- **Paging or continuous loading**: Browse large results page by page, or load the next page automatically when you scroll to the bottom.
- **Inline editing**: Edit cells, add or delete rows, and undo mistakes. Read-only connections can't be edited. Deletes use the primary key, or match the whole row when there isn't one.
- **SQL conditions**: Conditions are added to the query and sent to the database, rather than just hiding rows already on screen.
- **Auto refresh**: Re-run the query on a timer to watch data that is still changing.
- **Transpose**: Swap rows and columns.
- **Pivot**: Drag columns into row groups, column labels, and values. Values can be count, distinct count, sum, average, max, or min. Pivot only covers rows already loaded, so load everything first if you need totals for the full result. Pivot and transpose can't be used together.
- **Columns**: Hide, pin, and reorder columns. Headers mark primary keys and auto-increment columns.
- **Copy and export**: Copy a selection, or export the result as CSV, Excel, JSON, or `INSERT` statements.
- **Plans and history**: Explain and analyze results open on their own page as a plan tree. History lists the statements you've run; opening one brings back its original connection without running it.
- **Appearance**: Customize row height, zebra stripes, header, and grid colors, or follow the editor theme.

---

## Common Settings

| Setting | Description |
| --- | --- |
| `dmsql.locale` | UI language. Follows the editor by default, or can be fixed to English or Chinese. Command Palette and Settings titles always follow the editor language. |
| `dmsql.resultLocation` | Where the Result View opens: below the editor (default), on the right, or in a new tab. |
| `dmsql.pageSize` | Rows per page. Default 200. |
| `dmsql.pagingMode` | Paging (each page replaces the last) or continuous (the next page loads when you scroll to the bottom). |
| `dmsql.maxRows` | Maximum rows returned per query. Default 0 means no limit. |
| `dmsql.security.confirmDangerousSql` | Ask before running `DROP`, `TRUNCATE`, or `DELETE` / `UPDATE` without `WHERE`. On by default. |
| `dmsql.tree.showTableStats` | Show estimated row counts and sizes when expanding table lists. Turn off if databases with many tables are slow to expand. |
| `dmsql.editor.autoUpperCaseKeywords` | Convert SQL keywords to uppercase as you type or complete them. On by default. |
| `dmsql.autoCommit` | Commit automatically after DML/DDL. On by default. Mainly matters for databases like Oracle that don't commit on their own. |
| `dmsql.grid.themeMode` | Result grid theme: follow the editor (default), DMSQL Classic, or custom. |
| `dmsql.grid.density` | Row height: compact, standard (default), or comfortable. |
| `dmsql.mcp.allowWrite` | Allow MCP to write to the database. Off by default. When on, each write still needs confirmation, and read-only connections still can't be written to. |

---

**Feedback / Feature Requests**: Open an [Issue](https://github.com/dmsql123/dmsql/issues) on GitHub or email [service@dmsql.top](mailto:service@dmsql.top)
