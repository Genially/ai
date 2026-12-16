# Genially AI

This repository holds plugins that let AI agents work with Genially. Each plugin lives in its own folder under `plugins/`.

## Plugins

| Plugin | Description |
| --- | --- |
| `genially-creator` | Builds complete, interactive geniallys inside the Genially editor from a topic and a style: slides, AI Builder pieces, windows, AI images and videos, voiceovers and sound effects. Also reads a genially's Activity and reports how participants did. |

It has two skills: `genially-creator` makes and changes geniallys, and `genially-results` reads a genially's Activity (who took part and finished, the hardest questions, who needs help) and suggests what to reinforce, without changing anything or spending credits.

## Before you start

- A Genially account with AI credits to create geniallys; to read results, a plan that includes Activity.
- The Genially connector (`https://mcp.genially.com/mcp`) comes with the plugin. You sign in to Genially when you install the plugin or the first time the agent uses it, depending on the app. If you already have the Genially connector, the plugin uses the same one.
- Nothing else: it builds in Genially's cloud browser, through the connector, in every app (a chat on the web or on a phone too). It makes new geniallys and changes the ones you already have. While it builds, don't change that genially in your own editor.
- A browser the agent controls is only the fallback, for an account that hasn't the cloud browser yet, a day it can't be used, or when you ask to watch your genially being built: in Claude, the built-in browser of the desktop app or Claude in Chrome; in Codex, the browser of the Codex app or its Chrome extension.

See [plugins/genially-creator/README.md](plugins/genially-creator/README.md) for how the plugin works.

## Install

The plugin is listed as **Genially Studio**. Its id is `genially-creator`, and it lives in the `genially` marketplace, which is this repository: `Genially/ai`. You add the marketplace once and then install the plugin from it.

