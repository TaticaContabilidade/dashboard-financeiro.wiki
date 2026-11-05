Faz parte da seção [[Autenticação]].

## Hierarquia

| Papel | Quem | Alcance |
|-------|------|---------|
| **ADM** | Desenvolvedor do sistema e donos da Tática | **Plataforma inteira (master):** todas as empresas, todas as ferramentas, o financeiro e os colaboradores de todos os setores (D-18) |
| **Diretor** *(proposta, nome a confirmar)* | Responsável de cada empresa cliente | **Empresa inteira:** convida pessoas, gerencia setores e papéis, vê os colaboradores e os dados de todos os setores da própria empresa. Não vê outras empresas nem o financeiro |
| **Gerente** | Responsável de um setor | O próprio setor |
| **Colaborador** | Membro de um setor | Os próprios dados |

### ADM

- **Não é um papel por empresa:** é acesso master à plataforma. Substitui a definição anterior de "Adm em cada empresa cliente" (D-08/D-09, ver [[Registro de Decisões]]).
- **Criado só pelo Django admin, por um superusuário.** Nunca por convite nem por self-service, porque permitir isso abriria caminho para escalonamento de privilégio.
- **Superusuário do Django (`is_superuser`):** só o desenvolvedor. Os donos são ADM dentro da aplicação, mas não precisam acessar o Django admin.

### Diretor (proposta)

- **É o nível entre ADM e Gerente:** o que antes chamávamos de "Adm da empresa".
- **Cada empresa cliente tem um ou mais.**
- **O primeiro Diretor de uma empresa nova é convidado por um ADM.** Isso também resolve o cadastro de clientes novos sem depender de mexer no banco.

## Acesso ao módulo Financeiro

| Quem | No Financeiro |
|------|---------------|
| ADM | Acesso total |
| Gerente do **setor Financeiro** da **empresa Tática** | Vê e altera, quando a operação for possível no Omie (RF-05) |
| Colaborador do **setor Financeiro** da **empresa Tática** | Só vê. Nenhum endpoint de escrita aceita esse papel |
| Qualquer outro (Diretor, gerentes de outros setores, empresas clientes) | Sem acesso |

**Como identificar a Tática e o setor Financeiro** (D-17): por um marcador fixo no cadastro, e nunca pelo nome. A empresa tem o marcador "empresa interna" e o setor tem o marcador "setor financeiro". Assim, renomear a empresa ou o setor não altera quem tem acesso.

Neste serviço, a checagem fica concentrada numa única permission class do DRF.

## Quem convida quem

| Quem convida | Pode convidar |
|--------------|---------------|
| ADM | Qualquer papel abaixo de ADM, em qualquer empresa |
| Diretor | Gerente e Colaborador, só na própria empresa |
| Gerente / Colaborador | Ninguém |

Ver [[Convite]].

## Em aberto

- [ ] Confirmar o nível **Diretor** e o nome dele. Outras opções de nome: "Responsável", "Gestor da empresa".
- [ ] O Diretor pode convidar outro Diretor para a mesma empresa, ou só o ADM pode?
- [ ] O ADM, no financeiro, também altera dados (como o Gerente)? A suposição atual é que sim (acesso total).

Ver também: [[Requisitos Funcionais]] (RF-08 a RF-12).
