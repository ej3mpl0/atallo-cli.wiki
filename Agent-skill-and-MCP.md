## Ask an agent about the Xunta catalogue

Atallo provides an [agent skill](https://github.com/ej3mpl0/atallo-cli/blob/main/.agents/skills/atallo/SKILL.md) and a local [Model Context Protocol](https://modelcontextprotocol.io/) server. You can use them together or separately. Both work with an existing [Atallo checkout](https://github.com/ej3mpl0/atallo-cli/wiki/Getting-started) and Node.js 22 or 24.

The skill explains how to distinguish similar procedures, interpret dates and guide someone to the correct official service. The MCP server gives the agent six read-only tools. The public website runs independently. It has no remote MCP endpoint.

## Use the skill in Codex

Open the repository in a new Codex session so it can discover `.agents/skills/atallo/SKILL.md`. Start a question with `$atallo` to invoke it explicitly.

> $atallo I want to fish from the coast in Galicia. Which procedure do I need, what can I prepare here and where do I submit it?

The agent should identify `PE405A`, distinguish a printable form from SIPMAR and give you the official link. If you ask only “Quero pescar”, expect it to clarify sea or river first. Without the MCP connection, the skill can use [offline CLI commands](https://github.com/ej3mpl0/atallo-cli/wiki/Terminal) in this checkout.

## Connect a local MCP client

Use any client that supports stdio. Configure it to launch `node` with the absolute path to `mcp.mjs`. The client starts the process. You do not need to start the local web server.

From the repository root, choose the example for your shell.

**PowerShell**

```powershell
codex mcp add atallo -- node (Resolve-Path -LiteralPath .\mcp.mjs).Path
codex mcp get atallo
```

**macOS or Linux**

```sh
codex mcp add atallo -- node "$PWD/mcp.mjs"
codex mcp get atallo
```

For clients using an `mcpServers` JSON configuration, replace the example path with the absolute path on your computer. A Windows path such as `C:/Projects/atallo-cli/mcp.mjs` also works.

```json
{
  "mcpServers": {
    "atallo": {
      "command": "node",
      "args": ["/absolute/path/to/atallo-cli/mcp.mjs"]
    }
  }
}
```

Reconnect the client after configuration. To remove the Codex entry, run `codex mcp remove atallo`.

## Try the tools

| Tool | Example arguments | What to look for |
| --- | --- | --- |
| `atallo_search` | `{"query":"Quero pescar","limit":2}` | Both sea and freshwater licences. Omit the query to browse. |
| `atallo_procedure` | `{"code":"PE405A","lang":"es"}` | Steps, official page, service and available forms. |
| `atallo_prepare` | `{"code":"MT806A"}` | A blank checklist and handover instructions. |
| `atallo_calendar` | `{"month":"2026-12","query":"IN425B"}` | Published events in Madrid time. Omit the month for upcoming dates. |
| `atallo_changes` | `{"limit":3}` | Individual additions, removals and revisions, with detection times. |
| `atallo_archive` | `{"query":"ED202A"}` | Historical listings for codes absent from the current guide. |

Choose `lang` as `gl` (default) or `es`. Lists accept `limit` from 1 to 20, default 5, and a zero-based `offset`. Compare the returned items with `total` before assuming you have every match.

## Keep the catalogue current

Check `sourceDate` and `checkedAt`. To update the local data, run `node atallo.mjs actualizar` from the repository root and wait for the update to finish. The next tool call picks up the completed snapshot in the same session. See [catalogue updates](https://github.com/ej3mpl0/atallo-cli/wiki/Catalogue-updates) for requirements.

The server reads local public data over standard input and output. It does not open a port, sign in, pay, submit forms or send your query to the Xunta. Your agent client can still process the conversation. Use public keywords and codes, and keep personal information, case numbers, credentials and documents out of prompts and tool arguments.

[Privacy](https://github.com/ej3mpl0/atallo-cli/wiki/Privacy) · [Local HTTP API](https://github.com/ej3mpl0/atallo-cli/wiki/Local-API) · [Development and tests](https://github.com/ej3mpl0/atallo-cli/wiki/Development)
