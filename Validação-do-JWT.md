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

## Como está implementado

- **Autenticação:** `JWTStatelessUserAuthentication` do simplejwt. O usuário da requisição é um `TokenUser` montado só a partir do token, sem consulta a banco, e as claims ficam acessíveis como atributos (`request.user.papel`).
- **Chaves:** `SIGNING_KEY = None` (o serviço nunca emite token) e `VERIFYING_KEY` vem da variável `JWT_PUBLIC_KEY`.
- **Algoritmo:** o decode só aceita RS256, então um token HS256 é recusado.
- **Permissão:** fica num único lugar, `apps/acesso/permissoes.py` (`AcessoFinanceiro`), aplicada como permissão padrão de todas as views (deny-by-default). As claims booleanas só valem se forem o `true` do JSON, e `user_id: null` é barrado.
- **Para o React:** `GET /api/financeiro/meu-acesso/` diz se o usuário pode alterar. É só conveniência de interface; cada endpoint continua checando a permissão no servidor.
- **Testes:** geram um par de chaves a cada execução (`config/settings_test.py`) e assinam os próprios tokens.

## O que muda e o que continua igual

O JWT continua. Mudam só a forma de assinar e o conteúdo do token.

| Continua igual | Muda |
|----------------|------|
| Login no forms-meta, com a mesma biblioteca (simplejwt) | Algoritmo: HS256 → **RS256** |
| Access token de 15 min e refresh de 7 dias, com rotação e blacklist | Chaves: `SECRET_KEY` → par privada/pública |
| Envio no header `Authorization: Bearer` | Claims novas no token (ver abaixo) |
| Frontend React: armazenamento, interceptor e refresh automático | O financeiro passa a validar o token com a chave pública |

Efeito para o usuário: um único login novo depois do deploy, porque os tokens antigos (HS256) deixam de valer.

## Claims desatualizadas

As claims são gravadas no token no momento do login, e o refresh copia as mesmas claims. Se o papel ou o setor de alguém mudar, ou se a pessoa for desativada, o token antigo continua dizendo o que dizia antes até expirar: até 15 min no access, mas até 7 dias se o refresh continuar sendo renovado.

Decidido (D-25): no refresh, o forms-meta relê o usuário no banco e regrava as claims. Assim, a mudança vale em no máximo 15 minutos. Usuário desativado já não consegue renovar o token: o simplejwt instalado (5.5.1) checa `is_active` no refresh (`CHECK_USER_IS_ACTIVE`, ligado por padrão).

## Claims do token (D-26)

| Claim | Uso |
|-------|-----|
| `user_id` | Padrão do simplejwt |
| `papel` | `ADM`, `DIRETOR`, `GERENTE` ou `COLABORADOR` |
| `empresa_id` | Empresa do usuário |
| `setor_id` | Setor do usuário |
| `empresa_interna` | `true` se a empresa tem o marcador "empresa interna" (a Tática) |
| `setor_financeiro` | `true` se o setor tem o marcador "setor financeiro" |
