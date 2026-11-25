## Contas

**Cada empresa tem a própria conta Omie** (D-32, que revoga a conta única da D-10). Ver [[Multiempresa]].

## Credenciais

- **Onde ficam:** no banco, no model `ContaOmie` (tabela `omie_contas`), uma por empresa. `app_key` e `app_secret` são guardados **cifrados** com Fernet (`apps/omie/cifra.py`).
- **A chave de cifra** fica na variável `OMIE_CREDENCIAIS_CHAVE`, nunca no banco. Assim, um dump do banco sozinho não expõe as credenciais (RNF-03). Ver [[Deploy]].
- **Rotação da chave:** a variável aceita várias chaves separadas por vírgula, e a primeira cifra os valores novos. Para trocar: coloque a nova na frente (`NOVA,ANTIGA`), rode `manage.py recifrar_contas_omie` e remova a antiga.
- **Cadastro:** `manage.py configurar_conta_omie --empresa-id N`, que pede as credenciais no terminal sem eco e nunca por argumento. `--desativar` desliga a sincronização da empresa sem apagar as credenciais.
- **Leitura:** só por `ContaOmie.credenciais()`, no momento de montar a chamada ao Omie. As credenciais nunca vão para serializer, log ou `repr`.

## Como é uma chamada

Todas as chamadas são `POST` com JSON para `https://app.omie.com.br/api/v1/<módulo>/<serviço>/`:

```json
{"call": "ListarContasPagar", "app_key": "...", "app_secret": "...", "param": [{"pagina": 1, "registros_por_pagina": 100}]}
```

As datas vão no formato `dd/mm/aaaa`.

**Confirmado com o Omie real (2026-11-10):** uma chamada com credencial inventada voltou **HTTP 403** com `faultstring: "A chave de acesso não está preenchida ou não é válida."` e `faultcode: "SOAP-ENV:Server"`. O formato da chamada está correto, e esse erro é classificado como credencial.

## Cliente implementado (PR #4)

- **`apps/omie/cliente.py` (`ClienteOmie`):** `chamar()` e `listar()` (paginação), com atalhos para os métodos da tabela abaixo.
- **`apps/omie/erros.py`:** classifica cada resposta pelo que a sincronização deve fazer (transitório, limite, redundante, bloqueio, credencial, permanente). Fault desconhecido conta como permanente, para não insistir.
- **`apps/omie/limitador.py`:** trava de taxa por janela deslizante (800/min por IP, 200/min por app_key + método). Ver "Limites de consumo".
- **Novas tentativas** só para falha de rede/5xx: duas, com espera de 2 s e 5 s. O resto sobe na primeira vez.
- **`manage.py testar_conta_omie --empresa-id N`:** responde as pendências abaixo com uma conta real e mostra só contagens e estrutura, nunca valores.

## Mapeamento dos endpoints (levantado em 2026-11-10)

Fonte: documentação oficial em `app.omie.com.br/api/v1/...`, mais a central de ajuda (links em "Referências").

