O financeiro é **multiempresa** (D-32): cada empresa que contrata o sistema, inclusive a Tática, acessa só os dados financeiros do **próprio** Omie. Esta página descreve o desenho e o que já está implementado.

## Princípio

```
Empresa A ── Omie da A ──┐                       ┌── Diretor/financeiro da A veem só a A
Empresa B ── Omie da B ──┼── sync ──> Postgres ──┼── Diretor/financeiro da B veem só a B
Tática    ── Omie da T ──┘   (cada linha tem     └── ADM (desenvolvedor) escolhe a empresa
                              empresa_id)
```

- **Toda linha de dado financeiro tem `empresa_id`.** Não existe tabela financeira sem empresa.
- **A empresa vem do token**, na claim `empresa_id` (D-26). Nunca do body nem da URL sem checagem.
- **Só o ADM consulta outra empresa,** passando `?empresa_id=N`.

## O que já está implementado (PR #2)

| Peça | Onde | O que garante |
|------|------|---------------|
| Regra de acesso | `apps/acesso/permissoes.py` | Quem pode usar o módulo (ver [[Papéis]]). Token sem `empresa_id` válido é recusado |
| Trava de empresa | `apps/acesso/escopo.py` | `empresa_da_requisicao()` decide de qual empresa são os dados; um não-ADM pedindo outra empresa recebe **403** |
| Mixin das views | `EscopoEmpresaMixin` (mesmo arquivo) | Toda listagem é filtrada pela empresa, e toda criação grava a empresa da requisição, ignorando o body |
| Base dos models | `apps/core/models.py` | `ModeloDaEmpresa` (campo `empresa_id` indexado) e `.da_empresa(id)`, que falha alto com `None` |
| Conta Omie | `apps/omie/models.py` | `ContaOmie`: uma por empresa, credenciais cifradas (ver [[Integração Omie]]) |

## Regras para código novo

1. **Todo model financeiro herda de `ModeloDaEmpresa`.**
2. **Toda view sobre esses models usa `EscopoEmpresaMixin`,** antes da classe do DRF na herança:
   ```python
   class ContasPagarViewSet(EscopoEmpresaMixin, viewsets.ReadOnlyModelViewSet):
       queryset = ContaPagar.objects.all()
       ...
   ```
3. **Nunca use `Model.objects.all()` sem `.da_empresa()` fora de comandos de manutenção.** Se um comando precisar varrer todas as empresas, ele diz isso explicitamente num comentário.
4. **Unicidade sempre composta com a empresa.** Por exemplo, um título do Omie é único por `(empresa_id, codigo_omie)`, nunca só pelo código, porque dois Omies diferentes podem repetir códigos.
5. **Toda view nova ganha um teste de vazamento:** um usuário da empresa A não pode ver nem alterar nada da empresa B.

## Sincronização por empresa

Ver [[Sincronização]]. Resumo: o Cron Job percorre as `ContaOmie` com `ativa = True` e sincroniza uma empresa de cada vez, com ponto de corte, lock e registro de execução **por empresa**. A falha de uma empresa não impede as outras.

## Em aberto

- [ ] **Quem cadastra as credenciais Omie de cada empresa pela interface.** Hoje é só pelo comando `configurar_conta_omie`, rodado pelo ADM. O Diretor poderia cadastrar as da própria empresa?
- [ ] **Onboarding de empresa nova no financeiro:** contratar o módulo é por empresa? Existe empresa com acesso às ferramentas de Gestão mas sem o financeiro?
- [ ] **Volume:** com muitas empresas, a sincronização a cada ~5 min pode não caber no intervalo, e aí será preciso paralelizar ou espaçar. Reavaliar quando houver números reais.
