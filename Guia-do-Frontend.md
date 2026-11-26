Resumo para quem vai implementar o dashboard em `/financeiro` no **forms-meta** (backend Django e React). Este serviço (`dashboard-financeiro`) não tem tela: ele só fornece a API. O contrato completo de cada endpoint está em [[API do Dashboard]]; esta página reúne **o que muda no forms-meta** e **como testar localmente**.

Situação em 26/11/2026: a API do financeiro está pronta e testada (etapa 4); o deploy só acontece depois do frontend testado localmente (ver [[Deploy]]).

## 1. Backend do forms-meta: token de acesso

O financeiro **não tem login nem usuários**: confia no JWT emitido pelo forms-meta. Hoje o token do forms-meta não serve, por dois motivos.

### 1.1 Assinatura RS256 (D-20)

| Hoje | Precisa |
|------|---------|
| HS256 com a `SECRET_KEY` | **RS256**: o forms-meta assina com a chave **privada**; o financeiro valida com a **pública** |

No `SIMPLE_JWT` do forms-meta: `ALGORITHM = 'RS256'`, `SIGNING_KEY` = chave privada (variável de ambiente), `VERIFYING_KEY` = chave pública. O resto continua: access 15 min, refresh 7 dias, rotação e blacklist, header `Authorization: Bearer`. Efeito: todo mundo faz login de novo uma vez. Detalhes em [[Validação do JWT]].

### 1.2 Claims no token (D-26)

O financeiro decide o acesso só pelo token, sem consultar o forms-meta:

| Claim | Tipo | Exemplo |
|-------|------|---------|
| `user_id` | inteiro | `42` (padrão do simplejwt) |
| `papel` | texto | `ADM`, `DIRETOR`, `GERENTE` ou `COLABORADOR` |
| `empresa_id` | inteiro > 0 | `1` |
| `setor_id` | inteiro | `3` |
| `empresa_interna` | booleano JSON | `true` só na Tática |
| `setor_financeiro` | booleano JSON | `true` se o setor do usuário é o Financeiro |

- Booleanos têm de ser `true`/`false` do JSON: a string `"true"` é tratada como falso (de propósito, por segurança).
- **No refresh, reler o usuário no banco e regravar as claims (D-25)**, para mudança de papel ou setor valer em até 15 min.
- O modelo atual do forms-meta não tem tudo isso: `Usuario.Papel` só tem `GERENTE` e `COLABORADOR`, e `Setor`/`Empresa` não têm os marcadores. Os papéis `ADM`/`DIRETOR` e os marcadores "setor financeiro" (D-17: marcador fixo, nunca pelo nome) e "empresa interna" fazem parte do login redesenhado ([[Papéis]], [[Autenticação]]).
- **Para testar localmente sem o login redesenhado inteiro**, basta o mínimo: RS256, o marcador "setor financeiro" no `Setor` e as claims acima (com `papel` vindo do campo que existe hoje).

### 1.3 Quem acessa o financeiro

| Token | Resultado |
|-------|-----------|
| `ADM` | Qualquer empresa (escolhe com `?empresa_id=N`; sem o parâmetro, a do token) |
| `DIRETOR` | A própria empresa |
| `GERENTE` ou `COLABORADOR` com `setor_financeiro: true` | A própria empresa |
| Qualquer outro | **403** em tudo |
| Sem token, expirado ou assinatura inválida | **401** |

Qualquer papel que não seja ADM e mande `?empresa_id=` de outra empresa recebe **403**. **Esconder o menu "Financeiro" não é segurança:** o servidor checa tudo. O menu deve aparecer para quem `GET /api/financeiro/meu-acesso/` devolve 200.

## 2. React: cliente HTTP

- **Dois servidores:** a API do forms-meta continua em `VITE_API_URL`; o financeiro é outro endereço. Sugestão: `VITE_FINANCEIRO_API_URL` (local: `http://localhost:8001`).
- **Mesmo token:** um segundo cliente axios (ou um `baseURL` por chamada) que reaproveita os interceptors de `src/api/client.js`: o mesmo access token no header e, no 401, **o refresh continua sendo feito no forms-meta** (`/api/auth/refresh/`). O financeiro não tem endpoint de refresh.
- CORS: o financeiro já aceita `http://localhost:5173` por padrão (`DJANGO_CORS_ALLOWED_ORIGINS`).

