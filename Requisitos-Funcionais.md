Requisitos levantados em 2026-11-05.

- **Identificadores estáveis.** Não renumere. Um requisito removido fica ~~riscado~~, com o motivo ao lado.
- **(a detalhar)** marca requisitos cuja intenção já está definida, mas cujos campos, filtros ou regras ainda precisam ser validados com o usuário antes de implementar.

Ver também: [[Requisitos Não Funcionais]].

## Dashboard financeiro

A API fica neste repositório; as telas ficam no forms-meta.

- **RF-01: Contas a pagar.** Listar os títulos a pagar sincronizados do Omie, com fornecedor, categoria, vencimento, valor e situação (a vencer, vencido, pago), e mostrar os totais por situação. Filtros por período e por situação. Regras provisórias (D-40) e contrato em [[API do Dashboard]]. **(a detalhar com o setor financeiro: demais filtros e colunas)**
- **RF-02: Contas a receber.** O mesmo que o RF-01, para os títulos a receber, com cliente no lugar de fornecedor. **(a detalhar)**
- **RF-03: Fluxo de caixa.** Entradas, saídas e saldo por período, separando o realizado do previsto. Granularidade por dia, semana ou mês, provisória (D-40), em [[API do Dashboard]]. Saldo por conta corrente em `saldos/`, com total de todas as contas e só das do fluxo.
- **RF-04: Data da última atualização.** O dashboard mostra quando foi a última sincronização bem-sucedida com o Omie, no formato "atualizado há X min".
- **RF-05: Alteração pelo gerente.** O gerente financeiro pode alterar dados quando a API do Omie permitir. A alteração é gravada no Omie, e não só no nosso banco. Cada operação de escrita é decidida caso a caso antes de implementar (ver [[Integração Omie]]). **(a detalhar: quais operações)**

## Sincronização

Fica neste repositório. Ver [[Sincronização]].

- **RF-06: Sincronização incremental** a cada ~5 minutos. Busca no Omie só o que foi incluído ou alterado desde a última execução bem-sucedida.
- **RF-07: Reconciliação completa** uma vez por dia, de madrugada, para capturar exclusões e corrigir divergências.

## Acesso

Implementado no forms-meta, como parte do login novo. Ver [[Autenticação]].

- **RF-08: Acesso por papel ao financeiro.** Cada empresa acessa só o próprio financeiro (RF-13). Na própria empresa, acessam o Diretor (donos), o gerente financeiro e o colaborador financeiro; o ADM acessa o de qualquer empresa. ADM, Diretor e gerente veem e alteram (RF-05); o colaborador só vê. Ver [[Papéis]].
- **RF-09: Níveis de administração.** O **ADM** (só o desenvolvedor) tem acesso master à plataforma inteira. Cada empresa, inclusive a Tática, tem um ou mais **Diretores** (os donos), com acesso total **somente à própria empresa**. Ver [[Papéis]].
- **RF-10: Convite por e-mail.** O ADM ou o Diretor convida pessoas por e-mail, e o convite já define **setor e papel**. O convidado só preenche nome e senha. O ADM não entra por convite: é criado pelo Django admin. Ver [[Convite]].
- **RF-11: Fim do cadastro aberto.** O cadastro self-service atual, em que qualquer pessoa sem login escolhe empresa e setor numa lista, deixa de existir. A entrada na plataforma passa a ser só por convite.
- **RF-12: Gestão da empresa pelo Diretor.** O Diretor gerencia setores e papéis e desativa usuários da própria empresa. O ADM pode fazer isso em qualquer empresa. **(a detalhar)**

## Multiempresa

Ver [[Multiempresa]].

- **RF-13: Financeiro por empresa.** Cada empresa contratante, inclusive a Tática, vê e opera só os dados financeiros do **próprio** Omie. O ADM pode consultar qualquer empresa, escolhendo-a explicitamente.
- **RF-14: Conta Omie por empresa.** Cada empresa tem as próprias credenciais Omie, cadastradas e desativáveis sem apagar o histórico. **(a detalhar: quem cadastra pela interface)**
