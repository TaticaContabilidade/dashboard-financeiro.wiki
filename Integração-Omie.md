## Conta

**Uma única conta Omie, da própria Tática** (D-10). Como não existe uma conta por empresa cliente, os dados financeiros não precisam ser separados por empresa neste serviço.

## Credenciais

`OMIE_APP_KEY` e `OMIE_APP_SECRET` ficam em variáveis de ambiente do Render, no Web Service e no Cron Job. Nunca no git, no banco ou em log (RNF-03). Ver [[Deploy]].

## Endpoints

- [ ] Mapear na documentação oficial do Omie os endpoints de cada área e os campos usados:
  - contas a pagar (listagem e filtros por data de inclusão/alteração)
  - contas a receber (idem)
  - movimentos financeiros ou extrato (para o fluxo de caixa)
  - cadastros auxiliares: contas correntes, categorias, clientes e fornecedores
- [ ] Confirmar o limite de requisições do Omie e o que a API responde quando ele é atingido.
- [ ] Confirmar os filtros por data de alteração em cada endpoint. Eles são a base da sincronização incremental (ver [[Sincronização]]).
- [ ] Verificar se o plano da Tática tem **webhooks** para eventos financeiros (evolução futura da sincronização).

## Escrita no Omie (RF-05)

O gerente pode alterar dados quando a API permitir. Cada operação de escrita é decidida e documentada aqui antes de implementar; nenhuma é liberada em bloco.

- [ ] Lista de operações de escrita permitidas.

## Testes

Os testes nunca chamam a API real: o cliente HTTP do Omie é substituído por um mock (RNF-14).
