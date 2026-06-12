# Bling

### Bling para Claude, ChatGPT e agentes de IA

ERP Bling (gestão de SMB e e-commerce, da Locaweb) via API v3 oficial, pedidos de venda, produtos, contatos (clientes/fornecedores), contas a pagar/receber, NF-e, estoque e cadastros, por OAuth 2.0. Somente leitura. Pareia com o Banco MCP pra conciliar financeiro com o extrato do banco. A plataforma fornece o aplicativo OAuth, você só clica em Autorizar e loga com sua conta Bling.

- 📊 **16 ferramentas**
- ✏️ **Leitura e escrita**
- 💬 **Funciona com qualquer cliente MCP**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Login via magic-link (sem senha)**

[English version](README.en.md) · [Documentação completa](docs/) · [Skill pra agentes](skills/)

---

## Instalar em 1 clique

### Claude (Web e Desktop)

A Anthropic unificou a instalação de MCPs em `claude.ai/customize/connectors`. **O mesmo link serve pra Claude Web e Claude Desktop** (basta estar logado):

[➕ Abrir no Claude e conectar](https://claude.ai/customize/connectors?modal=add-custom-connector&mcpName=Bling&mcpServerUrl=https%3A%2F%2Fapi.mcp.ai%2Fp_bling)

**Manual** (se o deeplink não abrir): [claude.ai/customize/connectors](https://claude.ai/customize/connectors) → **+** → **Adicionar conector personalizado** → cole **Nome** `Bling` e **URL** `https://api.mcp.ai/p_bling`.

### Cursor

[➕ Instalar Bling no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=bling&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9ibGluZyJ9)

### VS Code (Copilot Chat)

[➕ Instalar Bling no VS Code](vscode:mcp/install?name=bling&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_bling%22%7D)

### ChatGPT, Manus, OpenClaw e mais 40+ clientes

Funciona em qualquer cliente MCP que suporte **MCP over HTTP**. A URL do servidor é sempre:

```
https://api.mcp.ai/p_bling
```

Detalhes por cliente: [INSTALL.md](INSTALL.md).

---

## Exemplos de uso

```
Liste os pedidos de venda dos últimos 7 dias
Quais contas a receber vencem esta semana?
Mostre os produtos com saldo de estoque baixo
```

---

## 16 ferramentas disponíveis

| Tool | Descrição |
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

Detalhe de cada tool: [docs/ferramentas.md](docs/ferramentas.md)

---

## Preços

Planos a partir do tier grátis. Veja [docs/precos.md](docs/precos.md).

---

## Privacidade & LGPD

- **Sub-processadores**: Bling, o LLM host que você escolher (Claude, ChatGPT, Cursor, agente próprio). Lista completa em [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Os dados retornados pelas tools são enviados ao **LLM host que você escolher**, sub-processador fora do nosso controle. Recomendamos planos com opt-out de treinamento.

---

## Perguntas frequentes

**O servidor é open source?**
O servidor é proprietário (hosted). Este repositório é o wrapper público com manifestos, docs e skills — tudo MIT.

**Posso usar com agente próprio (não Claude/Cursor)?**
Sim — qualquer cliente que suporte MCP over HTTP. URL: `https://api.mcp.ai/p_bling`.


---

## Suporte

- 📧 [bling@mcp.ai](mailto:bling@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/bling-mcp/issues)
- 📄 [docs/](docs/)

---

## Licença

MIT — veja [LICENSE](LICENSE). O servidor MCP em `api.mcp.ai/p_bling` é proprietário (hosted); este repositório (manifestos, docs, skills) é MIT.
