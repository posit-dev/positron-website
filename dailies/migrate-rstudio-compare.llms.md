# Comparing RStudio and Positron features

Compare RStudio and Positron features side-by-side. Understand what each IDE offers, what they share, and the future of both IDEs.

## What is happening to RStudio?

Be assured that RStudio is **not going away**. RStudio is stable and actively supported, and there is no timeline to deprecate it. That being said, RStudio and Positron are at very different points in their respective lifecycles, which is relevant when making decisions about adoption. Positron is under much more active development, with a rapidly expanding set of features. RStudio development, on the other hand, is much more focused on bug fixes and product stability. Some work, such as [Posit Assistant](assistant.llms.md), is available in both IDEs.

## Features unique to Positron

Some features are available in Positron, but not in RStudio. If any of these features are very appealing to you, that is a reason to move some or perhaps all of your work to Positron.

- Easy access to [multiple R versions](r-installations.llms.md) and [multiple concurrent R sessions](managing-interpreters.llms.md). R runs separately from the IDE, so if R crashes, you can start a new session without restarting Positron.

- [Python as a first-class citizen](guide-python.llms.md), with support for data science workflows that is on par with R.

- [SQL support](guide-sql.llms.md), with completions and diagnostics from your connected database, and support for other languages via built-in language intelligence or extensions.

- An integrated [Data Explorer](data-explorer.llms.md) to sort, filter, and profile data frames in your R or Python sessions. It also opens data files directly, without loading them first, including CSV, Parquet, Excel, SAS, SPSS, and Stata files.

- An [Object Explorer](object-explorer.llms.md) for data that is not rectangular, such as lists and model fits. It can copy the code that gets to any item, such as `fit$coefficients[["wt"]]`.

- A [notebook editor](positron-notebook-editor.llms.md) for Jupyter notebooks (`.ipynb`) that works with R and Python.

- Security vulnerability flags for installed R and Python packages in the [**Packages** pane](packages-pane.llms.md).

- A built-in [Model Context Protocol (MCP) server](mcp-server.llms.md) so coding agents such as Claude Code, Codex, and Gemini CLI can work in your live R and Python sessions.

- Extensibility via a large marketplace of third-party [extensions](extensions.llms.md).

&nbsp;

- [Remote sessions](remote-ssh.llms.md), i.e., where the UI is local but the compute is elsewhere, and [Dev Containers](dev-containers.llms.md).

## Features in both IDEs

Many features that used to be unique to RStudio are in Positron too. If one of these kept you from trying Positron, take another look.

- [Inline output for Quarto](quarto-inline-output.llms.md) documents, similar to R Notebooks in RStudio.

- A [**Packages** pane](packages-pane.llms.md) to install, update, and remove packages, with support for pak and renv. Positron also offers to install packages that your code uses but you do not have.

- [Import Data](import-data.llms.md), which generates code to load a data file, and can run it for you.

- A **History** pane for your Console input.

- Many [RStudio addins](migrate-rstudio-settings-and-extensions.llms.md#extending-positron-yourself) via *R: Run RStudio Addin*, and `.Rmd` templates from your installed packages via *R: New R Markdown from Template*.

- [Breakpoints and debugging](guide-r-debugging.llms.md) for R scripts, packages, and Shiny apps.

- Profiler output from the profvis package, and background scripts run with `rstudioapi::jobRunScript()`.

- AI assistance with [Posit Assistant](assistant.llms.md).

## Features unique to RStudio

Some features are present in RStudio, but not in Positron. Some of these features might come to Positron later, but if any of these are dealbreakers for you, that is a reason for you to stick with RStudio.

- Saving and reloading workspace state when you restart R. Follow along for updates in [the GitHub issue](https://github.com/posit-dev/positron/issues/10936).

- Deeper support for the visual editor in Quarto and R Markdown documents.

- `.Rproj` project files and project-level options. Positron treats any folder as a project instead. Read more in [Migrating from RStudio: The Rproj File](migrate-rstudio-rproj.llms.md).

&nbsp;

- A free, open source server edition, RStudio Server. Positron can [connect to a remote server over Secure Shell (SSH)](remote-ssh.llms.md) from the desktop app, but running Positron itself on a server requires [Posit Workbench or an academic license](faqs.llms.md#how-can-i-use-positron-with-a-server).

> **NOTE:**
>
> It is worth pointing out that using Positron is not an all-or-nothing decision. It is entirely reasonable to use Positron in some projects and RStudio in others. Likewise, within a specific project, some tasks might feel easier in Positron and others in RStudio. There is nothing irreversible or exclusive about interacting with the files that constitute a project from one IDE versus another.
