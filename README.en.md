# FinCEN (EUA)

### FinCEN (EUA) for Claude, ChatGPT and AI agents

Checks whether a name is on the FinCEN (US financial crimes) lists, for compliance and AML due diligence. Platform-hosted, no credentials, pay per query with prepaid credit.

- 📊 **1 tool**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Portuguese version](README.md) · [Full docs (PT-BR)](docs/)

---

## One-click install

### Claude (Web and Desktop)

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → name `FinCEN (EUA)`, URL `https://api.mcp.ai/p_fincen`.

### Cursor

[➕ Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=fincen&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9maW5jZW4ifQ==)

### VS Code (Copilot Chat)

[➕ Install in VS Code](vscode:mcp/install?name=fincen&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_fincen%22%7D)

### Any other MCP-over-HTTP client

```
https://api.mcp.ai/p_fincen
```

---

## 1 tool

| Tool | Description |
|---|---|
| `fincen_consultar` | Verifica se um nome consta nas listas do FinCEN (crimes financeiros dos EUA), para diligência de compliance e AML. |

---

## Pricing

See [docs/precos.md](docs/precos.md) (PT-BR).

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_fincen` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
