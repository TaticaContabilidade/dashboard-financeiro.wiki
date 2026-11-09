Faz parte da seção [[Autenticação]].

## Hierarquia

| Papel | Quem | Alcance |
|-------|------|---------|
| **ADM** | **Só o desenvolvedor do sistema** (D-31) | **Plataforma inteira (master):** todas as empresas, todas as ferramentas, o financeiro de qualquer empresa e os colaboradores de todos os setores (D-18) |
| **Diretor** | Donos de cada empresa, **inclusive da Tática** (D-30) | **Empresa inteira:** convida pessoas, gerencia setores e papéis, vê os colaboradores e os dados de todos os setores da própria empresa, **inclusive o financeiro**. Nunca vê outras empresas |
| **Gerente** | Responsável de um setor | O próprio setor |
| **Colaborador** | Membro de um setor | Os próprios dados |

### ADM

- **Não é um papel por empresa:** é acesso master à plataforma. Substitui a definição anterior de "Adm em cada empresa cliente" (D-08/D-09, ver [[Registro de Decisões]]).
- **Criado só pelo Django admin, por um superusuário.** Nunca por convite nem por self-service, porque permitir isso abriria caminho para escalonamento de privilégio.
- **Superusuário do Django (`is_superuser`):** também só o desenvolvedor. Os donos da Tática são Diretor, como os donos de qualquer empresa (D-30, D-31).

### Diretor

- **É o nível entre ADM e Gerente:** o que antes chamávamos de "Adm da empresa".
- **É o papel dos donos de cada empresa,** inclusive da Tática (D-30). Cada empresa tem um ou mais.
- **O primeiro Diretor de uma empresa nova é convidado por um ADM.** Isso também resolve o cadastro de clientes novos sem depender de mexer no banco.

## Acesso ao módulo Financeiro

O financeiro é multiempresa (ver [[Multiempresa]]): cada um vê **só a própria empresa**, exceto o ADM.

| Quem | No Financeiro |
|------|---------------|
| ADM (desenvolvedor) | Vê e altera o financeiro de **qualquer** empresa (D-23, D-31) |
| Diretor (donos), em qualquer setor | Vê e altera o financeiro da própria empresa (D-30, D-32) |
| Gerente do **setor Financeiro** | Vê e altera o da própria empresa, quando a operação for possível no Omie (RF-05) |
| Colaborador do **setor Financeiro** | Só vê o da própria empresa. Nenhum endpoint de escrita aceita esse papel |
| Gerente e Colaborador de outros setores | Sem acesso |

**Como identificar o setor Financeiro** (D-17): por um marcador fixo no cadastro do setor ("setor financeiro"), nunca pelo nome. O marcador "empresa interna" continua existindo para identificar a Tática, mas não decide mais o acesso ao financeiro.

Neste serviço, a regra fica concentrada numa única permission class do DRF (`apps/acesso/permissoes.py`), e a escolha da empresa fica em `apps/acesso/escopo.py`.

## Quem convida quem

| Quem convida | Pode convidar |
|--------------|---------------|
| ADM | Qualquer papel abaixo de ADM, em qualquer empresa |
| Diretor | Diretor, Gerente e Colaborador, só na própria empresa (D-22) |
| Gerente / Colaborador | Ninguém |

Ver [[Convite]].

Ver também: [[Requisitos Funcionais]] (RF-08 a RF-12).
