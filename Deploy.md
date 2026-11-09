## Render

Mesma conta e mesmo projeto do `forms-meta`, **geridos manualmente pelo dashboard do Render, sem `render.yaml`**. É a convenção do forms-meta: lá, um Blueprint chegou a criar um banco duplicado (ver a seção "Deploy" no CLAUDE.md do forms-meta).

| Recurso | Tipo | Status |
|---------|------|--------|
| API | **Web Service novo** (Docker) | - [ ] criar |
| Sincronização | **Cron Job** (mesma imagem, outro comando) | - [ ] criar |
| Banco | Database `dashboard_financeiro` na instância `forms-meta-db` existente, com role próprio | - [ ] criar |

Nenhum recurso é criado sem aprovação do usuário (RNF-13).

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
