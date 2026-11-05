## Código: branches e PR

Repositório: `git@github.com:TaticaContabilidade/dashboard-financeiro.git` (**privado**, D-16). A branch base é a **`dev`**, e o merge acontece **só via PR** (D-13).

1. Rodar os testes (`pytest`). Não commitar com teste quebrado.
2. Criar a branch a partir da `dev` atualizada, no formato `<tipo>/<nome-curto>`. Tipos: `feat/`, `fix/`, `docs/`, `chore/`, `test/`. Exemplo: `feat/sync-contas-pagar`.
3. Fazer commits atômicos, um por mudança logicamente coesa.
4. Enviar a branch: `git push -u origin <branch>`.
5. Abrir o PR com base na `dev`: `gh pr create --base dev`.
6. Mergear só depois do PR aberto e aprovado. Nunca dar push direto na `dev` ou na `main`, nem fazer `git merge` local seguido de push.

A proteção de branch (merge só com PR aprovado) será configurada no repositório depois, mas o fluxo já vale desde agora.

## Wiki

A wiki é um repositório git separado: `git@github.com:TaticaContabilidade/dashboard-financeiro.wiki.git`.

- **Edições vão direto na wiki, sem PR.** O GitHub não oferece PR para wiki.
- **Cada página reflete o estado atual.** Toda decisão nova também entra no [[Registro de Decisões]], que funciona como trilha de auditoria.
- **Dá para editar de dois jeitos:** pelo navegador ou pelo clone local, com `git pull` antes de editar e `git push` depois.
- **Mensagens de commit da wiki em português**, descrevendo o que mudou.

## CHANGELOG.md

Toda mudança de código também vai para o `CHANGELOG.md`, na raiz do repositório, organizado por branch:

- Abra um cabeçalho `## Alterações branch <nome>` sempre que a branch mudar.
- Dentro de cada branch, as entradas ficam em ordem cronológica, com a data (`### AAAA-MM-DD`).

É um diário técnico: o que mudou e por quê.

## O que nunca vai para o git (repositório de código)

- `.env` (só o `.env.example`)
- `*.pdf`
- Arquivos e diretórios com prefixo `_` (material local do usuário)
- Material de referência solto na raiz (planilhas, prints, documentação do Omie baixada). Só a cópia final, quando existir, entra no repositório.

Sempre conferir o `git status` antes do `git add`.
