Contrato dos endpoints que o React do forms-meta consome em `/financeiro` (RF-01 a RF-04). Regras de cálculo fixadas pelas D-36 e D-40.

**As regras de negócio desta página são provisórias (D-40):** foram escolhidas pelo time de desenvolvimento como base para o setor financeiro reagir, porque nem o próprio setor sabe ainda o que quer ver. Cada ajuste pedido pelo financeiro entra aqui e no [[Registro de Decisões]].

## Regras comuns

- **Acesso:** todos exigem o JWT e a permissão do financeiro (D-29). Quem não tem acesso recebe 403; sem token, 401.
- **Empresa:** sempre a do token. Só o ADM escolhe outra com `?empresa_id=N`; qualquer outro papel que peça outra empresa recebe 403 (ver [[Multiempresa]]).
- **Dinheiro:** sempre texto com 2 casas (`"1234.50"`), nunca número, para não perder centavos no JavaScript.
- **Datas:** `AAAA-MM-DD`. Data inválida, período invertido ou valor fora da lista é **400** com o nome do campo, nunca ignorado em silêncio.
- **Cancelados:** títulos com `cStatus = CANCELADO` no Omie ficam fora de tudo (listas, resumos e fluxo). O Omie os manda com `cLiquidado = S`; sem o filtro, apareceriam como pagos (1.572 na Tática).
- **Contas fora do fluxo (D-43):** no fluxo de caixa e no fluxo por categoria, as contas marcadas `nao_fluxo` no Omie ficam **fora** do realizado e do previsto, como no relatório do próprio Omie. A tela pode incluí-las com `?incluir_fora_do_fluxo=true` (aceita só `true` ou `false`). Linha sem conta corrente definida continua. As listas de contas a pagar/receber não mudam.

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
| `categoria` | código ou grupo do Omie, vários por vírgula | todas |
| `incluir_fora_do_fluxo` | `true`, `false` | `false` (D-43) |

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
- **Totais em dois cortes:** `saldo_atual_no_fluxo` (só as contas do fluxo) e `saldo_atual` (todas). **A tela destaca o saldo do fluxo** e mostra o total geral ao lado (D-43): na Tática, 74% do saldo está em contas fora do fluxo.

## `GET /api/financeiro/ultima-atualizacao/`

```json
{"ultima_sincronizacao": "2026-11-24T15:55:00-03:00", "atualizado_ha": "há 15 min"}
```

A última execução **bem-sucedida** da sincronização da empresa ([[Sincronização]]). Sem nenhuma: os dois campos `null`.

## Categorias e gastos por categoria (D-41, D-42)

O código de categoria do Omie tem estrutura fixa: `1.xx` receitas, `2.xx` despesas, `0.xx` transferências; o 2º nível (`2.03`) é o **grupo** e o 3º (`2.03.01`) a **subcategoria**, onde os lançamentos ficam. A numeração que o usuário vê no Omie ("1.1 - Serviços Prestados", "3.1 - Despesas com Pessoal") é o plano de contas escrito **na descrição**: os endpoints agrupam e filtram pelo código e mostram a descrição como está.

### `GET /api/financeiro/fluxo-de-caixa/por-categoria/`

Para o gráfico de gastos/receitas por categoria.

| Parâmetro | Valores | Padrão |
|-----------|---------|--------|
| `data_de`, `data_ate` | `AAAA-MM-DD` | o mês atual |
| `tipo` | `despesas`, `receitas` | `despesas` |
| `base` | `realizado` (pago, por data de pagamento), `previsto` (em aberto + previsões, por vencimento) | `realizado` |

```json
{
  "data_de": "2026-11-01", "data_ate": "2026-11-30", "tipo": "despesas", "base": "realizado",
  "total": "1000.00",
  "categorias": [
    {
      "codigo": "2.03", "descricao": "3.1 - Despesas com Pessoal", "total": "750.00", "percentual": "75.00",
      "subcategorias": [
        {"codigo": "2.03.01", "descricao": "Salários", "total": "600.00", "percentual": "60.00"},
        {"codigo": "2.03.02", "descricao": "Encargos", "total": "150.00", "percentual": "15.00"}
      ]
    }
  ]
}
```

