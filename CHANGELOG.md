# 更新日志 (Change Log)

本文档记录 DMSQL 的重大版本变更、新特性与缺陷修复。  
This document logs significant changes, new features, and bug fixes for DMSQL.

如果您在使用过程中遇到任何问题或建议，欢迎前往 [GitHub Issues](https://github.com/dmsql123/dmsql/issues) 提交反馈！  
If you encounter any issues, bugs, or have feature requests, feel free to open an issue at [GitHub Issues](https://github.com/dmsql123/dmsql/issues).

## [0.9.42] - 2026-12-22

### 优化

- **生产连接状态栏提示**：活跃连接标记为生产环境时，状态栏继续使用红色背景和 `[生产]` 前缀，并去掉容易被看成连接失败的警告三角图标。
- **结果网格工具栏布局**：去掉结果网格和历史记录右侧常驻竖条，宽表可使用更多横向空间。行高密度和斑马纹改到右下角「网格设置」中调整。透视模式改为顶部工具栏按钮，紧挨「转置」；打开后展开右侧透视配置，平时保持满宽。
- **列配置与快速查找**：列配置改为顶部工具栏下拉面板，可搜索列名、回车或点击定位目标列，并勾选显隐、拖拽调整顺序。快速查找改为放大镜按钮，打开后提示搜索范围为已加载数据；收起后若仍有关键字，按钮保持高亮并显示圆点。
- **编辑操作按钮按需显示**：保存、撤销、重做仅在存在未保存修改或可撤销、重做记录时出现，常规浏览时隐藏。
- **结果导出弹窗**：导出改为工具栏图标入口，打开居中弹窗。可分段选择导出范围，并以两行四列选择格式。
- **CSV 长整数按文本导出**：结果导出和数据工作台的 CSV 导出增加「长整数 / 雪花 ID / 前导零转文本」选项。启用双引号包裹时，16 位及以上整数写成 Excel 可识别的文本，避免打开后变成科学计数法。关闭引号包裹时该选项不可用。
- **Oracle 11g 远程库查询分页**：Oracle 12c 以下版本在分页和表预览中，若语句引用远程数据库链接，则不再额外套一层分页子查询，改由返回行数上限控制，降低跨库查询计划变差的风险。字符串、引号标识符和注释中的 `@` 不会被当成远程库引用。

### 修复

- **打包版 Excel 导出失败**：修复正式安装包导出 Excel 时因缺少运行依赖而失败的问题。
- **XML 导出合法性**：流式导出和结果导出统一处理数字开头、`xml` 保留前缀、特殊字符和重名列名，并去掉 XML 1.0 不允许的控制字符、转义特殊字符，使导出文件可被标准解析器读取。
- **非 MySQL 方言的 LIKE 字面量筛选**：表预览列头筛选和结果过滤在 SQLite、Oracle、SQL Server、达梦、Trino、DuckDB 以及 PostgreSQL 系列中，当筛选值包含 `%`、`_` 或 `\` 时补上转义声明，使通配符按字面匹配。

---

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

### 优化

- **导出格式文案与顺序**：统一导出工作台与结果面板侧边栏中的格式名称和排列顺序，并将 SQL IN 导出文件的头部注释与选项文案调整为更直观的描述。
- **代码与打包产物清理**：统一规范结果网格与笔记本前端样式类名及内部标识，清理部分历史命名残留，减小并净化发布包内容。

---

### Improvements

- **Export format labels and ordering**: Aligned format names and ordering between the Export workbench and the result grid sidebar, and updated the SQL IN option label and generated header comment for clarity.
- **Code and bundle cleanup**: Standardized CSS class names, event identifiers, and internal naming across the result grid and notebook frontend, removing leftover legacy naming from the packaged build.

## [0.9.40] - 2026-12-21

### 新增

- **PostgreSQL 17 及以上的 Direct SSL 协商**：PostgreSQL、人大金仓、GaussDB、openGauss 连接在开启 SSL 后，可以再打开「Direct SSL 协商（PG 17+）」。开启后会跳过传统的 SSLRequest 往返，直接开始 TLS 握手。导入连接串时，也会识别 `sslnegotiation=direct` 或 `postgres`，以及 `sslmode=require`、`verify-ca`、`verify-full`。默认仍使用兼容协商，PostgreSQL 16 及以下不受影响。
- **ClickHouse 的 BFloat16 类型**：类型目录、建表类型推断和字段类型图标现在会识别 `BFloat16` 与 `Array(BFloat16)`。

### 修复

- **JSON 导出中的非有限浮点数与大整数**：流式导出和结果面板的 JSON 导出会把 `NaN`、`Infinity`、`-Infinity` 以及大整数写成字符串，避免被写成 `null` 或导致导出失败。
- **表预览列筛选中的反斜杠**：查看单表数据且筛选会重新查询整表时，条件中的反斜杠会按数据库方言正确转义。MySQL、ClickHouse、Hive 等按反斜杠转义处理，PostgreSQL 等按普通字符处理。等于、不等于、属于列表和模糊匹配在输入 `\` 时，都能按原值查询。

---

### Added

- **Direct SSL negotiation for PostgreSQL 17 and later**: After SSL is enabled on a PostgreSQL, Kingbase, GaussDB, or openGauss connection, you can also turn on **Direct SSL negotiation (PG 17+)**. The connection then starts the TLS handshake directly and skips the traditional SSLRequest round trip. Connection-string import also recognizes `sslnegotiation=direct` or `postgres`, and `sslmode=require`, `verify-ca`, or `verify-full`. The default remains the compatible negotiation, so PostgreSQL 16 and earlier are unchanged.
- **ClickHouse BFloat16 types**: The type catalog, table-creation type inference, and column type icons now recognize `BFloat16` and `Array(BFloat16)`.

### Bug Fixes

- **Non-finite numbers and large integers in JSON export**: Streamed export and JSON export from the result panel now write `NaN`, `Infinity`, `-Infinity`, and large integers as strings, so they are not turned into `null` and the export does not fail.
- **Backslashes in table-preview column filters**: When viewing a single table and a filter queries the whole table again, backslashes in the condition are escaped for that database. MySQL, ClickHouse, Hive, and similar engines treat backslash as an escape character; PostgreSQL and similar engines treat it as a normal character. Equals, not-equals, list membership, and pattern matching now find the original value when the input contains `\`.

## [0.9.39] - 2026-12-20

### 优化

- **表数据预览的排序与列筛选**：查看单表数据时，如果结果已经全部加载，列头排序和列筛选仍在本地完成。如果后面还有未加载的数据，或当前不在第一页，点击列头排序或应用列筛选会按条件重新查询整张表，翻页、连续加载和刷新后仍保持这些条件，并可与工具栏中的筛选条件一起生效。自定义 SQL 的结果仍只处理当前已加载的数据。
- **仅看重复与仅看唯一**：列筛选面板不再提供「全部 / 仅看重复 / 仅看唯一」。结果全部加载完成后，列头右键菜单和列头菜单会出现「仅看重复」「仅看唯一」；选中后带勾选标记，再次点击即可取消。

### 修复

- **连续加载时的列排序**：连续加载模式下，结果网格可以像分页模式一样，通过列头或列头菜单对已加载的数据做升序或降序排列。
- **筛选后的底栏行数**：结果已经全部加载到本地后，再使用列筛选或快速查找，底栏会显示筛出的行数和已加载总行数，例如 `2 / 262`。
- **列高亮与数字显示格式**：切换「高亮重复值」「高亮 NULL」或数字显示格式后，网格会立即按新设置刷新。重复值和空值的高亮改为叠在单元格上，斑马纹、当前行和主题底色不再把它盖住。

---

### Improvements

- **Sorting and column filters in table preview**: When viewing a single table, header sorting and column filters still run locally if the full result is already loaded. If more rows remain unloaded, or the view is not on the first page, clicking a column header or applying a column filter queries the whole table again. Those conditions stay in place across paging, continuous loading, and refresh, and they can be combined with the filter already set on the toolbar. Results from custom SQL still apply only to the rows already loaded.
- **Duplicates and unique values**: The column filter panel no longer offers All, Duplicates, or Unique. After the full result is loaded, the column header context menu and the header menu show **Duplicates** and **Unique**. A selected item is marked, and clicking it again clears the filter.

### Bug Fixes

- **Column sorting during continuous loading**: In continuous-loading mode, the result grid can sort loaded rows in ascending or descending order from the column header or the header menu, the same way paging mode already could.
- **Row count after local filtering**: After the full result is loaded, applying a column filter or quick search updates the footer to show the filtered row count and the loaded total, for example `2 / 262`.
- **Column highlighting and number formats**: Turning on **Highlight duplicates**, **Highlight NULLs**, or a number display format refreshes the grid immediately. Duplicate and NULL highlights are drawn over the cell, so zebra stripes, the current row, and theme backgrounds no longer hide them.

## [0.9.38] - 2026-12-20

### 优化

- **分页流式导出**：导入导出工作台的各类导出格式，以及结果面板的 Excel 导出，均按批次读取结果并同步写入目标文件，避免将整表载入内存。导出过程中显示已写入行数与进度，支持中途取消，取消后自动删除未完成文件。
- **可以导入流式生成的 Excel**：用 ExcelJS、openpyxl 等工具流式写出的 `.xlsx` 也能导入。

---

### Improvements

- **Streamed batch export**: Export formats in the import and export workspace, and Excel export from the result panel, read rows in batches and write them to the file as they are read, so the full table is not held in memory. Progress and the number of rows written stay visible. A run can be cancelled, and an unfinished file is removed.
- **Spreadsheet files written in a stream can be imported**: `.xlsx` files produced by tools such as ExcelJS and openpyxl can be imported.

## [0.9.37] - 2026-12-17

### 新增

- **导入和导出放在同一个工作台**：可以在导入和导出之间切换。导入可以新建表、设置标题行和数据开始行、映射字段、分开改类型和长度，并预览建表语句。导出可以一次导出一张或多张表，选列、加条件，底部能看到执行情况。
- **拦截编辑器里的结构变更**：设置「DMSQL › 安全与资源树」勾选打开 `dmsql.safety.blockInteractiveDdl`。查询和改数据仍然可以执行。`CREATE`、`ALTER`、`DROP`、`TRUNCATE`、`RENAME` 会被拦住并提示。
- **多条结果可以按语句分成多个文件**：导出时可以选择一个目录，每条语句的结果各写一个文件。

### 优化

- **表别名可以跳到定义处**：`UPDATE` 和 `MERGE` 里的表别名也可以转到定义。
- **结果页签可以用快捷键切换**：`Alt` + 左右方向键可以循环切换多个结果。表头上的主键和字段类型图标有悬停说明。
- **库和 Schema 上可以直接导出或导入**：在数据库或 Schema 节点可以开始批量导出，也可以把数据导入新建的表。

### 修复

- **只读连接也可以导出数据**：树上的「导出数据」不再被只读连接拦住。

---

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

### 新增

- **导入时可以暂时关掉外键检查**：MySQL、MariaDB、TiDB、OceanBase、PolarDB、TDSQL 和 SQLite 导入时可以先不检查外键，导完自动恢复。
- **表结构的 DDL 可以切换格式**：DDL 页可以在格式化和原始语句之间切换，并记住选择。复制时复制当前看到的内容。
- **SQL 格式化多了两种排版**：可以按 DataGrip 风格，或让主子句各自单独换行。

### 优化

- **写 SQL 时的提示更全**：MySQL、PostgreSQL、SQL Server、ClickHouse、DuckDB 会提示常用函数、类型和写法，括号里能看到参数，也有常用代码片段。库名、存储过程和局部变量也能提示。
- **Oracle 和达梦的提示更全**：常用函数、伪列、系统包、序列和下一个值都会提示，悬停可以看到说明。
- **补全能跟上正在写的语句**：先写表别名再回头填字段时能弹出列。INSERT 括号里不会重复提示已写过的列。MERGE 和多表 UPDATE 也能认出别名。
- **PostgreSQL 生成列改成普通列时保留已有值**：PostgreSQL 13 及以上会去掉生成表达式，列里的数据还在。

### 修复

- **复制成 SQL 时，PostgreSQL 的二进制值可以执行**：`bytea` 会写成数据库能识别的十六进制写法。

---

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

### 新增

- **隧道和代理可以复用**：SSH、Socks 和 HTTP 代理可以从已有连接导入，也可以存成预设。预设更新后，使用它的连接会跟着更新。
- **结果里可以按列名查找**：查找可以在数据和列名之间切换。宽表可以按列名或注释定位到列。
- **筛选值可以按出现次数排序**：列筛选可以按值或按出现次数排列，并显示每个值出现了几次。
- **日期可以换显示格式**：可以保持数据库原来的格式，或显示为 `YYYY-MM-DD`、`DD/MM/YYYY`、`MM/DD/YYYY`。复制和编辑仍用原来的值。
- **导入可以选择文件编码**：可以在 UTF-8、GBK / GB18030 和 Windows-1252 之间切换，预览会按新编码重新读取。

### 优化

- **复制连接后直接打开编辑页**：方便接着改主机、库名或隧道。
- **连接串带上隧道和代理**：复制和粘贴连接串时会带上 SSH、Socks 和 HTTP 代理参数。密码不会写进连接串。
- **联合索引可以调整字段顺序**：索引里的字段可以直接前移或后移。
- **Oracle 的 RAW(16) 显示为 UUID**：这类字段按标准 UUID 显示。SQL*Plus 的 `PROMPT` 行不会被当成要执行的语句。

### 修复

- **重新执行会清掉旧结果**：关掉结果面板后再执行，旧结果和旧错误不会留下。多条语句跑完后会切到这一批新结果。
- **Oracle 使用设置里的连接超时**。
- **连接串使用产品自己的协议**：OceanBase、TiDB、StarRocks 等不再退化成 `mysql://` 或 `postgresql://`。OceanBase 会带上 MySQL 或 Oracle 模式，导入时也能识别。#16

---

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

### 修复

- **连接失败提示错误**：修正数据库连不上时资源树下显示「无可用驱动实例」的错误提示问题。

---

### Bug Fixes

- **Connection errors are shown correctly**: When a database cannot be reached, the object tree no longer reports that no driver instance is available.

## [0.9.33] - 2026-12-11

### 新增

- **SQL 可以折叠代码块**：用 `-- region` 和 `-- endregion` 把一段 SQL 折起来，也支持嵌套。
- **星号可以展开成字段**：补全 `SELECT *` 或 `别名.*` 时，可以展开成具体字段名。
- **格式化可以选择对齐方式**：可以按普通缩进、按列左对齐，或按列右对齐。
- **智能体查询可以单独限时**：查数据、抽样或查看执行计划时，可以给这一次单独指定超时时间。
- **Redis 可以按前缀搜键**：在键目录上按前缀搜索，例如 `session:*`。搜到的内容会完整显示。
- **Doris 可以查看分区**：表详情的分区页显示分区列表，以及模型、分桶和副本的概况。
- **MySQL 密码过期可以直接修改**：连接时如果密码已过期，会弹出窗口设置新密码，然后保存并重新连接。

### 优化

- **监控趋势改成折线图**：性能趋势显示时间和悬停读数，默认每 10 秒刷新一次。PostgreSQL 的会话列表增加「阻塞会话」，点击进程号可以找到堵住它的会话。
- **SQL Server 可以删除普通数据库**：系统库 `master`、`tempdb`、`model`、`msdb` 不能删除。删除时可以选择先断开占用的连接。

### 修复

- **空闲连接不再算作长耗时**：MySQL 和 PostgreSQL 的监控里，空闲连接不再计入长时间运行的会话。
- **导入 Excel 不再错位**：一行中间有空单元格时，后面的数据不会再往左挤。

---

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

### 修复

- **远程窗口里的资源树**：在 WSL、SSH 或 Dev Container 中展开表分组时，节点不再失效。查看数据、表详情和 DDL 可以正常打开。
- **Redis 长文本不再被截断**：键空间预览不再把长文本截成 500 个字符。编辑单元格时能看到完整内容，JSON 也可以正常解析。

---

### Bug Fixes

- **The object tree in remote windows**: Expanding a table group in WSL, SSH, or a Dev Container no longer drops the tree item. View Data, table details, and DDL open normally.
- **Redis long values stay complete**: Keyspace preview no longer cuts text at 500 characters. The cell editor shows the full value, and JSON parses correctly.

## [0.9.31] - 2026-12-09

### 新增

- **选中单元格可以看统计**：选中一块数据后，底部显示计数、非空、去重、求和、均值、最小、最大和中位数。点一下即可复制，可在底栏设置里关闭。
- **可以把选中内容复制成 SQL**：支持 `IN` 列表、`INSERT`、`UPDATE`、`DELETE`、`REPLACE INTO`，以及对应的回滚语句。`UPDATE` 只包含选中的列。
- **列上可以找重复值并控制数字显示**：可以只看重复值或只看唯一值，并高亮重复值和空值。长数字可以按文本显示，避免科学计数法，也可以加千分位或指定小数位。隐藏空列时，还可以隐藏每一行都相同的列。
- **单元格可以一键筛选**：右键当前值，按等于、不等于、只看空值或排除空值筛选。
- **结果页会标出连接环境**：生产、测试、开发分别用红、橙、绿条标在结果页签上。
- **Excel 导出改为真正的工作簿**：多个结果可以分成多个工作表，或写在同一张表里。15 位以上的整数、雪花 ID 和带前导零的数字按文本写出，避免变成科学计数法。
- **导出可以选表头并记住上次选项**：表头可以只用字段名、优先用注释，或字段名和注释各占一行。CSV 可以选择是否写入 BOM。文件名默认用当前结果页的名称。
- **导入可以保存列映射**：列对应关系可以保存、套用和删除。某一列可以自动填入 UUID、当前时间、当前日期或自增序号。空字符串可以按空值写入，或保持原样。
- **补全可以按中文注释和拼音查找**：输入注释或拼音首字母也能补全表和列。尚未执行的建表、加列语句，以及嵌套查询，也能推出列名。多表查询里没有重名的列可以省略表名前缀。按住 Ctrl 点击别名，或按 F12，可以跳到别名或公共表表达式的定义处。
- **PostgreSQL 的提示信息单独显示**：执行时产生的 NOTICE 会显示在单独的输出页里。
- **智能体可以搜索表和列**：可以用关键字同时搜索表名、列名和注释。

### 优化

- **PostgreSQL 的筛选不再因类型报错**：对数字、时间、UUID、JSON 等非文本列使用包含条件时，会先转成文本再比较。

---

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

### 优化

- **备份与还原**：备份和还原改为在界面中操作，可以选择表和内容，并查看进度。

---

### Improvements

- **Backup and restore**: Backup and restore now run in a visual workspace. You can choose the tables and what to include, and follow the progress.

## [0.9.29] - 2026-12-06

### 新增

- **ClickHouse 支持加密连接**：新建连接时可启用 HTTPS。使用默认加密端口 8443 时会自动开启加密；经 SSH 或代理转发时，仍按原始服务器域名完成证书校验。
- **连接可标记使用环境**：连接可标记为开发、测试或生产。标记为生产后，资源树和状态栏会显示明显提示；执行写入、修改或删除前需要再次确认。
- **可单独限制智能体访问**：每个连接可单独设置智能体的访问范围，包括跟随全局设置、禁止访问、仅允许查询，或与当前数据库用户的权限相同。
- **连接成功后可自动执行初始化语句**：在高级设置中填写初始化 SQL 后，每次连接成功或断线重连后会按顺序执行，可用于设置 Hive 队列、切换 Oracle Schema 或调整 MySQL 会话时区。只读连接会跳过其中的写入语句。
- **智能体查询增加超时限制**：通过智能体执行的查询默认在 60 秒后停止，可在设置中调整或关闭。在编辑器中手动执行的语句不受此限制。

### 优化

- **编辑字符串和注释时不再改动关键字**：光标位于单引号字符串，或行注释、块注释、PostgreSQL 美元引号内部时，不再弹出关键字补全，也不会把输入自动转为大写。
- **批量操作在单项失败后继续执行**：一次截断或删除多个对象时，某一项失败不会中止其余项。结束后汇总成功与失败明细，并只刷新受影响的数据库。同时支持一次复制多个对象的名称。
- **DuckDB 补齐 ATTACH 与 DETACH 的提示**：这两条语句现已支持语法高亮和代码补全。
- **已连接的数据库可从菜单重新连接**：资源树中，已连接节点的右键菜单提供「重新连接」，会先断开再建立连接，并刷新表结构缓存。尚未连接的节点仍显示「连接」。
- **关系图可按同名列显示逻辑连线**：关系图默认只显示数据库中的物理外键。勾选「同名连线」后，可按同名列或相同列注释临时画出虚线，用于表示可能的对应关系，不代表真实外键。

### 修复

- **连接中断后资源树会自动恢复**：MySQL 等连接因服务器超时、SSH 隧道中断或元数据查询超时而断开后，资源树不再继续显示为已连接。展开表或读取字段时会自动重新连接，不再提示尚未连接数据库。

---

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

### 新增

- **更多数据库可以查看执行计划**：达梦、MariaDB、Oracle、SQL Server，以及 Doris、StarRocks、ClickHouse、Trino、Hive 的执行计划，现在也会整理成可折叠的计划树。
- **执行计划会标出主要问题**：自动汇总总耗时、扫描行数、估算代价和索引使用情况，并提示全表扫描、写到磁盘、统计不准、特别慢的步骤，以及排序或临时表带来的开销。用智能体解释查询时，也会带回同样的问题摘要。

### 优化

- **执行计划面板重建**：顶部显示关键数字；计划树可以折叠，并标出每一步怎么读数据、占了多少时间；底部建议点一下就能定位到对应步骤；可以只看慢的路径，也可以展开完整 SQL、复制一份分析摘要。原来的原始结果仍然保留。

### 修复

- **PostgreSQL 分析**：查看实际执行计划时，同一条语句现在只会真正执行一次。
- **Oracle 和 SQL Server**：修复执行计划会报语法错误。
- **MySQL / Doris**：行数计算失败导致链接失效。

---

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

### 新增

- **结果表格可视化主题配色面板**：
  - 在结果面板右下角设置菜单中新增「网格主题」快捷切换，支持跟随编辑器主题、DMSQL 经典配色以及 8 套浅色/深色精选预设一键切换；
  - 点击「自定义主题配色…」可打开右侧调色抽屉，在不遮挡数据的情况下实时预览配色效果，支持常用颜色快速调整、细节样式折叠调节、透明度滑动、`JSON` 配置一键复制与导入，取消或按 `Esc` 可直接恢复原样。

---

### Added

- **Visual Grid Theme Designer**:
  - Added a quick **Grid Theme** switcher inside the bottom-right result grid settings menu, supporting Follow Editor Theme, DMSQL Classic, and 8 curated light/dark presets;
  - Click **Customize Theme Colors…** to open a non-blocking side color drawer with live preview over your data, layered controls for core colors and fine-grained styles, opacity adjustments, contrast warnings, one-click JSON copy/import, and lossless revert on cancel or `Esc`.

## [0.9.26] - 2026-12-03

### 优化

- **表格保存更安全，只读提示更清楚**：
  - 在表格里修改、新增或删除多条数据时，会作为一个整体一起提交，中途只要有一步失败就会全部自动撤销，不用担心改了一半；
  - 操作没有主键的表（或查询结果没带出主键）时，保存前会让你勾选要按哪些列匹配数据，防止误改或误删其他行，也支持一次删掉完全相同的重复行；
  - 精简了重复的删除确认弹窗，如果当前查询结果无法编辑，鼠标悬停在操作按钮上会直接告诉你具体原因（如包含多表关联、分组汇总等）。
- **精简表格自定义主题设置**：清理了几个不再使用的旧主题配置项，界面设置更清爽，原来保存过的旧配置会自动兼容。

### 修复

- **修复表格连续多选行问题**：修复点击行号后按住 `Shift` 无法连续选中多行的问题，现在可以正常用 `Shift` 连选多行了。

---

### Improvements

- **Safer Table Saves & Clearer Read-Only Tips**:
  - Saving multiple edits, inserts, or deletes from the result grid now succeeds or rolls back together—if anything goes wrong partway through, no partial changes are left behind;
  - When updating or deleting rows in a table without a primary key (or missing key columns in the result), you can pick which columns to match before saving to avoid changing unintended rows, and cleanly remove identical duplicate rows together;
  - Removed extra delete confirmation popups for smoother editing, and toolbar tooltips now explain clearly why a query result is read-only (such as joins or grouped summaries).
- **Cleaner Grid Theme Settings**: Removed outdated, unused theme options to keep custom theme settings simple while remaining compatible with older configurations.

### Bug Fixes

- **Grid Multi-Row Selection Fix**: Fixed an issue where holding `Shift` and clicking row numbers failed to select a continuous range of rows.

## [0.9.25] - 2026-12-03

### 新增

- **模拟数据本地 + AI 混合生成**：打破原本「本地 / AI」二选一模式，升级为「自定义列规则 / AI 生成 / 跨表引用规则」分标签配置；仅明确加入「AI 生成」页签的字段调用 AI 生成，其余列自动使用本地规则高速生成，兼顾生成速度、成本与复杂字段准确度，预览表头以 `AI` 标签清晰标识。
- **模拟数据精细化列规则与导出 SQL**：
  - 预览操作栏新增「复制插入 SQL」按钮，可一键复制与当前数据库方言一致的多行 `INSERT` 语句（自动跳过自增与未参与列）；
  - 新增「参与列」多选筛选及列级「空值 (NULL)」、「自定义文本」、「不生成（跳过列）」规则，支持仅对指定字段生成并由数据库自动填充其余默认值。

### 优化

- **模拟数据面板交互与 AI 配置体验升级**：
  - 自动合并中英文词库识别列名与表注释（移除冗余的语言切换项），将内置生成器按业务语义分组并根据字段类型智能预选默认规则；简化规则页签布局与深色模式文字对比度，单页结果隐藏多余翻页按钮，表格以斜体标记清晰区分 `[NULL]` 与跳过列；
  - 精简面板常驻配置区：当包含 AI 列且尚未配置接口时，点击生成即自动弹出连接配置与连通性测试向导，验证通过后自动保存并无缝继续生成。

### 修复

- **`.sql` 脚本导入智能解析 `INSERT` 语句**：修复导入 `.sql` 文件时未解析语句内容的问题，支持多方言 `INSERT / REPLACE`、多组 `VALUES`、转义字符、`NULL` 还原、省略列名自动对齐目标表字段及多表导出文件自动筛选，遇到无效脚本时给出清晰提示。
- **聚合与派生查询只读保护**：修复单表含 `GROUP BY`、聚合函数、`DISTINCT`、`HAVING`、派生子查询或 `WITH` CTE 等不可直接回写的结果集被误判为可编辑的问题，同时保留源表字段注释显示以及仅 `WHERE` 含子查询单表查询的可编辑能力。
- **模拟数据面板交互与多库兼容修复**：修复取消确认插入弹窗后按钮卡在「插入中…」的状态问题；修复第 2 页及以上双击编辑错改第 1 页且未即时刷新的问题；修复跨表引用规则在 Oracle、SQL Server、达梦数据库下因分页语法导致的采样失败问题。

---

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

### 新增

- **结果网格异步计算总行数**：
  - 分页查询先快速渲染首屏数据，不被统计耗时阻塞；工具栏右侧新增「计算总行数」按钮（存在更多数据时显示），点击即可后台异步计算精确总行数并在底栏展示「已加载 / 总行数」；
  - 网格设置及扩展配置新增「自动计算总行数」开关（默认关闭），开启后首屏渲染完毕即自动后台统计精确总行数，支持复杂 SQL 与多库方言。

### 优化

- **全数据库资源树按需懒加载**：PostgreSQL 族、SQL Server、MySQL、Doris / StarRocks、ClickHouse、Hive、Trino 等展开库或模式节点时先立即显示分组目录，点击具体分组后再查询对应内容，避免大库展开时长时间转圈等待。
- **多数据库大库加载提速**：优化 Hive / Impala 批量拉取与超时保护；为 Trino、MySQL 与 PostgreSQL 族慢元数据与体积统计增加超时降级；为 Doris / StarRocks、ClickHouse 与 OceanBase (Oracle 模式) 接入轻量表清单查询，加快大库展开速度。
- **弹出式行明细面板与网格样式升级**：
  - 行明细升级为「右侧悬浮图标 + 紧凑弹出式行明细框」，大表翻页与弹出零卡顿；支持字段/注释/值展示、上一行/下一行切换、筛选、隐藏空值、主键标记与多格式复制（横向/竖向/JSON），按 `Esc` 即可关闭；
  - 支持在表头菜单或网格设置中即时切换行明细位置（隐藏 / 左侧 / 右侧，默认右侧）及左右固定列边缘样式（阴影 / 线条），并优化弹窗次级按钮悬停配色。
- **复杂 SQL 分页与大结果集防护**：优化分页引擎对子查询、CTE、窗口函数及末尾注释的识别；完善 Hive 全版本分页、Oracle 11g 兼容与 ClickHouse 大查询防内存溢出保护；增强结果网格 `WHERE` 过滤对 `WITH` 查询的兼容。

### 修复

- **大表操作与闲置断线重连修复**：修复十万级以上大表在透视模式或大选区操作时可能出现的栈溢出问题；修复双击行号列或行明细图标列误触发单元格编辑的问题；修复数据库连接闲置断开后查看数据、刷新或翻页未自动重连的问题。

---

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

### 新增

- **查询结果面板布局一键切换**：在结果面板顶部工具栏新增布局切换按钮，点击即可在编辑器下方与右侧分栏之间实时切换并自动记忆偏好，保留当前查询结果与标签页状态。

### 优化

- **达梦 / Oracle / SQL Server 大库加载提速**：
  - 精简默认表列表查询并优化表统计信息获取方式，减少大库查询字典表时的耗时与连接卡顿；
  - 达梦与 Oracle 资源树模式节点改为按需加载：展开模式时先立即显示分组目录，点击具体分组后再加载对应内容，避免展开节点时长时间转圈等待。
- **MCP 表结构与索引信息增强**：完善 PostgreSQL、MySQL、SQL Server、SQLite 等数据库的索引定义查询能力，AI 通过 MCP 读取表结构或建表语句时默认附带完整索引定义，辅助精准分析慢查询与建索引建议。

---

### Added

- **One-Click Result Panel Layout Toggle**: Added a layout toggle button in the result panel toolbar to switch between bottom and right-side split views on the fly while preserving active results, tabs, and saving your preference.

### Improvements

- **Faster Large Database Browsing for Dameng / Oracle / SQL Server**:
  - Streamlined default table list queries and table statistics retrieval to reduce metadata query overhead and prevent connection stalls on large schemas;
  - Switched Dameng and Oracle schema nodes to on-demand group loading: expanding a schema shows object categories immediately without blocking, loading items only when a specific group is opened.
- **Enhanced MCP Table Schema & Index Context**: Enriched index definition extraction across PostgreSQL, MySQL, SQL Server, and SQLite so AI tools querying table schemas or DDL via MCP receive full index definitions for better slow-query analysis and indexing suggestions.

## [0.9.22] - 2026-11-30

### 新增

- **无条件更新/删除安全确认**：新增 `dmsql.safety.confirmWriteWithoutWhere` 设置项，执行不带 `WHERE` 条件的 `UPDATE` / `DELETE` 语句前弹出含目标表名与 SQL 预览的安全确认弹窗（并避免注释、引号或子查询场景误判）。
- **宽表列显隐与多结果集对照布局**：结果网格工具栏新增「列显隐」面板，支持搜索列名/注释、勾选显隐与一键重置；多结果集支持「标签视图 / 并排对照」切换并展示各结果集行数与耗时。
- **SQL 注释内参数默认值预填**：支持在 SQL 注释中声明参数默认值（如 `-- @param key = value`、`-- @set city = 'Beijing'`），运行含 `${var}` 参数脚本时自动预填初始值。
- **ClickHouse 26.11 支持 `INSERT ... RETURNING`**：执行带 `RETURNING` 的插入语句可完整返回并展示结果集，同步补充新版函数高亮与补全提示。

### 优化

- **结果网格当前焦点行高亮**：切换焦点单元格时柔和突出显示当前整行（跨固定列同步）。
- **大 SQL 脚本编辑流畅度优化**：优化长脚本的语句切分与当前语句高亮性能，降低大文件编辑与切行卡顿。
- **多数据库新版本驱动与语法兼容**：
  - **openGauss 7.0+**：兼容自增列识别、方括号标识符与相关补全提示；
  - **Redis 8.12**：完善新版只读命令识别与写操作拦截；
  - **OceanBase / Doris / SelectDB / 人大金仓 / GaussDB / UXDB / Azure SQL**：优化分页切分兼容性；完善 Doris 新版分词器与异步物化视图支持、SelectDB 向量函数提示、金仓复合对象（如 `INTERVAL`）文本展示及 GaussDB / UXDB / Azure SQL 语法提示。

---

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

### 优化

- **扩展启动速度与占用内存优化**：加载速度大幅提升（用时仅为之前的 5%~10%），数据库驱动、SSH / SOCKS 隧道与 SQL 格式化等组件改为按需加载（仅在实际连接或使用时载入），大幅缩短扩展启动耗时并降低常驻内存占用。

---

### Improvements

- **Extension Startup Speed & Memory Optimization**: Substantially improved loading speed (startup time reduced to just 5%~10% of before) by switching database drivers, SSH/SOCKS tunnels, and SQL formatting modules to on-demand loading (loaded only when actually connecting or invoking features), significantly shortening activation time and lowering idle memory usage.

## [0.9.20] - 2026-11-26

### 修复

- **PostgreSQL 美元引号代码块执行与切分修复**：修复 PostgreSQL 函数定义、匿名代码块及 `$$...$$` 字符串在执行或切分时，被内部分号或空行错误拆断的问题。(#12)

---

### Bug Fixes

- **PostgreSQL Dollar-Quoted Block Splitting Fix**: Fixed an issue where PostgreSQL function definitions, anonymous blocks, and `$$...$$` strings were incorrectly split by internal semicolons or blank lines during SQL execution or splitting. (#12)

## [0.9.19] - 2026-11-26

### 新增

- **本地文件直接查询（DuckDB）**：新建连接图库 File 分类新增支持 Parquet、CSV、JSON、Excel、Arrow 与 Avro 文件的直接选择打开。

---

### Added

- **Direct Local File Querying (DuckDB)**: Added direct support in the New Connection gallery's File category to open Parquet, CSV, JSON, Excel, Arrow, and Avro files.

## [0.9.18] - 2026-11-24

### 优化

- **模拟数据自定义匹配公式扩展**：新增当前日期、当前日期时间、当前时间、Unix 时间戳、毫秒时间戳与行号。

---

### Improvements

- **Expanded Mock Data Custom Matching Formulas**: Added Current Date, Current DateTime, Current Time, Unix Timestamp, Millisecond Timestamp, and Row Number.

## [0.9.17] - 2026-11-24

### 新增

- **无编辑器独立运行 MCP 与命令行工具（CLI）**：新增独立运行的 `dmsql` 命令行与 MCP 服务能力。即使关闭编辑器，Claude Code、Claude Desktop、Codex 等 AI 客户端也可复用已保存的多方言连接配置与加密凭据直连数据库（不暴露密码）；编辑器打开时自动转发至编辑器内连接。详见 [独立 MCP 与 CLI 官方文档](https://dmsql.top/docs/独立MCP与CLI)。
- **一键安装命令行工具**：命令面板新增「安装命令行工具 (CLI)」（`DMSQL: Install CLI`），可快速将 `dmsql` 安装至本地目录与系统环境变量 `PATH`，并支持通过 `--app` 参数切换不同编辑器的连接配置，无编辑器独立运行 MCP 与命令行工具首次使用前需要安装。

---

### Added

- **Standalone MCP & CLI Support**: Added standalone `dmsql` CLI and MCP server support. External AI clients such as Claude Code, Claude Desktop, and Codex can reuse saved multi-dialect connections and encrypted credentials to connect directly to databases even when the IDE is closed (without exposing passwords), and automatically forward to the active IDE connection pool when open. See the [Standalone MCP & CLI Guide](https://dmsql.top/docs/standalone-mcp-cli).
- **One-Click CLI Installation**: Added the "Install CLI" (`DMSQL: Install CLI`) command in the Command Palette to install `dmsql` to the local user directory and `PATH`, with `--app` support for switching between different editor connection profiles (required before first-time use of standalone MCP & CLI).

## [0.9.16] - 2026-11-18

### 优化

- **资源树分层精准刷新体验优化**：
  - **提升列表打开速度，行数后台补算**：展开或刷新库 / Schema 时立即显示表与对象列表，不再被行数统计卡住，小表精确行数改为后台异步补算；
  - **按需局部刷新，减少大库耗时**：刷新表、视图、过程、函数、包、序列、事件等分组时只重查该分组本身；刷新单张表时自动更新字段缓存，让补全与悬停提示即时生效；
  - **筛选提示与菜单更名**：开启表筛选后若刷新出被隐藏的新表，状态栏会给予轻量提示；物化视图刷新数据操作更名为「刷新数据」，避免与结构刷新混淆。

### 修复

- **多层级拓扑跨库串库与缓存隔离修复**：修复 PostgreSQL、SQL Server、DuckDB 多层级结构下跨库切换或刷新时，不同数据库下同名 Schema（如 `public`）及其下级分组缓存互相覆盖的问题；刷新指定数据库节点仅失效该库自身缓存。
- **SSH 隧道握手超时与自动重试修复**：将 SSH 隧道握手等待超时由 5 秒延长至 20 秒，并在首次握手超时后自动重试一次，提升高延迟网络环境下的连接成功率。

---

### Improvements

- **Resource Tree Layered & Targeted Refresh Polish**:
  - **Faster List Loading with Background Row Counts**: Expanding or refreshing a database/schema now shows tables and objects right away without blocking, while exact row counts for small tables load asynchronously in the background;
  - **Scoped Partial Refresh**: Refreshing object groups (tables, views, procedures, functions, packages, sequences, events) reloads only that category; refreshing a single table refreshes its column cache so IntelliSense and hover tooltips update immediately;
  - **Filter Notice & Action Clarity**: Shows a lightweight status bar notice when a refresh finds new tables hidden by an active filter; renamed the materialized view data refresh action to "Refresh Data" to avoid confusion with metadata refresh.

### Bug Fixes

- **Multi-Level Cross-Database Cache Isolation Fix**: Fixed an issue in PostgreSQL, SQL Server, and DuckDB where switching or refreshing across databases with identically named schemas (such as `public`) could overwrite child group references and caches; refreshing a database node now invalidates only that database's own cache.
- **SSH Tunnel Handshake Timeout & Retry Fix**: Extended the SSH tunnel handshake timeout from 5s to 20s with one automatic retry on initial timeout, improving connection reliability over high-latency networks.

## [0.9.15] - 2026-11-17

### 新增

- **跨宿主 MCP stdio 桥接接入**：新增「复制 MCP 客户端配置（stdio 桥接）」命令，支持 CodeBuddy、Antigravity、Windsurf、Kiro、Trae 等 AI 工具通过标准 stdio 配置接入当前窗口的 DMSQL MCP 服务，并在检测到已知宿主环境时支持快捷写入其全局 MCP 配置文件。

### 修复

- **未保存 SQL 笔记本重启恢复修复**：修复重启 IDE 后未保存的 SQL 笔记本（`.dmsnb`）偶发提示无法打开的问题。
- **多宿主环境 MCP 登记与传输稳定性修复**：优化 Cursor 等多宿主环境下的 MCP 适配与连接稳定性，同时兼容 Streamable HTTP 与 HTTP+SSE 协议并隔离会话避免串话；执行查询未指定连接时支持自动匹配当前连接、同名库连接或唯一已保存连接。

---

### Added

- **Cross-Host MCP stdio Bridge Integration**: Added the "Copy MCP Client Config (stdio Bridge)" command, enabling AI tools such as CodeBuddy, Antigravity, Windsurf, Kiro, and Trae to connect to the active window's DMSQL MCP service via standard stdio configuration, with one-click global MCP config writing for supported hosts.

### Bug Fixes

- **Unsaved SQL Notebook Restart Recovery Fix**: Fixed an issue where unsaved SQL Notebooks (`.dmsnb`) could fail to open immediately after an IDE restart.
- **Multi-Host MCP Registration & Transport Stability Fix**: Improved MCP host adaptation and transport stability in Cursor and other environments, supporting both Streamable HTTP and HTTP+SSE with isolated client sessions to prevent cross-talk, and automatically matching the active, database-matching, or sole saved connection when no connection ID is specified.

## [0.9.14] - 2026-11-14

### 新增

- **存储过程与函数可视化管理面板**：资源树中的存储过程与函数节点支持双击或点击悬停图标打开专属可视化管理面板，右键支持「打开可视化管理」「查看定义 SQL 语句」与「生成运行 SQL」。面板顶部展示基础元数据与有效状态并支持一键「生成调用」与「刷新」；「声明」页签支持源码编辑、编译保存、编译错误行内展示及导入导出；「参数」页签展示函数返回值与参数详情；「依赖关系」页签按引擎能力展示依赖项与被依赖项并支持点击跳转定位。
- **Oracle / 达梦模式触发器查看与编译**：支持双击节点或点击悬停图标，在绑定当前连接与模式的 SQL 编辑器标签页中打开触发器完整 DDL 进行查看与编译。
- **资源树对象交互与 DDL 查看补全**：
  - **索引**（Oracle / PostgreSQL / SQL Server）：双击或点击悬停图标跳转至所属表的「索引列表」详情页并高亮定位，右键支持查看 `CREATE INDEX` DDL；
  - **序列**（Oracle / 达梦 / OceanBase Oracle / PostgreSQL 系 / SQL Server / MariaDB）：双击或点击悬停图标弹出 `CREATE SEQUENCE` DDL；
  - **同义词与通用目录项**：Oracle / SQL Server 同义词右键新增「打开目标表」与「查看 DDL」，通用目录项补齐右键「复制名称」。
- **SQL Server 过程与函数模板补全**：补齐 SQL Server 新建存储过程与标量函数的 `CREATE OR ALTER` DDL 模板。

### 优化

- **Oracle / 达梦程序包防误触交互优化**：资源树「包（Package）」及包内成员节点改为双击打开可视化包管理面板，避免单击展开节点时误弹窗（悬停图标与右键「打开包」保持一键打开）。

---

### Added

- **Visual Routine (Procedure & Function) Management Panel**: Double-clicking or clicking the hover icon on procedure/function nodes opens a dedicated visual management panel (with context menu actions to manage, view definition SQL, or generate execution SQL). Features a metadata and validity header with one-click Call Generation and Refresh, a Declaration tab for editing, compiling, inline error display, and import/export, a Parameters tab for return type and parameter details, and an adaptive Dependencies tab with click-to-locate tree navigation.
- **Oracle & Dameng Schema Trigger DDL Editing**: Double-clicking or clicking the hover icon on schema trigger nodes opens the formatted trigger DDL directly in a bound SQL editor tab for viewing and compilation.
- **Resource Tree Object Interactions & DDL Viewing**:
  - **Indexes** (Oracle, PostgreSQL, SQL Server): Double-clicking or clicking the hover icon jumps to the owning table's Indexes tab with the target row highlighted; context menu supports viewing `CREATE INDEX` DDL.
  - **Sequences** (Oracle, Dameng, OceanBase Oracle, PostgreSQL family, SQL Server, MariaDB): Double-clicking or clicking the hover icon opens `CREATE SEQUENCE` DDL in an editor tab.
  - **Synonyms & Catalog Items**: Added "Open Target Table" and "View DDL" context actions for Oracle/SQL Server synonyms, and "Copy Name" for catalog items.
- **SQL Server Routine Creation Templates**: Added `CREATE OR ALTER` DDL templates for new SQL Server procedures and scalar functions.

### Improvements

- **Oracle & Dameng Package Click Polish**: Changed package and package member nodes in the resource tree to open the visual Package panel on double-click, preventing accidental popups when expanding nodes (hover icon and context menu continue to open directly).

## [0.9.13] - 2026-11-14

### 优化

- **高危 SQL 拦截与确认体验优化**：执行 DROP、TRUNCATE 或无 WHERE 的 DELETE / UPDATE 时，统一采用快捷确认弹窗（支持一键确认/取消，按 Esc 亦可取消）。
- **表详情触发器排版与联动增强**：表详情面板中触发器定义默认单行紧凑展示（超长自动省略截断，列宽自适应避免撑出横向滚动条），支持点击「查看详情」弹窗查看排版美化后的完整 SQL 并快捷复制；在资源树点击触发器或模式下的「表触发器」节点时，精准联动跳转至对应表详情的触发器标签页。(#10)

---

### Improvements

- **Dangerous SQL Guard & Confirmation Polish**: Streamlined confirmation for DROP, TRUNCATE, and unconstrained DELETE / UPDATE statements into a quick action prompt (confirm/cancel in one click, or press Esc to cancel).
- **Table Details Trigger Layout & Navigation Polish**: Trigger definitions in the table details panel now display compactly on a single line with dynamic column width to prevent unintended horizontal scrollbars, featuring a "View Details" modal for formatted SQL preview and quick copying; clicking trigger nodes or "Table Triggers" in the resource tree now seamlessly navigates to the triggers tab of the corresponding table details panel. (#10)
