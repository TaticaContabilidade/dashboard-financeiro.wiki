O que falta construir no **dashboard-financeiro**, em ordem, com status, dono e dependência. Atualizado em 2026-11-24.

**Como esta página funciona:**

- Cada item aponta para o requisito (RF/RNF) e para a página do assunto. **O detalhe fica na página do assunto**; aqui fica só a ordem e o status. As pendências `- [ ]` continuam nas páginas de origem, e este backlog só aponta para elas, para não haver duas versões do mesmo item.
- **Dono:** **Tech lead** (o agente, que neste projeto atua como tech lead: codifica, revisa a arquitetura e mantém esta página) ou **Levi** (decisões de negócio, custo/infra, revisão e aprovação de PR, testes com credenciais reais). Ver D-35.
- **Status:** ✅ feito · 🔄 em andamento · ⏳ aguardando alguém · ⬜ a fazer.
- O **forms-meta** não entra neste backlog: é outro projeto, com outro tech lead. O que este projeto precisa de lá fica só como observação, no fim da página.

## Etapa 0: Fundação ✅

| # | Item | Status | Dono | Onde |
|---|------|--------|------|------|
| 0.1 | Backend Django + DRF, validação do JWT RS256, permissão deny-by-default, `meu-acesso` e health | ✅ PR #1 | Tech lead | [[Validação do JWT]] |
| 0.2 | Estrutura multiempresa: `ModeloDaEmpresa`, trava de empresa nas views, `ContaOmie` com credenciais cifradas, comandos de cadastro e rotação de chave | ✅ PR #3 | Tech lead | [[Multiempresa]] |
| 0.3 | Ambiente local (Docker: Postgres 5436, API 8001) | ✅ PR #1 | Tech lead | [[Banco de Dados]] |

## Etapa 1: Integração com o Omie ✅

| # | Item | Status | Dono | Depende de | Onde |
|---|------|--------|------|------------|------|
| 1.1 | Cliente HTTP, classificação de erros, trava de taxa, comando `testar_conta_omie` | ✅ PR #4 (mergeado 2026-11-18) | Tech lead | — | [[Integração Omie]] |
| 1.2 | Teste real com a conta da Tática (etapas 1 a 8) | ✅ D-34 | Levi | — | [[Integração Omie]] |
| 1.3 | Etapas 8 a 10 do teste real: tipos de linha, identificadores, baixa em lote, previsões | ✅ D-36, PR #5 | Levi | 1.2 | [[Integração Omie]] |
| 1.4 | Chaves únicas e regras de cálculo (dupla contagem, baixa em lote, previsão velha) | ✅ D-36 | Tech lead | 1.3 | [[Integração Omie]], "Regras fixadas pelo teste real" |
| 1.5 | **Decisão:** proposta de uso do Omie (`ListarMovimentos` como fonte, `ListarExtrato` para saldos, cadastros diários, incremental por dia com upsert) | ✅ D-37 | Levi | 1.2 | [[Integração Omie]], "Uso aprovado" |
| 1.6 | **Decisão de negócio:** custo de R$ 49,90/mês por app de cada empresa, ou certificação na Omie.Store. Não trava o desenvolvimento; trava a entrada de clientes | ⏳ | Levi | — | [[Integração Omie]], "Pendências" |

## Etapa 2: Tabelas ✅

Depende de 1.4 e 1.5 (✅). Toda tabela herda `ModeloDaEmpresa`, com unicidade composta com `empresa_id` (D-32).

