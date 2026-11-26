Wiki do **dashboard-financeiro**: o módulo Financeiro da plataforma Tática.

O menu lateral tem todas as páginas. Se é a sua primeira vez aqui, leia nesta ordem:

1. [[Visão Geral]]: o que é o projeto, escopo e quem usa
2. [[Arquitetura]]: componentes e como os dados fluem
3. [[Requisitos Funcionais]] e [[Requisitos Não Funcionais]]
4. A página da área em que você vai mexer

## Mapa da wiki

| Seção | Páginas |
|-------|---------|
| **Projeto** | [[Backlog]] · [[Visão Geral]] · [[Arquitetura]] · [[Glossário]] |
| **Requisitos** | [[Requisitos Funcionais]] · [[Requisitos Não Funcionais]] |
| **Acesso** | [[Autenticação]] · [[Papéis]] · [[Convite]] · [[Validação do JWT]] |
| **Dados** | [[Banco de Dados]] · [[Integração Omie]] · [[Sincronização]] · [[API do Dashboard]] · [[Guia do Frontend]] · [[Multiempresa]] |
| **Operação** | [[Deploy]] · [[Fluxo de Trabalho]] |
| **Histórico** | [[Registro de Decisões]] |

## Como manter esta wiki

- **Cada página descreve o estado atual.** O histórico (o que foi decidido, quando e por quê) fica no [[Registro de Decisões]]. Se uma decisão mudar, atualize a página e acrescente uma linha no registro.
- **Itens em aberto** ficam como `- [ ]` na página do assunto, para facilitar a busca no clone local com `grep -rn "\- \[ \]" .`.
- **O que fazer e em que ordem** fica no [[Backlog]], que aponta para as pendências das páginas sem copiá-las. O forms-meta não entra no backlog: é outro projeto, e aqui fica só a observação do que este serviço espera de lá.
- **Página nova:** crie o arquivo `Nome-da-Página.md` e inclua no `_Sidebar.md` e na tabela acima.
- **Links entre páginas:** use `[[Nome da Página]]` ou `[[texto|Nome da Página]]`.
- **Para editar**, pelo navegador ou pelo clone `git@github.com:TaticaContabilidade/dashboard-financeiro.wiki.git`. Os detalhes estão em [[Fluxo de Trabalho]].