| Para quê | Serviço / método | Filtro incremental | Observações |
|----------|------------------|--------------------|-------------|
| Contas a pagar | `financas/contapagar/` · `ListarContasPagar` | `filtrar_por_data_de`/`_ate` + `filtrar_apenas_inclusao`/`filtrar_apenas_alteracao` | Status: `CANCELADO`, `PAGO`, `LIQUIDADO`, `EMABERTO`, `PAGTO_PARCIAL`, `VENCEHOJE`, `AVENCER`, `ATRASADO`. Id: `codigo_lancamento_omie`. Datas de inclusão/alteração em `info.dInc`/`dAlt` |
| Contas a receber | `financas/contareceber/` · `ListarContasReceber` | Mesmos filtros | Mesma estrutura, com cliente no lugar de fornecedor |
| Movimentos (títulos + baixas + conta corrente) | `financas/mf/` · `ListarMovimentos` | `dDtAltDe`/`dDtAltAte`, `dDtIncDe`/`dDtIncAte` | Cobre contas a pagar e a receber (`cNatureza` P/R), baixas e lançamentos em conta corrente. Traz `resumo` com `nValPago`, `nValAberto` e `cLiquidado`. A documentação diz que, sem `dDtEmisDe`/`dDtEmisAte`, devolve só os últimos 30 dias; **com `dDtAltDe`/`dDtAltAte` isso não acontece** (teste real, ver abaixo). Máximo de **100 por página** |
| Saldos por conta | `financas/extrato/` · `ListarExtrato` | Por período (`dPeriodoInicial`/`Final`) | `nSaldoAtual`, `nSaldoAtualPrevisto`, `nSaldoConciliado`. `cExibirApenasSaldo` traz só os saldos. Uma chamada por conta corrente |
| Contas correntes | `geral/contacorrente/` · `ListarContasCorrentes` | `filtrar_por_data_de` + `filtrar_apenas_alteracao` | `nCodCC`, `descricao`, `tipo_conta_corrente`, `saldo_inicial`, `inativo` |
| Categorias | `geral/categorias/` · `ListarCategorias` | **Não tem** | `codigo`, `descricao`, `conta_receita`/`conta_despesa`, `categoria_superior`. Releitura completa (cadastro pequeno) |
| Clientes e fornecedores | `geral/clientes/` · `ListarClientes` | `filtrar_por_data_de` + `filtrar_apenas_alteracao` | `codigo_cliente_omie`, `razao_social`, `nome_fantasia`, `cnpj_cpf`, `inativo` |

## Limites de consumo (artigo de 14/09/2026)

| Limite | Valor |
|--------|-------|
| Por **IP** | 960 requisições/min |
| Por IP + app_key + método | 240 requisições/min |
| Simultâneas por IP + app_key + método | 4 (alguns métodos: 1). Escritas simultâneas não são permitidas |
| Registros por página | **100** (confirmado no teste real de 2026-11-12: pedindo 500, o `ListarMovimentos` devolve 100). A documentação era conflitante (50/100/500) |
| Consulta repetida ao mesmo id em menos de 60 s | Só a primeira devolve dados |
| Erros não tratados | Na 10ª requisição com erro (mesmo IP + app_key + método): **bloqueio de 30 min (HTTP 425)** |

**A janela é fixa ou deslizante?** A documentação não diz. O cliente assume a **deslizante** (conta as requisições dos últimos 60 s a cada momento), que é a hipótese mais restritiva e serve para as duas. Os contadores não acumulam: o que tem mais de 60 s sai da conta.

**Consequências para o desenho:**

- **O limite por IP é compartilhado entre todas as empresas.** Todas as sincronizações saem do mesmo IP do Render, então as 960/min são o teto global do sistema, somando todas as empresas (ver [[Multiempresa]]).
- **Erro repetido derruba a empresa por 30 min.** Uma credencial errada, tentada a cada 5 min, chega ao bloqueio em menos de uma hora. A sincronização precisa parar de tentar quando a falha não for passageira (ver [[Sincronização]]).

## Custo da API (comunicado de 14/09/2026)

- **A API do Omie deixou de ser gratuita:** **R$ 49,90 por mês por aplicativo**, cobrados na fatura do Omie. O acesso é pausado se a fatura atrasar.
- **Isenções:** apps contratados oficialmente pela **Omie.Store** (parceiros certificados), integrações bancárias e Omie.PDV.
- **Impacto no multiempresa:** cada empresa usa o próprio Omie, logo o próprio aplicativo, e paga a própria mensalidade. Ver a decisão em aberto abaixo.

## Webhooks

- **Existem.** São configurados por empresa, na Área do Desenvolvedor do Omie, por um perfil Administrador.
- **Entrega:** `POST` em ordem (FIFO) por aplicativo e endpoint. A fila principal tem timeout de 7 s e 3 tentativas. Se falhar, o evento vai para uma fila de espera (DLQ), com uma tentativa a cada 10 min por até 5 dias. Enquanto um evento falha, os seguintes ficam parados.
- **O que a documentação não diz:** a lista de eventos financeiros, o formato do payload e qualquer **assinatura** que permita validar a origem. Se forem usados, o endpoint precisa de um segredo próprio por empresa (por exemplo, um token na URL), e o recomendado é só gravar o evento e responder 2xx na hora.