| # | Item | Status | Dono | Onde |
|---|------|--------|------|------|
| 2.1 | Duas tabelas: `financeiro_titulos` (a pagar, a receber, previsões) e `financeiro_lancamentos_conta` (conta corrente), com conversão das linhas do Omie e regra da previsão velha | ✅ PR #6 | Tech lead | [[Banco de Dados]] |
| 2.2 | Cadastros: contas correntes (com `nao_fluxo`), categorias, clientes/fornecedores, sem dados pessoais (D-38) | ✅ PR #7 | Tech lead / Levi | [[Banco de Dados]] |
| 2.3 | Saldos por conta corrente, um por dia | ✅ PR #7 | Tech lead | [[Banco de Dados]] |
| 2.4 | Registro de execuções da sincronização e ponto de corte por empresa | ✅ PR #7 | Tech lead | [[Sincronização]] |

## Etapa 3: Sincronização ✅

Depende da etapa 2.

| # | Item | Requisito | Status | Dono | Onde |
|---|------|-----------|--------|------|------|
| 3.1 | Comando por empresa, com lock próprio (advisory lock) e falha de uma empresa sem parar as outras | RNF-10 | ✅ PR #8 | Tech lead | [[Sincronização]] |
| 3.2 | Incremental a cada ~5 min (alterados de ontem até hoje, upsert) | RF-06, RNF-08 | ✅ PR #8 | Tech lead | [[Sincronização]] |
| 3.3 | Reconciliação diária: relê tudo, captura exclusões, atualiza cadastros e saldos | RF-07 | ✅ PR #8 | Tech lead | [[Sincronização]] |
| 3.4 | Suspender a empresa em erro de credencial/bloqueio; não avançar o ponto de corte em falha | RNF-09, RNF-11 | ✅ PR #8 | Tech lead | [[Sincronização]] |
| 3.5 | Registro de cada execução (início, fim, contagens, erro) | RNF-12, RF-04 | ✅ PR #8 | Tech lead | [[Sincronização]] |

## Etapa 4: API do dashboard 🔄

Depende da etapa 3. Toda view usa `EscopoEmpresaMixin` e ganha teste de vazamento entre empresas.

| # | Item | Requisito | Status | Dono | Onde |
|---|------|-----------|--------|------|------|
| 4.1 | Filtros e colunas das contas a pagar/receber; granularidade do fluxo de caixa. **Definidos provisoriamente pelo desenvolvimento (D-40)**; o ajuste fino fica para a revisão com o setor financeiro | RF-01 a RF-03 | ✅ provisório (D-40) | Levi | [[API do Dashboard]], "Para revisar com o setor financeiro" |
| 4.1b | Contas marcadas `nao_fluxo` no Omie: **ficam fora do fluxo (realizado e previsto), com opção de incluir; saldo do fluxo em destaque** (D-43) | RF-03 | ✅ PR #12 | Levi | [[API do Dashboard]] |
| 4.2 | Endpoint de contas a pagar | RF-01 | ✅ PR #9 | Tech lead | [[API do Dashboard]] |
| 4.3 | Endpoint de contas a receber | RF-02 | ✅ PR #9 | Tech lead | [[API do Dashboard]] |
| 4.4 | Endpoint de fluxo de caixa: realizado pelas linhas de conta corrente, previsto pelos títulos em aberto + previsões; **sem contar o mesmo dinheiro duas vezes** | RF-03 | ✅ PR #9 | Tech lead | [[API do Dashboard]] |
| 4.5 | "Atualizado há X min" | RF-04 | ✅ PR #9 | Tech lead | [[API do Dashboard]] |
| 4.6 | Saldo por conta corrente (a tabela já é preenchida pela sincronização) | RF-03 | ✅ PR #10 | Tech lead | [[API do Dashboard]] |
| 4.8 | Etapa 12 do teste real: medir o rateio de categorias | RF-03 | ✅ PR #11; rodado em 24/11 (rateio comum nas receitas; decisão D-42) | Tech lead / Levi | [[Integração Omie]], "Etapa 12" |
| 4.9 | Gastos por categoria (`por-categoria/`, `categorias/`, filtro `?categoria=`), D-41; rateio não sincronizado (D-42) | RF-03 | ✅ PR #12 (rotas restauradas no PR #13, perdidas no merge) | Tech lead | [[API do Dashboard]], "Gastos por categoria" |
| 4.7 | Revisão das regras provisórias com o setor financeiro, incluindo a diferença do saldo realizado de novembro com o Omie | RF-01 a RF-03 | ⬜ | Levi | [[API do Dashboard]], "Para revisar com o setor financeiro" |