## 3. Endpoints

Todos são `GET`, com o prefixo `/api/financeiro/`. Dinheiro vem sempre como **texto com 2 casas** (`"1234.50"`): não converta para `Number` para somar; use para exibir ou com uma lib de decimal. Datas `AAAA-MM-DD`. Totais e resumos são calculados no servidor: o frontend não soma páginas.

| Endpoint | Para quê | Parâmetros principais |
|----------|----------|-----------------------|
| `meu-acesso/` | Mostrar ou não o menu; esconder botões de alteração (`pode_alterar`) | — |
| `ultima-atualizacao/` | "Atualizado há X min" | — |
| `contas-a-pagar/` | Lista paginada + `resumo` por situação (a vencer, vencido, pago) | `data_de`, `data_ate`, `situacao`, `categoria`, `page`, `page_size` (até 100) |
| `contas-a-receber/` | O mesmo, para receber | idem |
| `fluxo-de-caixa/` | Gráfico realizado × previsto por período | `data_de`, `data_ate`, `granularidade` (`dia`/`semana`/`mes`), `categoria`, `incluir_fora_do_fluxo` |
| `fluxo-de-caixa/por-categoria/` | Gráfico de gastos/receitas por categoria (grupo + subcategorias, com %) | `data_de`, `data_ate`, `tipo` (`despesas`/`receitas`), `base` (`realizado`/`previsto`), `incluir_fora_do_fluxo` |
| `categorias/` | Árvore para o seletor do filtro `?categoria=` | — |
| `saldos/` | Saldo por conta corrente + totais | `data` |
| `/api/health/` | Health check (sem token) | — |

Exemplos de resposta e regras de cálculo: [[API do Dashboard]].

### Regras que a tela precisa respeitar

- **Contas fora do fluxo (D-43):** o fluxo vem por padrão **sem** as contas marcadas `nao_fluxo` no Omie. Um botão "incluir contas fora do fluxo" manda `incluir_fora_do_fluxo=true`; a resposta devolve o valor usado, para o botão mostrar o estado.
- **Saldo em destaque (D-43):** em `saldos/`, destacar `totais.saldo_atual_no_fluxo` e mostrar `totais.saldo_atual` (todas as contas) ao lado. Avisar quando `data_saldo` de uma conta não for a data pedida.
- **Gráfico de receitas por categoria (D-42):** o rateio entre categorias não é tratado; pode não bater com o Omie. Sugestão: uma nota discreta no gráfico de receitas.
- **Regras provisórias (D-40):** filtros, colunas e granularidade foram escolhidos pelo desenvolvimento e vão ser revistos com o setor financeiro ([[API do Dashboard]], "Para revisar com o setor financeiro"). Evite acoplar a tela a decisões que estão nessa lista.
- **Erros:** 400 traz o campo com problema (`{"data_de": ["Data inválida..."]}`), para mostrar perto do filtro; 403/401 trazem `{"detail": "..."}`. Período sem dados não é erro: vem com listas vazias e totais `"0.00"`.

## 4. Testar localmente

| Serviço | Endereço |
|---------|----------|
| Backend do forms-meta | `http://localhost:8000` |
| React do forms-meta | `http://localhost:5173` |
| API do financeiro (`docker compose up` neste repo) | `http://localhost:8001` |

1. Gerar um par de chaves de desenvolvimento (nunca no git; o prefixo `_` já é ignorado aqui):
   ```
   openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out _jwt_privada.pem
   openssl pkey -in _jwt_privada.pem -pubout -out _jwt_publica.pem
   ```
2. A **privada** vai para o `.env` do backend do forms-meta; a **pública** para `JWT_PUBLIC_KEY` no `.env` deste repo.
3. O banco local do financeiro precisa ter a empresa sincronizada com o **mesmo `empresa_id`** que o usuário de teste tem no forms-meta (a Tática é a empresa 1 no banco local do financeiro).
4. Testar pelo menos: Diretor vê; Colaborador do setor Financeiro vê mas `pode_alterar` é `false`; Gerente de outro setor recebe 403 e não vê o menu; token expirado renova sozinho pelo refresh.