## Proposta de uso (aguardando decisão)

1. **Fonte principal de títulos e baixas: `ListarMovimentos`.** Ele cobre a pagar e a receber num método só e já traz o resumo pago/aberto e a data de pagamento, que é o necessário para o fluxo de caixa realizado. `ListarContasPagar`/`ListarContasReceber` entram só se faltar algum campo. **O teste real confirmou que ele serve** (ver "Teste real com a conta da Tática"), com nome de fornecedor/cliente e de categoria vindos dos cadastros auxiliares.
2. **Saldos por `ListarExtrato`** (uma chamada por conta corrente, só saldos).
3. **Cadastros auxiliares** (categorias, contas correntes, clientes/fornecedores): uma vez por dia, na reconciliação.
4. **Incremental com granularidade de dia.** Os filtros de alteração aceitam só a data, sem hora. Cada rodada pede "alterados de ontem até hoje" e grava por *upsert* (`empresa_id` + id do Omie). Rebusca o que mudou no dia, mas não perde nada na virada da meia-noite.

## Teste real com a conta da Tática (2026-11-12)

Saída do `testar_conta_omie --empresa-id 1`, rodado pelo usuário. Só contagens e nomes de campos; nenhum valor saiu da máquina dele.

**Respostas às pendências:**

| Dúvida | Resultado |
|--------|-----------|
| Tamanho máximo de página | **100.** Pedindo 500, vieram 100 (`nTotPaginas=74` para 7.167 registros) |
| `dDtAltDe` cai na regra dos 30 dias? | **Não.** Dos 7.155 movimentos alterados nos últimos 90 dias, 2.207 foram emitidos há mais de 30 dias. O incremental por data de alteração funciona sem filtro de emissão |
| `ListarMovimentos` basta? | **Sim, para a pagar, a receber e o fluxo de caixa**, completado pelos cadastros (ver abaixo) |
| Paginação do cliente | Funciona: leu as 74 páginas pelo `nTotPaginas` (movimentos) e as 3 pelo `total_de_paginas` (categorias) |

**Volume da Tática:**

- ~80 movimentos alterados por dia (437 em 7 dias, 7.155 em 90): o incremental de cada rodada cabe em 1 ou 2 páginas.
- 7.424 contas a pagar no total; 13 contas correntes (9 ativas); 280 categorias (81 receita, 198 despesa).
- ~1 s por chamada. Ler 74 páginas em sequência levou ~70 s, bem abaixo dos limites (uma empresa sozinha não passa de ~60 chamadas/min).

**Estrutura de um movimento (`ListarMovimentos`):**

- `detalhes`: `nCodTitulo`, `cNatureza` (P/R), `cStatus`, `cGrupo`, `cOrigem`, `cTipo`, `cCodCateg`, `nCodCliente`, `nCodCC`, `nCodTitRepet`, `cNumParcela`, `cNumOS`, `dDtEmissao`, `dDtVenc`, `dDtPrevisao`, `dDtPagamento`, `dDtRegistro`, `nValorTitulo`.
- `resumo`: `cLiquidado`, `nValPago`, `nValAberto`, `nValLiquido`, `nJuros`, `nMulta`, `nDesconto`.
- **Status vistos:** `PAGO`, `RECEBIDO`, `A VENCER`, `VENCE HOJE`, `ATRASADO`, `PAGTO PARCIAL`, `CANCELADO`, `PREVISAO`. A grafia é diferente da do `ListarContasPagar` (`AVENCER`, `VENCEHOJE`...): o código não pode assumir uma lista única.
- Todos os 437 movimentos de 7 dias tinham `nCodCC`; 372 tinham data de pagamento.

**O que o movimento não traz e de onde vem:**

