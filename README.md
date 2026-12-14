<p align="center"><img src="assets/icon-512.png" width="96" height="96" alt="Printlooper"></p>

# Printlooper for AI assistants

[Printlooper](https://printlooper.com) is a 3D printing marketplace. Designers sell 3D designs, sellers sell printed products in their own shops, and print shops print and ship every order.

This repository connects Printlooper to AI assistants and coding agents through its remote [Model Context Protocol](https://modelcontextprotocol.io) server:

```
https://api.printlooper.com/mcp
```

It is a remote server (Streamable HTTP). There is nothing to install or run, and no API key. Public tools work without an account. Tools that act on an account open a Printlooper sign-in page in your browser (OAuth 2.1), where you approve the assistant.

## What you can ask

Without an account:

- "Find a 3D printable planter and print shops that can print it in PETG."
- "Which print shops in Texas print in multiple colors?"
- "Find magnets that fit a 3D printed box lid."
- "Check that this STL can be printed and give me a link to order it." The assistant gives you a link; you pay on printlooper.com.

With a free Printlooper account:

- Designers and sellers: "Show my listings and this month's orders", "Pause my oldest listing", "Add these photos to my planter listing", "Write a post about my new design with its link."
- Print shops: "What jobs are open?", "How do my PLA prices compare with other shops?", "Add PETG in glossy black", "Stop taking orders this week."
- In assistants other than Claude: "Make a printable phone stand shaped like a cat" or "Design a magnetic mount around four 10x3 mm magnets." These use your Printlooper AI credits.

Publishing a listing for the first time, confirming the rights to a design and paying always happen on printlooper.com.

## Add it

| App | How |
|---|---|
| Claude | Settings, Connectors, Browse connectors, search "Printlooper". Or add a custom connector with the address above |
| ChatGPT | Plugins, Add, Add custom MCP server. Paste the address and pick "OAuth or no authentication" |
| Claude Code | `claude mcp add --transport http printlooper https://api.printlooper.com/mcp`, or install this repository as a plugin: `/plugin marketplace add Printlooper/printlooper-ai-plugin` then `/plugin install printlooper@printlooper` |
| Cursor | [Add to Cursor](https://cursor.com/install-mcp?name=printlooper&config=eyJ1cmwiOiJodHRwczovL2FwaS5wcmludGxvb3Blci5jb20vbWNwIn0%3D), or add `"printlooper": { "url": "https://api.printlooper.com/mcp" }` under `mcpServers` in `~/.cursor/mcp.json` |
| VS Code | [Add to VS Code](https://vscode.dev/redirect/mcp/install?name=printlooper&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.printlooper.com%2Fmcp%22%7D), or add `"printlooper": { "type": "http", "url": "https://api.printlooper.com/mcp" }` under `servers` in your `mcp.json` |
| Codex | `codex mcp add printlooper --url https://api.printlooper.com/mcp`, then `codex mcp login printlooper` |
| Windsurf | Add `"printlooper": { "serverUrl": "https://api.printlooper.com/mcp" }` under `mcpServers` in `~/.codeium/windsurf/mcp_config.json` |
| Kiro | [Add to Kiro](https://kiro.dev/launch/mcp/add/?name=Printlooper&config=%7B%22url%22%3A%22https%3A%2F%2Fapi.printlooper.com%2Fmcp%22%7D) |
| Antigravity | Install this repository as a plugin. It reads `.antigravity-plugin/plugin.json` and `mcp_config.json` |
| Gemini CLI | `gemini extensions install https://github.com/Printlooper/printlooper-ai-plugin` |
| Hermes Agent | `hermes plugins install Printlooper/printlooper-ai-plugin`, then `hermes mcp login printlooper` |
| Anything else | Add it as a remote HTTP MCP server with the address above |

When the assistant first needs your account, it opens the Printlooper sign-in page. Approve it there. Never paste a Printlooper password or token into a chat. You can disconnect an assistant any time under Settings, Integrations, Connected apps on printlooper.com.

## What this plugin runs and sends

- It runs nothing on your computer. Every file here is a manifest that points your assistant at `https://api.printlooper.com/mcp`.
- Every tool call goes to Printlooper's own server at api.printlooper.com, run by Printlooper LLC. Nothing is sent to anyone else.
- Without an account, the server gets only what the tool needs: your search words, filters, or the link to a model you ask it to check.
- With an account, the assistant signs in with OAuth 2.1 (PKCE, with a Client ID Metadata Document or Dynamic Client Registration). Your assistant stores the token. Printlooper never sees your assistant's chats, only the tool calls.
- Some account tools change things: edit, pause or resume a listing, add photos, set a print shop's prices, materials or capacity. They are marked as changing data, so most assistants ask before each call. None of them takes payment or moves money.
- Making a 3D model with AI (`generate_3d_model`, `design_with_hardware`) spends the account's Printlooper AI credits. It needs a separate permission you approve on printlooper.com, and the tools tell the assistant to state the cost and get your agreement first. Buying credits or changing a plan only happens on printlooper.com. Claude does not list these tools.
- The tool list is served by the server and can change between versions of this repository.

How Printlooper handles your data: https://printlooper.com/privacy

## Try it without an assistant

```bash
curl -s https://api.printlooper.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

Or run the MCP Inspector (`npx @modelcontextprotocol/inspector`) against the same address with the Streamable HTTP transport.

## Listed in

- Claude connector directory
- Official MCP Registry as `com.printlooper/printlooper`

## More

- Guide for people: https://printlooper.com/integrations/ai-assistants
- Developer guide, every tool and the sign-in details: https://printlooper.com/developers
- Privacy policy: https://printlooper.com/privacy
- Support: support@printlooper.com

This repository holds only the manifests that point at the hosted server. The server itself is not open source.
