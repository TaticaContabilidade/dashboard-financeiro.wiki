## O que é

Módulo **Financeiro** da plataforma Tática. Para o usuário, aparece na página `/financeiro` do `forms-meta`. Hoje essa página é um placeholder "em construção" (`forms-meta/frontend/src/pages/financeiro.jsx`), protegido por login, e a landing page já tem um card para ela.

Este repositório é um **microsserviço separado** do `forms-meta`. A separação foi decisão do usuário: é uma aplicação grande e deve evoluir de forma independente.

## Escopo inicial

1. Contas a pagar
2. Contas a receber
3. Fluxo de caixa

Os dados vêm da **API do Omie**, de uma conta única da Tática (ver [[Integração Omie]]). Os detalhes de cada item estão em [[Requisitos Funcionais]].

## Quem usa

Somente a **equipe financeira da Tática**. Não é uma ferramenta para as empresas clientes nem para os outros setores da Tática. Ver [[Papéis]].

## Repositórios envolvidos

| Repositório | Papel |
|-------------|-------|
| `dashboard-financeiro` | API Django REST e sincronização com o Omie |
| `forms-meta` | Login e usuários (Django) e telas do dashboard (React, rota `/financeiro`) |

Ver também: [[Arquitetura]].