| Falta no movimento | Fonte |
|--------------------|-------|
| Nome do fornecedor/cliente | `ListarClientes`, pelo `nCodCliente` |
| Nome da categoria | `ListarCategorias`, pelo `cCodCateg` |
| Nome da conta corrente e se entra no fluxo | `ListarContasCorrentes`: `descricao` e **`nao_fluxo`** (conta marcada para ficar fora do fluxo de caixa) |
| Rateio em várias categorias | Só no `ListarContasPagar`/`Receber` (lista `categorias`). O movimento traz uma categoria só |
| Data/hora de alteração | Não vem no movimento (só `dDtRegistro`). O incremental usa o filtro `dDtAltDe`, e a gravação é *upsert* |

**Cuidados para as tabelas:**

- **Valores chegam como número JSON**, inteiro quando redondo e decimal quando não (no 1º registro vieram como `int`). Gravar em `DecimalField`, convertendo com `Decimal(str(valor))`, nunca `float`.
- **Saldos (`ListarExtrato`):** `nSaldoAtual`, `nSaldoAtualPrevisto`, `nSaldoAnterior`, `nSaldoAnteriorPrevisto`, `nSaldoConciliado`, `nSaldoDisponivel`, `nSaldoProvisorio`, mais `nLimiteCreditoTotal`. Uma chamada por conta ativa (9 na Tática).

### Etapa 8: tipos de linha e chave única (2026-11-12)

Sobre os 7.155 movimentos alterados em 90 dias. **O `ListarMovimentos` mistura três tipos de linha**, separados por `cGrupo`:

| `cGrupo` | Linhas | O que é (deduzido das contagens) | `nCodTitulo` | Valor em |
|----------|--------|----------------------------------|--------------|----------|
| `CONTA_A_PAGAR` / `CONTA_A_RECEBER` | 742 / 1.109 | **O título** (a conta a pagar/receber em si) | sempre | `nValorTitulo`, `nValPago`, `nValAberto` |
| `CONTA_CORRENTE_PAG` / `CONTA_CORRENTE_REC` | 1.679 / 1.082 | **O que passou na conta corrente:** baixas de títulos (`cOrigem` BAXP/BAXR), lançamentos direto no extrato (EXTP/EXTR) e transferências entre contas (TRAP/TRAR) | só nas baixas | `nValPago` (`nValorTitulo` vazio) |
| `PREVISAO_CONTRATO` | 2.543 (todas R) | **Previsão de recebimento de contrato** (faturamento recorrente) | sim | `nValorTitulo` (`nValPago` vazio) |

Evidências (as contagens batem exatamente):

- As 1.284 linhas sem `nCodTitulo` = EXTP 979 + EXTR 99 + TRAP 103 + TRAR 103.
- `nValorTitulo` vazio em 2.761 linhas = todas as `CONTA_CORRENTE_*`; `nValPago` vazio em 2.543 = todas as `PREVISAO_CONTRATO`; `nValAberto` preenchido em 1.851 = todas as `CONTA_A_*`.
- Os títulos repetidos aparecem como `CONTA_A_PAGAR` 577 + `CONTA_CORRENTE_PAG` 597 e `CONTA_A_RECEBER` 879 + `CONTA_CORRENTE_REC` 880: **um título pago aparece uma vez como título e uma vez por baixa.** Máximo de 5 linhas por título.
- Valores vêm como `int`, `float` ou `null`, misturados: confirma `Decimal(str(valor))` e campo anulável.

**Consequência para o dashboard: somar todas as linhas conta o mesmo dinheiro duas vezes** (o título pago e a baixa dele). Proposta:

| Tela | Linhas usadas |
|------|---------------|
| Contas a pagar / a receber (RF-01/02) | `CONTA_A_*` (situação, vencimento, valor, em aberto) |
| Fluxo de caixa **realizado** (RF-03) | `CONTA_CORRENTE_*`: o que de fato entrou e saiu do banco, inclusive lançamentos sem título. Fora as contas com `nao_fluxo`; transferências entre contas próprias se anulam no consolidado |
| Fluxo de caixa **previsto** (RF-03) | `CONTA_A_*` em aberto + `PREVISAO_CONTRATO` |

