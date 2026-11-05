Copia os dados do Omie (ver [[Integração Omie]]) para o database `dashboard_financeiro` (ver [[Banco de Dados]]). O dashboard sempre lê do nosso banco.

## Como roda

Um comando de management do Django, do mesmo código da API, executado por um **Render Cron Job** (D-12).

| Rodada | Frequência | O que faz |
|--------|------------|-----------|
| **Incremental** | a cada ~5 min | Busca só o que foi incluído ou alterado no Omie desde o último ponto de corte (RF-06) |
| **Reconciliação** | uma vez por dia, de madrugada | Relê tudo para capturar exclusões e corrigir divergências (RF-07) |

Requisito: o dado precisa estar atualizado **em questão de minutos** (RNF-08).

## Regras

- **Ponto de corte gravado no banco.** Cada rodada bem-sucedida registra até quando sincronizou. Uma rodada que falha não avança o ponto de corte (RNF-11).
- **Sem sobreposição.** Um lock no Postgres (por exemplo, `pg_try_advisory_lock`) garante que, se uma rodada ainda estiver em andamento, a próxima saia sem fazer nada (RNF-10).
- **Limite de requisições do Omie.** Paginação e nova tentativa com espera quando o Omie limitar (RNF-09).
- **Registro de cada execução.** Início, fim, quantidade de registros por entidade e o erro, se houver. É a base do "atualizado há X min" (RF-04) e do monitoramento (RNF-12).

## Custo e alternativa

O Cron Job do Render é cobrado pelo tempo de execução, e cada execução sobe um container novo, o que leva alguns segundos. Com intervalos de poucos minutos, um **Background Worker** (processo sempre ligado, com custo fixo) pode sair igual ou mais barato.

Decisão atual: **Cron Job**. Trocar não muda o código, só a configuração no Render.

## Evolução

- [ ] Webhooks do Omie: dado quase em tempo real, com menos chamadas. Fica para depois que o básico estiver rodando, e só se o plano do Omie oferecer webhooks para eventos financeiros.
