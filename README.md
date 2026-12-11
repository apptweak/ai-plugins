# AppTweak MCP Server & AI Plugins

The official [AppTweak](https://www.apptweak.com/en/mcp) MCP server and AI plugins for App Store Optimization (ASO). Bring live App Store and Google Play data (keyword rankings, metadata, competitors, reviews and Apple Ads insights) into Claude, ChatGPT, Cursor, Codex and GitHub Copilot. Each plugin bundles **Agent Skills** with a connection to a **hosted AppTweak MCP server**, and installs from this one repository.

## Connect the AppTweak MCP

- **Server URL:** `https://app.apptweak.com/mcp` (Streamable HTTP, OAuth sign-in with your AppTweak account, no API key)
- **Works with:** Claude, ChatGPT, Gemini CLI, Cursor, Codex and any client that supports remote MCP servers
- **Plans:** included in every AppTweak ASO Intelligence plan. More at https://www.apptweak.com/en/mcp

Building on the AppTweak API instead? Use the AppTweak API MCP: `https://app.apptweak.com/api/mcp`.

## What you can ask

- Which of my tracked keywords are close to the top 5, and what metadata changes would help?
- What did my competitors change in their store listings this week?
- Give me a weekly summary of keyword ranking movements across my apps and markets.
- How is Apple Ads share of voice moving on my top keywords?

## Available plugins

| Plugin | Use it to | Best for |
|---|---|---|
| **AppTweak**<br>`apptweak` | Ask questions and analyze apps, keywords, competitors, and markets using AppTweak data. | Marketers, ASO managers, indie developers and analysts: interactive research and analysis in conversation. |
| **AppTweak API**<br>`apptweak-api` | Explore the AppTweak API documentation and execute API requests from your coding agent. | Developers building on the AppTweak API: integrations, scripts, and automations. |

**Which one should I install?** If you want *answers* from AppTweak data, install **AppTweak**. If you want to *build software* that uses the AppTweak API, install **AppTweak API**. You can install both; each plugin knows about the other and will point you to it when it's the better fit.

## Compatibility

Every client loads the same skills and the same MCP endpoint. The table shows which marketplace file each client reads, and whether it loads the plugin natively or through a thin adapter.

| Client | Marketplace file | Plugin package | Adapter | Status |
|---|---|---|---|---|
| OpenAI Codex CLI / ChatGPT desktop | `.agents/plugins/marketplace.json` | Agent Plugins 1.0 (native) | none | Tested with Codex CLI 0.154 |
| Claude Code (also Claude.ai / Cowork) | `.claude-plugin/marketplace.json` | Claude plugin | `.claude-plugin/plugin.json` | Tested with Claude Code 2.1.283 |
| Cursor | `.cursor-plugin/marketplace.json` | Agent Plugins 1.0 (native) | none | Per Cursor docs, not yet tested |
| GitHub Copilot CLI / VS Code | `.github/plugin/marketplace.json` | Agent Plugins 1.0 (native) | none | Per GitHub docs, not yet tested |

> **ChatGPT web and mobile:** OpenAI marks plugins that bundle MCP servers as *Desktop only*. Web and mobile availability requires registering the MCP server as a ChatGPT app. That is a future publishing step.

## Installation

### OpenAI Codex CLI

```sh
codex plugin marketplace add apptweak/ai-plugins
codex plugin list                                   # browse
codex plugin add apptweak@apptweak
codex plugin add apptweak-api@apptweak
```

You can also run `/plugins` inside Codex to browse and install interactively. Start a new session after installing.

**ChatGPT (Business/Enterprise workspaces):** a workspace admin can import this repository under **Admin → Plugins → Add → Import marketplace**.

### Claude Code

Inside a session:

```
/plugin marketplace add apptweak/ai-plugins
/plugin install apptweak@apptweak
/plugin install apptweak-api@apptweak
```

Or from the shell:

```sh
claude plugin marketplace add apptweak/ai-plugins
claude plugin install apptweak@apptweak
claude plugin install apptweak-api@apptweak
```

Run `/plugin` to browse. On **Claude.ai / Claude Desktop / Cowork**, go to **Customize → Plugins → Add → Add marketplace** and enter `apptweak/ai-plugins`.

### GitHub Copilot CLI

```sh
copilot plugin marketplace add apptweak/ai-plugins
copilot plugin marketplace browse apptweak
copilot plugin install apptweak@apptweak
copilot plugin install apptweak-api@apptweak
```

### VS Code (GitHub Copilot agent plugins)

Add the marketplace to your settings, then search `@agentPlugins` in the Extensions view:

```json
"chat.plugins.marketplaces": ["apptweak/ai-plugins"]
```

### Cursor

Cursor team marketplaces are managed from the dashboard and require a Teams or Enterprise plan:

1. Open the Cursor dashboard → **Plugins & MCPs** → **Add Marketplace**.
2. Choose **Import from Repo** and select `https://github.com/apptweak/ai-plugins`.
3. Team members can then install **AppTweak** and/or **AppTweak API** from the marketplace panel.

### Other MCP clients (Cline, Windsurf and more)

Any client that supports remote MCP servers can connect to the AppTweak MCP directly. Add this to the client's MCP settings file, then sign in with your AppTweak account when the client asks:

```json
{
  "mcpServers": {
    "apptweak": {
      "url": "https://app.apptweak.com/mcp"
    }
  }
}
```

Some clients name the fields differently: Cline also needs `"type": "streamableHttp"`, and Windsurf uses `"serverUrl"` instead of `"url"`.

## FAQ

### Do I need to host the MCP server myself?

No. AppTweak hosts both servers: the AppTweak MCP (`apptweak-mcp`) at `https://app.apptweak.com/mcp` and the AppTweak API MCP (`apptweak-api-mcp`) at `https://app.apptweak.com/api/mcp`. This repository holds only the plugin manifests and Agent Skills, so there is nothing to deploy or keep running.

### Do I need an API key or a token to install?

No. Installing needs no credentials, and this repository stores none. The first time a tool runs, your client opens an AppTweak sign-in (OAuth) and keeps the session for you.

### Can I connect without installing a plugin?

Yes. Any client that supports remote MCP servers can use `https://app.apptweak.com/mcp` directly (see [Other MCP clients](#other-mcp-clients-cline-windsurf-and-more)). The plugins add Agent Skills on top, which guide the assistant to the right AppTweak tools.

### Does this App Store MCP cover Google Play too?

Yes. The same connection returns App Store and Google Play data for iOS and Android apps, including the apps, keywords and competitors you track in AppTweak.

### Which AppTweak plan do I need?

The AppTweak plugin works with any ASO Intelligence plan, with no separate API plan. The AppTweak API plugin runs requests on [AppTweak API](https://www.apptweak.com/en/app-store-api) credits. Compare plans on the [pricing page](https://www.apptweak.com/en/pricing).

### How much can I use it?

The AppTweak plugin is metered per person: each user has a daily allowance that depends on your AppTweak subscription and refreshes every 24 hours, so teammates never drain a shared pool. In the AppTweak API plugin, searching and reading the docs is free; each API request uses your company's API credits, which are shared company-wide and reset monthly.

### Can I use it in ChatGPT on the web or on my phone?

Not yet. OpenAI offers plugins that include an MCP server in the ChatGPT desktop app only. Web and mobile need a separate ChatGPT app listing, which is a later step.

### Can the assistant change my app or my store listing?

No. The assistant works through your AppTweak account, within what your account and plan allow. It cannot edit your app or its App Store or Google Play listing.

### Can I fork the plugins or edit the skills?

Yes. Everything here is under the [Apache License 2.0](LICENSE), so you can adapt the skills to your team's workflows. The license does not cover the AppTweak name or logos.

### Where do I get help?

For install problems, open an issue in this repository. For questions about your account, plan or data, see the [AppTweak Help Center](https://help.apptweak.com/en/).

More about the AppTweak MCP: https://www.apptweak.com/en/mcp

## License

The plugins in this repository are released under the [Apache License 2.0](LICENSE). The license grants no rights to the AppTweak name or logos.

---

## For maintainers

### Architecture

Each plugin is defined **once**, in the [Agent Plugins 1.0](https://agent-plugins.org/specification) format. Codex, Cursor, and Copilot load that format natively. Claude Code doesn't support it yet, so it gets one thin adapter manifest that points back at the canonical files.

```
.
├── .agents/plugins/marketplace.json     ADAPTER    OpenAI Codex / ChatGPT catalog
├── .claude-plugin/marketplace.json      ADAPTER    Claude catalog
├── .cursor-plugin/marketplace.json      ADAPTER    Cursor catalog
├── .github/plugin/marketplace.json      ADAPTER    GitHub Copilot catalog
├── .github/workflows/validate.yml                  CI
├── plugins/<plugin>/
│   ├── plugin.json                      CANONICAL  identity, metadata, OpenAI presentation (extensions.com.openai)
│   ├── mcp.json                         CANONICAL  the single remote MCP server
│   ├── skills/<skill>/SKILL.md          CANONICAL  shared by every client
│   ├── .claude-plugin/plugin.json       ADAPTER    Claude manifest; reuses ./mcp.json and ./skills
│   ├── .claude-plugin/icon.png          ADAPTER    Claude directory icon; copy of assets/logo.png
│   ├── assets/                                     logos (see the plugin README)
│   └── README.md
└── scripts/
    ├── validate.py                                 drift + consistency checks (stdlib only)
    └── schemas/agent-plugins-1.0.0/                pinned official JSON schemas
```

**Rule:** edit the canonical files first, then update the adapters to match. Never treat an adapter as the source of truth. `scripts/validate.py` fails when they disagree.

What an adapter may duplicate:
- **Marketplace catalogs:** plugin name, source path, short description, and version (where the format has one).
- **`.claude-plugin/plugin.json`:** name, displayName, version, description, author, homepage, repository, license, and keywords, plus `privacyPolicyUrl` and `termsOfServiceUrl`, which the Claude directory listing reads and which mirror `extensions.com.openai.interface.privacyPolicyURL` and `termsOfServiceURL`. It sets `"mcpServers": "./mcp.json"`, so there is no second MCP config. Its `icon` points to `.claude-plugin/icon.png`, where the Claude directory expects the listing icon.
- **`.claude-plugin/icon.png`:** a byte-identical copy of `assets/logo.png`.
- **Skills:** never duplicated.

Files deliberately **not** included:
- **`.codex-plugin/plugin.json`:** Codex prefers a root `plugin.json` with the Agent Plugins `$schema`, and the inline `extensions.com.openai` block replaces the legacy overlay.
- **`.cursor-plugin/plugin.json`:** Cursor loads Agent Plugins natively.
- **`.mcp.json`:** Claude Code loads the canonical `mcp.json` (`streamable-http` is an accepted alias for `http`). The Claude directory notes that there is no `.mcp.json` ("agent-plugins manifest detected"). That note needs no action; AGENTS.md lists every directory finding that needs none.
- **`.app.json`:** this requires a real, registered ChatGPT app ID; see the TODOs below.

### Validation

```sh
python3 scripts/validate.py
```

The validator runs locally and in CI and needs Python 3.9+ with the standard library only; it makes no network calls. It checks:
- every JSON file parses;
- all four catalogs list exactly the plugins in `plugins/`, with valid sources;
- names, versions, descriptions, and metadata agree across the canonical manifests and adapters;
- manifests use the pinned Agent Plugins 1.0.0 schemas;
- each plugin has one `streamable-http` MCP server named `<plugin>-mcp` on `app.apptweak.com`, with no headers;
- the required guidance skill exists and skill frontmatter is valid;
- skill names don't collide;
- referenced paths exist;
- the repository contains no secrets.

CI (`.github/workflows/validate.yml`) also validates `plugins/*/plugin.json` and `plugins/*/mcp.json` against the pinned official schemas with `check-jsonschema`.

Optional local checks with vendor tools:

```sh
claude plugin validate . --strict
claude plugin validate plugins/apptweak --strict
pipx run --spec skills-ref agentskills validate plugins/apptweak-api/skills/apptweak-api-guidance
```

### Adding a plugin

1. Create `plugins/<name>/` with `plugin.json`, `mcp.json`, `skills/<name>-guidance/SKILL.md`, `.claude-plugin/plugin.json`, and `README.md`. Copy an existing plugin as a template.
2. Add an entry for it to **all four** marketplace catalogs.
3. Update the plugin table in this README and the guidance skills of the other plugins.
4. Run `python3 scripts/validate.py`.

### Releasing a change

Bump `version` in `plugins/<name>/plugin.json` using semver, mirror it in `.claude-plugin/plugin.json` and the Cursor and Copilot catalogs, then run the validator.

### Open TODOs

- **Public ChatGPT listing:** needs a registered ChatGPT app ID for each MCP server, referenced through `.app.json`. The privacy policy and terms URLs are already set in `extensions.com.openai.interface`.
- **Cursor and Copilot:** test installation end to end.