**Chave única:** nenhuma combinação testada serve. `nCodTitulo + cGrupo` ainda colide em 1.322 linhas: as 1.284 sem título (lançamentos e transferências) mais 38 (provavelmente mais de uma baixa do mesmo título no mesmo grupo). Falta o id próprio da baixa/lançamento, que não estava na estrutura da etapa 3 porque ela mostra só os campos do 1º movimento.

### Etapa 9: identificador de cada tipo de linha (2026-11-18)

A etapa 3 mostrava só os campos do 1º movimento. A etapa 9 juntou os campos de **todas** as linhas de cada `cGrupo`:

| `cGrupo` | Identificador sem colisão | Campos próprios | Ligação |
|----------|---------------------------|-----------------|---------|
| `CONTA_A_PAGAR` / `_RECEBER` | **`nCodTitulo`** (0 colisões em 735 e 1.050) | `nValAberto`, `nValPago`, `cNumParcela`, `nCodCtr`/`nCodNF`/`nCodOS` (a receber) | — |
| `CONTA_CORRENTE_PAG` / `_REC` | **Nenhum campo sozinho.** `nCodBaixa` não colide, mas só existe nas baixas de título (584 de 1.652; 860 de 1.041). `nCodMovCC` existe em quase todas, mas colide (127; 16) | `nCodMovCC`, `nValorMovCC`, `nCodBaixa`, `dDtConcilia`, `dDtCredito` | `nCodTitulo` da baixa → título: **100%** dos títulos citados existem em `CONTA_A_*` (565 de 565; 859 de 859) |
| `PREVISAO_CONTRATO` | **`nCodTitulo`** (0 colisões em 2.543) | `nCodCtr`, `cNumCtr`, `cNumParcela`; valor em `nValorTitulo`/`nValLiquido` (159 sem valor) | Nenhum `nCodTitulo` em comum com `CONTA_A_*`; a ligação possível é pelo contrato (`nCodCtr`) |

**Leituras (a confirmar na etapa 10):**

- Confirmado: **o título pago aparece de novo como baixa na conta corrente.** Somar os dois conta o dinheiro duas vezes.
- Títulos com mais de uma baixa: 19 a pagar e 1 a receber (pagamento parcial). Por isso `nCodTitulo` não serve de chave na conta corrente.
- `nCodMovCC` repetido sugere **baixa em lote**: um único movimento bancário (`nValorMovCC`) pagando vários títulos, cada um com o próprio `nCodBaixa` e `nValPago`. Se for isso, o fluxo realizado soma `nValPago`, nunca `nValorMovCC`.
- 5 linhas de `CONTA_CORRENTE_PAG` não têm `nCodMovCC` nem valor.

**Chave proposta para a conta corrente:** `empresa_id + cGrupo + (nCodBaixa quando houver, senão nCodMovCC)`.

### Etapa 10: chave da conta corrente, baixa em lote e previsões (2026-11-18)

| Hipótese | Resultado |
|----------|-----------|
| Chave `empresa_id + cGrupo + nCodMovCC + nCodBaixa` (ausente = 0) | ✅ **0 colisões** em 2.692 linhas de conta corrente |
| Baixa em lote: um `nCodMovCC` pagando vários títulos | ✅ **34 de 34** grupos repetidos: todas as linhas são baixas, o `nValorMovCC` é o mesmo em todas e **a soma dos `nValPago` = `nValorMovCC`** |
| Linha única no movimento: `nValPago` = `nValorMovCC` | ✅ 2.544 de 2.544 |
| As 5 linhas sem `nCodMovCC` | São baixas (`nCodBaixa`) sem movimento bancário e sem valor (`cOrigem` MANP 2, RPTP 3). Gravadas, somam zero no fluxo |
| A previsão convive com o título faturado? | **Não.** Todas as 2.543 têm status `PREVISAO`, 2.542 vencem hoje ou no futuro, e **nenhuma** tem título a receber do mesmo contrato no mesmo mês. Ao faturar, o Omie troca a previsão pelo título. (A coincidência de `cNumParcela`, 2.325, não serve: a numeração da parcela se repete a cada ciclo do contrato) |

