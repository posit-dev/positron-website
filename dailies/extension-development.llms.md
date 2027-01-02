# Extension Development

Build VS Code-compatible extensions for Positron. Create custom tools using TypeScript, Node.js, and the @posit-dev/positron npm package.

Positron is compatible with VS Code extensions so you can create extensions [as you would for VS Code](https://code.visualstudio.com/api/get-started/your-first-extension). You can use Positron to develop your extension and run it in a new **Extension Development Host** window.

## Prerequisites

To follow these docs and run the examples, you’ll need:

- Basic familiarity with TypeScript/JavaScript and npm
- An up-to-date version of Positron installed
- Node.js (version 18 or greater)

These docs use the [@posit-dev/positron](https://www.npmjs.com/package/@posit-dev/positron) npm package for type safety and IntelliSense.

The easiest way to follow along is to download the [Positron extension template](https://github.com/posit-dev/positron-extension-template) and add the examples to it as needed.

For more comprehensive setup instructions see the [VS Code documentation on developing an extension.](https://code.visualstudio.com/api/get-started/your-first-extension)

## What can you build?

The Positron API provides access to Positron-specific features like running code in active Python or R sessions, utilizing Positron’s preview pane, or contributing new database connections.

The following are the different sections of the API and how they’re used.

| Namespace | Typical use case |
|----|----|
| `positron.window` | [Preview URLs](extension-development-examples.llms.md#display-a-web-page) and HTML, monitor Console layout, [add links to Console output](extension-development-examples.llms.md#add-links-to-console-output) |
| `positron.runtime` | [Execute Python or R code](extension-development-examples.llms.md#run-code-in-the-console) in the active console, enumerate sessions, inspect variables |
| `positron.dataConnections` | [Add drivers](extension-development-examples.llms.md#add-a-data-connection-driver) for databases and other data sources to [Data Connections](data-connections.llms.md) |
| `positron.languages` | Provide statement range & help topic providers for new languages |
| `positron.methods` | Call low-level RPCs or show purpose-built dialogs |
| `positron.environment` | Inspect environment variable contributions from all installed extensions |

## Setting up your extension

The easiest way to start an extension is to use the [Positron extension template](https://github.com/posit-dev/positron-extension-template).

Alternatively, you can use VS Code’s [extension template system](https://code.visualstudio.com/api/get-started/your-first-extension) to scaffold out a plain VS Code extension and then add Positron functionality to that by installing the Positron npm package.

``` bash
npm install @posit-dev/positron
```

### Key files

There are two files that are critical when setting up your extension.

#### Extension script (`extension.ts`)

``` typescript
import * as vscode from 'vscode';
import { tryAcquirePositronApi } from '@posit-dev/positron';

export function activate(context: vscode.ExtensionContext) {
    // Register a command
    const disposable = vscode.commands.registerCommand('myExtension.helloWorld', () => {
        const positron = tryAcquirePositronApi();
        
        if (positron) {
            vscode.window.showInformationMessage('Hello from Positron!');
            // Use Positron features here
        } else {
            vscode.window.showInformationMessage('Hello from VS Code!');
        }
    });
    
    context.subscriptions.push(disposable);
}

export function deactivate() {}
```

The `activate()` function is run when your extension is [activated.](https://code.visualstudio.com/api/references/activation-events) It’s where you setup the code behind commands and other extension contributions.

#### Extension manifest (`package.json`)

``` json
{
    "name": "my-extension",
    "displayName": "My Extension",
    "version": "0.0.1",
    "engines": {
        "vscode": "^1.74.0"
    },
    "activationEvents": [],
    "main": "./out/extension.js",
    "contributes": {
        "commands": [
            {
                "command": "myExtension.helloWorld",
                "title": "Hello World"
            }
        ]
    },
    "dependencies": {
        "@posit-dev/positron": "^0.2.5"
    }
}
```

Your extension’s `package.json` file uses custom extension fields to declare what your extension contributes. It’s important to note that you need to add the contribution (in this case the command `myExtension.helloWorld`) to *both* the Typescript/Javascript code and the `package.json`.

Now users can run your command from the Command Palette via .

### Detecting Positron

You have two ways to detect if your extension is running in Positron:

#### Option 1: Context keys

Use the `isPositron` context key in your extension manifest for simple detection:

``` json
"commands": [
    {
        "category": "My Extension",
        "command": "myExtension.myCommand",
        "title": "My Extension Command",
        "enablement": "isPositron"
    }
]
```

This enables commands, keybindings, and menu items to be visible *only* in Positron.

#### Option 2: Positron API

Detect Positron in your code:

``` typescript
import { tryAcquirePositronApi } from '@posit-dev/positron';

const positron = tryAcquirePositronApi();
if (positron) {
    // Positron features are available with full type safety
}
```

Alternatively, if you just need to check but don’t need the API you can use `inPositron()`:

``` typescript
import { inPositron } from '@posit-dev/positron';

if (inPositron()) {
    // Behavior specific for Positron
}
```

## Examples

See [Extension Examples](extension-development-examples.llms.md) for code that you can add to your extension:

- [Display a web page](extension-development-examples.llms.md#display-a-web-page)
- [Run code in the Console](extension-development-examples.llms.md#run-code-in-the-console)
- [Stream output with observers](extension-development-examples.llms.md#stream-output-with-observers)
- [Add links to Console output](extension-development-examples.llms.md#add-links-to-console-output)
- [Add a data connection driver](extension-development-examples.llms.md#add-a-data-connection-driver)

## Best practices

### Performance

- Batch API calls when possible; use `getSessionVariables()` instead of multiple individual lookups.
- All API methods are asynchronous; always use `await` or handle promises appropriately.

### Testing

- See [Testing Extensions](extension-development-testing.llms.md) to test your extension against the Positron API, both locally and in continuous integration (CI).

### Resource management

- Clean up event listeners in your extension’s `deactivate()` function.
- Add disposables to `context.subscriptions` for automatic cleanup.

### Security

- Set `localResourceRoots` when creating webviews.
- Use content security policies for webviews that load external content.
- Never expose sensitive data in webview messages.

## Version compatibility

You can ensure your extension only activates in versions of Positron that you explicitly support by declaring a suitable version range in your `package.json`.

### Positron versioning

Positron follows a calendar versioning scheme, while VS Code uses semantic versioning. Because of this, common range operators such as the caret (`^`) behave differently on each platform:

- **VS Code**: `major.minor.patch`
  - A caret range stays within the current major version; `^1.74.0` expands to `>=1.74.0` and `<2.0.0`.
  - Stepping up to `2.0.0` can therefore introduce breaking changes.
- **Positron**: `YYYY.M.P` (year · month · patch)
  - Under calendar versioning, the caret simply means “this version or anything newer”; `^2025.6.0` translates to `>=2025.6.0` with no upper bound.
  - Entering a new year (`2026.x.x`) is *not* automatically breaking—always consult the release notes.

### Specifying Positron version requirements

Add a `positron` entry under the `engines` section of your `package.json` to declare the minimum build that your extension supports.

``` json
{
    "engines": {
        "vscode": "^1.74.0",    // VS Code 1.74.0 or later
        "positron": "^2025.6.0" // Positron 2025.6.0 or later
    }
}
```

### `@posit-dev/positron` versioning

You can check the [version compatibility table](https://github.com/posit-dev/positron-api-pkg?tab=readme-ov-file#version-compatibility) in the `@posit-dev/positron` package to check for any breaking changes you may need to be aware of.

## Next steps

### Resources

- Start quickly with the [Positron extension template](https://github.com/posit-dev/positron-extension-template).
- See more examples of the available API in the [showcase extension](https://github.com/posit-dev/positron-api-showcase).
- Complete type documentation is available on [npm](https://www.npmjs.com/package/@posit-dev/positron).
- Browse the source code of the [API package repository](https://github.com/posit-dev/positron-api-pkg).
- For inspiration, browse real-world extensions built with the Positron API, like [Julia for Positron](https://github.com/TidierOrg/positron-julia) and [Shiny](https://github.com/posit-dev/shiny-vscode).

### Get help

- Ask questions in [GitHub discussions](https://github.com/posit-dev/positron/discussions).
- File bugs in the [API repository](https://github.com/posit-dev/positron-api-pkg/issues).

> **NOTE:**
>
> Start with the extension template to get a working setup quickly. Then add features one at a time as you learn the API.
