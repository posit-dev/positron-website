# Using Data Connections

Create, explore, and manage database connections in Positron. Browse schemas, preview tables in the Data Explorer, and generate connection code in Python, R, or ggsql.

The **Data Connections** view in the primary sidebar is where you create connections, browse their structure, preview data, and generate connection code. See [Data Connections](data-connections.llms.md) for an overview of the feature and the data sources it supports.

## Create a connection

1.  Select the **Add Connection** button at the top of the **Data Connections** view.
2.  Choose a database provider, such as DuckDB, PostgreSQL, or SQLite. The dialog lists each provider with a short description of what it connects to.
3.  If the provider offers more than one way to connect, choose a connection method and select **Next**. For example, PostgreSQL offers **User & Password**, **Local Server (No Password)**, **Client Certificate (SSL)**, and **Connection String**.
4.  Fill in the connection details and give the connection a name, then select **Save**.

Positron stores passwords, tokens, and connection strings in your operating system’s secret storage, not in plain text.

## Open a database file

When you open a DuckDB (`.duckdb`, `.ddb`) or SQLite (`.sqlite`, `.sqlite3`, `.db`) file from the Explorer, Positron shows a landing page instead of the editor. The page offers to create a data connection to the file, or to open the connection you already have to it. Nothing connects until you select the button on that page.

## Explore a connection

Expand a connection in the tree to browse its structure: catalogs, schemas, tables, views, columns, and indexes, depending on what the database supports. A green dot on a connection indicates a live connection.

Double-click a table or view (or right-click and choose **Open in Data Explorer**) to preview it in the [Data Explorer](data-explorer.llms.md), where you can sort, filter, and view column profiles.

For Snowflake and Databricks connections, click an item such as a schema, table, or view to open its details in an editor tab. The details include the owner, comment, columns, and, for a view, its definition. Snowflake semantic views and Databricks metric views also show their dimensions and measures. To preview a metric view, **Open in Data Explorer** runs an aggregate query on it, because a metric view does not accept `SELECT *`.

A stopped Databricks SQL warehouse starts when it gets a query, and this can take several minutes. While a query waits for the warehouse to start, Positron shows a notification.

Right-click an item in the tree and choose **Copy Name** to copy its name. Where the item has a path, **Copy Path** copies a quoted, fully qualified form, such as `"DB"."SCHEMA"."TABLE"`, that pastes directly into SQL.

Collapsing a connection disconnects it, unless you have Data Explorer tabs open from that connection. In that case, the connection stays open until you close the last of those tabs. Connections from R and Python stay open when you collapse them.

## Connections from R and Python

When your R or Python code opens a database connection, the connection shows in the **Data Connections** view as a connected row. The row shows the name of the connection and the session that owns it, for example “SQLiteConnection · R 4.6.0 · RSQLite”. Expand the row to browse its schemas, tables, and columns, and double-click a table to preview it in the Data Explorer. For a Python connection, you can also select the database icon in the [Variables pane](variables-pane.llms.md) to show its row.

The connection belongs to your R or Python session, so collapsing the row, a refresh, or a window reload does not close it. To close the connection, choose **Disconnect** from the **Actions** menu of the row. Positron then closes the connection in your session.

If you change the database from code, the row might not update. For example, `DBI::dbWriteTable()` in R does not tell Positron about the new table. Select **Refresh** to read the database again.

## Generate connection code

Data Connections can generate ready-to-run code so you can use a connection in your own scripts and notebooks. Right-click a connection and choose **Connect With**, then **Python**, **R**, or **ggsql**. The menu shows only the languages that Positron can generate code for with that connection. The dialog offers the following actions:

- Choose a **Package** variant where offered. For example, PostgreSQL can generate Python code using the psycopg2 or SQLAlchemy packages, or R code using the DBI package. Positron remembers the package you choose for each connection and language.
- Review the generated **Connection Code**.
- Select **Copy** to copy the code to the clipboard, **Create Script** to open it in a new file, or **Connect** to run it in the active console.

The [ggsql](https://ggsql.org) option generates a query for that SQL extension for declarative data visualization. It is available for SQLite, DuckDB, MotherDuck, ODBC, PostgreSQL, and Redshift connections. On Posit Workbench, it is also available for Snowflake and Databricks connections that use Workbench managed credentials. Databricks needs ggsql 0.6.0 or later. To write SQL in a `.sql` file and run it in a ggsql console, see [SQL in Positron](guide-sql.llms.md).

> **NOTE:**
>
> Positron does not bundle ggsql. To run the generated code, [install the ggsql extension](https://ggsql.org/get_started/installation.html) for Positron. If ggsql is not installed when you connect, Positron explains what is missing and links to the installation instructions.

By default, generated code references your stored credentials rather than embedding them. Check **Include Secrets** to embed credentials directly in the code. Positron asks for confirmation first, since the resulting code contains your secrets in plain text.

## Manage connections

Right-click a connection, or select its **Actions** menu, to take the following actions:

- **Edit Connection** (saved and detected connections): Change the connection details. Editing a detected connection saves it.
- **Refresh** (all connections): Reload that part of the tree from the database. A refresh preserves your expansion state and briefly highlights refreshed items. **Refresh** is available at every level of the tree, not just on connections.
- **Remove** (saved connections): Delete the saved connection, including its saved settings and stored secrets. Positron asks for confirmation before removing, because you cannot undo this. Removing also closes any Data Explorer tabs open on the connection.
- **Save Connection** (detected connections): Keep a detected connection as a saved connection.
- **Hide** (detected connections): Hide a detected connection that you do not wish to use. Hiding closes the connection and any Data Explorer tabs open on it, and Positron asks for confirmation first if tabs are open. A hidden connection stays hidden after a reload.
- **Disconnect** (live connections): Close a live connection. For a connection that your R or Python code opened, Positron closes the connection in your session.

While you have hidden connections, the top of the view shows **Show Hidden Connections** . Its tooltip shows how many connections are hidden. Select it, or run *Data Connections: Show Hidden Connections* from the Command Palette, to show hidden connections again.

Select the **Refresh All** button at the top of the view to reload every expanded connection at once.

## Troubleshooting

If a connection fails to open or part of the tree fails to expand, Positron shows a notification with the reason.

Each driver writes to its own Output channel, named `Data Connections: <driver>` (for example, `Data Connections: PostgreSQL`). Positron creates the channel the first time you use that driver. To see more detail, including per-query timing, use the gear menu in the Output panel to set the log level to **Trace**. Drivers never log SQL text or connection strings.
