Copia os dados do Omie (ver [[Integração Omie]]) para o database `dashboard_financeiro` (ver [[Banco de Dados]]). O dashboard sempre lê do nosso banco.

## Como roda

Um comando de management do Django, do mesmo código da API, executado por um **Render Cron Job** (D-12).

| Rodada | Frequência | O que faz |
|--------|------------|-----------|
| **Incremental** | a cada ~5 min | Busca só o que foi incluído ou alterado no Omie desde o último ponto de corte (RF-06) |
| **Reconciliação** | uma vez por dia, de madrugada | Relê tudo para capturar exclusões e corrigir divergências (RF-07) |

Requisito: o dado precisa estar atualizado **em questão de minutos** (RNF-08).

## Por empresa (D-32)

Cada empresa tem o próprio Omie (ver [[Multiempresa]]). A cada rodada, o comando:

1. Lista as `ContaOmie` com `ativa = True`.
2. Para cada empresa, abre um lock próprio (`pg_try_advisory_lock` com o `empresa_id`). Se ela ainda estiver sendo sincronizada pela rodada anterior, pula para a próxima empresa.
3. Busca no Omie **daquela empresa**, com as credenciais dela, e grava tudo com o `empresa_id` dela.
4. Registra a execução e o ponto de corte **daquela empresa**.

**A falha de uma empresa não interrompe as outras.** Credencial errada ou Omie fora do ar numa empresa fica registrada na execução dela, e o comando segue para a próxima.

## Regras

- **Ponto de corte gravado no banco, por empresa.** Cada rodada fica em `omie_execucoes` (`ExecucaoSincronizacao`). O corte é o `alterados_ate` da última execução **bem-sucedida** (`ultima_bem_sucedida()`); a próxima incremental pede "alterados de `alterados_ate` até hoje", relendo o dia do corte de propósito. Uma rodada que falha não avança o ponto de corte (RNF-11).
- **Sem sobreposição.** Um lock no Postgres (por exemplo, `pg_try_advisory_lock`) garante que, se uma rodada ainda estiver em andamento, a próxima saia sem fazer nada (RNF-10).
- **Limite de requisições do Omie.** Paginação (100 por página, confirmado) e espera quando o Omie limitar (RNF-09). O teto de 960/min é **por IP**, compartilhado por todas as empresas; o de 240/min é por IP + app_key + método (ver "Limites do Omie" abaixo).
- **Registro de cada execução.** Início, fim, quantidade de registros por entidade e o erro, se houver. É a base do "atualizado há X min" (RF-04) e do monitoramento (RNF-12).

## Limites do Omie que moldam a sincronização

Detalhes em [[Integração Omie]].

- **Teto global de 960 requisições/min por IP,** somando todas as empresas. A sincronização controla o próprio ritmo e espaça as empresas quando o volume crescer.
- **Incremental por dia, não por hora.** O Omie filtra alteração só por data, então cada rodada pede "alterados de ontem até hoje" e faz *upsert*. É idempotente: rebuscar o mesmo título não duplica nada.
- **Parar de insistir em erro permanente.** Dez erros seguidos bloqueiam a empresa por 30 min (HTTP 425). Credencial inválida ou aplicativo sem pagamento marcam a `ContaOmie` com erro e suspendem as tentativas até alguém corrigir. Erro passageiro (instabilidade, limite de requisições) espera e tenta na próxima rodada, com espera crescente.
- **Nada de consultas repetidas ao mesmo id em menos de 60 s:** o Omie devolve vazio a partir da segunda.

## Custo e alternativa

O Cron Job do Render é cobrado pelo tempo de execução, e cada execução sobe um container novo, o que leva alguns segundos. Com intervalos de poucos minutos, um **Background Worker** (processo sempre ligado, com custo fixo) pode sair igual ou mais barato.

Decisão atual: **Cron Job**. Trocar não muda o código, só a configuração no Render.

## Evolução

- [ ] Webhooks do Omie: dado quase em tempo real, com menos chamadas. Fica para depois que o básico estiver rodando, e só se o plano do Omie oferecer webhooks para eventos financeiros.
