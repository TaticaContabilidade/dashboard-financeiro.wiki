O login **não** é implementado neste repositório. Ele fica no `forms-meta` (Django + simplejwt), e este serviço só valida o JWT emitido por lá. O redesenho do login descrito nesta seção também é implementado no `forms-meta`, seguindo o CLAUDE.md daquele repositório.

> **Fora do escopo deste repositório por enquanto (D-27).** O redesenho do login será feito pelo usuário quando estiver trabalhando no forms-meta. Aqui, este serviço **assume que o login já funciona** conforme o contrato abaixo: JWT RS256 com as claims da [[Validação do JWT]]. Nos testes automatizados deste repositório, os tokens são gerados com um par de chaves de teste, então a suíte não depende do forms-meta. Só a integração real (forms-meta → financeiro) fica quebrada até o login novo existir lá.

**Páginas desta seção:**
- [[Papéis]]: quem pode o quê, e quem acessa o financeiro
- [[Convite]]: como um usuário novo entra na plataforma
- [[Validação do JWT]]: como este serviço confere o token

## Situação atual no forms-meta (será substituída)

Hoje a estrutura é `Empresa` → `Setor` → `Usuario`, com `papel` `GERENTE` ou `COLABORADOR`.

- **Cadastro aberto:** o colaborador se cadastra sozinho, escolhendo empresa e setor numa lista pública. Isso expõe a carteira de clientes da Tática e permite que qualquer pessoa entre em qualquer empresa. O problema já está registrado no backlog B2B de `forms-meta/MIGRACAO-DJANGO-REACT.md`.
- **Tokens:** o access token dura 15 min e o refresh, 7 dias, com rotação. O token vai no header `Authorization: Bearer`.

## Modelo novo (em modelagem)

```
Empresa (a Tática é uma delas; marcador "empresa interna")
 └─ Setor (ex.: Financeiro, Comercial; marcador "setor financeiro")
     └─ Usuario   papel: ADM | DIRETOR | GERENTE | COLABORADOR
Convite: empresa, setor, papel, email, token, criado_por,
         criado_em, expira_em, aceito_em, revogado_em
```

## Usuários existentes

- **Banco de desenvolvimento:** só usuários de teste, que podem ser apagados e recriados.
- **Produção:** **2 registros** (verificado pelo usuário em 2026-11-05).

As mudanças do modelo novo são aditivas (entram o papel `ADM` e a tabela de convites), então os usuários existentes continuam válidos. Usuário real não é apagado, é desativado ([[Requisitos Não Funcionais]], RNF-07).
