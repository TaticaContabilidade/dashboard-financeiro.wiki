Faz parte da seção [[Autenticação]].

Este serviço não emite token nem tem tabela de usuários. Ele recebe o JWT que o forms-meta emitiu no login e confere três coisas:

1. **Assinatura:** o token foi emitido pelo forms-meta e não foi adulterado.
2. **Validade:** o token não expirou.
3. **Permissão:** as claims dão acesso à operação pedida (ver [[Papéis]]).

## Chave: RS256 (D-20)

- **O forms-meta** assina os tokens com a **chave privada**, que fica só nele.
- **Este serviço** guarda só a **chave pública**, que permite validar mas não emitir. Se a chave vazar daqui, ninguém consegue fabricar um token.
- **As duas chaves** ficam em variáveis de ambiente (ver [[Deploy]]), nunca no git.

Isso exige mudar a configuração do simplejwt no forms-meta (`ALGORITHM = 'RS256'`, `SIGNING_KEY` e `VERIFYING_KEY`). A troca de algoritmo invalida os tokens já emitidos, então todos os usuários precisam fazer login de novo uma vez.

## Em aberto

- [ ] **Claims.** Definir o que o token precisa carregar para a permissão funcionar. Proposta: `papel`, `empresa_id`, `setor_id`, além de dois indicadores derivados dos marcadores do cadastro: `empresa_interna` e `setor_financeiro`.
