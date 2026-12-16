# Genially Creator

Genially Creator is a skill that builds complete, interactive geniallys for you. Give it a topic and a style
reference and it plans the genially with you, generates its pictures, videos, sound effects and voiceovers,
then builds every slide in the Genially editor, reviews each one and fixes what looks unfinished. It can also add
slides, pieces or sound to a genially you already have.

It also reads how a genially went. Ask "how did my class do with…" and it reads the genially's Activity (who took
part and finished, the questions most got wrong and the wrong answer most chose, who needs help, what the open
answers say) and suggests what to reinforce. That part only reads: it changes nothing and spends no credits.

## What you need

- A Genially account with AI credits to create geniallys; to read results, a plan that includes Activity.
- The Genially connector, included with the plugin: you sign in to your Genially account when you install it in Codex,
  or the first time Claude uses it. If you already have the Genially connector, the plugin uses the same one.
- Nothing else: it builds in Genially's cloud browser, through the connector, in every app (a chat on the web or on
  a phone too). It makes new geniallys and changes the ones you already have.
- A browser the agent can control is only the fallback, for an account that hasn't the cloud browser yet, a day it
  can't be used, or when you ask to watch your genially being built: in Claude, the built-in browser or Claude in
  Chrome; in Codex, the browser in the Codex app or its Chrome extension.

## What it does in your account

- It works inside the Genially editor on your behalf: by default in a browser Genially runs for that genially,
  which stops when the work is done; in the fallback, in your own browser with your session.
- While it builds, don't change that genially in your own editor: your save and its save would collide.
- It spends your team's AI credits only after you approve the cost.
- It doesn't publish your genially: you publish it yourself from the editor.

## Data

The plugin works in the Genially editor on your behalf and sends what it needs to your Genially account through
`mcp.genially.com`. It stores nothing itself. Genially keeps the script that draws your genially for a week after
its last change, so the assistant can change it later.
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
