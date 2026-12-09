### Highlights

- Something cool is 🪩
- [GitHub Copilot in Positron](#github-copilot-in-positron)

<div id="checkbox"></div>

#### GitHub Copilot in Positron

GitHub Copilot now works in Positron in two places: chat in Posit Assistant through the **GitHub Copilot Agent** engine, and code completions from the GitHub Copilot Language Server.

To chat with Copilot models, run _Posit Assistant: Configure AI Providers_ from the Command Palette and connect **GitHub Copilot Agent** under **Agent engines**. To continue an existing conversation with a Copilot model, select **Switch to GitHub Copilot Agent** above its chat input. See [Moving from the GitHub Copilot provider](https://assistant.posit.co/docs/getting-started/agent-engines/?utm_source=positron&utm_medium=referral&utm_campaign=positron-2026-12-release-highlights&utm_content=copilot-section#moving-from-the-github-copilot-provider) for details.

Code completions come from the new built-in GitHub Copilot Completions extension. They use your GitHub sign-in in Positron, so connecting GitHub Copilot Agent also turns on completions. Completions appear in every language, including Markdown and Quarto, and Copilot Chat settings such as `github.copilot.enable` no longer apply. See [GitHub Copilot completions](https://positron.posit.co/assistant-completions?utm_source=positron&utm_medium=referral&utm_campaign=positron-2026-12-release-highlights&utm_content=copilot-section#github-copilot) to learn more, including how to turn completions off or keep them out of specific files.

With this change, Positron no longer includes the GitHub Copilot Chat extension. Its chat view, inline chat, and chat participants such as `@shiny` are not part of Positron, and past Copilot Chat conversations do not open in Positron. Commit message generation in the Source Control view uses your other providers, such as Posit AI Pass, rather than Copilot models.

### Changelog

#### New features

- Added new ✨
- [[#17337](https://github.com/posit-dev/positron/pull/17337)] Assistant: chat with GitHub Copilot models through the **GitHub Copilot Agent** engine. Positron no longer includes the GitHub Copilot Chat extension, its chat view, or inline chat.
- [[#17747](https://github.com/posit-dev/positron/pull/17747)] Assistant: GitHub Copilot completions and next edit suggestions come from the built-in GitHub Copilot Completions extension. They use your GitHub sign-in in Positron.

#### Bug fixes

- Fixed 🐛

#### Dependencies

- Updated bundled version ⚙️
