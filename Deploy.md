## Render

Mesma conta e mesmo projeto do `forms-meta`, **geridos manualmente pelo dashboard do Render, sem `render.yaml`**. É a convenção do forms-meta: lá, um Blueprint chegou a criar um banco duplicado (ver a seção "Deploy" no CLAUDE.md do forms-meta).

| Recurso | Tipo | Status |
|---------|------|--------|
| API | **Web Service novo** (Docker) | - [ ] criar |
| Sincronização | **Cron Job** (mesma imagem, outro comando) | - [ ] criar |
| Banco | Database `dashboard_financeiro` na instância `forms-meta-db` existente, com role próprio | - [ ] criar |

Nenhum recurso é criado sem aprovação do usuário (RNF-13).

## Proposta de custo (backlog 5.1, 25/11/2026) — aguardando aprovação

Preços oficiais do Render em 25/11/2026 ([render.com/pricing](https://render.com/pricing)), em dólar, sem imposto. O plano da workspace (Hobby/Pro) é o que o forms-meta já paga e não muda: três serviços a mais cabem no limite, e o tráfego da API é JSON pequeno, dentro da banda incluída.

| Recurso | Plano proposto | Custo/mês | Por quê |
|---------|----------------|-----------|---------|
| Web Service `dashboard-financeiro` (Docker) | Starter (`0.5c-512mb`) | **US$ 7** | Sempre ligado. O Free dorme após inatividade e leva ~1 min para acordar: inviável para dashboard. Mesmo plano do forms-meta |
| Cron Job incremental (`sincronizar_omie`, a cada 5 min) | `0.5c-512mb`, US$ 0,00016/min | **US$ 1,40 a 2,80** | 8.640 rodadas/mês × 1 a 2 min cada (estimativa, ver abaixo). Mínimo de US$ 1 por cron |
| Cron Job reconciliação (`sincronizar_omie --reconciliacao`, 1×/dia de madrugada) | `1c-2g`, US$ 0,00058/min | **US$ 1** (mínimo) | ~15 min × 30 = 450 min ≈ US$ 0,26, cobrado o mínimo. 2 GB porque lê todos os movimentos de uma vez (42 mil na Tática) e 512 MB pode não bastar |
| Banco | database `dashboard_financeiro` + role próprio na `forms-meta-db` | **US$ 0** extra | Hoje ocupa 30 MB. Só custa se o disco da `forms-meta-db` estiver perto do limite (US$ 0,30/GB, de 5 em 5 GB, não diminui) |
| **Total** | | **≈ US$ 10 a 11/mês** | ≈ R$ 60 a 65 |

**Alternativas descartadas:**

- **Background Worker** em loop no lugar do cron incremental: US$ 7 fixo, mais caro que o cron (US$ 1,40 a 2,80). Só compensa se cada rodada passar de ~4 min.
- **Banco próprio:** `basic-256mb` US$ 6 + disco; sem ganho enquanto o volume for pequeno, e a decisão já era reaproveitar a `forms-meta-db`.
- **Incremental a cada 10 min:** cai para ~US$ 1 (o mínimo), mas o dado fica até 10 min atrasado. RNF-08 pede "minutos"; a escolha é sua.

**Pontos a confirmar antes de criar:**

- [ ] **Duração real de uma incremental.** Só rodou a carga completa até agora (15 min). Rodar uma vez local e medir: `time docker compose exec backend python manage.py sincronizar_omie`. Se passar de 5 min, o intervalo sobe.
- [ ] **Disco e plano da `forms-meta-db`** no dashboard do Render: quanto está ocupado e se o plano aguenta mais um database (limite de 100 conexões: a API usa 2 a 3, o cron 1).
- [ ] **Região:** todos os serviços na mesma região da `forms-meta-db`, para usar a Internal Database URL (sem SSL, sem tráfego externo).
- [ ] **IP de saída compartilhado:** o Omie limita 960 req/min **por IP**, e o IP de saída do Render é compartilhado com outros clientes da região. Risco baixo; se aparecer erro de limite, a sincronização já recua e tenta na rodada seguinte.

**Dependência do forms-meta:** o serviço pode subir e sincronizar antes, mas **ninguém consegue usar o dashboard** até o forms-meta emitir o JWT RS256 com as claims combinadas e ter as telas em `/financeiro` (ver [[Backlog]], "Observação: o que depende do forms-meta"). Subir agora tem a vantagem de validar sincronização e custo reais antes do lançamento; esperar adia o gasto (~US$ 10/mês).

**Ajustes no código antes do deploy (PR pequeno, tech lead):**

- Recusar subir com `DJANGO_SECRET_KEY` padrão quando `DJANGO_DEBUG=false`.
- HTTPS atrás do proxy do Render: `SECURE_PROXY_SSL_HEADER`, HSTS e cookies seguros.
- Número de workers do gunicorn por variável (`WEB_CONCURRENCY`, padrão 2 para 512 MB).
- Tirar `pytest`/`pytest-django` da imagem de produção (requirements de desenvolvimento separado).

**Branch de produção:** o repositório ainda **não tem `main`**, só a `dev`. Proposta: criar a `main` a partir da `dev` e o Render publicar a `main` (deploy automático a cada merge). Cada release vira um PR `dev` → `main`, aprovado por você, e a `dev` fica livre para trabalho em andamento sem ir para produção.

**Passo a passo da criação (5.2, Levi, no dashboard):** na `forms-meta-db`, `CREATE DATABASE dashboard_financeiro;` e um role com senha forte dono só desse database → Web Service Docker apontando para o repo, branch `main`, health check `/api/health/` e as variáveis abaixo → os dois Cron Jobs com a mesma imagem e as mesmas variáveis, só trocando o comando → cadastrar a credencial Omie da Tática com `configurar_conta_omie` pelo Shell do Web Service.

## Criar o database na `forms-meta-db`

O Render não tem botão para criar um database dentro de uma instância existente: é feito por SQL, conectando com o usuário principal da instância.

1. **Abrir a instância:** dashboard → `forms-meta-db` → **Info**. Anotar a **região**, a **versão do PostgreSQL** e o disco usado.
2. **Liberar o seu IP, se for preciso:** em **Networking/Access Control**, o seu IP precisa estar permitido para conexão externa. Se você adicionar o IP só para esta tarefa, remova-o no fim.
3. **Conectar:** botão **Connect** → aba **External** → copiar o **PSQL Command**. Ele contém a senha principal: não cole em chat nem em arquivo. Sem `psql` instalado, use o do Docker na mesma versão do servidor:
   `docker run --rm -it postgres:16-alpine psql "<External Database URL>"`
4. **Gerar a senha do role novo** num terminal à parte: `openssl rand -base64 32 | tr -d '/+='`. Sem `/`, `+` nem `=`, a senha não quebra a URL.
5. **Rodar o SQL:**
   ```sql
   CREATE ROLE dashboard_financeiro WITH LOGIN PASSWORD '<senha gerada>';
   CREATE DATABASE dashboard_financeiro;
   REVOKE ALL ON DATABASE dashboard_financeiro FROM PUBLIC;
   GRANT CONNECT, TEMPORARY ON DATABASE dashboard_financeiro TO dashboard_financeiro;
   \c dashboard_financeiro
   REVOKE ALL ON SCHEMA public FROM PUBLIC;
   GRANT USAGE, CREATE ON SCHEMA public TO dashboard_financeiro;
   ```
   O role novo só cria e lê tabelas no database `dashboard_financeiro` e não tem acesso às tabelas do forms-meta. O database fica com o dono do usuário principal, porque no PostgreSQL 16 ele não consegue passar a posse para um role que acabou de criar, e isso não atrapalha as migrations. Se o `CREATE ROLE` for recusado por falta de permissão, pare aqui e avise o tech lead.
6. **Conferir:** `\l` mostra o database. Depois, saia e teste o login do role novo com a mesma URL externa, trocando usuário, senha e database:
   `psql "postgresql://dashboard_financeiro:<senha>@<host externo>/dashboard_financeiro" -c "select 1"`
7. **Montar o `DATABASE_URL`** a partir da **Internal Database URL**, trocando usuário, senha e database: `postgresql://dashboard_financeiro:<senha>@<host interno>:5432/dashboard_financeiro`. Como o host interno (`dpg-...`) não termina em `.render.com`, a conexão é sem SSL, pela rede interna. Essa URL vai só nas variáveis do Web Service e dos Cron Jobs.

## Container

- **`migrate` roda no start do container, não no build**, porque durante o build o Render não enxerga o Postgres interno. É o mesmo padrão do `forms-meta/backend/Dockerfile`.
- **`makemigrations` é sempre local:** a migration é revisada e commitada.

## Variáveis de ambiente

| Variável | Uso |
|----------|-----|
| `DATABASE_URL` | Connection string do `dashboard_financeiro`, com o role próprio |
| `DJANGO_SECRET_KEY` | Chave do Django deste serviço |
| `DJANGO_DEBUG` | `false` em produção |
| `DJANGO_ALLOWED_HOSTS` | Domínio do Web Service |
| `DJANGO_CORS_ALLOWED_ORIGINS` | Domínio do frontend do forms-meta |
| `OMIE_CREDENCIAIS_CHAVE` | Chave Fernet que cifra as credenciais Omie de cada empresa no banco. Aceita várias, separadas por vírgula, para rotação. Só é exigida quando alguma credencial é gravada ou lida (ver [[Integração Omie]]) |
| `JWT_PUBLIC_KEY` | Chave **pública** RS256 do forms-meta, em PEM (multilinha ou com `\n`). **Obrigatória:** sem ela o processo não sobe. A privada nunca vem para cá (ver [[Validação do JWT]]) |

Todas também ficam documentadas no `.env.example` quando o projeto for criado.
