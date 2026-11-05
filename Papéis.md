Faz parte da seção [[Autenticação]].

## Alcance de cada papel

| Papel | Alcance |
|-------|---------|
| **Superusuário (Django)** | A plataforma inteira. Só pessoas da Tática |
| **Adm** | Total, **mas só na própria empresa**: convida pessoas, gerencia setores e papéis, desativa usuários |
| **Gerente** | O próprio setor |
| **Colaborador** | O próprio setor |

Existe um ou mais Adm em **cada** empresa cliente (D-08). O Adm nunca enxerga outras empresas nem a plataforma inteira (D-09).

## Acesso ao módulo Financeiro

O acesso é para quem é da **empresa Tática**, do **setor Financeiro**, com papel **Gerente** ou **Colaborador**. Ninguém de empresa cliente acessa, nem mesmo o Adm.

| Papel | No Financeiro |
|-------|---------------|
| Gerente financeiro | Vê e altera, quando a operação for possível no Omie (RF-05) |
| Colaborador financeiro | Só vê. Nenhum endpoint de escrita aceita esse papel |

Neste serviço, a checagem fica concentrada numa única permission class do DRF, para que o novo modelo de login possa ser adaptado num lugar só.

## Em aberto

- [ ] Como identificar a "empresa Tática" e o "setor Financeiro" de forma robusta, sem depender do nome digitado. Exemplo: um marcador fixo no cadastro da empresa e do setor.
- [ ] O Adm da Tática acessa o financeiro?

Ver também: [[Requisitos Funcionais]] (RF-08 a RF-12).
