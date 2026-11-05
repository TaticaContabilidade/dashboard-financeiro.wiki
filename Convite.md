Faz parte da seção [[Autenticação]]. É a única forma de entrar na plataforma (RF-10 e RF-11). O ADM não entra por convite: é criado pelo Django admin (ver [[Papéis]]).

## Fluxo

1. Quem convida (ADM ou Diretor, ver [[Papéis]]) informa o e-mail, o setor e o papel do convidado.
2. O sistema envia um e-mail com um link de uso único, válido por **7 dias** (D-19).
3. O convidado abre o link e preenche só nome e senha. Empresa, setor e papel já vêm do convite.

## Regras

- **Link de uso único, que expira em 7 dias** (RNF-06).
- **Mecanismo reaproveitado:** o mesmo token stateless que o forms-meta já usa na redefinição de senha (`default_token_generator`).
- **Limite de papel:** ninguém convida para um papel acima do próprio. O ADM convida qualquer papel abaixo de ADM; o Diretor convida Diretor, Gerente e Colaborador da própria empresa; Gerente e Colaborador não convidam (ver [[Papéis]]).
- **Sem lista de empresas em tela pública:** nenhuma tela acessível sem login mostra a lista de empresas.

## Em aberto

- [ ] Provedor de e-mail. No forms-meta o SMTP é "opcional", mas um convite que não chega impede a pessoa de entrar. Ver o RNF 4 do backlog B2B em `forms-meta/MIGRACAO-DJANGO-REACT.md`.
- [ ] Tela de convites pendentes (reenviar, revogar).
