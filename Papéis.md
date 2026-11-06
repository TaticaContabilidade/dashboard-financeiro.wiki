Faz parte da seção [[Autenticação]].

## Hierarquia

| Papel | Quem | Alcance |
|-------|------|---------|
| **ADM** | Desenvolvedor do sistema e donos da Tática | **Plataforma inteira (master):** todas as empresas, todas as ferramentas, o financeiro e os colaboradores de todos os setores (D-18) |
| **Diretor** | Donos de cada empresa, **inclusive da Tática** (D-30) | **Empresa inteira:** convida pessoas, gerencia setores e papéis, vê os colaboradores e os dados de todos os setores da própria empresa. Nunca vê outras empresas. No financeiro, ver a tabela abaixo |
| **Gerente** | Responsável de um setor | O próprio setor |
| **Colaborador** | Membro de um setor | Os próprios dados |

### ADM

- **Não é um papel por empresa:** é acesso master à plataforma. Substitui a definição anterior de "Adm em cada empresa cliente" (D-08/D-09, ver [[Registro de Decisões]]).
- **Criado só pelo Django admin, por um superusuário.** Nunca por convite nem por self-service, porque permitir isso abriria caminho para escalonamento de privilégio.
- **Superusuário do Django (`is_superuser`):** só o desenvolvedor. Os donos são ADM dentro da aplicação, mas não precisam acessar o Django admin.

### Diretor

- **É o nível entre ADM e Gerente:** o que antes chamávamos de "Adm da empresa".
- **É o papel dos donos de cada empresa,** inclusive da Tática (D-30). Cada empresa tem um ou mais.
- **O primeiro Diretor de uma empresa nova é convidado por um ADM.** Isso também resolve o cadastro de clientes novos sem depender de mexer no banco.

## Acesso ao módulo Financeiro

| Quem | No Financeiro |
|------|---------------|
| ADM | Acesso total: vê e altera (D-23) |
| Diretor da **empresa Tática** (donos) | Vê e altera, em qualquer setor (D-30) |
| Gerente do **setor Financeiro** da **empresa Tática** | Vê e altera, quando a operação for possível no Omie (RF-05) |
| Colaborador do **setor Financeiro** da **empresa Tática** | Só vê. Nenhum endpoint de escrita aceita esse papel |
| Qualquer outro (Diretor de empresa cliente, gerentes de outros setores, empresas clientes) | Sem acesso: os dados são da conta Omie da Tática (D-10) |

**Como identificar a Tática e o setor Financeiro** (D-17): por um marcador fixo no cadastro, e nunca pelo nome. A empresa tem o marcador "empresa interna" e o setor tem o marcador "setor financeiro". Assim, renomear a empresa ou o setor não altera quem tem acesso.

Neste serviço, a checagem fica concentrada numa única permission class do DRF.

## Quem convida quem

| Quem convida | Pode convidar |
|--------------|---------------|
| ADM | Qualquer papel abaixo de ADM, em qualquer empresa |
| Diretor | Diretor, Gerente e Colaborador, só na própria empresa (D-22) |
| Gerente / Colaborador | Ninguém |

Ver [[Convite]].

## Em aberto

- [ ] Com os donos da Tática como Diretor, o **ADM** passa a ser só o desenvolvedor? (A D-18 dizia "desenvolvedor e donos".)
- [ ] O financeiro vai ser oferecido às empresas clientes, cada uma vendo os dados do **próprio** Omie? Se sim, a conta Omie deixa de ser única (D-10) e o módulo vira multiempresa. Até decidir, o Diretor de empresa cliente fica sem acesso.

Ver também: [[Requisitos Funcionais]] (RF-08 a RF-12).
