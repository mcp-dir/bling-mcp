# Bling

### Bling for Claude, ChatGPT and AI agents

Bling ERP (SMB and e-commerce management, by Locaweb) via the official v3 API, sales orders, products, contacts (customers/suppliers), payables/receivables, NF-e invoices, stock and registrations, over OAuth 2.0. Read-only. Pairs with the Banco MCP to reconcile finances with the bank statement. The platform provides the OAuth app, just click Authorize and log into your Bling account.

- 📊 **16 tools**
- ✏️ **Read and write**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Portuguese version](README.md) · [Full docs (PT-BR)](docs/)

---

## One-click install

### Claude (Web and Desktop)

[➕ Open in Claude and connect](https://claude.ai/customize/connectors?modal=add-custom-connector&mcpName=Bling&mcpServerUrl=https%3A%2F%2Fapi.mcp.ai%2Fp_bling)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors) → **+** → **Add custom connector** → name `Bling`, URL `https://api.mcp.ai/p_bling`.

### Cursor

[➕ Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=bling&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9ibGluZyJ9)

### VS Code (Copilot Chat)

[➕ Install in VS Code](vscode:mcp/install?name=bling&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_bling%22%7D)

### Any other MCP-over-HTTP client

```
https://api.mcp.ai/p_bling
```

---

## 16 tools

| Tool | Description |
|---|---|
| `bling_list_accounts` | Lista as contas Bling conectadas a este install — id, label. |
| `bling_list_pedidos_vendas` | Lista pedidos de venda (GET /pedidos/vendas). |
| `bling_get_pedido_venda` | Detalha um pedido de venda por id (GET /pedidos/vendas/{id}). |
| `bling_list_produtos` | Lista produtos (GET /produtos). |
| `bling_get_produto` | Detalha um produto por id (GET /produtos/{id}). |
| `bling_list_contatos` | Lista contatos (clientes/fornecedores) (GET /contatos). |
| `bling_get_contato` | Detalha um contato por id (GET /contatos/{id}). |
| `bling_list_contas_pagar` | Lista contas a pagar (GET /contas/pagar). |
| `bling_list_contas_receber` | Lista contas a receber (GET /contas/receber). |
| `bling_list_nfe` | Lista notas fiscais eletrônicas (GET /nfe). |
| `bling_get_nfe` | Detalha uma NFe por id (GET /nfe/{id}). |
| `bling_list_estoque_saldos` | Lista saldos de estoque por produto (GET /estoques/saldos). |
| `bling_list_categorias_produtos` | Lista categorias de produtos (GET /categorias/produtos). |
| `bling_list_formas_pagamento` | Lista formas de pagamento (GET /formas-pagamentos). |
| `bling_list_depositos` | Lista depósitos/almoxarifados (GET /depositos). |
| `bling_list_vendedores` | Lista vendedores (GET /vendedores). |

---

## Pricing

See [docs/precos.md](docs/precos.md) (PT-BR).

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_bling` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
