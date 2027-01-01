# Change Log

This document logs significant changes, new features, and bug fixes for DMSQL.

If you encounter any issues, bugs, or have feature requests, feel free to open an issue at [GitHub Issues](https://github.com/dmsql123/dmsql/issues).

## [1.0.2] - 2027-01-01

### Added

- **LiteMD Markdown integration**: Works with LiteMD, a Markdown live-preview editor compatible with Obsidian and Typora syntax, so SQL code blocks in Markdown documents can bind a DMSQL connection and run in place. Results open in the DMSQL result panel.
- **MongoDB document database support** (#17):
  - **Connections**: MongoDB appears under NoSQL in the connection gallery. Standard URIs and `mongodb+srv://` are supported, with authentication database, replica set, direct connection, and TLS. SSH tunnels are supported, except with `mongodb+srv://`. Authentication includes client certificates (`MONGODB-X509`, with the key password stored encrypted) and LDAP (`PLAIN`, with a clear warning when TLS is off).
  - **Explorer**: Browse databases, collections, and read-only views. Views use an eye icon and can show their definition. Read-only connections cannot write.
  - **Query editor**: `.mongodb` and `.mongodb.js` files have syntax highlighting and a dedicated icon. CodeLens applies to the active statement block and can pick the connection and database, run it, or run it in a new tab. Completion covers collection and view names, method templates, nested field paths (quoted when needed), and `$` operators and aggregation stages.
  - **Runnable statements**: Supports `show dbs` / `show collections`, `find`, `findOne`, `countDocuments`, `estimatedDocumentCount`, `aggregate`, `distinct`, `getIndexes`, `createView`, and `explain`. `insertOne`, `insertMany`, `updateOne`, `updateMany`, `replaceOne`, `deleteOne`, and `deleteMany` require confirmation; an empty filter on a bulk update or delete also requires typing the collection name. Statements are parsed and executed without `eval`. Dates, `ObjectId`, `Decimal128`, `Long`, and similar values are read and written as Extended JSON instead of plain strings.
  - **Execution plans and aggregation preview**: `.explain()` opens a diagnostic panel that distinguishes a full collection scan, an index scan, and an `_id` lookup, and shows returned rows, documents examined, keys examined, time, and the scan ratio. The plan JSON can be copied, and the panel can open index management. Multi-stage `aggregate` pipelines can be previewed step by step, with the row count and added or removed fields for each stage.
  - **Results and document editing**: Results can switch between a table and a JSON document view. The table can update individual fields and filter loaded documents with `FILTER`. The editor offers both Extended JSON and a field form: JSON has syntax coloring, line numbers, and folding; the form can set string, number, boolean, date, `ObjectId`, and other types. The context menu can edit a document, add or change a field, or clone it as a new document.
  - **Indexes, statistics, and collection maintenance**: The index panel can create, inspect, and drop indexes, including unique, sparse, and TTL indexes, ascending or descending keys, and a custom name. The `_id` index is protected. Collection statistics show document count, data size, and index size. Schema sampling shows field coverage, type distribution, mixed-type warnings, and sample values. Collections can be renamed, emptied while keeping indexes, or dropped. New collections can be regular, capped, or time series.
  - **Import, export, and MCP**: Collections can be streamed to NDJSON or CSV. Import accepts NDJSON, JSONL, JSON, and CSV, and can continue after errors, stop on the first error, or upsert by `_id`. MCP provides the read-only tool `dmsql_mongo_read` for listing collections, sampling schema, finding documents, and running aggregations. It cannot write.

### Improvements

- **SQL editor navigation and cross-connection statement binding**: Tables, views, stored procedures, and functions support `Ctrl/Cmd + click` navigation and `F12` peek definition. `-- @dmsql-target` or the context menu item Bind Target Connection can assign a connection and database / schema to one or more statements. CodeLens shows the bound target and can run in a new tab; the connection name in the result panel follows the active tab.
- **Unused CTE column hints and import preview**: Unused output columns in simple CTEs are dimmed, and this can be turned off in settings. The import workbench can preview the first 5 write statements so column mapping, null handling, and conflict policy can be checked first.
- **Oracle package editor and explorer**: Procedures and functions inside a package can be run directly, including output parameters, return values, and cursor result sets. Parameter lists mark default values, and compile errors can jump to the corresponding line and column. The Packages group shows an object count, and package members can expand to show parameters and return values.

## [1.0.1] - 2026-12-30

### Added

- **Persistent SQL file bindings**: Local SQL files opened with New Query, switched through CodeLens, or actually executed now remember their connection and database. DMSQL does not reconnect automatically after a restart, and merely opening a file does not save a binding. Renames are migrated, and bindings are cleared when a connection is deleted.
- **Offline query builder drafts**: Without a live database connection, SQL can be turned into an unbound `.dmsqb` draft. Opening the draft shows a prompt to bind a connection and load column metadata.
- **View draft from a query**: The SQL editor context menu can generate a `CREATE VIEW` draft from the current query.
- **Result grid column statistics**: The column header menu can show null counts, distinct counts, numeric range, and frequent values for the rows already loaded. No extra query is sent.
- **HTML export for table structure**: Batch table-structure export can write a single offline HTML data dictionary.
- **Oracle expired password reset**: If an Oracle account password has expired, the connection flow can prompt for a new password and reconnect.

### Improvements

- **Data Flow files now use `.dmsflow`**: Data Flow files use the `.dmsflow` suffix. The preview setting is now `dmsql.flow.previewPolicy`, and parameter types, date macros, run modes, and command-step environment variables were updated with it. Existing `.flow.json` files need to be renamed to `.dmsflow` before they can be opened again.
- **Data compare refreshes after sync**: After a successful table-level sync, the compare runs again and the difference view is refreshed.
- **Completion badges for keys and nullability**: Column completion now marks `PK` and `NOT NULL`.
- **Connection tree filter matches pinyin initials**: Typing the pinyin initials of a Chinese connection name can find that connection.
- **Result pane coloring by connection environment**: Production and other environment tags are reflected on the result grid header and row numbers.
- **SQL Server procedure and function templates**: Template comments note that `CREATE OR ALTER` is available on SQL Server 2016 and later. On 2014 and earlier, use `CREATE` / `ALTER` to keep existing permissions.

### Bug Fixes

- **MySQL native backup and restore default to `utf8mb4`**: `mysqldump` and `mysql` now receive `--default-character-set=utf8mb4` unless a character set is already specified in the extra arguments. This avoids garbled or lost 4-byte characters, such as emoji, when using older clients such as MySQL 5.7.
- **PostgreSQL generated columns**: Table structure now recognizes generated columns. Mock data generation skips them so inserts do not fail.

## [1.0.0] - 2026-12-29

### Added

- **Visual Query Builder (`.dmsqb`) with AI Bidirectional Generation**: Compose joins, subqueries/CTEs, set operations, and predicate groups visually, and generate or validate `.dmsqb` files from natural language or existing SQL via MCP.
- **Database ER Diagrams (ERD)**: Generate interactive entity-relationship diagrams from schemas or tables to inspect foreign keys and logical relationships, search tables and columns, and export images.
- **Visual Data Flow (`.flow.json`) & Headless CLI Runner**: Build cross-database streaming pipelines, local multi-source transforms, quality gates, and nested subflows, and execute batch jobs with `dmsql flow run`.
- **Schema Compare & Data Compare**: Compare tables, indexes, and constraints across dialects with sync SQL generation, and diff table data rows with generated writeback scripts.
- **Cross-Table Global Data Search**: Search values and keywords across tables in a database or connection in parallel and jump straight to matching records.
- **Native Backup & Restore**: Integrate native CLI tools (`mysqldump`/`mysql`, `pg_dump`/`pg_restore`/`psql`, `dexp`/`dimp`) for local and remote backup/restore jobs with live execution logs.
- **AI / MCP Security Guard & Data Masking Center**: Configure role-based MCP read/write boundaries, automated masking rules for sensitive columns, and masked result previews.
- **Result Grid Enhancements**: Officially released Hide Empty Columns, Split View comparison, and Live Tail streaming.
- **Leading-Comma SQL Formatting Style & Keyword Casing Setting**: Added the `leadingComma` option to `dmsql.format.indentStyle` with vertically aligned leading commas in `SELECT` / `GROUP BY` / `ORDER BY`, aligned `AS` aliases (skipping overly long prefixes), aligned inline `--` comments, indented `JOIN ... ON` / `WHERE ... AND` clauses, CJK display-width handling, and nested subquery support. Added `dmsql.format.keywordCase` (`upper` / `lower` / `preserve`, defaulting to `upper`).

### Improvements

- **Explorer Object Count Preloading & Refresh Continuity**: Expanding a database or object group now renders nodes immediately while asynchronously preloading lightweight object counts in the background. Refreshing a table or group keeps loaded sibling counts in sync instead of clearing them.
- **Result Grid Pivot Empty State & Drag UX**: Updated the bilingual empty-state guide for pivot mode and cleared leftover selection handles when switching modes. Replaced column-drag indicator glyphs with crisp inline SVGs and restyled the selection fill handle as a theme-adaptive `┘` corner bracket.
- **UI Copy & Setting Descriptions Polish**: Standardized bilingual wording across settings, execution plan charts, import/export, MCP security notes, connections, and backup/restore dialogs for clearer, more objective guidance.

### Bug Fixes

- **Result Grid Context Menu & Copy As Submenu Viewport Adaptation**: Both the cell context menu and the Copy As submenu now adapt to the visible viewport based on their measured size (flipping upward or leftward when tight, and capping height with scrolling on compact panels). Also fixed the untranslated `Copy As` label in Simplified Chinese (`复制为`).
- **Multi-Dialect Table Row Counts & Refresh Guards**: Added row count and estimate fallbacks for the PostgreSQL family, Doris, Oracle, Dameng, SQLite, and DuckDB, guarded batch exact counting on tables larger than 100 MB, and preserved unknown row counts for ClickHouse.
- **Explorer Group Actions & Filter Isolation**: Added missing context and inline refresh bindings for 13 object group types and fixed cross-catalog filter/cache isolation issues.
- **Whitespace Handling for Non-Text Columns on Import**: In Auto (non-text to NULL) mode, whitespace-only values targeting numeric or date columns are written as `NULL` to avoid conversion errors.
- **Bare Carriage Return & Redis Command Safety Guards**: Fixed single-line comment parsing so statements after bare `\r` cannot bypass read-only or dangerous SQL checks, switched Redis administrative commands to subcommand allowlists with dangerous-command prompts, and aligned the MCP write classifier with the read-only guard.
- **Stable Connection Order After Editing**: Saving, editing, or updating an existing connection now updates it in place instead of moving it to the end of the list.
- **SQL Server Unqualified Query Save Target**: Saving edits from an editor query without a schema prefix now writes back to the login's default schema instead of the resource tree's current session schema.

## [0.9.43] - 2026-12-25

### Added

- **SQL Server `GO` batch splitting**: When executing T-SQL scripts, standalone `GO` batch separators are recognized automatically. `GO` inside strings or comments is ignored. If a script has no `GO` but contains `DECLARE @` variables or `CREATE/ALTER PROCEDURE|FUNCTION|TRIGGER|VIEW`, the whole script is submitted as one batch so procedure bodies are not cut at semicolons.

### Bug Fixes

- **Oracle and Dameng column metadata completeness**: Table structure view now reads column length, precision, scale, default values, and identity flags. Older servers without `identity_column` fall back to a compatible query, so column details stay accurate.
- **MySQL and MariaDB statement splitting that follows `sql_mode`**: When executing or splitting scripts that contain `SET sql_mode`, the splitter follows `NO_BACKSLASH_ESCAPES` and `ANSI_QUOTES` / `ANSI` changes, including `@OLD_SQL_MODE` save/restore, `/*!40101 SET ... */` conditional comments, and `CONCAT` / `REPLACE` dynamic concatenation. Backslash path literals such as `'C:\temp\'` and double-quoted identifiers no longer swallow the closing quote and mis-split later statements.
- **Safety guard recognition of CTEs and execution plans**: Read-only blocking and unconstrained `WHERE` confirmation now strip leading `WITH` / `WITH RECURSIVE` CTEs and `EXPLAIN ANALYZE` / MariaDB `ANALYZE` before inspecting the main statement, so writes cannot bypass the guard. The execution-plan entry accepts a single statement only, so a second attached statement is not run with it.

## [0.9.42] - 2026-12-22

### Improvements

- **Production connection status bar**: When the active connection is marked as production, the status bar still uses a red background and the `[Production]` prefix, and no longer shows a warning triangle that could be mistaken for a connection error.
- **Result grid toolbar layout**: Removed the persistent vertical bar on the right of the result grid and history view, giving wide tables more horizontal space. Row density and zebra striping now live in the bottom-right Grid Settings menu. Pivot mode is a toolbar button next to Transpose; opening it shows the pivot panel on the right, and the grid stays full width otherwise.
- **Column configuration and quick search**: Column configuration opens as a toolbar dropdown. You can search column names, press Enter or click to locate a column, toggle visibility, and drag to reorder. Quick search is a magnifying-glass button that states the search covers loaded data only; if a keyword remains after closing, the button stays highlighted with a dot.
- **Edit actions shown on demand**: Save, Undo, and Redo appear only when there are unsaved changes or undo/redo history, and stay hidden during ordinary browsing.
- **Result export dialog**: Export is a toolbar icon that opens a centered dialog. Scope is chosen with a segmented control, and formats are shown as a two-by-four card grid.
- **CSV long integers written as text**: Result export and the data workbench CSV export add an option to write long integers, Snowflake IDs, and leading zeros as text. When quoting is enabled, integers of 16 or more digits are written in a form Excel treats as text, so they are not converted to scientific notation. The option is unavailable when quoting is turned off.
- **Oracle 11g remote-link paging**: On Oracle versions below 12c, paging and table preview no longer wrap queries that reference a remote database link in an extra paging subquery. Row limits are applied by the driver instead, reducing the chance of a poorer remote query plan. `@` inside strings, quoted identifiers, and comments is not treated as a remote link.

### Bug Fixes

- **Packaged Excel export failure**: Fixed Excel export failing in the official install package because a runtime dependency was omitted.
- **Valid XML export**: Streaming export and result export now normalize column names that start with a digit, use the reserved `xml` prefix, contain special characters, or collide after sanitizing. Illegal XML 1.0 control characters are removed and special characters are escaped, so the file can be read by a standard parser.
- **LIKE literal matching on non-MySQL dialects**: Table-preview column filters and result filters on SQLite, Oracle, SQL Server, Dameng, Trino, DuckDB, and the PostgreSQL family now add an escape clause when the value contains `%`, `_`, or `\`, so those characters match literally.

## [0.9.41] - 2026-12-21

### Improvements

- **Export format labels and ordering**: Aligned format names and ordering between the Export workbench and the result grid sidebar, and updated the SQL IN option label and generated header comment for clarity.
- **Code and bundle cleanup**: Standardized CSS class names, event identifiers, and internal naming across the result grid and notebook frontend, removing leftover legacy naming from the packaged build.

## [0.9.40] - 2026-12-21

### Added

- **Direct SSL negotiation for PostgreSQL 17 and later**: After SSL is enabled on a PostgreSQL, Kingbase, GaussDB, or openGauss connection, you can also turn on **Direct SSL negotiation (PG 17+)**. The connection then starts the TLS handshake directly and skips the traditional SSLRequest round trip. Connection-string import also recognizes `sslnegotiation=direct` or `postgres`, and `sslmode=require`, `verify-ca`, or `verify-full`. The default remains the compatible negotiation, so PostgreSQL 16 and earlier are unchanged.
- **ClickHouse BFloat16 types**: The type catalog, table-creation type inference, and column type icons now recognize `BFloat16` and `Array(BFloat16)`.

### Bug Fixes

- **Non-finite numbers and large integers in JSON export**: Streamed export and JSON export from the result panel now write `NaN`, `Infinity`, `-Infinity`, and large integers as strings, so they are not turned into `null` and the export does not fail.
- **Backslashes in table-preview column filters**: When viewing a single table and a filter queries the whole table again, backslashes in the condition are escaped for that database. MySQL, ClickHouse, Hive, and similar engines treat backslash as an escape character; PostgreSQL and similar engines treat it as a normal character. Equals, not-equals, list membership, and pattern matching now find the original value when the input contains `\`.

## [0.9.39] - 2026-12-20

### Improvements

- **Sorting and column filters in table preview**: When viewing a single table, header sorting and column filters still run locally if the full result is already loaded. If more rows remain unloaded, or the view is not on the first page, clicking a column header or applying a column filter queries the whole table again. Those conditions stay in place across paging, continuous loading, and refresh, and they can be combined with the filter already set on the toolbar. Results from custom SQL still apply only to the rows already loaded.
- **Duplicates and unique values**: The column filter panel no longer offers All, Duplicates, or Unique. After the full result is loaded, the column header context menu and the header menu show **Duplicates** and **Unique**. A selected item is marked, and clicking it again clears the filter.

### Bug Fixes

- **Column sorting during continuous loading**: In continuous-loading mode, the result grid can sort loaded rows in ascending or descending order from the column header or the header menu, the same way paging mode already could.
- **Row count after local filtering**: After the full result is loaded, applying a column filter or quick search updates the footer to show the filtered row count and the loaded total, for example `2 / 262`.
- **Column highlighting and number formats**: Turning on **Highlight duplicates**, **Highlight NULLs**, or a number display format refreshes the grid immediately. Duplicate and NULL highlights are drawn over the cell, so zebra stripes, the current row, and theme backgrounds no longer hide them.

## [0.9.38] - 2026-12-20

### Improvements

- **Streamed batch export**: Export formats in the import and export workspace, and Excel export from the result panel, read rows in batches and write them to the file as they are read, so the full table is not held in memory. Progress and the number of rows written stay visible. A run can be cancelled, and an unfinished file is removed.
- **Spreadsheet files written in a stream can be imported**: `.xlsx` files produced by tools such as ExcelJS and openpyxl can be imported.

## [0.9.37] - 2026-12-17

### Added

- **Import and export share one workspace**: Switch between importing and exporting. Import can create a table, set the header row and first data row, map columns, edit type and length separately, and preview the create-table statement. Export can write one table or many, choose columns, add a filter, and show progress at the bottom.
- **Structure changes in the editor can be blocked**: In Settings, under DMSQL › Security & Explorer, turn on `dmsql.safety.blockInteractiveDdl`. Queries and data changes still run. `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, and `RENAME` are stopped, with a notice.
- **Several results can be saved as separate files**: Choose a folder, and each statement's result is written to its own file.

### Improvements

- **A table alias can jump to its definition**: Aliases in `UPDATE` and `MERGE` can go to definition too.
- **Result tabs can be switched with the keyboard**: `Alt` plus Left or Right cycles through result tabs. Primary-key and column-type icons in the header have a hover description.
- **Export or import can start from a database or schema**: A database or schema node can start a batch export, or import data into a new table.

### Bug Fixes

- **A read-only connection can still export data**: Export Data on the tree is no longer blocked for a read-only connection.

## [0.9.36] - 2026-12-15

### Added

- **Import can skip foreign key checks**: MySQL, MariaDB, TiDB, OceanBase, PolarDB, TDSQL, and SQLite can turn foreign key checks off for the import, then turn them back on.
- **Table DDL can switch format**: The DDL tab can show formatted or original text, and remembers the choice. Copy uses what is on screen.
- **SQL formatting has two more layouts**: DataGrip style, or each main clause on its own line.

### Improvements

- **SQL suggestions cover more of what you type**: MySQL, PostgreSQL, SQL Server, ClickHouse, and DuckDB suggest common functions, types, and clauses, and show parameters inside parentheses. Common snippets are included. Schema names, procedure calls, and local variables are suggested too.
- **Oracle and Dameng suggestions are broader**: Common functions, pseudocolumns, packages, sequences, and the next value are suggested, with a short description on hover.
- **Suggestions follow the statement you are writing**: A table alias still offers its columns if you go back to fill them in. Columns already written in an INSERT list are not offered again. MERGE and multi-table UPDATE recognize aliases.
- **Turning a PostgreSQL generated column into a normal column keeps its values**: On PostgreSQL 13 and later, the generated expression is dropped and the stored values stay.

### Bug Fixes

- **Copy as SQL can run PostgreSQL binary values**: `bytea` is written as a hex literal the database accepts.

## [0.9.35] - 2026-12-14

### Added

- **Tunnels and proxies can be reused**: SSH, SOCKS, and HTTP proxy settings can be imported from another connection or saved as a preset. Connections that use a preset pick up later changes to it.
- **Find a column by name**: Search can look through cell values or column names. In a wide result, a column can be found by its name or comment.
- **Filter values can be sorted by how often they appear**: A column filter can sort by value or by count, and each value shows how many times it appears.
- **Dates can use another display format**: Keep the database format, or show `YYYY-MM-DD`, `DD/MM/YYYY`, or `MM/DD/YYYY`. Copy and edit still use the original value.
- **Import can choose the file encoding**: Switch among UTF-8, GBK / GB18030, and Windows-1252. The preview is read again with the new encoding.

### Improvements

- **Copy connection opens the editor**: The new connection opens for editing, so the host, database, or tunnel can be changed immediately.
- **Connection strings include the tunnel and proxy**: Copied and pasted strings include SSH, SOCKS, and HTTP proxy settings. Passwords are not written into the string.
- **Composite index columns can be reordered**: A column in an index can move up or down directly.
- **Oracle RAW(16) values appear as UUIDs**: Those values are shown as standard UUIDs. A SQL*Plus `PROMPT` line is not treated as a statement to run.

### Bug Fixes

- **Running again clears the old result**: After the result panel is closed, the next run does not keep the previous result or error. A batch of statements opens on the new tabs.
- **Oracle uses the configured connection timeout**.
- **Connection strings use the product protocol**: OceanBase, TiDB, StarRocks, and similar databases no longer fall back to `mysql://` or `postgresql://`. OceanBase includes its MySQL or Oracle mode, and importing a string recognizes it. #16

## [0.9.34] - 2026-12-13

### Bug Fixes

- **Connection errors are shown correctly**: When a database cannot be reached, the object tree no longer reports that no driver instance is available.

## [0.9.33] - 2026-12-11

### Added

- **SQL regions can be folded**: `-- region` and `-- endregion` fold a block of SQL, including nested blocks.
- **Star columns can expand to field names**: Completing `SELECT *` or `alias.*` can expand the star into the actual column list.
- **Formatting can choose an alignment**: Indent normally, align columns to the left, or align them to the right.
- **An agent query can have its own time limit**: A query, a sample, or an explain plan can be given a timeout for that one call.
- **Redis keys can be found by prefix**: Search the key list with a pattern such as `session:*`. Matching values are shown in full.
- **Doris partitions are visible**: The Partitions tab lists partitions and summarizes the model, buckets, and replicas.
- **An expired MySQL password can be changed in place**: If the password has expired, a dialog sets a new one, saves it, and reconnects.

### Improvements

- **Performance trends use a line chart**: The chart shows the time and the value under the pointer, and refreshes every 10 seconds by default. PostgreSQL sessions include a blocking-session column. Clicking the process ID finds the session that is blocking it.
- **SQL Server can drop an ordinary database**: `master`, `tempdb`, `model`, and `msdb` cannot be dropped. Dropping a database can first disconnect the sessions that are using it.

### Bug Fixes

- **Idle connections are no longer counted as long-running**: MySQL and PostgreSQL monitoring no longer treats idle connections as long-running sessions.
- **Excel import keeps empty cells in place**: An empty cell no longer shifts the rest of the row to the left.

## [0.9.32] - 2026-12-09

### Bug Fixes

- **The object tree in remote windows**: Expanding a table group in WSL, SSH, or a Dev Container no longer drops the tree item. View Data, table details, and DDL open normally.
- **Redis long values stay complete**: Keyspace preview no longer cuts text at 500 characters. The cell editor shows the full value, and JSON parses correctly.

## [0.9.31] - 2026-12-09

### Added

- **Selection statistics**: Selecting cells shows count, non-empty, distinct, sum, average, minimum, maximum, and median at the bottom. Click a figure to copy it. This can be turned off in the footer settings.
- **Copy the selection as SQL**: Copy an `IN` list, `INSERT`, `UPDATE`, `DELETE`, `REPLACE INTO`, or the matching rollback statements. `UPDATE` includes only the selected columns.
- **Find repeated values and control number display**: Show only duplicates or only unique values, and highlight duplicates and nulls. Long numbers can be shown as text to avoid scientific notation, with a thousands separator or a fixed number of decimals. Columns that contain the same value on every row can be hidden along with empty columns.
- **Filter from a cell**: Right-click a value to keep matches, exclude matches, show only nulls, or hide nulls.
- **Result tabs show the connection environment**: Production, test, and development connections are marked with a red, orange, or green bar.
- **Excel export writes a real workbook**: Multiple results can go into separate sheets or be stacked on one sheet. Integers of 15 digits or more, snowflake IDs, and numbers with leading zeros are written as text so they do not become scientific notation.
- **Export headers and remembered options**: Headers can use the field name, prefer the column comment, or use both on two rows. CSV can include or omit the UTF-8 BOM. The default file name comes from the current result tab.
- **Saved column mappings for import**: Column mappings can be saved, applied, and deleted. A column can be filled with a UUID, the current time, the current date, or an increasing number. Empty strings can be imported as null or kept as empty.
- **Completion by Chinese comments and pinyin**: Tables and columns can be found by their comments or pinyin initials. Unsaved create-table and add-column statements, and nested queries, also contribute column names. In a multi-table query, a column that is not ambiguous can omit its table prefix. Ctrl+click or F12 jumps to an alias or common-table-expression definition.
- **PostgreSQL notices on their own page**: NOTICE messages from a statement appear on a separate output tab.
- **The agent can search tables and columns**: A keyword can match table names, column names, and comments together.

### Improvements

- **PostgreSQL filters no longer fail on non-text columns**: A contains filter on a number, time, UUID, or JSON column is compared as text.

## [0.9.30] - 2026-12-08

### Improvements

- **Backup and restore**: Backup and restore now run in a visual workspace. You can choose the tables and what to include, and follow the progress.

## [0.9.29] - 2026-12-06

### Added

- **Encrypted connections for ClickHouse**: HTTPS can be enabled for a new ClickHouse connection. The default secure port 8443 turns encryption on automatically. Connections forwarded through SSH or a proxy still validate the certificate against the original server name.
- **Connections can be labeled by environment**: A connection can be marked Development, Test, or Production. Production connections are clearly indicated in the object tree and status bar, and writing, changing, or deleting data requires a second confirmation.
- **Agent access can be limited per connection**: Each connection can follow the global setting, block agent access, allow queries only, or grant the same permissions as the database user.
- **Initialization SQL after connect**: SQL entered in Advanced Settings runs in order after each successful connection and after a reconnect. It can set a Hive queue, switch an Oracle schema, or adjust the MySQL session time zone. Read-only connections skip any write statements in that script.
- **A time limit for agent queries**: Queries run by the agent stop after 60 seconds by default. The limit can be changed or turned off in settings. Statements run manually in the editor are not affected.

### Improvements

- **Keywords stay unchanged inside strings and comments**: While the cursor is inside a quoted string, a line comment, a block comment, or a PostgreSQL dollar-quoted block, keyword suggestions are not offered and typed text is not converted to uppercase.
- **Batch actions continue after one item fails**: When several objects are truncated or dropped together, a failure on one item does not stop the rest. A summary lists what succeeded and what failed, and only the affected databases are refreshed. Names of multiple objects can also be copied at once.
- **ATTACH and DETACH prompts for DuckDB**: Both statements now have syntax highlighting and completion.
- **Reconnect from the object tree**: A connected node has a Reconnect command. It disconnects, connects again, and refreshes the cached table structure. A node that is not connected still shows Connect.
- **Diagrams can show likely links by matching column names**: Relationship diagrams show physical foreign keys by default. Same-name Links draws temporary dashed lines for columns with the same name or the same comment. These lines indicate a possible relationship and are not real foreign keys.

### Bug Fixes

- **The object tree recovers after a dropped connection**: If MySQL or a similar connection drops because the server timed out, the SSH tunnel closed, or a metadata query timed out, the tree no longer stays marked as connected. Expanding a table or loading columns reconnects automatically instead of reporting that the database is not connected.

## [0.9.28] - 2026-12-04

### Added

- **Explain plans for more databases**: Dameng, MariaDB, Oracle, SQL Server, Doris, StarRocks, ClickHouse, Trino, and Hive plans now show as a foldable tree.
- **Plans point out the main problems**: The panel summarizes total time, rows scanned, estimated cost, and index use, and flags full scans, disk spills, stale statistics, slow steps, and sort or temporary-table overhead. Asking the agent to explain a query returns the same summary.

### Improvements

- **Explain plan panel rebuilt**: Key figures sit at the top. The tree folds, and each step shows how it reads data and how much of the time it takes. A suggestion jumps straight to that step. You can focus on the slow path, expand the full SQL, and copy a short summary. The raw result view remains.

### Bug Fixes

- **PostgreSQL analyze**: An actual explain now executes the statement only once.
- **Oracle and SQL Server**: Fixed a syntax error when viewing an execution plan.
- **MySQL / Doris**: Counting rows no longer drops the connection.

## [0.9.27] - 2026-12-04

### Added

- **Visual Grid Theme Designer**:
  - Added a quick **Grid Theme** switcher inside the bottom-right result grid settings menu, supporting Follow Editor Theme, DMSQL Classic, and 8 curated light/dark presets;
  - Click **Customize Theme Colors…** to open a non-blocking side color drawer with live preview over your data, layered controls for core colors and fine-grained styles, opacity adjustments, contrast warnings, one-click JSON copy/import, and lossless revert on cancel or `Esc`.

## [0.9.26] - 2026-12-03

### Improvements

- **Safer Table Saves & Clearer Read-Only Tips**:
  - Saving multiple edits, inserts, or deletes from the result grid now succeeds or rolls back together—if anything goes wrong partway through, no partial changes are left behind;
  - When updating or deleting rows in a table without a primary key (or missing key columns in the result), you can pick which columns to match before saving to avoid changing unintended rows, and cleanly remove identical duplicate rows together;
  - Removed extra delete confirmation popups for smoother editing, and toolbar tooltips now explain clearly why a query result is read-only (such as joins or grouped summaries).
- **Cleaner Grid Theme Settings**: Removed outdated, unused theme options to keep custom theme settings simple while remaining compatible with older configurations.

### Bug Fixes

- **Grid Multi-Row Selection Fix**: Fixed an issue where holding `Shift` and clicking row numbers failed to select a continuous range of rows.

## [0.9.25] - 2026-12-03

### Added

- **Hybrid Local + AI Mock Data Generation**: Replaced the rigid Local-vs-AI toggle with a unified tabbed workflow (`Custom Column Rules` / `AI Generation` / `Cross-Table References`). Only columns explicitly placed under **AI Generation** call the AI model, while all other columns use fast local generators—balancing speed, cost, and accuracy—with `AI` badges in preview headers.
- **Granular Column Rules & Copy Insert SQL**:
  - Added a **Copy INSERT SQL** button next to **Confirm Insert** to copy dialect-aware batched `INSERT` statements while automatically skipping auto-increment and excluded columns;
  - Added an **Included Columns** quick filter along with per-column **NULL**, **Custom Text**, and **Do Not Generate (Skip)** rules so excluded columns fall back to database defaults.

### Improvements

- **Mock Data Panel & AI Setup Polish**:
  - Removed the redundant dictionary language option by merging English and Chinese semantic matching for column names and comments automatically; grouped built-in generators by business domain with type-aware defaults, improved dark-theme contrast, hid redundant pagination on single-page previews, and clearly styled `[NULL]` and skipped cells;
  - Streamlined AI setup: removed the permanent key-entry section inside the panel; when AI columns are configured without an active setup, clicking **Generate** opens a guided setup & connection test dialog that saves settings and continues seamlessly.

### Bug Fixes

- **SQL File Import `INSERT` Parsing**: Fixed `.sql` file import failing to parse statement values—now supporting multi-dialect `INSERT / REPLACE`, multi-row `VALUES`, escaped strings, `NULL` values, column alignment when column lists are omitted, target-table filtering in multi-table dumps, and clear feedback when no valid `INSERT` statements exist.
- **Read-Only Guard for Aggregate & Derived Queries**: Fixed single-table queries containing `GROUP BY`, aggregates, `DISTINCT`, `HAVING`, derived subqueries, or `WITH` CTEs being mistakenly treated as editable, while preserving source column comments and keeping simple single-table queries with `WHERE` subqueries editable.
- **Mock Data Panel & Multi-DB Compatibility Fixes**: Fixed the insert button getting stuck on "Inserting..." after canceling confirmation; fixed inline editing on page 2+ modifying page 1 without refreshing; fixed cross-table reference sampling errors on Oracle, SQL Server, and Dameng caused by incompatible row-limit syntax.

## [0.9.24] - 2026-12-02

### Added

- **Async Total Row Count in Result Grid**:
  - Paginated queries render the first page immediately without waiting for count queries. Added a "Calculate Total Rows" toolbar button (shown when more data exists) to compute exact total rows asynchronously and display "Loaded / Total" in the footer;
  - Added an "Auto Calculate Total Rows" toggle (`dmsql.grid.autoCountTotalRows`, off by default) in grid settings to compute totals automatically in the background, compatible with complex SQL and multiple dialects.

### Improvements

- **On-Demand Lazy Tree Loading Across Databases**: Expanding database or schema nodes in PostgreSQL family, SQL Server, MySQL, Doris/StarRocks, ClickHouse, Hive, and Trino now shows object groups immediately and loads items only when opened, avoiding long spinners on large databases.
- **Faster Large Schema Browsing**: Improved Hive/Impala batch fetch size with timeout cancellation; added adaptive fallback for slow metadata/size queries in Trino, MySQL, and PostgreSQL family; enabled lightweight table list queries for Doris/StarRocks, ClickHouse, and OceanBase (Oracle mode).
- **Popup Row Detail Panel & Grid Visual Polish**:
  - Upgraded row details to a floating action icon and compact popup panel (smooth even on 100k+ row tables), featuring Field/Comment/Value layout, prev/next row switching, filtering, Hide NULLs, PK badges, multi-format copy (Row / Column / JSON), and `Esc` to close;
  - Added instant toggles in header menu and grid settings for row detail position (Hidden / Left / Right, default Right) and pinned column edge style (Shadow / Line), plus refined secondary button hover colors.
- **Complex SQL Pagination & Large Result Protection**: Improved pagination handling around subqueries, CTEs, window functions, and trailing comments; improved Hive, Oracle 11g, and ClickHouse pagination compatibility with server-side overflow protection; enhanced grid `WHERE` filtering for `WITH` CTE queries.

### Bug Fixes

- **Large Table Grid & Idle Reconnect Fixes**: Fixed stack overflow errors on 100k+ row tables during pivot aggregation or large selections; prevented double-clicking row number or detail icon columns from entering edit mode; fixed missing auto-reconnect when viewing, refreshing, or paging on idle-disconnected connections.

## [0.9.23] - 2026-12-01

### Added

- **One-Click Result Panel Layout Toggle**: Added a layout toggle button in the result panel toolbar to switch between bottom and right-side split views on the fly while preserving active results, tabs, and saving your preference.

### Improvements

- **Faster Large Database Browsing for Dameng / Oracle / SQL Server**:
  - Streamlined default table list queries and table statistics retrieval to reduce metadata query overhead and prevent connection stalls on large schemas;
  - Switched Dameng and Oracle schema nodes to on-demand group loading: expanding a schema shows object categories immediately without blocking, loading items only when a specific group is opened.
- **Enhanced MCP Table Schema & Index Context**: Enriched index definition extraction across PostgreSQL, MySQL, SQL Server, and SQLite so AI tools querying table schemas or DDL via MCP receive full index definitions for better slow-query analysis and indexing suggestions.

## [0.9.22] - 2026-11-30

### Added

- **Confirm Unfiltered Write Statements**: Added `dmsql.safety.confirmWriteWithoutWhere` setting to show a confirmation dialog with target table name and SQL preview before running `UPDATE` / `DELETE` statements without a `WHERE` clause (avoiding false positives from comments, literals, or subqueries).
- **Column Visibility Picker & Side-by-Side Result Layout**: Added a Column Visibility panel in the result grid toolbar with search, toggle, and reset; multi-result views now support switching between Tabs and Side-by-Side layouts with row count and duration summaries.
- **SQL Comment Parameter Default Pre-fill**: Supports declaring parameter defaults in SQL comments (e.g., `-- @param key = value`, `-- @set city = 'Beijing'`) to pre-fill `${var}` prompts without modifying the script.
- **ClickHouse 26.11 `INSERT ... RETURNING` Support**: Full support for returning and rendering result sets from `INSERT ... RETURNING`, plus updated highlighting and auto-completion for new functions.

### Improvements

- **Focused Row Highlighting in Result Grid**: Softly highlights the active row across pinned columns when navigating cells.
- **Large SQL Script Editing Performance**: Improved statement splitting and active-statement highlighting speed to reduce lag in large SQL files.
- **Multi-Database New Version Compatibility**:
  - **openGauss 7.0+**: Supports `GENERATED AS IDENTITY` columns, bracketed identifiers, and related completions;
  - **Redis 8.12**: Updated read-only command detection and write-command interception;
  - **OceanBase / Doris / SelectDB / Kingbase / GaussDB / UXDB / Azure SQL**: Improved pagination splitting; added Doris tokenizer and async materialized view support, SelectDB `VARIANT`/vector hints, proper text formatting for Kingbase composite types (such as `INTERVAL`), and incremental syntax hints for GaussDB/UXDB/Azure SQL.

## [0.9.21] - 2026-11-28

### Improvements

- **Extension Startup Speed & Memory Optimization**: Substantially improved loading speed (startup time reduced to just 5%~10% of before) by switching database drivers, SSH/SOCKS tunnels, and SQL formatting modules to on-demand loading (loaded only when actually connecting or invoking features), significantly shortening activation time and lowering idle memory usage.

## [0.9.20] - 2026-11-26

### Bug Fixes

- **PostgreSQL Dollar-Quoted Block Splitting Fix**: Fixed an issue where PostgreSQL function definitions, anonymous blocks, and `$$...$$` strings were incorrectly split by internal semicolons or blank lines during SQL execution or splitting. (#12)

## [0.9.19] - 2026-11-26

### Added

- **Direct Local File Querying (DuckDB)**: Added direct support in the New Connection gallery's File category to open Parquet, CSV, JSON, Excel, Arrow, and Avro files.

## [0.9.18] - 2026-11-24

### Improvements

- **Expanded Mock Data Custom Matching Formulas**: Added Current Date, Current DateTime, Current Time, Unix Timestamp, Millisecond Timestamp, and Row Number.

## [0.9.17] - 2026-11-24

### Added

- **Standalone MCP & CLI Support**: Added standalone `dmsql` CLI and MCP server support. External AI clients such as Claude Code, Claude Desktop, and Codex can reuse saved multi-dialect connections and encrypted credentials to connect directly to databases even when the IDE is closed (without exposing passwords), and automatically forward to the active IDE connection pool when open. See the [Standalone MCP & CLI Guide](https://dmsql.top/docs/standalone-mcp-cli).
- **One-Click CLI Installation**: Added the "Install CLI" (`DMSQL: Install CLI`) command in the Command Palette to install `dmsql` to the local user directory and `PATH`, with `--app` support for switching between different editor connection profiles (required before first-time use of standalone MCP & CLI).

