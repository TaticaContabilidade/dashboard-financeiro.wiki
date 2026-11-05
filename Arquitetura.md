## Visão geral

```
                      ┌───────────────── Render ─────────────────┐
                      │                                          │
Omie API ──(sync)──>  │  Cron Job ──> Postgres <── Web Service   │ <── React (forms-meta)
                      │  (comando      dashboard_    (API Django │      rota /financeiro
                      │   Django)      financeiro    REST)       │
                      └──────────────────────────────────────────┘
                                                          ▲
                                     JWT emitido pelo forms-meta (login)
```

## Componentes

| Componente | Onde fica | Responsabilidade |
|------------|-----------|------------------|
| **Banco** | Database `dashboard_financeiro` na instância `forms-meta-db` | Cópia dos dados do Omie e controle da sincronização. Ver [[Banco de Dados]] |
| **API** | Este repositório, num Web Service novo no Render | Endpoints de contas a pagar, contas a receber e fluxo de caixa; valida o JWT e o papel do usuário |
| **Sincronização** | Este repositório (mesmo código da API), num Render Cron Job | Comando de management do Django que busca os dados no Omie e grava no banco. Ver [[Sincronização]] |
| **Dashboard** | `forms-meta/frontend`, rota `/financeiro` | Telas e gráficos em React que consomem a API |
| **Login** | `forms-meta/backend` | Usuários, empresas, papéis e convites; emite o JWT. Ver [[Autenticação]] |

## Stack

A mesma do `forms-meta/backend`:

- Python 3.12, Django 6.1 e Django REST Framework
- simplejwt (usado aqui só para validar o token)
- psycopg 3, dj-database-url e gunicorn
- pytest-django e factory-boy nos testes

## Princípios

- **O dashboard lê do nosso banco, nunca direto do Omie.** Consultar o Omie a cada requisição esbarraria no limite de requisições e na lentidão da API.
- **Totais e agregados são calculados no servidor.** Nunca aceitamos valores prontos enviados pelo cliente.
- **Este serviço não tem tabela de usuários.** A identidade e o papel de quem acessa vêm do JWT emitido pelo forms-meta.

## Por que React e não Power BI

O dashboard foi proposto inicialmente em Power BI, e a ideia foi descartada em 2026-11-05 ([[Registro de Decisões]], D-04):

- **Embutir Power BI com segurança é caro:** exige Power BI Embedded ou capacidade paga, mais RLS configurado no token de embed.
- **A opção gratuita expõe os dados:** "Publicar na web" deixa o relatório público, sem login.

Em React, o login e as permissões vêm do forms-meta, sem licença e com o mesmo visual do resto da plataforma. O Power BI pode voltar no futuro só para análise interna, lendo o mesmo Postgres.
