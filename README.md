# Nitrosend for GitHub Copilot

<img src="assets/logo.png" alt="Nitrosend orange N mark" width="96" />

Prepare and review email campaigns, automation flows, contacts and transactional messages from GitHub Copilot through Nitrosend's hosted MCP server. The bundled `nitrosend-email` skill keeps account selection, sender, audience, consent and live-send review explicit. A free Nitrosend plan is available.

## Install

Nitrosend is listed in [awesome-copilot](https://github.com/github/awesome-copilot), the default plugin marketplace for GitHub Copilot in VS Code, Copilot CLI and the GitHub Copilot app. The plugin installs the Nitrosend MCP server and the `nitrosend-email` skill.

**Copilot CLI:**

```sh
copilot plugin install nitrosend@awesome-copilot
```

**VS Code:** open the agent plugins view, search `nitrosend`, then install.

**MCP server only:** Nitrosend is also in the [GitHub MCP registry](https://github.com/mcp/com.nitrosend/nitrosend). Search `@mcp nitrosend` in the VS Code Extensions view and install. To set it up by hand, add this server to `.vscode/mcp.json` (keep any servers already in the file):

```json
{
  "servers": {
    "nitrosend": {
      "type": "http",
      "url": "https://api.nitrosend.com/mcp"
    }
  }
}
```

Every route connects to `https://api.nitrosend.com/mcp` and signs in with browser OAuth: VS Code or Copilot CLI asks you to authenticate when it first connects to the server. No API key is needed. Choose the intended Nitrosend login, then ask for account status to confirm the selected account and brand before preparing work. This repository stores no API key, sender credential or customer data.

Full walkthrough: [nitrosend.com/integrations/github-copilot](https://nitrosend.com/integrations/github-copilot) and the [VS Code (Copilot) docs](https://docs.nitrosend.com/integrations/vscode).

Nitrosend's [MCP guide](https://docs.nitrosend.com/mcp) covers setup and authentication. [Privacy](https://nitrosend.com/privacy), [terms](https://nitrosend.com/terms) and [contact by email](mailto:contact@nitrosend.com) are available for review. The production MCP tool list and schemas are authoritative; features may differ by account, brand and permissions. Preparing or testing a message does not send it live. Confirm the exact sender, audience and content before a live send or contact import, then read back the provider state.

The [Nitrosend Claude plugin](https://github.com/nitrosend/claude) and [Gemini CLI extension](https://github.com/nitrosend/gemini) are separate first-party packages for those hosts. This repository is MIT licensed and maintained by Nitrosend.
