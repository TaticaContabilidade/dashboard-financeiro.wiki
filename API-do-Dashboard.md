Contrato dos endpoints que o React do forms-meta consome em `/financeiro` (RF-01 a RF-04). Regras de cálculo fixadas pelas D-36 e D-40.

**As regras de negócio desta página são provisórias (D-40):** foram escolhidas pelo time de desenvolvimento como base para o setor financeiro reagir, porque nem o próprio setor sabe ainda o que quer ver. Cada ajuste pedido pelo financeiro entra aqui e no [[Registro de Decisões]].

## Regras comuns

- **Acesso:** todos exigem o JWT e a permissão do financeiro (D-29). Quem não tem acesso recebe 403; sem token, 401.
- **Empresa:** sempre a do token. Só o ADM escolhe outra com `?empresa_id=N`; qualquer outro papel que peça outra empresa recebe 403 (ver [[Multiempresa]]).
- **Dinheiro:** sempre texto com 2 casas (`"1234.50"`), nunca número, para não perder centavos no JavaScript.
- **Datas:** `AAAA-MM-DD`. Data inválida, período invertido ou valor fora da lista é **400** com o nome do campo, nunca ignorado em silêncio.
- **Cancelados:** títulos com `cStatus = CANCELADO` no Omie ficam fora de tudo (listas, resumos e fluxo). O Omie os manda com `cLiquidado = S`; sem o filtro, apareceriam como pagos (1.572 na Tática).

## `GET /api/financeiro/contas-a-pagar/` e `/contas-a-receber/`

Parâmetros (todos opcionais):

| Parâmetro | Valores | Efeito |
|-----------|---------|--------|
| `data_de`, `data_ate` | `AAAA-MM-DD` | vencimento dentro do período |
| `situacao` | `a_vencer`, `vencido`, `pago` | só essa situação |
| `page`, `page_size` | inteiro (`page_size` até 100; padrão 20) | paginação |

Resposta:

```json
{
  "count": 25, "next": "...?page=2", "previous": null,
  "results": [{
    "codigo_titulo": 123, "numero_documento": "NF 10",
    "nome_cliente_fornecedor": "Fornecedor Alpha", "descricao_categoria": "Despesas Operacionais",
    "data_emissao": "2026-11-01", "data_vencimento": "2026-11-20", "data_pagamento": null,
    "valor_titulo": "1000.00", "valor_pago": "400.00", "valor_aberto": "600.00",
    "situacao": "vencido"
  }],
  "resumo": {
    "a_vencer": {"quantidade": 10, "total": "5000.00"},
    "vencido":  {"quantidade": 2,  "total": "600.00"},
    "pago":     {"quantidade": 13, "total": "8200.00"}
  }
}
```

- **Situação:** `pago` se o título está liquidado; senão `vencido` se o vencimento já passou; senão `a_vencer`. Baixa parcial continua `vencido`/`a_vencer` até quitar.
- **Resumo:** soma **todos** os títulos que passam pelos filtros, não só a página. `pago` soma o que foi pago (`valor_pago`, com juros e descontos); `vencido` e `a_vencer` somam o que **ainda falta** (`valor_aberto`), para a baixa parcial não contar o valor inteiro.
- Ordem: vencimento, depois código do título.

## `GET /api/financeiro/fluxo-de-caixa/`

| Parâmetro | Valores | Padrão |
|-----------|---------|--------|
| `data_de`, `data_ate` | `AAAA-MM-DD` | o mês atual |
| `granularidade` | `dia`, `semana` (segunda a domingo), `mes` | `mes` |

```json
{
  "data_de": "2026-11-01", "data_ate": "2026-11-30", "granularidade": "mes",
  "periodos": [{
    "inicio": "2026-11-01", "fim": "2026-11-30",
    "realizado": {"entradas": "1000.00", "saidas": "400.00", "saldo": "600.00"},
    "previsto":  {"entradas": "2300.00", "saidas": "700.00", "saldo": "1600.00"}
  }],
  "totais": {
    "realizado": {"entradas": "1000.00", "saidas": "400.00", "saldo": "600.00"},
    "previsto":  {"entradas": "2300.00", "saidas": "700.00", "saldo": "1600.00"}
  }
}
```

- **Realizado:** linhas de conta corrente (`financeiro_lancamentos_conta`) por **data de pagamento**, somando `valor` (o `nValPago` da linha), nunca o total do movimento (D-36).
- **Previsto:** títulos não liquidados por **vencimento**, somando o que falta (`valor_aberto`), mais as previsões de contrato ainda válidas (D-36). Um título com baixa parcial aparece com a parte paga no realizado e o resto no previsto, sem contar duas vezes.
- `saldo` é entradas − saídas do período, não o saldo bancário.
- Só aparecem os períodos com algum valor.

