# Qt Documentation MCP

The hosted Qt Documentation MCP server gives the agent structured
access to official Qt documentation instead of relying on training
data. This Qt 5 adaptation bundles it again because the server now
serves **Qt 5.15** documentation alongside Qt 6.8 LTS, 6.11 and
6.12.

**Endpoint:** `https://qt-docs-mcp.qt.io/mcp`

## Pin every lookup to Qt 5.15

The server defaults to the latest Qt release. An unpinned lookup
therefore returns Qt 6 documentation, which is exactly the failure
mode these skills exist to prevent. The skills instruct the agent
to pin framework lookups as follows:

| Tool | Required arguments for this fork |
|------|----------------------------------|
| `qt_documentation_search` | `product="qt"`, `version="5.15"` |
| `qt_documentation_read` | `version="5.15"` |

Notes:

- Use `version="5.15"`, not `"5.15.0"` — the server rejects the
  three-component form for the 5.15 docset and resolves `"5.15"`
  to the current 5.15.x documentation.
- Treat results labelled with any other version as
  non-authoritative for a Qt 5.15 target, even if the API looks
  similar.
- Use the MCP for uncertain API details (signatures, properties,
  default values, since-version), not as a substitute for the
  Qt 5 rules encoded in the skills.

## Setup

Plugin installs (Claude Code, Cursor) register the server from
the repository's `.mcp.json` automatically. For other MCP
clients, register it manually — adjust the field names to your
client's configuration format:

```json
{
  "mcpServers": {
    "qt-docs": {
      "type": "http",
      "url": "https://qt-docs-mcp.qt.io/mcp"
    }
  }
}
```

To verify, ask the agent to look up a Qt 5.15 API (for example
the QML `Connections` type) and check that the result is labelled
with a 5.15.x version.

## Offline alternative

Where outbound HTTPS is unavailable (intranet or embedded build
environments), the community
[jztan/qt4-doc-mcp-server](https://github.com/jztan/qt4-doc-mcp-server)
serves a locally installed Qt documentation set — Qt 4.8, Qt 5 or
Qt 6, one at a time — over MCP. Point `QT_DOC_BASE` at a local
Qt 5.15 HTML documentation tree. Its helper script only downloads
Qt 4.8.4 documentation, so the Qt 5.15 docs must be supplied
locally; expect roughly 500 MB for docs, cache and search index.
