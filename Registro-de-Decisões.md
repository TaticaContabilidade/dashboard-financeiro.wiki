Histórico das decisões do projeto, da mais antiga para a mais recente. O estado atual de cada assunto fica na página correspondente; aqui fica o quê, quando e por quê.

| # | Data | Decisão | Motivo | Página |
|---|------|---------|--------|--------|
| D-01 | 2026-11-05 | Repositório separado do forms-meta (microsserviço) | Aplicação grande, que evolui de forma independente | [[Visão Geral]] |
| D-02 | 2026-11-05 | Escopo inicial: contas a pagar, contas a receber e fluxo de caixa | Pedido do usuário | [[Requisitos Funcionais]] |
| D-03 | 2026-11-05 | Backend em Django REST com Postgres | Mesma stack do forms-meta | [[Arquitetura]] |
| D-04 | 2026-11-05 | Dashboard em React no forms-meta, não em Power BI | Power BI embutido com segurança exige capacidade paga e RLS; "Publicar na web" deixa o relatório público | [[Arquitetura]] |
| D-05 | 2026-11-05 | Web Service novo no Render, na mesma conta do forms-meta, sem `render.yaml` | Convenção do forms-meta | [[Deploy]] |
| D-06 | 2026-11-05 | Acesso exclusivo da equipe financeira da Tática | Pedido do usuário | [[Papéis]] |
| D-07 | 2026-11-05 | Gerente vê e altera; colaborador só vê | Pedido do usuário | [[Papéis]] |
| D-08 | 2026-11-05 | Login do forms-meta será redesenhado: ~~Adm em cada empresa~~ (substituído pela D-18) e convite por e-mail que já define setor e papel | O modelo atual expõe a lista de empresas e permite que qualquer pessoa se cadastre em qualquer uma | [[Autenticação]] |
| D-09 | 2026-11-05 | ~~Adm tem acesso total só à própria empresa~~ (substituído pela D-18); superusuário só da Tática | Evitar que o Adm de um cliente veja outras empresas ou o financeiro | [[Papéis]] |
| D-10 | 2026-11-05 | ~~Conta Omie única, da Tática~~ (revogada pela D-32) | Pedido do usuário | [[Integração Omie]] |
| D-11 | 2026-11-05 | Database `dashboard_financeiro` na instância `forms-meta-db`, com role próprio | Sem custo extra e isolado por usuário de banco | [[Banco de Dados]] |
| D-12 | 2026-11-05 | Sincronização via Render Cron Job: incremental a cada ~5 min e reconciliação diária | O dado precisa estar atualizado em minutos, e o limite de requisições do Omie impede reler tudo a cada rodada | [[Sincronização]] |
| D-13 | 2026-11-05 | Branches saem da `dev` e o merge acontece só via PR | Pedido do usuário; a proteção de branch será configurada depois | [[Fluxo de Trabalho]] |
| D-14 | 2026-11-05 | Usuários de teste podem ser apagados; produção tem 2 registros e as mudanças do login são aditivas | Verificado pelo usuário | [[Autenticação]] |
| D-15 | 2026-11-05 | Documentação na wiki do GitHub do repositório, não num `docs/` dentro do código | Pedido do usuário (modelo wiki) | [[Home]] |
| D-16 | 2026-11-05 | Repositório `TaticaContabilidade/dashboard-financeiro` **privado**, criado pelo usuário | A wiki documenta decisões de segurança e a estrutura do financeiro | [[Fluxo de Trabalho]] |
| D-17 | 2026-11-05 | Tática e setor Financeiro identificados por marcadores fixos no cadastro ("empresa interna" e "setor financeiro"), nunca pelo nome | Renomear a empresa ou o setor não pode alterar quem tem acesso | [[Papéis]] |
| D-18 | 2026-11-05 | ADM passa a ser acesso master à plataforma (desenvolvedor ~~e donos da Tática~~, ver D-31): todas as empresas, ferramentas, financeiro e colaboradores; criado só pelo Django admin. Substitui o "Adm por empresa" das D-08 e D-09 | Esclarecimento do usuário sobre o que é o ADM | [[Papéis]] |
| D-19 | 2026-11-05 | Convite válido por 7 dias | Sugestão aceita pelo usuário | [[Convite]] |
| D-20 | 2026-11-05 | JWT assinado com RS256: o forms-meta guarda a chave privada e este serviço só a pública | Um vazamento neste serviço não permite emitir tokens | [[Validação do JWT]] |
| D-21 | 2026-11-05 | Nível **Diretor** entre ADM e Gerente: acesso total só à própria empresa cliente, ~~sem acesso ao financeiro~~ (revisto pela D-30) | Necessário depois que o ADM virou master (D-18) | [[Papéis]] |
| D-22 | 2026-11-05 | O Diretor pode convidar outro Diretor para a própria empresa | Pedido do usuário (ex.: sócios) | [[Papéis]] |
| D-23 | 2026-11-05 | O ADM vê e altera no financeiro, como o Gerente | Pedido do usuário | [[Papéis]] |
| D-24 | 2026-11-05 | O JWT continua; muda só o algoritmo (RS256) e entram claims novas | Esclarecimento ao usuário: login, tempos de expiração e frontend continuam iguais | [[Validação do JWT]] |
| D-25 | 2026-11-05 | No refresh, o forms-meta relê o usuário e regrava as claims | Sem isso, uma mudança de papel ou setor só valeria em até 7 dias | [[Validação do JWT]] |
| D-26 | 2026-11-05 | Claims do token: `papel`, `empresa_id`, `setor_id`, `empresa_interna`, `setor_financeiro` | O suficiente para a permissão do financeiro sem consultar o banco do forms-meta | [[Validação do JWT]] |
| D-27 | 2026-11-05 | O login novo fica fora do escopo deste repositório por enquanto; este serviço assume o contrato do JWT (RS256 + claims da D-26) e os testes usam um par de chaves próprio | O usuário vai implementar o login quando estiver trabalhando no forms-meta | [[Autenticação]] |
| D-28 | 2026-11-06 | Ambiente local: Postgres em `localhost:5436` e API em `localhost:8001`; backend na raiz do repositório (`config/`, `apps/`) | Não colidir com o forms-meta (5433, 5434 e 8000); o repositório só contém o backend | [[Banco de Dados]] |
| D-29 | 2026-11-06 | Permissão do financeiro é a permissão padrão do DRF (deny-by-default) e `GET /api/financeiro/meu-acesso/` informa ao React se o usuário pode alterar | Endpoint novo nunca fica aberto por esquecimento; a interface não precisa duplicar a regra | [[Validação do JWT]] |
| D-30 | 2026-11-06 | Diretor é o papel dos donos de cada empresa, inclusive da Tática. O Diretor da Tática vê e altera o financeiro, em qualquer setor; o de empresa cliente continua sem acesso | Pedido do usuário. O bloqueio do cliente vem da conta Omie única (D-10): sem ele, o dono de um cliente veria as finanças da Tática | [[Papéis]] |
| D-31 | 2026-11-09 | ADM é só o desenvolvedor; os donos da Tática são Diretor, como os de qualquer empresa | Pedido do usuário, depois que o Diretor virou o papel dos donos (D-30) | [[Papéis]] |
| D-32 | 2026-11-09 | Financeiro multiempresa: cada empresa contratante acessa só os dados do próprio Omie. Uma `ContaOmie` por empresa, credenciais cifradas no banco, toda tabela com `empresa_id` e trava de empresa nas views. Revoga a D-10 | O sistema será vendido a outras empresas; a estrutura entra agora, antes de existir dado, porque separar depois é caro | [[Multiempresa]] |
| D-33 | 2026-11-10 | Cliente do Omie: trava de taxa por janela deslizante de 60 s (800/min por IP, 200/min por app_key + método) e novas tentativas só para falha de rede/5xx; limite, redundância, bloqueio, credencial e erro permanente sobem na primeira vez | A documentação não diz se a janela é fixa ou deslizante (a deslizante cobre as duas), e insistir em erro leva ao bloqueio de 30 min | [[Integração Omie]] |
| D-34 | 2026-11-12 | Teste real com a conta da Tática: página de 100 registros; filtro `dDtAltDe` do `ListarMovimentos` traz títulos antigos (sem regra dos 30 dias); `ListarMovimentos` serve como fonte principal, completado pelos cadastros de clientes, categorias e contas correntes | Saída do `testar_conta_omie` rodado pelo usuário (só contagens e estrutura) | [[Integração Omie]] |
| D-35 | 2026-11-18 | Página [[Backlog]] com o trabalho em etapas, status, dono e dependência, apontando para as pendências das páginas. O forms-meta fica fora do backlog, só como observação do que este serviço espera de lá. Neste projeto o agente atua como **tech lead**; o forms-meta tem o próprio | Pedido do usuário: não misturar os dois projetos e não perder o fio da meada | [[Backlog]] |
