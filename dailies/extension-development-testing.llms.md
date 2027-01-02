# Testing Extensions

Test your Positron extension. Run integration tests against the live Positron API locally and in continuous integration with GitHub Actions.

These resources can help you test an extension that you [develop for Positron](extension-development.llms.md):

- The [Positron extension template](https://github.com/posit-dev/positron-extension-template) has simple testing infrastructure setup for you that can be extended to fit your extension’s needs.
- The [Positron showcase extension](https://github.com/posit-dev/positron-api-showcase) has a more fleshed out testing implementation.
- Refer to the [VS Code testing docs](https://code.visualstudio.com/api/working-with-extensions/testing-extension) for more information.

## Testing against the Positron API in CI

You can run extension-host integration tests against the live `positron.*` API in continuous integration (CI) without building Positron from source. The [`@posit-dev/positron-test-electron`](https://github.com/posit-dev/positron-test-electron) package downloads a real Positron build (daily or stable) and runs your test suite against it, the same way [`@vscode/test-electron`](https://code.visualstudio.com/api/working-with-extensions/testing-extension) works for VS Code.

Start with the sample [GitHub Actions workflow](https://github.com/posit-dev/positron-extension-template/blob/main/.github/workflows/positron-api-tests.yaml) in the [Positron extension template](https://github.com/posit-dev/positron-extension-template). It runs your Positron API tests on every push and pull request. The workflow checks out your extension, sets up Node.js, installs dependencies with `npm ci`, and uses the [`posit-dev/setup-positron`](https://github.com/posit-dev/setup-positron) action to run your tests against a Positron build. Copy this workflow into your extension to get CI coverage with minimal setup.

The test script in the template builds on `@posit-dev/positron-test-electron`, which you can also call directly for more control. Install it as a development dependency:

``` bash
npm install --save-dev @posit-dev/positron-test-electron
```

Run your test suite programmatically:

``` typescript
import * as path from 'path';
import { runTests } from '@posit-dev/positron-test-electron';

async function main() {
    const code = await runTests({
        channel: 'daily',
        extensionDevelopmentPath: path.resolve(__dirname, '../../'),
        extensionTestsPath: path.resolve(__dirname, './suite/index.js'),
    });
    process.exit(code);
}

main();
```

Or run it from the command line:

``` bash
npx positron-test-electron \
    --channel daily \
    --extension-development-path . \
    --extension-tests-path ./out/test/index.js
```

Set `channel` to `daily` to test against upcoming changes, or `stable` to test against released builds. You can also pin a specific `version`, such as `2026.08.0-365`. The package supports macOS, Windows, and Linux.
