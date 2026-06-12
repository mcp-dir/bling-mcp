# Ferramentas

Bling expõe 16 ferramentas.

### 1. `bling_list_accounts`
**Input**: `account` (opcional)

Lista as contas Bling conectadas a este install — id, label.

### 2. `bling_list_pedidos_vendas`
**Input**: `pagina` (opcional), `limite` (opcional), `dataInicial` (opcional), `dataFinal` (opcional), `idContato` (opcional), `numero` (opcional), `account` (opcional)

Lista pedidos de venda (GET /pedidos/vendas).

### 3. `bling_get_pedido_venda`
**Input**: `id`, `account` (opcional), `ids` (opcional)

Detalha um pedido de venda por id (GET /pedidos/vendas/{id}).

### 4. `bling_list_produtos`
**Input**: `pagina` (opcional), `limite` (opcional), `nome` (opcional), `codigo` (opcional), `idCategoria` (opcional), `tipo` (opcional), `criterio` (opcional), `account` (opcional)

Lista produtos (GET /produtos).

### 5. `bling_get_produto`
**Input**: `id`, `account` (opcional), `ids` (opcional)

Detalha um produto por id (GET /produtos/{id}).

### 6. `bling_list_contatos`
**Input**: `pagina` (opcional), `limite` (opcional), `pesquisa` (opcional), `idTipoContato` (opcional), `numeroDocumento` (opcional), `idVendedor` (opcional), `uf` (opcional), `account` (opcional)

Lista contatos (clientes/fornecedores) (GET /contatos).

### 7. `bling_get_contato`
**Input**: `id`, `account` (opcional), `ids` (opcional)

Detalha um contato por id (GET /contatos/{id}).

### 8. `bling_list_contas_pagar`
**Input**: `pagina` (opcional), `limite` (opcional), `dataEmissaoInicial` (opcional), `dataEmissaoFinal` (opcional), `dataVencimentoInicial` (opcional), `dataVencimentoFinal` (opcional), `situacao` (opcional), `idContato` (opcional), `account` (opcional)

Lista contas a pagar (GET /contas/pagar).

### 9. `bling_list_contas_receber`
**Input**: `pagina` (opcional), `limite` (opcional), `dataEmissaoInicial` (opcional), `dataEmissaoFinal` (opcional), `dataVencimentoInicial` (opcional), `dataVencimentoFinal` (opcional), `situacao` (opcional), `idContato` (opcional), `account` (opcional)

Lista contas a receber (GET /contas/receber).

### 10. `bling_list_nfe`
**Input**: `pagina` (opcional), `limite` (opcional), `dataEmissaoInicial` (opcional), `dataEmissaoFinal` (opcional), `situacao` (opcional), `tipo` (opcional), `numeroLoja` (opcional), `account` (opcional)

Lista notas fiscais eletrônicas (GET /nfe).

### 11. `bling_get_nfe`
**Input**: `id`, `account` (opcional), `ids` (opcional)

Detalha uma NFe por id (GET /nfe/{id}).

### 12. `bling_list_estoque_saldos`
**Input**: `idsProdutos` (opcional), `codigos` (opcional), `account` (opcional)

Lista saldos de estoque por produto (GET /estoques/saldos).

### 13. `bling_list_categorias_produtos`
**Input**: `pagina` (opcional), `limite` (opcional), `account` (opcional)

Lista categorias de produtos (GET /categorias/produtos).

### 14. `bling_list_formas_pagamento`
**Input**: `pagina` (opcional), `limite` (opcional), `account` (opcional)

Lista formas de pagamento (GET /formas-pagamentos).

### 15. `bling_list_depositos`
**Input**: `pagina` (opcional), `limite` (opcional), `account` (opcional)

Lista depósitos/almoxarifados (GET /depositos).

### 16. `bling_list_vendedores`
**Input**: `pagina` (opcional), `limite` (opcional), `account` (opcional)

Lista vendedores (GET /vendedores).

## Prompts de exemplo

```
Liste os pedidos de venda dos últimos 7 dias
Quais contas a receber vencem esta semana?
Mostre os produtos com saldo de estoque baixo
```
