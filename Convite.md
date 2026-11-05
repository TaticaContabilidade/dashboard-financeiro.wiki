Faz parte da seção [[Autenticação]]. É a única forma de entrar na plataforma (RF-10 e RF-11).

## Fluxo

1. O Adm informa o e-mail, o setor e o papel do convidado.
2. O sistema envia um e-mail com um link de uso único e com validade.
3. O convidado abre o link e preenche só nome e senha. Empresa, setor e papel já vêm do convite.

## Regras

- **Link de uso único, com expiração** (RNF-06).
- **Reaproveita o token da redefinição de senha.** O mecanismo é o token stateless que o forms-meta já usa na redefinição de senha (`default_token_generator`), sem reinventar outro.
- **Sem lista de empresas na tela pública.** Nenhuma tela sem login mostra a lista de empresas.

## Em aberto

- [ ] Validade do convite (sugestão: 7 dias).
- [ ] Provedor de e-mail. No forms-meta o SMTP é "opcional", mas um convite que não chega impede a pessoa de entrar. Ver o RNF 4 do backlog B2B em `forms-meta/MIGRACAO-DJANGO-REACT.md`.
- [ ] Tela de convites pendentes (reenviar, revogar).