## Etapa 4b: Frontend e teste local 🔄

Decidido em 26/11/2026 (D-44): o deploy espera o frontend testado localmente. O trabalho é no forms-meta, fora deste backlog; aqui fica só o que este serviço entrega.

| # | Item | Status | Dono | Onde |
|---|------|--------|------|------|
| 4b.1 | Guia do que o forms-meta precisa: token RS256, claims, cliente HTTP, endpoints, teste local | ✅ | Tech lead | [[Guia do Frontend]] |
| 4b.2 | Implementar token e telas no forms-meta | ⬜ | Levi / time do forms-meta | [[Guia do Frontend]] |
| 4b.3 | Teste local ponta a ponta (forms-meta + financeiro) | ⬜ | Levi | [[Guia do Frontend]], "Testar localmente" |

## Etapa 5: Deploy ⬜

Nada é criado no Render sem aprovação (RNF-13).

| # | Item | Status | Dono | Onde |
|---|------|--------|------|------|
| 5.1 | Proposta com custo: Web Service, Cron Job (ou Background Worker), database + role na `forms-meta-db` | 🔄 proposta escrita (≈ US$ 10–11/mês); aguarda o teste local do frontend (D-44) | Tech lead | [[Deploy]] |
| 5.2 | Aprovar e criar os recursos; definir as variáveis (`JWT_PUBLIC_KEY`, `OMIE_CREDENCIAIS_CHAVE`, `DATABASE_URL`...) | ⬜ | Levi | [[Deploy]] |

## Depois do básico rodando

| # | Item | Requisito | Dono | Onde |
|---|------|-----------|------|------|
| 6.1 | Escrita no Omie pelo gerente: decidir as operações, uma a uma | RF-05 | Levi decide, tech lead implementa | [[Integração Omie]], "Escrita no Omie" |
| 6.2 | Cadastro de credenciais Omie pela interface (quem pode: ADM? Diretor?) | RF-14 | Levi decide | [[Multiempresa]] |
| 6.3 | Contratação do módulo por empresa e onboarding de empresa nova | RF-13 | Levi decide | [[Multiempresa]] |
| 6.4 | Volume: paralelizar ou espaçar a sincronização com muitas empresas | RNF-08 | Tech lead | [[Multiempresa]] |
| 6.5 | Webhooks do Omie (eventos e payload a perguntar ao suporte) | — | Tech lead | [[Sincronização]] |

## Observação: o que depende do forms-meta (fora deste backlog)

O forms-meta é outro projeto, com outro tech lead, e o trabalho lá é acompanhado por ele. Fica registrado aqui só **o que este serviço espera de lá**, para não perder a dependência:

- **Token:** JWT RS256 com as claims `user_id`, `papel`, `empresa_id`, `setor_id`, `empresa_interna`, `setor_financeiro` (D-20, D-26), relidas no refresh (D-25). Este serviço já valida esse contrato; **sem ele, ninguém usa o dashboard em produção**.
- **Login redesenhado:** papéis ADM/Diretor/Gerente/Colaborador, convite por e-mail, fim do cadastro aberto (RF-09 a RF-12). O contrato está em [[Papéis]], [[Convite]] e [[Autenticação]]; as pendências de [[Convite]] (provedor de e-mail, tela de convites) são do lado do forms-meta.
- **Telas do dashboard** em `/financeiro` no React do forms-meta, consumindo a API da etapa 4 (D-04).
- **PR #20 do forms-meta** (CLAUDE.md do login) está desatualizado em relação às D-30 e D-31; fica para quando o forms-meta estiver sendo alterado.
