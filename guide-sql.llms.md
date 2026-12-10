# SQL in Positron

Write and run SQL in Positron. Link each `.sql` file to a data connection for table and column completions and warnings for unknown names, and run statements in a ggsql console.

SQL support in Positron builds on [Data Connections](data-connections.llms.md). When a `.sql` file has a data connection, the file gets table and column completions from that database, hover information, warnings for names the database does not have, and navigation to the **Data Connections** view.

You can also run the statement under the cursor with , as you do in [Python](guide-python.llms.md) and [R](guide-r.llms.md). Statements run in a [ggsql](https://ggsql.org) console connected to the file’s database.

## Choose a connection for a file

Each `.sql` file uses one data connection. The connection determines which tables and columns Positron offers and the SQL dialect it uses to parse the file.

The status bar shows the connection for the active `.sql` file. Click it, or run *SQL: Select Data Connection* from the Command Palette, to choose one. The list includes your saved connections, plus an **Automatic** option.

When you choose a connection, Positron links the file to it. Positron remembers the link, including after you rename the file or save it under a new name. When you open a linked file, Positron opens its connection for you. To connect by hand instead, for example when connecting asks for credentials or starts a warehouse that you pay for while it runs, disable [`sql.connectOnOpen`](positron://settings/sql.connectOnOpen).

**Automatic**, the default, does not link the file. Instead, the file uses the only open data connection. If more than one connection is open, or none are, choose a connection for the file. Until a file has a connection, Positron completes SQL keywords only and does not warn about unknown names.

## Write SQL

Once a file has a connection, Positron reads the connection’s schema and uses it as you type:

- **Completions**: Positron offers the names that fit where the cursor is. It offers tables after `FROM` and `JOIN`, and columns from the tables the statement reads, including columns from a common table expression (CTE) defined with `WITH`. After a qualifier such as `orders.` or an alias, it offers only that table’s columns.
- **Warnings**: Positron shows warnings for syntax problems and for table and column names that are not in the connection’s schema. Positron does not flag aliases or CTE names that the statement defines.
- **Hover**: Hold the pointer over a table to see its columns, or over a column to see its type.
- **Links**: a table or column name to reveal it in the **Data Connections** view.

If you create or change tables after Positron reads the schema, run *SQL: Refresh Database Schema* from the Command Palette to read it again.

### SQL dialect

Positron parses each file in the dialect of its connection’s driver, so quoting, string escapes, and comments follow the rules of that database. A file without a connection uses a generic dialect that accepts most SQL. To use the same dialect for every `.sql` file, set [`sql.dialect`](positron://settings/sql.dialect).

## Run SQL

> **IMPORTANT:**
>
> Positron does not bundle ggsql. To execute SQL code, [install the ggsql extension](https://ggsql.org/get_started/installation.html). If it is not installed, Positron shows a notification that offers **Install ggsql**.

To run SQL, place the cursor in a statement and press . Positron runs that statement only, even if it spans several lines, and then moves the cursor to the next statement. To run part of a statement, or several statements at once, select the text first. You can also run *SQL: Run SQL Statement* from the Command Palette.

You can also run SQL with these shortcuts:

- : Run the statement under the cursor, and keep the cursor where it is.
- : Run all statements from the start of the file to the current line.
- : Run all statements from the current line to the end of the file.

Statements run in a ggsql console connected to the file’s database:

- If a ggsql console is already connected to that database, the statement runs there.
- Otherwise, Positron starts a new ggsql console, connects it to the database, and then runs the statement.

Positron never reconnects a ggsql console to a different database, because reconnecting discards any in-memory data in that console. Files that use different databases each get their own console.

A statement can include a ggsql visualization after its query, for example, `SELECT ... VISUALISE x, y DRAW line`. runs the query and the visualization together, and the plot appears in the [Plots pane](plots-pane.llms.md). See the [ggsql documentation](https://ggsql.org) to learn the syntax.

If a statement does not run, Positron shows a notification with the reason, for example, when the file has no connection or ggsql cannot connect to the database. When ggsql reports a connection error, the details appear in the **Console**.

### Supported databases

You can run SQL against DuckDB, SQLite, MotherDuck, PostgreSQL, Redshift, and ODBC connections.

On Posit Workbench, you can also run SQL against Snowflake and Databricks connections that use Workbench managed credentials. Databricks needs ggsql 0.6.0 or later. ggsql reaches PostgreSQL, Redshift, Snowflake, and Databricks through ODBC, so you also need the ODBC driver for that database installed.

### Passwords and other credentials

When you enter a password, token, or connection string, Data Connections keeps it in secure storage. It uses these values to browse the database, but it does not give them to ggsql. When Positron connects a ggsql console to a file’s database, it sends a `-- @connect:` line without these values. If the database needs a password, the connection fails and the **Console** shows the error from the driver.

The ggsql kernel gives the connection details to the database driver as they are. It does not get values from your R or Python session, and it does not replace environment variable names in a connection string with their values. To connect without typing a password in your SQL file, use one of these options:

- **Passwordless authentication**: Single sign-on (SSO), cloud identity, and the Workbench managed credentials for Snowflake and Databricks do not need a password in the connection. Ask your database administrator which methods your database supports.

- **Credentials in a data source name (DSN)**: Add the user and password to the data source definition in your `odbc.ini` file. Make the file readable only by you, for example, with `chmod 600 ~/.odbc.ini` on macOS and Linux. Then, name only the DSN in the connection:

  ``` sql
  -- @connect: odbc://DSN=StateDW
  ```

- **Driver credential files**: Some drivers read credentials from their own configuration. For example, the PostgreSQL ODBC driver can read a password from a `.pgpass` file or the `PGPASSWORD` environment variable. Refer to the documentation for your driver.

If you write a password in a `-- @connect:` line, it is in plain text in your file. Do not commit that file to version control or share it.

> **NOTE:**
>
> We know that these options are not a good fit for every workflow. Tell us how you connect to your databases and what you need from Positron in [this GitHub issue](https://github.com/posit-dev/positron/issues/15258).

## SQL in Quarto documents

In [Quarto](quarto.llms.md) documents, `{sql}` and `{ggsql}` cells get the same completions, hover, and warnings as `.sql` files. These cells run in a ggsql console, as `.sql` files do.

To choose the database for a cell, start the cell with a `-- @connect:` line. A cell without a `-- @connect:` line uses the database of the nearest cell above it that has one, and skips cells with `eval: false`. A cell above all `-- @connect:` lines uses an in-memory DuckDB database.

```` markdown
```{sql}
-- @connect: duckdb://sales.duckdb
SELECT region, SUM(amount) AS total
FROM orders
GROUP BY region
```
````

A relative path to a DuckDB or SQLite file starts from the folder of the document. To get the `-- @connect:` line for a data connection, right-click the connection in the **Data Connections** view and choose **Connect With**, then **ggsql**.

In a document that renders with knitr, such as a document with `{r}` cells, `{sql}` cells do not run in ggsql. Instead, knitr runs them with R when you preview or render the document. Positron still gives completions, hover, and warnings for these cells, from the open data connection.

## Settings

- [`sql.enabled`](positron://settings/sql.enabled): Turn on SQL support. Enabled by default.
- [`sql.dialect`](positron://settings/sql.dialect): The SQL dialect used to parse `.sql` files. **Automatic** (the default) follows each file’s data connection. Choose a dialect to use it for every file.
- [`sql.diagnostics.enabled`](positron://settings/sql.diagnostics.enabled): Show warnings for syntax problems and unknown names in SQL files. Turning this off removes both kinds of warning. Enabled by default.
- [`sql.diagnostics.unknownNames`](positron://settings/sql.diagnostics.unknownNames): Show a warning for table and column names that are not in the file’s data connection. Turning this off keeps the syntax warnings. Enabled by default.
- [`sql.connectOnOpen`](positron://settings/sql.connectOnOpen): Open a file’s data connection when you open the file. Applies only to files you linked to a connection. Enabled by default.

The ggsql extension also has a setting for `.sql` files:

- [`ggsql.enableSqlFiles`](positron://settings/ggsql.enableSqlFiles): Show the ggsql **Source Current File** and **Run Query** buttons in `.sql` files. Enabled by default.

## Current limitations

SQL support has some limitations today:

- In Quarto documents, Positron does not warn about unknown table names in SQL cells, because it reads each cell alone. A table that an earlier cell creates is not in the schema yet.
- DuckDB lets only one process open a database file with write access. If a DuckDB connection with write access is open in Data Connections or in another session, ggsql cannot connect to that file. Positron shows how to resolve the conflict. Read-only DuckDB connections, the default, can share the file with ggsql 0.6.0 or later.
- ggsql connects to PostgreSQL through ODBC, so PostgreSQL connections that use **Local Server (No Password)**, **Client Certificate (SSL)**, or **Entra ID (Workbench Managed Credentials)** cannot run SQL. You can still browse these connections and preview their tables. To run SQL, use a **User & Password** connection.
- The Positron SQL parser does not cover the full grammar of every database, so some valid SQL shows a syntax warning. For example, the DuckDB `ASOF JOIN` and `USING SAMPLE` clauses show a warning even though they run.
- For very large databases, Positron reads only part of the schema. Completions can be missing some tables, and Positron does not warn about unknown table names for that connection.

Let us know what you think of SQL support in Positron, including which databases and workflows you need and anything that does not work as you expect, in the [Positron GitHub Discussions](https://github.com/posit-dev/positron/discussions).
