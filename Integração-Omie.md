## Contas

**Cada empresa tem a própria conta Omie** (D-32, que revoga a conta única da D-10). Ver [[Multiempresa]].

## Credenciais

- **Onde ficam:** no banco, no model `ContaOmie` (tabela `omie_contas`), uma por empresa. `app_key` e `app_secret` são guardados **cifrados** com Fernet (`apps/omie/cifra.py`).
- **A chave de cifra** fica na variável `OMIE_CREDENCIAIS_CHAVE`, nunca no banco. Assim, um dump do banco sozinho não expõe as credenciais (RNF-03). Ver [[Deploy]].
- **Rotação da chave:** a variável aceita várias chaves separadas por vírgula, e a primeira cifra os valores novos. Para trocar: coloque a nova na frente (`NOVA,ANTIGA`), rode `manage.py recifrar_contas_omie` e remova a antiga.
- **Cadastro:** `manage.py configurar_conta_omie --empresa-id N`, que pede as credenciais no terminal sem eco e nunca por argumento. `--desativar` desliga a sincronização da empresa sem apagar as credenciais.
- **Leitura:** só por `ContaOmie.credenciais()`, no momento de montar a chamada ao Omie. As credenciais nunca vão para serializer, log ou `repr`.

## Endpoints

- [ ] Mapear na documentação oficial do Omie os endpoints de cada área e os campos usados:
  - contas a pagar (listagem e filtros por data de inclusão/alteração)
  - contas a receber (idem)
  - movimentos financeiros ou extrato (para o fluxo de caixa)
  - cadastros auxiliares: contas correntes, categorias, clientes e fornecedores
- [ ] Confirmar o limite de requisições do Omie e o que a API responde quando ele é atingido.
- [ ] Confirmar os filtros por data de alteração em cada endpoint. Eles são a base da sincronização incremental (ver [[Sincronização]]).
- [ ] Verificar se o Omie oferece **webhooks** para eventos financeiros (evolução futura da sincronização). Num cenário multiempresa, cada empresa precisaria configurar o webhook no próprio Omie.

## Escrita no Omie (RF-05)

ADM, Diretor e Gerente do setor financeiro podem alterar dados da própria empresa quando a API permitir (ADM em qualquer empresa). Cada operação de escrita é decidida e documentada aqui antes de implementar; nenhuma é liberada em bloco.

- [ ] Lista de operações de escrita permitidas.

## Testes

Os testes nunca chamam a API real: o cliente HTTP do Omie é substituído por um mock (RNF-14).
