# Converly MCP

Set up and manage your conversion tracking by chatting with your AI assistant.

Converly tracks form conversions and fires them to ad platforms (Google Ads, Meta, GA4, and more) when someone submits a form on your website. The Converly MCP server lets an AI assistant like Claude or ChatGPT do that work for you: connect ad platforms, build and publish conversion flows, install tracking, and check your conversions, all inside your Converly account.

This is a **remote, hosted MCP server**. There is nothing to install or run. You add it as a custom connector in your AI assistant and authorize it, and that is it.

**Connector address:** `https://app.converly.io/mcp`

## Use with Claude Code and Cowork (plugin)

This repository is also a Claude Code plugin. It bundles the hosted connector together with two skills, one for guided conversion-tracking setup and one for diagnosing missing conversions.

The setup skill is a copy. Its master lives with the Converly server, which also serves it straight to Claude through the connector (Skills over MCP), so this copy is refreshed from the master with each release rather than edited here.

```
/plugin marketplace add converlyio/converly-mcp
/plugin install converly@converly
```

The plugin connects to the same hosted server; you authorize with your Converly account on first use.

## What you can do

Connect it, then just say what you want. For example:

- "Connect my Google Ads account and set up conversion tracking for my contact form."
- "Create a flow that sends a Lead event to Meta whenever someone submits my Typeform."
- "Did my form conversions fire to Google Ads yesterday? Show me what happened."
- "Why is my conversion not showing up in Google Ads?"
- "Publish my new flow and give me the snippet to install on my site."
- "Add our office IP so our own team visits do not get tracked."

## Connect it