### Etapa 11: cadastros (2026-11-18)

- **Conversão confirmada:** contas correntes 13 de 13, categorias 280 de 280 e amostra de 50 clientes 50 de 50, sem nenhuma linha ignorada. Os nomes de campo da documentação (`codigo`, `descricao`, `categoria_superior`, `codigo_cliente_omie`, `razao_social`, `nome_fantasia`, `inativo`) existem.
- **O cadastro de clientes traz `cnpj_cpf`, `pessoa_fisica`, endereço, inscrições e `dadosBancarios`:** a D-38 (não guardar) se aplica de fato. 1.501 clientes/fornecedores na Tática.
- **`nao_fluxo = S` em 11 das 13 contas.** Usar a marcação como filtro esvaziaria o fluxo de caixa, então o significado não é o que supusemos ou a configuração da Tática é atípica.
- **Medição (2026-11-18):** as 2 contas ativas **no fluxo** têm 2.433 dos 2.692 lançamentos de 90 dias (90%); as 7 ativas **fora do fluxo** têm 259 (10%); as 4 inativas, nenhum. A marcação parece coerente ("contas auxiliares fora do fluxo"), e não um erro de interpretação.
- **Medição de jan–nov/2026 (2026-11-25):** as 7 contas fora do fluxo têm 5% dos lançamentos, 14% das entradas e 13% das saídas em valor, e **74% do saldo atual**; 187 das 716 transferências passam por elas.
- **Decisão (D-43, 2026-11-25):** seguir o Omie. Contas `nao_fluxo` ficam fora do fluxo realizado **e do previsto**, com opção de incluí-las (`?incluir_fora_do_fluxo=true`); a tela de saldos destaca o saldo do fluxo. Ver [[API do Dashboard]].

### Etapa 12: rateio de categorias (2026-11-24)

O gráfico de gastos por categoria (D-41) soma os movimentos pela categoria de cada linha, mas o `ListarMovimentos` traz **uma categoria só**; o rateio entre várias só aparece no `ListarContasPagar`/`Receber` (lista `categorias`). A etapa 12 lê todas as contas a pagar e a receber e conta: quantos títulos têm rateio e quanto do valor eles representam, se o rateio atravessa grupos (ex.: `2.03` e `2.04`; rateio dentro do mesmo grupo não muda o total do grupo no gráfico), por ano de vencimento, se a soma das partes fecha com o título, e qual categoria o movimento usa num título rateado.

Resultado com a conta da Tática (só contagens):

| | A pagar | A receber |
|---|---|---|
| Títulos | 7.516 | 18.085 |
| Com rateio (2+ categorias) | 21 (0,9% do valor) | **800 (6,2% do valor)** |
| Rateio entre grupos diferentes | 3 | **208** |
| Só dentro do mesmo grupo | 18 | 592 |
| Por ano de vencimento | 1 a 6 por ano | **546 em 2026** (196 em 2020, poucos entre 2021 e 2025) |
| Soma das partes ≠ valor do título | 0 | 0 |
| Categoria no `ListarMovimentos` (títulos rateados dos últimos 90 dias) | 3 de uma das partes, 3 fora da lista | 503 de uma das partes, 5 fora da lista |

**Conclusões:**

- **Despesas:** rateio desprezível (21 títulos, 3 entre grupos). O gráfico de gastos pode usar a categoria do movimento.
- **Receitas:** rateio é **prática atual** (546 títulos em 2026) e o movimento joga o valor inteiro numa das categorias. Sem tratar o rateio, o gráfico de receitas erra o grupo em 208 títulos e a subcategoria em todos os 800.
- A lista `categorias` é confiável: as partes sempre fecham com o valor do título, com `codigo_categoria`, `percentual` e `valor`.
- O `nCodTitulo` do movimento é o `codigo_lancamento_omie` do título: 508 títulos rateados foram casados pelos dois.

