# Release Notes

View release notes for all Positron versions. Track new features, bug fixes, and improvements across monthly releases.

## Latest release

The current release of Positron is 2026.12.0-353.

### Release highlights

Welcome to the 2026.12.0 release of Positron!

- [GitHub Copilot and Posit Assistant](#github-copilot-and-posit-assistant)
- [SQL support and Data Connections](#sql-support-and-data-connections)
- [Save and copy plots your way](#save-and-copy-plots-your-way)
- [Positron’s Viewer uses the integrated browser](#positrons-viewer-uses-the-integrated-browser)
- [Open more file types in the Data Explorer](#open-more-file-types-in-the-data-explorer)

#### GitHub Copilot and Posit Assistant

Positron no longer includes the GitHub Copilot Chat extension, or its chat view and inline chat. To use GitHub Copilot models with [Posit Assistant](https://assistant.posit.co/?utm_source=positron&utm_medium=referral&utm_campaign=positron-2026-12-release-highlights&utm_content=assistant-section), sign in to the GitHub Copilot [Agent Engine](https://assistant.posit.co/docs/getting-started/agent-engines/?utm_source=positron&utm_medium=referral&utm_campaign=positron-2026-12-release-highlights&utm_content=copilot-agent-engines) provider. Code completions now come from the built-in GitHub Copilot Completions extension, which uses the same GitHub sign-in. See [GitHub Copilot completions](https://positron.posit.co/assistant-completions?utm_source=positron&utm_medium=referral&utm_campaign=positron-2026-12-release-highlights&utm_content=copilot-section#github-copilot) to learn more.

![Clicking Switch to GitHub Copilot Agent in Posit Assistant, after which the model picker shows Copilot Agent with the default model](https://cdn.posit.co/positron/releases/release-notes/assets/2026-12-copilot-agent-engine.gif)

To use GitHub Copilot models with the Copilot CLI, set up the [Positron MCP server](https://opensource.posit.co/blog/2026-11-04_positron-mcp/?utm_source=positron&utm_medium=referral&utm_campaign=positron-2026-12-release-highlights&utm_content=copilot-mcp-server). The Copilot Chat extension will no longer work if you install it yourself, and it is not supported.

You can now review the file edits of Posit Assistant in the editor, and keep or undo each change. Posit Assistant can open in its own window, with its own conversation tabs. Plots that an agent makes show the name of the agent in the Plots pane, and you can click the name to see where the agent ran the code.

#### SQL support and Data Connections

[SQL support](https://positron.posit.co/guide-sql?utm_source=positron&utm_medium=referral&utm_campaign=positron-2026-12-release-highlights&utm_content=sql-section) is now on by default and generally available. In `.sql` files and Quarto SQL cells, Positron offers table and column completions, hover, and diagnostics from the connected database. In Quarto documents, a `-- @connect:` line names the database for a cell, and `{sql}` cells run in ggsql like `{ggsql}` cells. In SQL files, Alt+Enter runs the statement at the cursor. To turn off Positron’s SQL support, use the [`sql.enabled`](positron://settings/sql.enabled) setting.

The [Data Connections](https://positron.posit.co/data-connections?utm_source=positron&utm_medium=referral&utm_campaign=positron-2026-12-release-highlights&utm_content=data-connections-section) pane is now generally available. Your Data Connections now show database connections that your R and Python code opens, and you can hide detected connections that you do not use. For Databricks, the pane shows Unity Catalog metric views and the details of each object.

On [Posit Workbench](https://posit.co/products/enterprise/workbench?utm_source=positron&utm_medium=referral&utm_campaign=positron-2026-12-release-highlights&utm_content=data-connections-workbench), you can connect to Azure Database for PostgreSQL with your Microsoft Entra ID credentials. You can also connect ggsql to Snowflake and Databricks with Workbench managed credentials.

#### Save and copy plots your way

The **Save Plot** dialog in the [Plots pane](https://positron.posit.co/plots-pane?utm_source=positron&utm_medium=referral&utm_campaign=positron-2026-12-release-highlights&utm_content=plots-section) has new options to size your plot. You can choose a custom size with a live preview, and keep the aspect ratio when you change the width or height. For PNG, JPEG, and TIFF files, you can choose a resolution. PDFs use inches, with page presets such as Letter and A4, and portrait or landscape orientation. Save Plot also remembers the last folder and format that you used.

You can also copy a plot to the clipboard at a custom size and resolution. In R, `locator()` and `identify()` now work in the Plots pane. R plots on Windows and Linux now have the same text and line sizes as in RStudio. In Python, Altair charts show in the Plots pane as interactive plots, and plots show while a loop is still running.

#### Positron’s Viewer uses the integrated browser

On Desktop, the Viewer pane now uses the new integrated browser to show apps and HTML content. Copy and paste work, and you get DevTools, find in page, zoom, and auto-refresh. The Viewer also keeps a history of R HTML widgets. Its URL bar follows apps that change their URL without a page load, such as Shiny, Dash, and Streamlit apps. To use the previous Viewer, turn off the [`viewer.useIntegratedBrowser`](positron://settings/viewer.useIntegratedBrowser) setting.

From the Viewer, you can add elements, comments, screenshots, and console logs to Posit Assistant. Agents also get new Viewer commands to type, drag, upload files, and handle dialogs.

#### Open more file types in the Data Explorer

The [Data Explorer](https://positron.posit.co/data-explorer?utm_source=positron&utm_medium=referral&utm_campaign=positron-2026-12-release-highlights&utm_content=data-explorer-section) can now open SAS (`.sas7bdat`, `.xpt`), SPSS, Stata, ORC, OpenDocument spreadsheet, and geospatial files. Positron downloads the DuckDB extension for each format the first time that you open a file of that type. For SAS files, Import Data can generate code that uses haven for R or pyreadstat for Python. You can also search for text and numbers across all columns.

### Changelog

#### New features

- \[[\#17337](https://github.com/posit-dev/positron/pull/17337)\] Assistant: Positron no longer bundles the GitHub Copilot Chat extension, or its chat view and inline chat. To use GitHub Copilot models with Posit Assistant, sign in to the GitHub Copilot Agent Engine provider. To use GitHub Copilot models with the Copilot CLI, set up the Positron MCP server.
- \[[\#17747](https://github.com/posit-dev/positron/pull/17747)\] Assistant: GitHub Copilot completions come from the built-in GitHub Copilot Completions extension, which uses your GitHub sign-in in Positron.
- \[[\#15607](https://github.com/posit-dev/positron/issues/15607)\] Assistant: you can review the file edits of Posit Assistant in the editor, and keep or undo each change.
- \[[\#17353](https://github.com/posit-dev/positron/pull/17353)\] Assistant: **Open in New Window** and **Move into New Window** open Posit Assistant in a dedicated window with its own conversation tabs.
- \[[\#15637](https://github.com/posit-dev/positron/issues/15637)\] Assistant: plots that an AI agent such as Posit Assistant makes show the name of the agent in the Plots pane. Click the name to see where the agent ran the code.
- \[[\#11711](https://github.com/posit-dev/positron/issues/11711)\] Assistant: you can add elements, comments, screenshots, and console logs from the Viewer and integrated browser tabs to Posit Assistant.
- \[[\#11711](https://github.com/posit-dev/positron/issues/11711)\] Assistant: new Viewer commands let agents type, drag, upload files, navigate, handle dialogs, and evaluate JavaScript.
- \[[\#17069](https://github.com/posit-dev/positron/issues/17069)\] Assistant: the Open URL in Viewer command can wait for the page to finish loading, so Posit Assistant can use the page as soon as it opens.
- \[[\#11667](https://github.com/posit-dev/positron/issues/11667)\] Assistant: Posit Assistant can read the details of a data connection object, such as the metric definitions of Databricks metric views and Snowflake semantic views. If it asks for an object that does not exist, it gets the closest names.
- \[[\#15948](https://github.com/posit-dev/positron/issues/15948)\] Assistant: the built-in skills describe settings with the type, default, and allowed values from your version of Positron.
- \[[\#16261](https://github.com/posit-dev/positron/issues/16261)\] Assistant: shell commands that Posit Assistant runs get the same environment variables as your terminals.
- \[[\#17573](https://github.com/posit-dev/positron/issues/17573)\] Plots: you can choose a custom size, with a live preview, when you save a plot.
- \[[\#2267](https://github.com/posit-dev/positron/issues/2267)\] Plots: the Save Plot dialog has a **Maintain aspect ratio** option, on by default, that keeps the ratio of width to height when you change either size.
- \[[\#10991](https://github.com/posit-dev/positron/issues/10991)\] Plots: the Save Plot dialog has a **Resolution** choice for PNG, JPEG, and TIFF files. The default is the pixel density of your screen, and the [`plots.saveResolutions`](positron://settings/plots.saveResolutions) setting controls the choices.
- \[[\#2875](https://github.com/posit-dev/positron/issues/2875)\] Plots: Save Plot sizes PDFs in inches, with page presets such as Letter, Legal, A4, and 5x7 in, and portrait or landscape orientation.
- \[[\#2841](https://github.com/posit-dev/positron/issues/2841)\] Plots: Save Plot remembers the last folder and format that you used, for the rest of the session.
- \[[\#13689](https://github.com/posit-dev/positron/issues/13689)\] Plots: you can copy a plot to the clipboard at a custom size and resolution.
- \[[\#14657](https://github.com/posit-dev/positron/issues/14657)\] Plots: the empty Variables and Plots panes tell you what each pane is for, with a link to its documentation.
- \[[\#6704](https://github.com/posit-dev/positron/issues/6704)\] R: `locator()`, `identify()`, and `grid::grid.locator()` work in the Plots pane. Click the plot to choose a point.
- \[[\#6720](https://github.com/posit-dev/positron/issues/6720)\] R: `rstudioapi::jobRunScript()` runs the script in a new R console in the background, so your current console stays free. This means that `targets::tar_make(as_job = TRUE)` works.
- \[[\#10071](https://github.com/posit-dev/positron/issues/10071)\] Python: Altair charts in the Console show in the Plots pane as interactive HTML plots. You can open them in a web browser with **Open Plot in New Window**.
- \[[\#11457](https://github.com/posit-dev/positron/issues/11457)\] Python: the Console suggests `%gui tk` when you import tkinter, so tkinter windows respond and close correctly.
- \[[\#3460](https://github.com/posit-dev/positron/issues/3460)\] Python: Cmd/Ctrl+Enter on a doctest example in a docstring runs the example in the Console, without the `>>>` and `...` prompts.
- \[[\#16709](https://github.com/posit-dev/positron/issues/16709)\] Data Connections: database connections that R and Python code opens show as connected rows in the Data Connections pane.
- \[[\#17195](https://github.com/posit-dev/positron/issues/17195)\] Data Connections: you can hide a detected connection from its actions menu, and show hidden connections again with *Data Connections: Show Hidden Connections*.
- \[[\#11667](https://github.com/posit-dev/positron/issues/11667)\] Data Connections: the Data Connections pane shows Databricks Unity Catalog metric views, with their dimensions, measures, and joins. **Open in Data Explorer** runs an aggregate query on them.
- \[[\#11667](https://github.com/posit-dev/positron/issues/11667)\] Data Connections: Databricks catalogs, schemas, tables, views, volumes, and files show their details when you click them. A notification shows while a query waits for a stopped Databricks SQL warehouse to start.
- \[[\#11667](https://github.com/posit-dev/positron/issues/11667)\] Data Connections: each connection in the Data Connections pane shows the logo of its driver.
- \[[\#17577](https://github.com/posit-dev/positron/pull/17577)\] Data Connections: **Connect With** offers only the languages that a connection can generate code for.
- \[[\#17036](https://github.com/posit-dev/positron/issues/17036)\] Data Connections: Data Connections is generally available, and its settings no longer show the **Preview** label.
- \[[\#15021](https://github.com/posit-dev/positron/issues/15021)\] Data Connections: the Posit Connect Pins driver can use your Connect sign-in from Posit Publisher, so you sign in to Connect one time for both.
- \[[\#11711](https://github.com/posit-dev/positron/issues/11711)\] Viewer: on Desktop, the Viewer uses the integrated browser to show apps and HTML, with copy and paste, DevTools, find in page, zoom, and auto-refresh. To turn it off, use the [`viewer.useIntegratedBrowser`](positron://settings/viewer.useIntegratedBrowser) setting.
- \[[\#8647](https://github.com/posit-dev/positron/issues/8647)\] Viewer: the Viewer keeps a history of R HTML widgets.
- \[[\#17022](https://github.com/posit-dev/positron/issues/17022)\] Interpreter: the interpreter picker labels Python interpreters by their environment or tool, with the version next to the label.
- \[[\#17024](https://github.com/posit-dev/positron/issues/17024)\] Interpreter: unsupported Python versions have their own group in the session picker.
- \[[\#16078](https://github.com/posit-dev/positron/issues/16078)\] Quarto: when no kernel runs yet, for example in a preview tab, notebook and Quarto kernel badges show a gray “not started” icon. The session picker names the interpreter that will start.
- \[[\#17563](https://github.com/posit-dev/positron/pull/17563)\] Quarto: `{Rcpp}` cells run with inline output in documents that use knitr. Positron compiles them with `Rcpp::sourceCpp()`, as knitr does.
- \[[\#4338](https://github.com/posit-dev/positron/issues/4338)\] Quarto: with inline output on, Positron loads the `params` from the front matter of a knitr document into the R session. When you save the document with changed `params`, they load again.
- \[[\#16472](https://github.com/posit-dev/positron/issues/16472)\] Data Explorer: open SAS (`.sas7bdat`, `.xpt`), SPSS, Stata, ORC, OpenDocument spreadsheet, and geospatial files. Positron downloads the DuckDB extension for each format on first use. To configure the readers, use the [`dataExplorer.fileReaders`](positron://settings/dataExplorer.fileReaders) setting.
- \[[\#16472](https://github.com/posit-dev/positron/issues/16472)\] Data Explorer: Import Data can generate haven (R) and pyreadstat (Python) code for `.sas7bdat` and `.xpt` files.
- \[[\#3302](https://github.com/posit-dev/positron/issues/3302)\] Data Explorer: you can search for text and numbers across all columns.
- \[[\#15877](https://github.com/posit-dev/positron/issues/15877)\] Data Explorer: the **Include current filters and sorts** option in Import Data is no longer experimental.
- \[[\#16368](https://github.com/posit-dev/positron/issues/16368)\] MCP: the Positron MCP server runs commands through two tools, one for read-only commands and one for commands that can change state. Agents can ask before they run the second kind.
- \[[\#17133](https://github.com/posit-dev/positron/issues/17133)\] MCP: *Positron MCP: Add to Coding Agent* can set up Antigravity CLI.
- \[[\#17538](https://github.com/posit-dev/positron/issues/17538)\] MCP: when an agent sandbox blocks direct connections, agents can reach the Positron MCP server through a local HTTP proxy.
- \[[\#8912](https://github.com/posit-dev/positron/issues/8912)\] Console: the [`console.tabs.enabled`](positron://settings/console.tabs.enabled) setting and the *Console: Show Tabs* and *Console: Hide Tabs* commands show or hide the console tab list. While the list is hidden, a dropdown in the Console title switches consoles.
- \[[\#12444](https://github.com/posit-dev/positron/issues/12444)\] Console: as you type, the Console suggests code from your history and open files as inline text. Press Tab to accept a suggestion. Use [`console.inlineSuggestions`](positron://settings/console.inlineSuggestions) to change where suggestions come from or to turn them off.
- \[[\#17491](https://github.com/posit-dev/positron/issues/17491)\] SQL: SQL support in `.sql` files and Quarto SQL cells is on by default. To turn it off, use the [`sql.enabled`](positron://settings/sql.enabled) setting.
- \[[\#17114](https://github.com/posit-dev/positron/issues/17114)\] SQL: SQL and ggsql cells in Quarto documents get completions, hover, and diagnostics from the database in their `-- @connect:` line. `{sql}` cells run in ggsql, like `{ggsql}` cells.
- \[[\#17204](https://github.com/posit-dev/positron/issues/17204)\] SQL: in SQL files, Alt+Enter runs the statement at the cursor and does not move the cursor. The shortcuts to run to or from the current line run the statements above or below the cursor.
- \[[\#16634](https://github.com/posit-dev/positron/issues/16634)\] Packages: the Packages pane labels packages that ship with Positron, such as the ipykernel dependencies for Python. It also explains how they relate to the copy in your environment.
- \[[\#12927](https://github.com/posit-dev/positron/issues/12927)\] Packages: you can select more than one package in the Packages pane to update or uninstall them together.
- \[[\#579](https://github.com/posit-dev/positron/issues/579)\] Kernel supervisor: when a kernel fails to start, the Supervisor output channel shows the launch command, working directory, and environment. Positron hides each value unless it knows that the value is safe.
- \[[\#11543](https://github.com/posit-dev/positron/issues/11543)\] Workbench: you can connect to Azure Database for PostgreSQL with your Microsoft Entra ID credentials, managed by Workbench.
- \[[\#17129](https://github.com/posit-dev/positron/issues/17129)\] Workbench: Data Connections can connect ggsql to Snowflake and Databricks with Workbench managed credentials.
- \[[\#16139](https://github.com/posit-dev/positron/issues/16139)\] Workbench: Workbench includes the File Navigator extension. It shows the files in a directory, like the Files pane in RStudio, and it can go to directories outside the workspace.
- \[[\#17586](https://github.com/posit-dev/positron/issues/17586)\] Help: the **Help** menu and the Help pane home page link to Positron courses on Posit Academy.
- \[[\#16066](https://github.com/posit-dev/positron/issues/16066)\] Explorer: the context menu in the Explorer has **Open with Default Application**.
- \[[\#17184](https://github.com/posit-dev/positron/issues/17184)\] Object Explorer: the Name and Type columns size to fit their contents and the width of the editor.
- \[[\#14220](https://github.com/posit-dev/positron/issues/14220)\] New Folder: the New Folder Flow has a **Generate with AI** field. Describe your project, and Posit Assistant starts a chat with that request when the new folder opens.

#### Bug fixes

- \[[\#16089](https://github.com/posit-dev/positron/issues/16089)\] Assistant: when you stop a response, Posit Assistant removes its code from the console queue if the code has not started. Before, the code waited and then ran later.
- \[[\#11667](https://github.com/posit-dev/positron/issues/11667)\] Assistant: an object that the database cannot list no longer stops Posit Assistant from reading the rest of a schema. An example is a foreign catalog that is not available.
- \[[\#17464](https://github.com/posit-dev/positron/issues/17464)\] Assistant: the local Positron docs for AI features install on Windows.
- \[[\#17245](https://github.com/posit-dev/positron/issues/17245)\] Plots: after you remove a plot, the toolbar and navigation in the Plots pane act on the correct plot.
- \[[\#15986](https://github.com/posit-dev/positron/issues/15986)\] Plots: the zoom dropdown updates after you choose a zoom level for the only plot.
- \[[\#8049](https://github.com/posit-dev/positron/issues/8049)\] Plots: the Plots pane shows a short message instead of an error dialog when a plot cannot render at a small size.
- \[[\#17374](https://github.com/posit-dev/positron/issues/17374)\] Plots: when you pick **Intrinsic** for a plot in an editor tab, other plots no longer change size and no error dialog shows. An editor tab also keeps its plot size after a window reload.
- \[[\#17039](https://github.com/posit-dev/positron/issues/17039)\] R: on Windows and Linux, text, point symbols, and line widths in R plots have the same size as in RStudio and on macOS.
- \[[\#12138](https://github.com/posit-dev/positron/issues/12138)\] R: in the Console, `dev.size()`, `par("din")`, and grid report the size of the Plots pane, so a base `legend()` drawn after a resize fits its text.
- \[[\#7680](https://github.com/posit-dev/positron/issues/7680)\] R: the Plots pane shows the complete plot when R waits for input, for example at a `readline()`, `menu()`, or `devAskNewPage()` prompt.
- \[[\#15260](https://github.com/posit-dev/positron/issues/15260)\] R: plots in Quarto inline output and notebooks use the default figure size of 7 x 5 in, instead of the width of the editor.
- \[[\#17279](https://github.com/posit-dev/positron/issues/17279)\] R: on R 4.6.2, R code no longer fails with `REFCNT on locked WRAPPER data increased to 2` when the Variables pane is open.
- \[[\#17206](https://github.com/posit-dev/positron/issues/17206)\] R: on Windows, R can read and write files with paths longer than 260 characters when long paths are on in the registry.
- \[[\#16965](https://github.com/posit-dev/positron/issues/16965)\] R: the check for missing R packages no longer blocks the Console when a package repository is slow or not available. It also no longer reports packages in code that is commented out.
- \[[\#16121](https://github.com/posit-dev/positron/issues/16121)\] R: the function signature dialog in the editor also closes when you run code. Before, it stayed open until the R code finished.
- \[[\#17421](https://github.com/posit-dev/positron/pull/17421)\] R: a late reply to an interrupted `readline()` or `file.choose()` no longer becomes the answer to the next prompt.
- \[[\#14592](https://github.com/posit-dev/positron/issues/14592)\] R: in an R package, the test explorer no longer shows Debug and Coverage actions that do nothing. The **Test Results** area shows the R test run, not an empty Python test run.
- \[[\#14667](https://github.com/posit-dev/positron/issues/14667)\] R: in an R package, the test explorer no longer turns run actions into debug actions that do nothing when you hold Alt/Option.
- \[[\#11519](https://github.com/posit-dev/positron/issues/11519)\] Python: plots show in the Plots pane while a loop runs, instead of all at once at the end.
- \[[\#14207](https://github.com/posit-dev/positron/issues/14207)\] Python: when you run `plt.show()` many times in a session, the Plots pane no longer slows down.
- \[[\#7591](https://github.com/posit-dev/positron/issues/7591)\] Python: when you run a second script, its plot no longer draws on top of the plot from the previous script.
- \[[\#11248](https://github.com/posit-dev/positron/issues/11248)\] Python: HoloViews and hvplot plots that use the matplotlib backend show in the Plots pane instead of inline in the Console.
- \[[\#4892](https://github.com/posit-dev/positron/issues/4892)\] Python: Altair charts with a container height fill the Plots pane.
- \[[\#4256](https://github.com/posit-dev/positron/issues/4256)\] Python: ipywidgets `Output` content shows in the Console when code writes it before the widget shows. This includes leafmap linked maps, legends, and colorbars.
- \[[\#5247](https://github.com/posit-dev/positron/issues/5247)\] Python: the Help pane shows docstring parameters with more than one name, such as `X, Y`, and removes raw Sphinx roles such as `:rc:`.
- \[[\#15046](https://github.com/posit-dev/positron/issues/15046)\] Python: the Python Kernel output no longer shows a `SystemExit` traceback when the interpreter restarts.
- \[[\#16343](https://github.com/posit-dev/positron/issues/16343)\] Python: uv environment creation follows your uv configuration, for example `python-preference = "only-system"`.
- \[[\#17584](https://github.com/posit-dev/positron/issues/17584)\] Python: Positron offers to restore a `uv.lock` environment in a workspace with no `.venv`, also when you have another Python interpreter selected.
- \[[\#16709](https://github.com/posit-dev/positron/issues/16709)\] Data Connections: when Data Connections is enabled, R and Python database connections stay open.
- \[[\#16815](https://github.com/posit-dev/positron/issues/16815)\] Data Connections: the error for a row that is no longer valid tells you to refresh the connection.
- \[[\#9323](https://github.com/posit-dev/positron/issues/9323)\] Viewer: the Viewer no longer shows the previous page under a new one.
- \[[\#17112](https://github.com/posit-dev/positron/issues/17112)\] Viewer: after you enter a URL, **Reload** and **Back** act on the page that you can see.
- \[[\#17113](https://github.com/posit-dev/positron/issues/17113)\] Viewer: when you enter a URL that the Viewer cannot show, the old page no longer stays on screen without a response.
- \[[\#17190](https://github.com/posit-dev/positron/issues/17190)\] Viewer: the URL bar updates when an app changes its URL without a page load, as with routers in Shiny, Dash, and Streamlit.
- \[[\#17637](https://github.com/posit-dev/positron/issues/17637)\] Viewer: marimo 0.26.0 apps load in the Viewer on Positron Server and Workbench.
- \[[\#17445](https://github.com/posit-dev/positron/pull/17445)\] Viewer: when you use Positron in a browser, apps that check the origin of WebSocket connections, such as Socket.IO apps, connect instead of being refused.
- \[[\#16999](https://github.com/posit-dev/positron/issues/16999)\] Interpreter: a Python console that you end with `exit()` no longer becomes the “last used” interpreter when it comes to the front.
- \[[\#17021](https://github.com/posit-dev/positron/issues/17021)\] Interpreter: the session picker no longer lists environments of other projects in your home folder.
- \[[\#16861](https://github.com/posit-dev/positron/issues/16861)\] Interpreter: a Python environment that you create in a workspace with a symlink in its path shows once in the session picker. **Use Existing** focuses the running console.
- \[[\#17025](https://github.com/posit-dev/positron/issues/17025)\] Interpreter: the interpreter picker no longer suggests that you create a Python environment when a named global environment, such as a named conda environment, exists.
- \[[\#17071](https://github.com/posit-dev/positron/issues/17071)\] Interpreter: interpreter definition variants show the Python or R version in the session picker.
- \[[\#15544](https://github.com/posit-dev/positron/issues/15544)\] Quarto: inline output shows the complete R plot when later calls add to it, for example `points()`, `abline()`, or more `par(mfrow)` panels.
- \[[\#17240](https://github.com/posit-dev/positron/issues/17240)\] Quarto: in inline output and Jupyter notebooks, an R plot page shows all of its layers when the same statement starts another page. An example is `plot()` on a gof object from the ergm package.
- \[[\#16014](https://github.com/posit-dev/positron/issues/16014)\] Quarto: chunks that run with inline output send a correct code location to R, so the R kernel log no longer shows code location errors.
- \[[\#17509](https://github.com/posit-dev/positron/issues/17509)\] Quarto: the inline output setting explains that each document runs in its own session, like a Jupyter notebook.
- \[[\#17401](https://github.com/posit-dev/positron/pull/17401)\] Quarto: a cell with incomplete code no longer hangs in the Console, and a cell that cannot run, such as a diagram, no longer shows an error.
- \[[\#17761](https://github.com/posit-dev/positron/issues/17761)\] Quarto: an R cell with a `fig-width` or `fig-height` that is not a number, such as `6in`, runs in inline output at the default size. Before, the cell did not run.
- \[[\#17389](https://github.com/posit-dev/positron/issues/17389)\] Notebooks: when you select the kernel group of an extension, such as marimo, in the notebook kernel picker, you can select a kernel from that extension.
- \[[\#17268](https://github.com/posit-dev/positron/issues/17268)\] Data Explorer: the Data Explorer can open `.xlsx` files on Windows ARM64.
- \[[\#11063](https://github.com/posit-dev/positron/issues/11063)\] Data Explorer: on Windows and Linux, Shift+mouse wheel scrolls horizontally in the Data Explorer and over notebook and Quarto outputs.
- \[[\#17724](https://github.com/posit-dev/positron/pull/17724)\] Data Explorer: the code snippet that shows when you preview a Snowflake table is correct.
- \[[\#17217](https://github.com/posit-dev/positron/issues/17217)\] MCP: on Windows, Claude Code finds the Positron MCP server after you add it with *Positron MCP: Add to Coding Agent* or the MCP setting.
- \[[\#17558](https://github.com/posit-dev/positron/issues/17558)\] MCP: the setup of the Positron MCP server for Claude Code works when only the Claude Code extension is installed.
- \[[\#17701](https://github.com/posit-dev/positron/issues/17701)\] MCP: clients that use MCP revision 2026-07-28, such as Codex 0.174, can connect to Positron.
- \[[\#17758](https://github.com/posit-dev/positron/pull/17758)\] MCP: when an agent cannot reach Positron, the error from the MCP bridge gives the reason.
- \[[\#17041](https://github.com/posit-dev/positron/issues/17041)\] Console: a console restart no longer waits for another console of the same interpreter to start. A notebook no longer gets a second kernel when its kernel restarts after a crash at the same time as a cell starts a kernel.
- \[[\#17137](https://github.com/posit-dev/positron/issues/17137)\] Console: the input prompt for `readline()` and `Y/n` confirmations no longer disappears after a few minutes.
- \[[\#17463](https://github.com/posit-dev/positron/pull/17463)\] Console: when you use Positron in a browser, the Console and Variables panes scroll natively with the mouse wheel and touchpad, including Shift+wheel horizontal scrolls.
- \[[\#17657](https://github.com/posit-dev/positron/issues/17657)\] Console: when you press Shift or another modifier key alone, the Console no longer scrolls to the bottom.
- \[[\#17730](https://github.com/posit-dev/positron/issues/17730)\] Console: when a Shiny console is active, **+** starts a console with the name of the runtime, such as “R 4.6.1”, not a second “Shiny” console.
- \[[\#17204](https://github.com/posit-dev/positron/issues/17204)\] SQL: when you run a selection of several SQL statements, each statement runs on its own. It no longer fails with SQLite connections or shows only the last result with DuckDB.
- \[[\#17108](https://github.com/posit-dev/positron/issues/17108)\] SQL: read-only DuckDB connections open read-only in ggsql, so a `.sql` file can run against a database that is open in the Data Connections pane. This needs a ggsql release newer than 0.5.2. For a DuckDB file lock conflict, the error tells you how to resolve it.
- \[[\#13915](https://github.com/posit-dev/positron/issues/13915)\] Packages: package operations no longer cover the Console with a progress notification, unless they take more than 10 seconds.
- \[[\#16634](https://github.com/posit-dev/positron/issues/16634)\] Packages: the Packages pane no longer offers to uninstall packages that ship with Positron, and no longer marks them “(latest)”. With automatic `requirements.txt` updates on, when you uninstall a package that Positron also bundles, its line is commented out.
- \[[\#17165](https://github.com/posit-dev/positron/pull/17165)\] Packages: the buttons in the Packages pane have tooltips.
- \[[\#11674](https://github.com/posit-dev/positron/issues/11674)\] Kernel supervisor: when the kernel supervisor cannot start because the `PATH` for terminals is not correct, the error tells you to look at `PATH` and the `terminal.integrated.env` settings.
- \[[\#17606](https://github.com/posit-dev/positron/issues/17606)\] Kernel supervisor: when Positron loses the connection to a kernel, the error message gives the reason.
- \[[\#17536](https://github.com/posit-dev/positron/pull/17536)\] Kernel supervisor: the kernel supervisor log has less detail by default. Its files are in a folder for each session, and Positron removes them on exit.
- \[[\#16907](https://github.com/posit-dev/positron/issues/16907)\] Help: when an interpreter session restarts or exits, its help proxy servers stop and its old Help pages leave the history.
- \[[\#15641](https://github.com/posit-dev/positron/issues/15641)\] Welcome: the Environment Setup checks on the Welcome page show a title that matches each result, and explain what is wrong and what to do.
- \[[\#17307](https://github.com/posit-dev/positron/pull/17307)\] Welcome: the “Not checked” icon in the Environment Setup card is easier to see in light themes.
- \[[\#15367](https://github.com/posit-dev/positron/issues/15367)\] Remote: Positron reconnects to running sessions after a remote host disconnects (thanks, @leeschmalz).
- \[[\#17410](https://github.com/posit-dev/positron/issues/17410)\] Remote SSH: Remote SSH no longer shows the name of the previous host when a connection to a different host fails.
- \[[\#17611](https://github.com/posit-dev/positron/issues/17611)\] WSL: the `positron` command in WSL downloads the server from the correct path for release builds.
- \[[\#3932](https://github.com/posit-dev/positron/issues/3932)\] Windows: the Windows zip in portable mode keeps its logs in the portable folder, not the user profile. Its update check works and offers the new zip as a download.
- \[[\#17269](https://github.com/posit-dev/positron/pull/17269)\] Editor: in a split editor, **Move into New Window** in the editor action bar moves the tab from the group that you clicked, not the active group.
- \[[\#17786](https://github.com/posit-dev/positron/pull/17786)\] Settings: the Settings editor no longer shows the Chat category, because its settings have no effect in Positron. The MCP settings are under **Features \> MCP**.
- \[[\#17100](https://github.com/posit-dev/positron/issues/17100)\] Extensions: bundled extensions, such as Shiny and Air, no longer replace a newer installed version on the first launch of a new release.
- \[[\#17559](https://github.com/posit-dev/positron/pull/17559)\] Security: updated the bundled JavaScript debugger and the workspace trust rules for settings to fix CVE-2026-70094.

#### Dependencies

- Updated `code-oss` upstream to v1.143.0.
