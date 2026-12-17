# Interpreter Sessions

Learn what an interpreter session is in Positron, how to start one, and which parts of Positron use the active session.

When you run Python or R code in Positron, the code runs in a session. A session is a running instance of a language, for example Python 3.13 or R 4.5. Positron calls the Python or R program an *interpreter*, so these are also called interpreter sessions. The session holds your variables, the packages you imported or loaded, and other state. When you run a line from a script or type code in the **Console**, Positron sends that code to a session for that language.

## Start a session

Positron often starts a session for you when you open a folder. For more information, see [Interpreter startup](interpreter-startup.llms.md).

To start a session yourself, click the **Interpreter picker** in the top right of the window. The picker shows the name of the active session.

[![Positron with a red box around the Interpreter picker in the top right. Python is the active session. The Console lists a Python and an R session.](images/active-interpreter-session.png)](images/active-interpreter-session.png "The Interpreter picker, in the top right of the window")

The Interpreter picker, in the top right of the window

The menu lists the sessions that are running. Select **New Console Session**, and then select an interpreter.

[![Positron with the Interpreter picker open. A red box marks New Console Session, below the running Python and R sessions.](images/console-session-picker.png)](images/console-session-picker.png "The Interpreter picker, open to show the running sessions")

The Interpreter picker, open to show the running sessions

> **NOTE:**
>
> The interpreters in the **New Console Session** list are like the kernels you choose from in Jupyter, and a session is like a running kernel. Restarting a session is like restarting a kernel.

Positron finds the Python and R installations on your computer. If an interpreter that you expect is not in the list, see [Python installations](python-installations.llms.md) or [R installations](r-installations.llms.md).

For other ways to start a console session, see [Create a console session](managing-interpreters.llms.md#create-a-console-session).

## How Positron uses the active session

One session at a time is the active session. The **Interpreter picker** shows its name, and many components of Positron use the active session:

- You can execute code interactively in the **Console** for the active console session.
- The [**Variables** pane](variables-pane.llms.md) displays the variables in the active session.
- The [**Packages** pane](packages-pane.llms.md) lists the packages in the active session.
- The [**Help** pane](help-pane.llms.md) gets documentation from the active session, so it shows help only for the packages installed in that session’s environment.
- Code completions and diagnostics in the editor come from the active console session, so they reflect the packages and variables in that session.
- New terminals use the environment of the active console session, such as its Python virtual environment or its R version.

The [**Plots** pane](plots-pane.llms.md) is different. It keeps the plots from all sessions in one history, and it shows which session made each plot. The database connections that your code opens also stay in the [**Data Connections** view](data-connections.llms.md), whichever session is active.

[![Positron after a Python script ran. Red boxes mark the Interpreter picker, Console, Variables pane, and the session label on the plot.](images/console-session-linked-panes.png)](images/console-session-linked-panes.png "A Python session drives the Console and the Variables pane, and the Plots pane labels the plot with its session")

A Python session drives the Console and the Variables pane, and the Plots pane labels the plot with its session

When you select a notebook or a Quarto document with [inline output](quarto-inline-output.llms.md), the session for that document becomes the active session. When you go back to a script, the last console session that you used becomes active again.

## Use more than one session

You can run more than one session at the same time. For example, you can run Python and R together, or two versions of Python. To make a different session active, select it in the **Interpreter picker** or in the session list in the **Console** pane. For more information, see [Change the active interpreter session](managing-interpreters.llms.md#change-the-active-interpreter-session).

When you run more than one session for the same language, check which session is active before you run code.

> **NOTE:**
>
> In Jupyter, each notebook has its own kernel, and you see the state of a kernel only in its notebook. Positron also gives each notebook its own session. Positron additionally has console sessions, which do not belong to one document. When you run code from a script, it runs in a console session.
>
> While you work in a notebook, the **Variables** pane and the other panes show the state of that notebook’s session. While you work in a script, they show the state of a console session.

To check session status, or to restart, rename, or delete a session, see [Managing Interpreters](managing-interpreters.llms.md).
