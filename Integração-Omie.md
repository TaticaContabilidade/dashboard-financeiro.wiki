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
| Movimentos (títulos + baixas + conta corrente) | `financas/mf/` · `ListarMovimentos` | `dDtAltDe`/`dDtAltAte`, `dDtIncDe`/`dDtIncAte` | Cobre contas a pagar e a receber (`cNatureza` P/R), baixas e lançamentos em conta corrente. Traz `resumo` com `nValPago`, `nValAberto` e `cLiquidado`. **Sem `dDtEmisDe`/`dDtEmisAte`, devolve só os últimos 30 dias** |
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
| Registros por página | **Conflitante na documentação:** 50 (páginas dos métodos), 100 (central de ajuda), e um exemplo usa 500. O cliente usa 100; o `testar_conta_omie` testa 500, 100 e 50 |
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

1. **Fonte principal de títulos e baixas: `ListarMovimentos`.** Ele cobre a pagar e a receber num método só e já traz o resumo pago/aberto e a data de pagamento, que é o necessário para o fluxo de caixa realizado. `ListarContasPagar`/`ListarContasReceber` entram só se faltar algum campo. **Validar com dados reais antes de fixar.**
2. **Saldos por `ListarExtrato`** (uma chamada por conta corrente, só saldos).
3. **Cadastros auxiliares** (categorias, contas correntes, clientes/fornecedores): uma vez por dia, na reconciliação.
4. **Incremental com granularidade de dia.** Os filtros de alteração aceitam só a data, sem hora. Cada rodada pede "alterados de ontem até hoje" e grava por *upsert* (`empresa_id` + id do Omie). Rebusca o que mudou no dia, mas não perde nada na virada da meia-noite.

## Pendências

- [ ] **Teste real com a conta da Tática** (`testar_conta_omie`): tamanho máximo de página, se `dDtAltDe` também cai na regra dos 30 dias, e se `ListarMovimentos` basta para a pagar, a receber e o fluxo de caixa. O formato da chamada já foi confirmado.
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
