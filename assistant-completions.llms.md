# Completions

Boost your productivity with AI code suggestions via Posit AI Next Edit Suggestions or GitHub Copilot completions. Inline suggestions support faster coding in Python, R, and more.

Code completions are text suggestions that appear inline as you type in an editor. These suggestions can be lines or blocks of code based on the context of what you’re writing. Other names for code completions include inline suggestions, ghost text, or inline completions.

> **IMPORTANT:**
>
> Completions come from Posit AI Pass or GitHub Copilot. For Posit AI Next Edit Suggestions (NES), [connect the Posit AI Pass provider](assistant-providers.llms.md). For GitHub Copilot, [sign in to GitHub in Positron](#enable-copilot).

## Using code completions

When code completions are available, ghost text appears in your editor as you type. The ghost text represents the suggested completion.

Interact with suggestions by:

- Pressing the TabTab key to accept the entire suggestion.
- Pressing to accept the suggestion word-by-word for a single-line suggestion, or line-by-line for multi-line suggestions.
- Pressing EscEsc or continuing to type to dismiss the suggestion.

### Commands

The following commands apply to both providers:

| Command | Description |
|----|----|
| *Snooze Inline Suggestions* | Pause inline suggestions temporarily for a specified duration. |
| *Cancel Snooze Inline Suggestions* | Resume snoozed inline suggestions immediately. |

### Settings

The following settings apply to both providers:

- [`positron.assistant.aiExcludes`](positron://settings/positron.assistant.aiExcludes): Files matching these patterns will not have their contents sent to AI providers for code completions or chat context.
- [`editor.inlineSuggest.minShowDelay`](positron://settings/editor.inlineSuggest.minShowDelay): Delay in milliseconds before showing inline suggestions. For example, setting this to `500` will show suggestions half a second after typing.
- [`editor.inlineSuggest.enabled`](positron://settings/editor.inlineSuggest.enabled): Set to `false` to turn off inline suggestions altogether, regardless of provider.

## Posit AI Next Edit Suggestions (NES)

When using Posit AI Pass as your completions provider, code completions take the form of Posit AI Next Edit Suggestions (NES), a preview feature. Posit AI NES proposes edits anywhere in the file, not just at the cursor. It responds to your recent changes, including insertions, deletions, and modifications to existing code.

Posit AI NES suggestions appear inline in the editor. You can accept, navigate, or dismiss them using the same keybindings as other code completions.

### Enable

Positron turns on Posit AI NES by default once you have [connected the Posit AI Pass provider](assistant-providers.llms.md). You do not need to change any other settings.

### Restrict to specific languages

Posit AI NES skips `plaintext`, `markdown`, and `scminput` unless you configure otherwise. Use the [`nextEditSuggestions.enabled`](positron://settings/nextEditSuggestions.enabled) setting to change which languages Posit AI NES applies to.

### Disable

To disable Posit AI NES, do any of the following:

- Sign out of Posit AI Pass in Positron via the Accounts menu or the *Accounts: Manage Accounts* command. This also affects chat and other features that rely on the account.
- Set [`nextEditSuggestions.enabled`](positron://settings/nextEditSuggestions.enabled) to `{ "*": false }` to disable Posit AI NES everywhere. To disable only some languages, set those entries to `false`.

To exclude specific files from Posit AI NES regardless of language, [use the shared `aiExcludes` setting](#shared-settings).

## GitHub Copilot

Positron includes the GitHub Copilot Completions extension, which gets suggestions from the GitHub Copilot Language Server. Suggestions appear in the editor and in notebook cells, but not in the Console.

Copilot can suggest ghost text at the cursor or propose an edit elsewhere in the file. These edits are GitHub Copilot Next Edit Suggestions, separate from [Posit AI NES](#posit-ai-nes). Copilot picks which kind of suggestion to show, and there is no setting to turn off one kind without the other. To learn more, visit the GitHub Copilot [inline suggestions](https://code.visualstudio.com/docs/copilot/ai-powered-suggestions#_getting-your-first-suggestions) documentation.

### Enable

GitHub Copilot completions are on by default and use your GitHub account in Positron. If you are already signed in to GitHub in Positron, for example to connect [GitHub Copilot Agent](assistant-providers.llms.md) in Posit Assistant, you do not need to do anything else.

If you are not signed in to GitHub, run *GitHub Copilot Completions: Sign In* from the Command Palette and sign in with an account that has access to GitHub Copilot.

If your GitHub account does not have access to GitHub Copilot, the status bar item tells you so.

If you [turned off Copilot completions in `providers.json`](#disable-copilot), turn them back on by removing the `copilot` entry from `providers.json` or setting its `enabled` to `true`. On Posit Workbench, your administrator might have turned off providers by default. Ask them to allow GitHub Copilot.

#### Let the language server sign in

By default, Copilot completions use the GitHub account from the Positron **Accounts** menu. To have the Copilot Language Server sign in to GitHub on its own instead, set [`copilotCompletions.signInMethod`](positron://settings/copilotCompletions.signInMethod) to `languageServer`. When you sign in, Positron copies a one-time code to your clipboard and asks you to continue in your browser.

> **WARNING:**
>
> With `languageServer`, the language server saves your GitHub token as plain text in `~/.config/github-copilot`, a folder that GitHub Copilot plugins in other editors also use. To keep it somewhere else, set [`copilotCompletions.configDirectory`](positron://settings/copilotCompletions.configDirectory) to an absolute path, and the language server uses a `github-copilot` folder inside it. If you use Positron in a browser or on a remote machine, set it in your **Remote** settings. The folder is on the machine where the language server runs.

### Disable

To turn off GitHub Copilot completions, do any of the following:

- Disable the GitHub Copilot Completions extension. In the Extensions view, search for `@builtin copilot`. Select the gear icon next to **GitHub Copilot Completions**, then select **Disable**.

- Add a `copilot` entry under `providers` in [`providers.json`](assistant-providers.llms.md#provider-configuration-file). To open the file, run *Open AI Provider Settings (JSON)*.

  ``` json
  {
    "providers": {
      "copilot": { "enabled": false }
    }
  }
  ```

  This only turns off completions. You stay signed in to GitHub, and GitHub Copilot Agent in Posit Assistant keeps working.

- Set [`ai.enabled`](positron://settings/ai.enabled) to `false`. This turns off every AI feature in Positron.

- Sign out of GitHub from the **Accounts** menu. This also signs you out of GitHub for Git and other features. If you set [`copilotCompletions.signInMethod`](positron://settings/copilotCompletions.signInMethod) to `languageServer`, select **Sign Out** from the status bar item’s menu instead.

To keep Positron from sending specific files to GitHub Copilot, add patterns to the shared [`aiExcludes`](#shared-settings) setting. For example, `*.qmd` and `*.md` keep Copilot out of Quarto and Markdown files. These files are also kept out of Posit AI NES and Posit Assistant chat context.

### Status bar item

Once you sign in, the **GitHub Copilot Completions** item appears on the right side of the status bar. It shows the current state of Copilot completions:

- The Copilot icon means you are signed in and completions are working.
- The Copilot warning icon means something went wrong, such as your account not having access to GitHub Copilot.
- A spinning icon means Copilot is busy.

Hold the pointer over the item to see your GitHub Copilot usage for the current period and when it resets.

Select the item to open a menu with these options:

- **Sign In**: Appears when you need to sign in again. If there is a problem, such as using up your quota, the menu shows an action for it instead, such as **Learn More**.
- **Manage GitHub Account**: Opens the Accounts list, where you can sign out of GitHub. If you set `copilotCompletions.signInMethod` to `languageServer`, this is **Sign Out** instead.
- **Restart Language Server**: Restarts the language server.
- **Show Log**: Opens the **GitHub Copilot Completions** log in the Output panel.

You can also run these actions from the Command Palette. Their commands start with *GitHub Copilot Completions*.

## Troubleshooting

If you are not receiving suggestions:

- Check that [`ai.enabled`](positron://settings/ai.enabled) is not set to `false`. When it is, Positron disables all AI features including code completions, regardless of other settings.
- For Posit AI NES, confirm you are signed in to Posit AI Pass in the [language model provider configuration](assistant-getting-started.llms.md#configure-a-language-model-provider), and check that [`nextEditSuggestions.enabled`](positron://settings/nextEditSuggestions.enabled) does not turn off the current language.
- For GitHub Copilot, check the [status bar item](#status-bar-item). If it shows a warning icon, hold the pointer over it to see what is wrong, or select **Show Log** from its menu. If there is no status bar item, check that you are signed in to GitHub in Positron, and that the `copilot` provider is not turned off in [`providers.json`](assistant-providers.llms.md#provider-configuration-file). On Workbench, your administrator might have turned it off.
- Check that [`positron.assistant.aiExcludes`](positron://settings/positron.assistant.aiExcludes) does not match the current file.
- Run the *AI: Create Diagnostic Report* command to see your providers, feature settings, and recent Posit AI NES logs in one report. The report does not include GitHub Copilot logs, so use **Show Log** for those. See [AI diagnostics](troubleshooting.llms.md#ai-diagnostics).
