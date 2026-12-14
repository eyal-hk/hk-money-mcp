# HK Money

View company reports, metrics and published meetings with your HK website permissions. Changes depend on your company settings and website permissions.

This repository contains public installation settings. An HK Money account and sign-in are required. The connector is free. Your AI provider may have plan restrictions. Check the destination and permissions before you approve access.

**Server** `https://api.hak.co.il/mcp` · Streamable HTTP · OAuth with PKCE

## Install from this repository

Use one method per client. If you already configured this server manually, remove the duplicate configuration before adding the plugin.

**Claude Code** — Run the following in a Claude Code conversation.

```text
/plugin install hk-money --marketplace eyal-hk/hk-money-mcp
```

**Codex** — Run these commands in a terminal with the Codex CLI and Node.js installed. Select the plugin in a new conversation. The first connection may open your default browser.

```sh
codex plugin marketplace add eyal-hk/hk-money-mcp
codex plugin add hk-money@hk-money-mcp
```

## Manual setup and other clients

* [![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=HK%20Money&config=%7B%22url%22%3A%22https%3A%2F%2Fapi.hak.co.il%2Fmcp%22%2C%22oauth%22%3A%7B%22clientId%22%3A%22hk-desktop-mcp%22%2C%22redirectUri%22%3A%22http%3A%2F%2F127.0.0.1%3A8769%2Foauth%2Fcallback%22%2C%22oauthScopes%22%3A%5B%22hk.read%22%2C%22hk.write%22%5D%7D%7D) or merge [kiro.json](kiro.json) into your MCP settings.
* [Add to Cursor](https://cursor.com/install-mcp?name=hk-money&config=eyJ1cmwiOiJodHRwczovL2FwaS5oYWsuY28uaWwvbWNwIiwiYXV0aCI6eyJDTElFTlRfSUQiOiJoay1jdXJzb3IiLCJzY29wZXMiOlsiaGsucmVhZCIsImhrLndyaXRlIl19fQ%3D%3D) or merge [mcp.json](mcp.json) into your Cursor settings.
* **Claude** — Open Customize → Connectors → Add custom connector. Use the server URL above, then connect in the browser. For **Claude Code**, merge [claude-code.json](claude-code.json) into your project's `.mcp.json` and authenticate from `/mcp`.
* **Gemini CLI** — Run `gemini extensions install https://github.com/eyal-hk/hk-money-mcp`. In Gemini CLI, run `/mcp auth hk-money`.
* **VS Code** — Add the server from [vscode.json](vscode.json) to the user MCP configuration. Run MCP: List Servers, select HK Money and authenticate.
* **Perplexity** — Add a custom remote connector with the server URL. The public client ID is `hk-perplexity`. The scopes are `hk.read hk.write`.
* **Mistral Vibe CLI** — Add [vibe.toml](vibe.toml) to the Vibe configuration.
* **Codex** — Merge [codex.toml](codex.toml) into `~/.codex/config.toml`. For other desktop clients accepting local MCP commands, including Windsurf, JetBrains and Cline, merge [desktop.json](desktop.json) into your MCP settings. Both local configurations run the pinned mcp-remote adapter via Node.js and npx. They use a local callback on port 8769. Connect one server at a time.

Use the same Google account as on the HK Money website. Return to the original conversation and ask “Which companies can I access?” if the assistant has not resumed your request.

[Disconnect an assistant](https://admin.hak.co.il/ai-connect) · [Help](https://admin.hak.co.il/ai-connections/help) · [Privacy](https://admin.hak.co.il/ai-connections/privacy) · [Terms](https://admin.hak.co.il/ai-connections/terms) · [Contact](mailto:info@hak.co.il)

## Google Antigravity

Download and extract this repository, then run `agy plugin install .` from its root. Open `/plugin`, expand `hk-money` under Installed, and choose **Sign in**. The plugin connects directly to the production server using [mcp_config.json](mcp_config.json). [Antigravity installation guide](https://antigravity.google/docs/build-plugins/)

## Claude and Grok on the web

* In [Claude](https://claude.ai/plugins), choose **Add → Add marketplace → Add from a repository**. Enter `eyal-hk/hk-money-mcp`, choose **Use**, then **Sync** if offered. Add HK Money, register automatically and select **Connect**.
* In [Grok Connectors](https://grok.com/connectors), choose **Add a custom connector**. Use **HK Money** and the server URL above. Leave custom headers empty.

Check that sign-in opens `admin.hak.co.il` for your intended account. After approving access, ask “Which HK companies can I access?” to confirm your connection. Never paste a password or an authorization link into chat.