| Where you use it | How to install |
| --- | --- |
| Claude: chat, Cowork and Claude Code on the web (claude.ai, desktop app) | [From Customize](#claude-chat-cowork-and-claude-code-on-the-web) |
| Claude desktop app, Code tab | [Two commands in a terminal](#claude-code-terminal-desktop-app-and-jetbrains) |
| Claude Code in a terminal or in JetBrains | [Two commands](#claude-code-terminal-desktop-app-and-jetbrains) |
| Claude Code in VS Code | [From Manage plugins](#claude-code-in-vs-code) |
| Codex CLI and the Codex app (Codex in the ChatGPT desktop app) | [Two commands](#codex-cli-and-codex-app) |
| ChatGPT in a workspace | [An admin imports the marketplace](#chatgpt-workspaces) |
| Microsoft 365 Copilot Cowork | [Upload a ZIP](#microsoft-365-copilot-cowork) (not tested by Genially yet) |
| Microsoft Copilot Studio | [Upload the skill and add the connector](#microsoft-copilot-studio) (not tested by Genially yet) |
| Codex IDE extension | Not available: the extension doesn't support plugins. Use the Codex CLI or the Codex app. |
| Any other app that supports MCP | [The connector alone](#the-connector-alone) |

### Claude: chat, Cowork and Claude Code on the web

This installs the plugin in your Claude account, so it works in the chat, in Cowork and in Claude Code on the web, in the browser and in the desktop app.

1. Open **Customize** and then **Plugins** (<https://claude.ai/customize/plugins>).
2. Select **Add**, then **Add marketplace**, and enter `Genially/ai`.
3. Install **Genially Studio** from that marketplace.
4. Open the plugin's **Connectors** tab and connect Genially with your account.
5. Start a new chat or session.

In a Team or Enterprise organization an Owner may have to allow the marketplace first.

### Claude Code: terminal, desktop app and JetBrains

In a terminal:

```bash
claude plugin marketplace add Genially/ai
```

```bash
claude plugin install genially-creator@genially
```

Or type the same inside a Claude Code session in the terminal, as `/plugin marketplace add Genially/ai` and `/plugin install genially-creator@genially`.

The terminal, the local sessions of the desktop app's Code tab and the VS Code extension read the same settings on one computer, so this also installs the plugin for the Code tab: start a new session there. To see it, select **+** next to the prompt box and open the plugin browser (**Add plugins**, or **Plugins** and then **Browse plugins**).

### Claude Code in VS Code

1. Type `/plugins` in the prompt box to open **Manage plugins**.
2. In the **Marketplaces** tab, enter `Genially/ai`.
3. In the **Plugins** tab, select **Install** on Genially Studio.

### Codex CLI and Codex app

```bash
codex plugin marketplace add Genially/ai
```

```bash
codex plugin add genially-creator@genially
```

You sign in to Genially during the install. Start a new session before you use the plugin. You can also run `/plugins` in Codex and install Genially Studio from there.

In the Codex app (Codex in the ChatGPT desktop app), a marketplace you have added shows as a source in the **Plugins** tab: run the first command, restart the app, open **Plugins**, choose the Genially source and install Genially Studio with the plus button.

### ChatGPT workspaces

A workspace admin imports the marketplace for everyone: **Admin** > **Plugins** > **Add** > **Import marketplace**, with `https://github.com/Genially/ai` in **Source**. Members then install Genially Studio from the **Plugins** tab, under the workspace's name. ChatGPT may mark it **Desktop only**, because it comes with a connector: it is then installed and used from the ChatGPT desktop app.

### Microsoft 365 Copilot Cowork

Copilot Cowork installs a plugin from a ZIP. Genially hasn't tested this one inside Cowork yet: the package passes Microsoft's validation, and that is all we can say for now.

1. Download `genially-studio-<version>-copilot.zip` from the [latest release](https://github.com/Genially/ai/releases/latest), where `<version>` is the release's version (for example `0.55.0`). It holds both skills.
2. In Copilot Cowork, open **Plugins**, select **Add** > **Upload** and choose the ZIP.
3. Select the plugin, select **Share**, choose **Only you** (or specific people) and select **Publish**.
4. Turn it on in **Sources & Skills**. The first time Cowork uses Genially, select **Connect** and sign in with your Genially account.

You need a Microsoft 365 Copilot license with access to Cowork, and an administrator of your organization may have to consent to the Genially connector first. For the whole organization, an administrator uploads the same ZIP in the Microsoft 365 admin center (**Manage apps** > **Upload custom app**) and chooses who gets it. Custom plugins don't work in Cowork on mobile. Microsoft's own steps are in [its page on plugins in Copilot Cowork](https://learn.microsoft.com/en-us/copilot/cowork/cowork-plugins).

The ZIP is the manifest and icons of [copilot/genially-creator](copilot/genially-creator) plus the plugin's `skills/` folder.

### Microsoft Copilot Studio

Copilot Studio takes each skill and the connector separately, and you add them to the same agent. Genially hasn't built a whole genially from Copilot Studio yet.

1. From the [latest release](https://github.com/Genially/ai/releases/latest), download one ZIP per skill you want, where `<version>` is the release's version (for example `0.55.0`):
   - `genially-studio-<version>-copilot-studio-genially-creator.zip` to create and change geniallys;
   - `genially-studio-<version>-copilot-studio-genially-results.zip` to read how a genially went.

   The ZIP that ends in `-copilot.zip` is the one for Copilot Cowork, and Copilot Studio rejects it.
2. Open your agent in Copilot Studio. In **Skills**, select **Upload a skill** and choose a ZIP. Repeat it for the other one.
3. In **Tools**, add a **Model Context Protocol** server with the URL `https://mcp.genially.com/mcp` and **OAuth 2.0** authentication, and sign in with your Genially account.
4. To update, upload the ZIPs of the new release in their place: both skills should come from the same version.

You need a Copilot Studio user license and permission to create agents, which an administrator of your organization gives you. Microsoft's own steps are in its pages on [uploading a skill](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-add-existing) and on [adding an MCP server](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent).

### The connector alone

Where plugins can't be installed, you can still add the Genially connector as a custom MCP server or connector with the URL `https://mcp.genially.com/mcp`. It gives the agent Genially's tools, without the instructions the plugin adds for building a whole genially.

## Where the content comes from

The content of this repository is published from an internal Genially repository. Open an issue here to report a problem.

## License

Copyright 2026 Genially. Licensed under the Apache License 2.0. See [LICENSE](LICENSE).
