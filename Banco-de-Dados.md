## Onde fica

PostgreSQL no Render:

```
forms-meta-db (instância: é ela que o Render cobra)
 ├─ forms_meta            ← login (usuarios, empresas, setores, convites) e ferramentas de Gestão
 └─ dashboard_financeiro  ← este serviço: dados do Omie e controle da sincronização
```

- **Instância:** o servidor Postgres (CPU, RAM, disco). O plano e o custo são por instância.
- **Database:** um conjunto de tabelas dentro da instância. Vários databases dividem os recursos da mesma instância, sem custo extra.

## Decisões

Registradas como D-11 no [[Registro de Decisões]].

- **Database `dashboard_financeiro`** dentro da instância **`forms-meta-db`**, que já existe. Não há custo extra.
- **Role (usuário de banco) próprio**, com permissão só no `dashboard_financeiro`. O forms-meta não lê os dados financeiros, e este serviço não lê o `forms_meta` (RNF-05).
- **Sem tabela de usuários aqui.** A identidade vem do JWT (ver [[Validação do JWT]]).
- **Tabelas gerenciadas pelo Django** (`managed = True`, migrations normais). As tabelas legadas do Node no forms-meta são criadas por DDL externo; aqui não existe isso.

## Cuidados

- **Backup e restauração são por instância.** Restaurar o `forms-meta-db` volta os dois databases no tempo, juntos.
- **Recursos compartilhados.** CPU, RAM, disco e o limite de conexões são divididos com o forms-meta. Se o financeiro passar a pesar, a migração para uma instância própria é um dump seguido de restore.
- **SSL** é ligado automaticamente quando o host termina em `.render.com`, como no forms-meta.

## Ambiente local (Docker)

Postgres 16 via `docker compose`, em **`localhost:5436`** (D-28). O forms-meta já usa 5434 (dev) e 5433 (teste), então os dois projetos rodam ao mesmo tempo. O banco de teste (`test_dashboard_financeiro`) é criado e apagado automaticamente pelo pytest-django nesse mesmo Postgres. A API local fica em `localhost:8001` (8000 é do backend do forms-meta).

## Modelo de dados

- **Toda tabela financeira tem `empresa_id`** (herda de `ModeloDaEmpresa`), indexado e sem FK, porque as empresas moram no banco do forms-meta. Unicidade sempre composta com a empresa. Ver [[Multiempresa]].
- **Sem FK entre tabelas do Omie.** A sincronização grava na ordem em que o Omie devolve, e um lançamento pode chegar antes do título dele. A ligação é pelo código do Omie.
- **Valores** em `DecimalField(15, 2)`. Nulo quer dizer "o Omie não informou", diferente de zero.

### Tabelas

| Tabela | Model | O que guarda | Chave única | Base de |
|--------|-------|--------------|-------------|---------|
| `omie_contas` | `ContaOmie` | Uma conta Omie por empresa, com credenciais cifradas | `empresa_id` | Sincronização |
| `financeiro_titulos` | `Titulo` | Contas a pagar, a receber e previsões de contrato (`tipo`) | `empresa_id + tipo + codigo_titulo` | Contas a pagar/receber e fluxo **previsto** |
| `financeiro_lancamentos_conta` | `LancamentoConta` | O que passou na conta corrente: baixas, lançamentos diretos, transferências | `empresa_id + natureza + codigo_movimento + codigo_baixa` (0 quando ausente; pelo menos um dos dois) | Fluxo **realizado** |
| `financeiro_contas_correntes` | `ContaCorrente` | Contas correntes/caixas; `fora_do_fluxo` (do `nao_fluxo`) tira a conta do fluxo de caixa | `empresa_id + codigo` | Nome da conta, filtro do fluxo |
| `financeiro_categorias` | `Categoria` | Categorias (código texto, ex.: `2.01.03`), receita/despesa, categoria superior | `empresa_id + codigo` | Nome da categoria |
| `financeiro_clientes_fornecedores` | `ClienteFornecedor` | Razão social, nome fantasia, ativo | `empresa_id + codigo` | Nome do fornecedor/cliente |
| `financeiro_saldos` | `SaldoConta` | Saldos do `ListarExtrato`, **uma linha por conta por dia** (o dia de hoje é regravado a cada rodada; os anteriores ficam como histórico) | `empresa_id + codigo_conta_corrente + data` | Saldo atual e histórico |
| `omie_execucoes` | `ExecucaoSincronizacao` | Cada rodada da sincronização de uma empresa: tipo, situação, período pedido, contagens, erro | — | Ponto de corte, "atualizado há X min", monitoramento |

**Por que duas tabelas (D-37):** o `ListarMovimentos` mistura o título e a baixa dele. Separadas, cada tela consulta a sua e não soma o mesmo dinheiro duas vezes. As regras de cálculo estão em [[Integração Omie]], "Regras fixadas pelo teste real".

**Cuidados no código:**

- `LancamentoConta.valor` (`nValPago`) é o que o fluxo realizado soma. `valor_movimento` (`nValorMovCC`) se repete em cada baixa de um lote e **nunca** é somado.
- `Titulo.valor_pago` não entra no fluxo realizado (o pagamento já está no lançamento).
- Previsões entram no previsto só por `Titulo.objects.previsoes_validas()`, que ignora a previsão já faturada.
- A conversão de uma linha do Omie para a tabela fica em `apps/omie/conversao.py`.

- **Minimização (D-38):** os cadastros guardam só o necessário para mostrar nomes. CPF/CNPJ, endereço, telefone, e-mail, agência e número de conta que o Omie devolve são descartados na conversão, antes de gravar.
- Nomes dos campos de categoria e de cliente/fornecedor confirmados pela etapa 11 (2026-11-18). O significado de `fora_do_fluxo` (`nao_fluxo`) ainda está em aberto: ver [[Integração Omie]], "Etapa 11".