## `GET /api/financeiro/saldos/`

| Parâmetro | Valores | Padrão |
|-----------|---------|--------|
| `data` | `AAAA-MM-DD` | hoje |

```json
{
  "data": "2026-11-24",
  "contas": [{
    "codigo": 123, "descricao": "Banco A", "tipo": "CC", "ativa": true, "fora_do_fluxo": false,
    "data_saldo": "2026-11-24",
    "saldo_atual": "1500.50", "saldo_conciliado": "1450.00", "saldo_disponivel": "1400.00",
    "saldo_atual_previsto": "1800.00", "limite_credito": null
  }],
  "totais": {"saldo_atual": "1700.50", "saldo_atual_no_fluxo": "1500.50"}
}
```

- O saldo vem do `ListarExtrato` do Omie. A sincronização grava o saldo **do dia** de cada conta ativa e guarda os dias anteriores como histórico ([[Banco de Dados]]). Para cada conta vale o **último saldo gravado até a data pedida**; `data_saldo` diz de quando ele é, para a tela avisar quando não for do dia.
- O histórico começa na primeira sincronização (24/11/2026 na Tática): antes disso não há saldo gravado.
- Lista as contas ativas (com ou sem saldo) e as inativas que tenham saldo até a data. Ordem: ativas primeiro, depois por descrição.
- Campo que o Omie não informou vem `null`, não zero.
- **Totais em dois cortes**, porque a regra das contas fora do fluxo ainda não foi decidida (backlog 4.1b): `saldo_atual` soma todas as contas, `saldo_atual_no_fluxo` só as que não estão marcadas `nao_fluxo`. A tela escolhe qual mostrar.

## `GET /api/financeiro/ultima-atualizacao/`

```json
{"ultima_sincronizacao": "2026-11-24T15:55:00-03:00", "atualizado_ha": "há 15 min"}
```

A última execução **bem-sucedida** da sincronização da empresa ([[Sincronização]]). Sem nenhuma: os dois campos `null`.

## Gastos por categoria (proposta aprovada, D-41; ainda não implementado)

Para o gráfico de gastos/receitas por categoria do frontend:

- **`GET /api/financeiro/fluxo-de-caixa/por-categoria/`** com `data_de`, `data_ate`, `tipo` (`despesas` ou `receitas`) e `base` (`realizado` ou `previsto`). Devolve os grupos de categoria (2º nível do código, ex.: `2.03`) já somados, cada um com as subcategorias, o total e o percentual, do maior para o menor.
- **Código × descrição:** o código interno do Omie segue um padrão fixo (`1.xx` receitas, `2.xx` despesas, `0.xx` transferências); a numeração que o usuário vê no Omie ("1.1 - Serviços Prestados", "3.1 - Despesas com Pessoal") é o plano de contas escrito **na descrição**. O endpoint agrupa e filtra pelo código e mostra a descrição como está.
- **Transferências (`0.xx`) ficam fora**: não são gasto nem receita.
- **Valor líquido de estornos:** dinheiro que voltou numa categoria de despesa é descontado dela.
- Lançamento com categoria apagada do Omie cai em "Categoria não cadastrada", para o total fechar.
- Junto: **`GET /api/financeiro/categorias/`** (árvore para o seletor) e o filtro **`?categoria=`** em contas a pagar/receber e fluxo (grupo traz as subcategorias; vários separados por vírgula).
- Depende da etapa 12 do teste real (rateio), em [[Integração Omie]].

## Para revisar com o setor financeiro

Escolhas provisórias da D-40, a confirmar ou ajustar:

- [ ] **Título atrasado fora do período:** o previsto só considera vencimentos dentro do período. Um título de outubro ainda em aberto não aparece no previsto de novembro. Alternativa: somar os atrasados no primeiro período.
- [ ] **Transferências entre contas próprias** (`TRAP`/`TRAR`) entram no realizado como entrada e saída. O saldo fica certo, mas entradas e saídas aparecem infladas (1.127 + 1.129 linhas na Tática). Alternativa: tirá-las do fluxo consolidado.
- [ ] **Contas fora do fluxo** (`nao_fluxo`): ainda entram no realizado. Decisão pendente em [[Integração Omie]], "Etapa 11" (backlog 4.1b).
- [ ] **Filtros e colunas** das contas a pagar/receber: hoje só período de vencimento e situação. Candidatos: categoria, fornecedor/cliente, conta corrente, período por pagamento ou emissão, busca por documento.
- [ ] **Saldo por conta corrente:** qual total mostrar (todas as contas ou só as do fluxo) e quais dos saldos do Omie interessam (atual, conciliado, disponível, previsto).
- [ ] **Situação "vence hoje"**: hoje conta como `a_vencer`; o Omie mostra separado.
