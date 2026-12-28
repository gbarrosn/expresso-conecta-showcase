# Expresso Conecta

Vitrine de um aplicativo multiplataforma de apoio às equipes de atendimento.

## Problema

Durante o atendimento, a equipe precisa localizar serviços digitais e alternar entre tarefas sem perder o contexto de trabalho.

## Solução

O aplicativo reúne acessos rápidos, catálogo pesquisável e navegação integrada em Android e desktop.

## Funcionalidades

- Busca de serviços por nome e categoria.
- Navegação em abas e janelas flutuantes conforme a plataforma.
- Registro de conclusão de atendimento e sincronização de dados.
- Relato de falhas e indicadores de conectividade.

## Arquitetura

```mermaid
flowchart LR
  A[Android] --> S[Serviços de integração]
  D[Desktop] --> S
  A --> C[Catálogo de serviços]
  D --> C
```

## Tecnologias

Kotlin, Android, Electron, React, TypeScript e Google Apps Script.

## Demonstração

O portfólio inclui um roteiro simulado de busca de serviço e conclusão de atendimento. A demonstração utiliza dados fictícios. Consulte o [perfil](https://github.com/gbarrosn) para acompanhar a divulgação.

## Escopo

Esta vitrine apresenta uma visão geral. Código, configurações e dados operacionais permanecem no repositório privado.