- Mesmas regras do fluxo de caixa (D-36, D-40, D-43): realizado pelas linhas de conta corrente, previsto pelo valor em aberto dos títulos + previsões válidas, cancelados fora, contas fora do fluxo fora (com o mesmo `?incluir_fora_do_fluxo=true`).
- **Valor líquido:** numa categoria de despesa, o dinheiro que voltou (estorno) é descontado; numa de receita, o que saiu é descontado.
- **Transferências (`0.xx`) ficam fora**: não são gasto nem receita.
- Grupos e subcategorias do maior para o menor; `percentual` é sobre o `total` (soma 100%, ou 99,99% por arredondamento). Categoria que somou zero não aparece.
- Lançamento com categoria apagada do Omie cai em "Categoria não cadastrada", para o total fechar.
- **Rateio não tratado (D-42):** o Omie põe uma categoria só em cada movimento; um título rateado entra inteiro nela. Nas despesas da Tática isso é desprezível (21 títulos); **nas receitas, cerca de 800 títulos rateados (546 com vencimento em 2026) podem cair na categoria errada**, e o gráfico de receitas pode não bater com o do Omie. Ver [[Integração Omie]], "Etapa 12".

### `GET /api/financeiro/categorias/`

Árvore das categorias da empresa, para o seletor do filtro:

```json
{"categorias": [
  {"codigo": "2.03", "descricao": "3.1 - Despesas com Pessoal", "tipo": "despesa", "subcategorias": [
    {"codigo": "2.03.01", "descricao": "Salários", "tipo": "despesa", "subcategorias": []}
  ]}
]}
```

`tipo`: `receita`, `despesa` ou `transferencia`.

### Filtro `?categoria=`

Em `contas-a-pagar/`, `contas-a-receber/` e `fluxo-de-caixa/`: `?categoria=2.03` (o grupo traz as subcategorias), `?categoria=2.03.01` ou vários separados por vírgula (`?categoria=2.03,1.01.02`). Código fora do formato é 400.

## Para revisar com o setor financeiro

Escolhas provisórias da D-40, a confirmar ou ajustar:

- [ ] **Título atrasado fora do período:** o previsto só considera vencimentos dentro do período. Um título de outubro ainda em aberto não aparece no previsto de novembro. Alternativa: somar os atrasados no primeiro período.
- [ ] **Transferências entre contas próprias** (`TRAP`/`TRAR`) entram no realizado como entrada e saída. O saldo fica certo, mas entradas e saídas aparecem infladas (1.127 + 1.129 linhas na Tática). Alternativa: tirá-las do fluxo consolidado.
- [ ] **Filtros e colunas** das contas a pagar/receber: hoje período de vencimento, situação e categoria. Candidatos: fornecedor/cliente, conta corrente, período por pagamento ou emissão, busca por documento.
- [ ] **Saldo por conta corrente:** quais dos saldos do Omie interessam (atual, conciliado, disponível, previsto). O total em destaque já está decidido (D-43).
- [ ] **Saldo realizado diferente do Omie (25/11/2026):** em novembro de 2026, o Omie mostrou 7.877,59 e o saldo realizado da API (`totais.realizado.saldo`, padrão do D-43) ficou em 84% disso. Descartado: linha sem conta corrente, lançamento com data futura e uma conta ou categoria isolada. A confirmar com o financeiro: qual tela/valor do Omie é a referência (saldo ou entradas, só realizado ou com previsto, quais contas). Depois, comparar dia a dia com `granularidade=dia`.
- [ ] **Situação "vence hoje"**: hoje conta como `a_vencer`; o Omie mostra separado.
