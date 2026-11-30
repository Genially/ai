# Genially Creator

Genially Creator is a skill that builds complete, interactive geniallys for you. Give it a topic and a style
reference and it plans the genially with you, generates its pictures, videos, sound effects and voiceovers,
then builds every slide in the Genially editor, reviews each one and fixes what looks unfinished. It can also add
slides, pieces or sound to a genially you already have.

## What you need

- A Genially account with AI credits.
- The Genially connector, included with the plugin: you sign in to your Genially account when you install it in Codex,
  or the first time Claude uses it. If you already have the Genially connector, the plugin uses the same one.
- A browser the agent can control, with the Genially editor open. In Claude Code, use its built-in browser or
  Claude in Chrome. In Codex, use the browser in the Codex app or its Chrome extension.
- Without a browser (a chat on the web or on a phone, the Codex CLI alone), Genially's cloud browser builds a new
  genially instead, through the connector, where your account has it. Changing a genially you already have still
  needs a browser.

## What it does in your account

- It works inside the Genially editor with your own session.
- It spends your team's AI credits only after you approve the cost.
- It doesn't publish your genially: you publish it yourself from the editor.

## Data

The plugin works in the Genially editor with your session and sends what it needs to your Genially account through
`mcp.genially.com`. It stores nothing itself.
See the [Genially privacy policy](https://genially.com/privacy/).

## Install

The plugin is listed as **Genially Studio**; its id is `genially-creator`, in the `genially` marketplace
(`Genially/ai`). The steps for every app (the Claude desktop app, Cowork and chat, Claude Code in a terminal or in
VS Code, Codex, ChatGPT) are in the [install guide](https://github.com/Genially/ai#install).

Claude, in the chat, Cowork or the desktop app: open **Customize** > **Plugins**, select **Add** > **Add marketplace**,
enter `Genially/ai` and install Genially Studio. Then connect Genially in the plugin's **Connectors** tab.

Claude Code, in a terminal:

```bash
claude plugin marketplace add Genially/ai
```

```bash
claude plugin install genially-creator@genially
```

Or, inside a Claude Code session (needs Claude Code 2.1.275 or later):

```text
/plugin install genially-creator --marketplace Genially/ai
```

Codex:

```bash
codex plugin marketplace add Genially/ai
```

```bash
codex plugin add genially-creator@genially
```

Or run `/plugins` in Codex, find Genially Studio and install it.

## License

Apache-2.0
