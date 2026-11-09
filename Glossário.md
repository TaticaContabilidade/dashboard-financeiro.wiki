| Termo | Significado |
|-------|-------------|
| **Omie** | ERP de onde vêm os dados financeiros. A Tática usa uma conta única. Ver [[Integração Omie]] |
| **Título** | Um lançamento de conta a pagar ou a receber (valor, vencimento, situação) |
| **Fluxo de caixa** | Entradas, saídas e saldo ao longo do tempo, realizados e previstos |
| **Sincronização incremental** | Busca só o que foi incluído ou alterado no Omie desde a última execução. Ver [[Sincronização]] |
| **Reconciliação** | Releitura completa dos dados do Omie, para capturar exclusões e corrigir divergências |
| **Ponto de corte** | Momento até o qual a última sincronização bem-sucedida já trouxe os dados |
| **forms-meta** | Plataforma principal da Tática: login, ferramentas de Gestão e as telas do Financeiro |
| **JWT** | Token de acesso emitido pelo forms-meta no login. Este serviço o valida. Ver [[Validação do JWT]] |
| **ADM** | Acesso master à plataforma inteira: só o desenvolvedor. Ver [[Papéis]] |
| **Diretor** | Papel dos donos de cada empresa (inclusive da Tática), com acesso total à própria empresa, entre ADM e Gerente. Ver [[Papéis]] |
| **Empresa interna / setor financeiro** | Marcadores no cadastro que identificam a Tática e o setor Financeiro, sem depender do nome |
| **Convite** | Link enviado por e-mail pelo qual um usuário novo entra na plataforma. Ver [[Convite]] |
| **Instância (Render)** | Servidor Postgres cobrado pelo Render; pode conter vários databases. Ver [[Banco de Dados]] |
| **Role** | Usuário de banco de dados (Postgres) com permissões próprias |
| **RF / RNF** | Requisito funcional / requisito não funcional. Ver [[Requisitos Funcionais]] e [[Requisitos Não Funcionais]] |
| **D-xx** | Identificador de uma decisão no [[Registro de Decisões]] |
| **Multiempresa** | Cada empresa vê só os dados do próprio Omie; toda tabela financeira tem `empresa_id`. Ver [[Multiempresa]] |
| **Trava de empresa** | Regra que decide de qual empresa são os dados de uma requisição (`apps/acesso/escopo.py`). Ver [[Multiempresa]] |
| **ContaOmie** | Credenciais Omie de uma empresa, guardadas cifradas no banco. Ver [[Integração Omie]] |