This repository follows the [Agent Plugins standard](https://agent-plugins.org/), so one package can share its connector and skills across compatible tools. It also includes manifests for Claude Code, Cursor and Gemini CLI. The manual connector routes below connect to the same hosted server.

### Claude (web or desktop)

1. Open **Settings**, then **Connectors**, then **Add custom connector**.
2. Paste the address: `https://app.converly.io/mcp`
3. Authorize it. You log in to Converly (or create an account, which starts a free trial) and approve access.
4. Start a new chat and try "Help me set up conversion tracking."

### ChatGPT

1. Enable **Developer Mode** under Settings, then Apps, then Advanced.
2. Add a connector and paste the address: `https://app.converly.io/mcp`
3. Authorize it, then start chatting.

> Custom connectors require a supported plan on the AI side. Claude allows one custom connector on the Free plan and more on paid plans. ChatGPT requires a paid plan with Developer Mode.

### Cursor

Add the following entry to `~/.cursor/mcp.json`. If the file already has an `mcpServers` section, add `converly` inside it and keep your other servers.

```json
{
  "mcpServers": {
    "converly": {
      "url": "https://app.converly.io/mcp"
    }
  }
}
```

Open Cursor Settings (Cmd+, on Mac), go to **Tools & MCP**, and choose **Connect** next to `converly`. Approve access in the Converly page that opens in your browser. Start a chat and ask for help setting up conversion tracking.

[Cursor connection instructions](https://cursor.com/docs/mcp)

### Grok Bot

1. In the Grok Bot app (desktop or mobile), open **Connect apps**, then choose **Add a custom connector**.
2. Enter **Converly** as the name, choose **Remote HTTPS**, and enter `https://app.converly.io/mcp` as the server URL.
3. Choose **Add plugin**. If Grok Bot asks you to sign in to Converly, complete the sign-in. Converly's approval screen names Cursor, because Grok Bot connects through Cursor's system.
4. Ask your Bot to help set up conversion tracking.

[Grok Bot connection instructions](https://docs.x.ai/grok-bot/computer-and-apps)

### grok.com (custom connector)

Custom connectors on grok.com are for SuperGrok plans.

1. Open [Connectors](https://grok.com/connectors).
2. Choose **New Connector**, then **Custom**.
3. Enter `https://app.converly.io/mcp` and complete the Converly sign-in.
4. Start a conversation and ask for help setting up conversion tracking.

On Grok Business or Enterprise, a team admin must make the connector available first.

[grok.com connection instructions](https://docs.x.ai/grok/connectors)

### Codex

Run these commands in your terminal:

```sh
codex mcp add converly --url https://app.converly.io/mcp
codex mcp login converly --scopes openid,profile,offline_access,account:read,sites:read,flows:read,destinations:read,events:read,sites:write,flows:write,destinations:disconnect,handoffs:create,destination_conversions:write
```

The first command saves the server and may then report a sign-in error. That's expected. The second command signs in, and its `--scopes` list asks only for the permissions Converly gives AI assistants. Complete the Converly sign-in in your browser, then start Codex. Use `/mcp` to check the connection and ask for help setting up conversion tracking.

[Codex connection instructions](https://learn.chatgpt.com/docs/extend/mcp) and [command reference](https://learn.chatgpt.com/docs/developer-commands)

### Gemini CLI

Install the extension from this repository:

```sh
gemini extensions install https://github.com/converlyio/converly-mcp
```

Review and accept the installation prompts, then start `gemini`. Run `/mcp auth converly` and complete the Converly sign-in in your browser. Use `/mcp` to check the connection. The extension includes both Converly skills.

Gemini CLI itself needs a Gemini API key or a Google Workspace or Cloud sign-in. Google no longer supports personal Google sign-in for Gemini CLI.

[Gemini extension instructions](https://github.com/google-gemini/gemini-cli/blob/main/docs/extensions/reference.md) and [MCP sign-in instructions](https://github.com/google-gemini/gemini-cli/blob/main/docs/tools/mcp-server.md)

### OpenClaw

With your OpenClaw Gateway running, run:

```sh
openclaw mcp set converly '{"url":"https://app.converly.io/mcp","transport":"streamable-http","auth":"oauth"}'
openclaw mcp login converly
```

Follow the sign-in link and approve access in Converly, then send a new message to your agent. You can check the connection with `openclaw mcp probe converly`. (`openclaw mcp add` tests the connection before saving, and that test fails until you have signed in, so use `set` as shown.)

For a local Gateway, use its localhost address. For a remotely hosted Gateway, use HTTPS. Converly does not accept sign-in callbacks to plain HTTP addresses on your local network, such as `http://192.168.1.10`.

[OpenClaw connection instructions](https://docs.openclaw.ai/tools/mcp)

### Hermes Agent

Add this entry to `~/.hermes/config.yaml`. If it already has an `mcp_servers` section, add `converly` inside it and keep your other servers.

```yaml
mcp_servers:
  converly:
    url: https://app.converly.io/mcp
    auth: oauth
```

In a separate terminal, run `hermes mcp login converly` and complete the Converly sign-in in your browser. Then start `hermes chat`, or use `/reload-mcp` in an existing session, and ask for help setting up conversion tracking. If Hermes reports that its model isn't supported, pick one your sign-in allows with `hermes model`.

[Hermes connection instructions](https://hermes-agent.nousresearch.com/docs/user-guide/features/mcp)

## How it stays safe

You stay in control the whole way:

- You authorize the connection through Converly's own login and a consent screen.
- The assistant cannot finish ad platform logins by itself. When you connect Google Ads or Meta, it hands you a secure link and you complete the login in your browser.
- Anything destructive or billing related requires explicit confirmation. Deleting a flow, disconnecting a platform, or changing your plan all require you to confirm by name first.
- Access is scoped, and every read or write is checked against your account on each request.

## Tools

The server exposes 34 tools, grouped here by what they do:

**Getting started and help**
`get_setup_status`, `search_converly_help`, `contact_converly_support`

**Sites and install**
`list_sites`, `create_site`, `update_site`, `get_install_snippet`, `get_install_status`

**Cookie consent**
`get_consent_settings`, `enable_consent_integration`, `update_consent_settings`, `disable_consent_integration`

**Flows** (a flow fires a conversion when a form is submitted)
`list_flows`, `get_flow`, `create_flow`, `update_flow`, `validate_flow`, `publish_flow`, `unpublish_flow`, `delete_flow`

**Form and booking tools**
`list_trigger_types`, `list_trigger_filter_options`, `connect_trigger_source`

**Destinations** (your ad platforms)
`list_destinations`, `list_destination_types`, `list_action_types`, `connect_destination`, `check_handoff_status`, `disconnect_destination`, `list_conversions`, `create_conversion`

**Conversions and events**
`list_events`, `get_event_detail`

**Account**
`get_subscription`

The server also ships guided **prompts** (one-click workflows in clients that support them): set up conversion tracking, connect an ad platform, check recent conversions, and set up cookie consent.

**Set up cookie consent**

Read this website’s cookie consent settings and help me choose its banner integration.

> Help me set up cookie consent in Converly. Start with get_consent_settings for the website I choose. Explain what enabling its banner integration changes and ask before enabling it. If Converly has not seen the banner, confirm it is on this website. If my banner is not listed, offer to contact Converly support after asking me. Give no legal advice.

## Links

- Converly for AI assistants: https://converly.io/mcp
- Converly home: https://converly.io
- Pricing and free trial: https://converly.io/pricing

## Security and data handling

Declared for reviewers and anyone auditing this plugin before installing it.

**This plugin contains no executable code.** It contains manifests, two Markdown skills with metadata, documentation and logo images. There are no install or lifecycle hooks, no bundled binaries or minified code, and no `postinstall` steps. Installing the package downloads these files but runs no bundled code.

**Network endpoints contacted:**

- `https://app.converly.io/mcp` is the hosted Converly MCP server, and the only MCP endpoint configured by this plugin. It is declared in `.mcp.json`, `mcp.json` and `gemini-extension.json`. Cursor discovers it from the root `mcp.json`. All three files point to the same server using streamable HTTP.

**Credentials:** none are stored in, read by, or bundled with this plugin. Access is authorized through OAuth against the user's own Converly account on first use, and the resulting token is held by the MCP client, not by anything in this repository. The plugin never reads local files, environment variables, SSH keys, or `.env` files.

**Ad platform credentials never pass through this plugin or the MCP server.** Connecting a destination such as Google Ads or Meta returns a Converly-hosted link that the user opens in their own browser to authorize the platform directly.

**Scope:** the MCP server exposes named, purpose-scoped tools. There is no shell-execution tool and no catch-all passthrough. Destructive operations (deleting a flow, disconnecting a platform, changing the plan) require explicit user confirmation, and tools carry read-only and destructive annotations so clients can prompt appropriately.

**Telemetry:** none beyond the API requests the user's own actions generate.

## About this repository

This repository is the public home and documentation for the Converly MCP integration. It does not contain the server code. The server is a hosted part of Converly and runs at `https://app.converly.io/mcp`. For questions or issues with the MCP, open an issue here or contact Converly support.
