# Extension Examples

Examples of the Positron API for extension developers. Preview web pages, run code in the Console, stream output, add links to Console output, and add data connection drivers.

These examples show how to use Positron features in an extension. To set up an extension first, see [Extension Development](extension-development.llms.md).

The examples use the `vscode` module and the `tryAcquirePositronApi()` function. Import both at the top of your extension script:

``` typescript
import * as vscode from 'vscode';
import { tryAcquirePositronApi } from '@posit-dev/positron';
```

> **NOTE:**
>
> Prefer to look at examples in a full extension context? Check out the [Positron API showcase extension.](https://github.com/posit-dev/positron-api-showcase)

## Display a web page

``` typescript
const disposable = vscode.commands.registerCommand('myExtension.showWebPage', () => {
    const positron = tryAcquirePositronApi();
    if (positron) {
        const url = vscode.Uri.parse('https://example.com');
        positron.window.previewUrl(url);
    }
});
```

Add this command to your package.json:

``` json
{
    "command": "myExtension.showWebPage",
    "title": "Show Web Page"
}
```

## Run code in the Console

Execute code in the active Python or R session:

``` typescript
const disposable = vscode.commands.registerCommand('myExtension.runCode', () => {
    const positron = tryAcquirePositronApi();
    if (positron) {
        // Run Python code
        positron.runtime.executeCode('python', 'print("Hello from extension!")', true);
        
        // Or run R code
        // positron.runtime.executeCode('r', 'print("Hello from R")', true);
    }
});
```

The third parameter (`true`) means the code appears in the console history.

> **IMPORTANT:**
>
> The `executeCode` API should be used with caution because R and Python both have the ability to run arbitrary code with the user’s full permissions.
>
> Avoid building code strings from untrusted inputs, including those under indirect control (e.g., filenames). If you must incorporate untrusted strings into the code string, ensure that they are escaped properly.

## Stream output with observers

Capture and process output from long-running computations as they execute:

``` typescript
export async function runLongTask(code: string) {
  const positron = tryAcquirePositronApi();
  if (!positron) return;

  // Create an observer to handle output events
  const observer = {
    onStarted: () => vscode.window.showInformationMessage("Analysis started"),
    onOutput: (message) => {
      // Process output chunks as they arrive
      console.log("Output:", message.text || message);
    },
    onError: (error) => {
      console.error("Runtime error:", error);
      vscode.window.showErrorMessage(`Error: ${error.message}`);
    },
    onFinished: () => vscode.window.showInformationMessage("Analysis complete"),
  };

  // Execute code with streaming output
  await positron.runtime.executeCode(
    "python",
    code,
    true,    // show in console
    false,   // not an evaluation
    undefined,
    undefined,
    observer
  );
}
```

Use observers to process output progressively without blocking the UI. This approach works especially well for monitoring long-running analyses or streaming results.

## Add links to Console output

A Console link provider makes parts of the Console output into clickable links. It works like a [terminal link provider](https://code.visualstudio.com/api/references/vscode-api#TerminalLinkProvider) in VS Code. Use it when your extension knows what some text in the output refers to, such as a file, a function definition, or a step in a pipeline.

This example does not run inside a command. Instead, register the provider when your extension activates. Add `onStartupFinished` to `activationEvents` in your `package.json`, so that Positron activates your extension without a command:

``` json
"activationEvents": ["onStartupFinished"]
```

Then register the provider in your `activate()` function:

``` typescript
export function activate(context: vscode.ExtensionContext) {
    const positron = tryAcquirePositronApi();
    if (!positron) {
        return;
    }

    // Matches text such as `R/analysis.R:12`. For simplicity, this example assumes that
    // paths are relative to the workspace folder.
    const fileLocation = /([\w./-]+\.R):(\d+)/g;

    const disposable = positron.window.registerConsoleLinkProvider('r', {
        provideConsoleLinks(consoleLine, token) {
            const folder = vscode.workspace.workspaceFolders?.[0];
            if (!folder) {
                return [];
            }
            return [...consoleLine.line.matchAll(fileLocation)].map(match => ({
                startIndex: match.index,
                length: match[0].length,
                target: vscode.Uri.joinPath(folder.uri, match[1]),
                line: Number(match[2]),
                tooltip: `Open ${match[1]}`,
            }));
        }
    });
    context.subscriptions.push(disposable);
}
```

Positron asks your provider about a line of output when the user moves the mouse pointer over it. The `consoleLine` argument has the text of the line (`line`), without color or formatting codes. It also has the `sessionId` and `languageId` of the session that wrote the line. The provider returns the links in that line:

- `startIndex` and `length` give the range of the link in `line`. Both count UTF-16 code units, like JavaScript string indexes.
- `target` is the Uniform Resource Identifier (URI) to open when the user clicks the link. Note that Positron does not run `command:` URIs.
- `line` and `column` are optional, 1-based positions to reveal in `target`. Positron ignores `column` if you do not also set `line`. Use them only for targets that open in an editor, because `line` replaces any fragment (`#...`) that `target` has.
- `tooltip` is optional text to show when the user points to or focuses the link.

A link keeps the color of its text, like a link in the terminal. It shows an underline when the user points to it or focuses it.

More details about how Positron uses your provider

- The first argument to `registerConsoleLinkProvider()` is a language ID, such as `r` or `python`. Register a provider once for each language that it supports.
- Positron asks about lines of standard output, standard error, and output messages. It does not ask about error messages, tracebacks, empty lines, or lines longer than 4096 UTF-16 code units.
- Positron asks about each line once. It asks again the next time the user points to the line if the text of the line changes, such as a progress bar that rewrites its line. It also asks again after an extension registers or removes a provider.
- Positron cancels a request when the output leaves the Console, or when an extension registers or removes a provider. Check `token.isCancellationRequested` in long-running work.
- Positron shortens a link that runs past the end of the line, and drops a link that starts outside it. When links overlap, Positron keeps the one that starts first. A link never replaces a hyperlink that the output already has. Positron also drops a link that overlaps a web address (`http` or `https`) in the line, because Positron already makes those clickable.

## Add a data connection driver

A data connection driver adds a data source to [Data Connections](data-connections.llms.md). This example registers a mock driver that has two tables and does not need a real database.

Add this activation event to your `package.json`, so that Positron activates your extension when it needs the list of drivers:

``` json
"activationEvents": ["onView:workbench.panel.positronDataConnections"]
```

Then register the driver in your `activate()` function:

``` typescript
export function activate(context: vscode.ExtensionContext) {
    const positron = tryAcquirePositronApi();
    if (!positron) {
        return;
    }

    // The tables and columns in the mock database.
    const tables = {
        users: ['id', 'name'],
        orders: ['id', 'user_id', 'total'],
    };

    const disposable = positron.dataConnections.registerDriver({
        id: 'my-extension-mockdb',
        name: 'Mock Database',
        description: 'Connect to a mock database',
        iconSvg: '<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 16 16"><circle cx="8" cy="8" r="7" fill="steelblue"/></svg>',
        supportedLanguageIds: [],
        mechanisms: [{
            id: 'name',
            label: 'Database Name',
            description: 'Connect with a database name',
            parameters: [{
                id: 'database',
                label: 'Database Name',
                type: positron.DataConnectionParameterType.String,
                required: true,
            }],
        }],
        connect: async (mechanismId, parameters) => {
            // Use `parameters.database` to open a real connection here.
            let connected = true;
            return {
                isReadOnly: async () => true,
                isConnected: async () => connected,
                disconnect: async () => { connected = false; },
                getChildren: async () => Object.entries(tables).map(([table, columns]) => ({
                    name: table,
                    kind: positron.DataConnectionNodeKind.Table,
                    getChildren: async () => columns.map(column => ({
                        name: column,
                        kind: positron.DataConnectionNodeKind.Field,
                    })),
                })),
            };
        },
    });
    context.subscriptions.push(disposable);
}
```

To try the driver, open the **Data Connections** view and select **Add Connection**. After you save the connection, expand it to see the tables.

- `mechanisms` lists the ways to connect, such as a password or a connection string. Positron makes a form from the `parameters` of each one. For passwords and tokens, use a parameter with `secret: true`, so that Positron keeps the value in secret storage.
- `connect()` receives the values from the form and returns the connection. If the connection fails, throw an error.
- `getChildren()` returns the items to show in the tree. Positron calls it when the user expands a connection or an item.

A driver can also open a table in the Data Explorer with `preview()`, or generate Python and R code with `generateConnectionCode()`. For a complete driver, see the [SQLite driver](https://github.com/posit-dev/positron/tree/main/extensions/positron-data-driver-sqlite) in the Positron repository.
