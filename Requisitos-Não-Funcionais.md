Requisitos levantados em 2026-11-05. Os identificadores são estáveis: não renumere. Um requisito removido fica ~~riscado~~, com o motivo ao lado.

Ver também: [[Requisitos Funcionais]].

## Segurança

- **RNF-01: Permissão sempre checada no servidor.** Todo endpoint checa o papel do usuário. Esconder botão ou rota no React não é controle de acesso. O colaborador nunca consegue chamar um endpoint de escrita.
- **RNF-02: Isolamento entre empresas.** Ninguém vê dados de outra empresa, inclusive os financeiros. Toda tabela financeira tem `empresa_id`, e toda consulta passa pela trava de empresa (ver [[Multiempresa]]); toda view nova tem teste de vazamento entre empresas. O acesso global (ADM) é exclusivo do desenvolvedor e só é concedido pelo Django admin.
- **RNF-03: Credenciais fora do código.** Chaves de assinatura e senhas de banco ficam só em variáveis de ambiente. As credenciais Omie de cada empresa ficam no banco, **cifradas**, com a chave de cifra em variável de ambiente. Nada disso vai para o git nem para log.
- **RNF-04: Sem dado financeiro em log.** Os logs registram o que aconteceu (contagens, tempos, erros), nunca payloads financeiros completos.
- **RNF-05: Banco isolado por usuário de banco.** O role do `dashboard_financeiro` não acessa o `forms_meta`, e vice-versa. Ver [[Banco de Dados]].
- **RNF-06: Convite seguro.** O link de convite é de uso único e expira. Ver [[Convite]].
- **RNF-07: Usuário real é desativado, não apagado.** Apagar o usuário quebraria o vínculo das respostas dele nas ferramentas de Gestão.

## Atualização e confiabilidade

Ver [[Sincronização]].

- **RNF-08: Atraso máximo de minutos.** O dado no dashboard fica no máximo ~5 a 10 minutos atrás do Omie, exceto durante falhas.
- **RNF-09: Respeitar o limite de requisições do Omie.** Sincronização incremental, paginação e nova tentativa com espera crescente (backoff) quando o Omie limitar.
- **RNF-10: Sem execuções sobrepostas.** Duas rodadas de sincronização nunca rodam ao mesmo tempo (lock no Postgres).
- **RNF-11: Falha não corrompe os dados.** Uma rodada que falhar no meio não avança o ponto de corte; a próxima recomeça de onde a última bem-sucedida parou.

## Operação

- **RNF-12: Observabilidade mínima.** Cada execução da sincronização registra início, fim, quantidade de registros e o erro, se houver. A API tem um endpoint de health check.
- **RNF-13: Sem custo novo sem aprovação.** Qualquer recurso novo no Render, ou fora dele, só é criado depois de aprovado pelo usuário. Ver [[Deploy]].

## Qualidade

- **RNF-14: Testes automatizados.** Usam `pytest-django` e nunca chamam a API real do Omie nem um SMTP real.
- **RNF-15: Idioma.** Interface, mensagens, código de domínio, commits e documentação em português (pt-BR).