**Decisão (D-42, 2026-11-25):** o rateio **não** é sincronizado; o gráfico por categoria usa a categoria do movimento e a distorção nas receitas fica documentada em [[API do Dashboard]]. A proposta descartada era uma tabela `financeiro_rateios` lida na reconciliação diária (~260 chamadas a mais por dia na Tática) para dividir cada pagamento pelos percentuais; fica como caminho se o financeiro precisar do gráfico de receitas exato.

## Regras fixadas pelo teste real (D-36)

**Chaves únicas** (sempre com `empresa_id`):

| Linhas | Chave |
|--------|-------|
| Títulos (`CONTA_A_*`) e previsões (`PREVISAO_CONTRATO`) | `cGrupo + nCodTitulo` |
| Conta corrente (`CONTA_CORRENTE_*`) | `cGrupo + nCodMovCC + nCodBaixa` (ausente = 0) |

**Cálculos** (sempre no servidor):

- **Contas a pagar/receber:** só títulos (`CONTA_A_*`).
- **Fluxo realizado:** só conta corrente, somando **`nValPago`**. Nunca `nValorMovCC`, que se repete em cada baixa do lote: somá-lo multiplicaria o pagamento. Contas com `nao_fluxo` ficam fora, com opção de incluir (D-43); transferências entre contas próprias (TRAP/TRAR) se anulam no consolidado.
- **Fluxo previsto:** títulos em aberto (`nValAberto`) + previsões de contrato (`nValorTitulo`; 159 vêm sem valor e contam zero).
- **Proteção contra previsão velha:** o incremental por alteração **não vê exclusões**. Quando a previsão é faturada, ela some do Omie, mas continuaria no nosso banco até a reconciliação diária. Para o previsto não contar duas vezes nesse intervalo, **uma previsão é ignorada no cálculo se já existir título a receber do mesmo contrato (`nCodCtr`) no mesmo mês de vencimento.** A reconciliação diária apaga as previsões que sumiram.

## Pendências

- [x] ~~Teste real com a conta da Tática~~: feito em 2026-11-12 (seção acima).
- [ ] **Custo por empresa (R$ 49,90/mês por app):** cada cliente cria o próprio app e paga? A Tática absorve? Ou vale buscar a certificação na Omie.Store (isenção, e possivelmente uma instalação mais simples para o cliente)? **Decisão de negócio.**
- [ ] Lista de eventos e formato do payload dos webhooks: perguntar ao suporte do Omie.

## Referências

- Documentação dos métodos: `https://app.omie.com.br/api/v1/financas/contapagar/` (troque o caminho pelo serviço)
- [Limites de consumo da API](https://ajuda.omie.com.br/pt-BR/articles/8112984-limites-de-consumo-da-api-do-omie)
- [Comunicado: novas regras de uso de APIs](https://ajuda.omie.com.br/pt-BR/articles/15959035-comunicado-novas-regras-de-uso-de-apis)
- [Boas práticas de integração](https://ajuda.omie.com.br/pt-BR/articles/12607801-boas-praticas-de-integracao-com-as-apis-do-omie)
- [Tratando os erros de API](https://ajuda.omie.com.br/pt-BR/articles/8001888-tratando-os-erros-de-api)
- [Características e recomendações dos webhooks](https://ajuda.omie.com.br/pt-BR/articles/9565655-caracteristicas-e-recomendacoes-dos-webhooks)

## Escrita no Omie (RF-05)

ADM, Diretor e Gerente do setor financeiro podem alterar dados da própria empresa quando a API permitir (ADM em qualquer empresa). Cada operação de escrita é decidida e documentada aqui antes de implementar; nenhuma é liberada em bloco.

- [ ] Lista de operações de escrita permitidas.

## Testes

Os testes nunca chamam a API real: o cliente HTTP do Omie é substituído por um mock (RNF-14).
