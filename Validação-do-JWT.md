Faz parte da seção [[Autenticação]].

Este serviço não emite token nem tem tabela de usuários. Ele recebe o JWT que o forms-meta emitiu no login e confere três coisas:

1. **Assinatura**: o token foi emitido pelo forms-meta e não foi adulterado.
2. **Validade**: o token não expirou.
3. **Permissão**: as claims (papel, setor, empresa) dão acesso à operação pedida. Ver [[Papéis]].

## Em aberto

- [ ] **Tipo de chave.** Duas opções:
  - **HS256:** a mesma chave secreta (`SIGNING_KEY`) configurada nos dois serviços. É mais simples, mas quem tiver essa chave consegue emitir tokens.
  - **RS256:** o forms-meta assina com a chave privada e este serviço guarda só a chave pública. Se a chave vazar daqui, não dá para emitir tokens.
- [ ] **Claims.** Definir o que o token precisa carregar para a permissão funcionar, por exemplo `papel`, setor e empresa, ou um indicador de acesso ao financeiro.
