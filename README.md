# Expresso Conecta | Centralização de serviços digitais

**Uma área de trabalho para facilitar o atendimento sem misturar contextos de navegação.**

O Expresso Conecta é um case multiplataforma de integração de serviços digitais e apoio a equipes de atendimento, com catálogo pesquisável e navegação integrada.

## O desafio

Atendimentos que dependem de múltiplos portais exigem que a equipe alterne constantemente entre sistemas. Quando alguém precisa usar o próprio dispositivo de atendimento, separar a navegação da pessoa atendida da sessão de trabalho é particularmente importante.

## A solução

- **Catálogo dinâmico:** serviços organizados por nome e categoria, com pesquisa para localizar o portal adequado.
- **Dois contextos de navegação:** área persistente de trabalho do atendente e contexto temporário para atendimento assistido.
- **Janela flutuante:** acesso ao serviço durante o atendimento sem perder o contexto da área principal.
- **Encerramento da sessão temporária:** limpeza de cookies e cache do contexto do atendimento; registro operacional limitado ao serviço e à duração.
- **Registro de falhas:** permite acompanhar problemas encontrados durante o uso.

## Fluxo de atendimento ilustrativo

```mermaid
flowchart TD
  A["Área de trabalho do atendente"] --> B["Catálogo pesquisável"]
  B --> C["Seleção de serviço"]
  C --> D["Sessão de trabalho persistente"]
  C --> E["Sessão temporária de atendimento"]
  E --> F["Conclusão do atendimento"]
  F --> G["Limpeza da sessão temporária"]
  F --> H["Registro operacional mínimo"]
  D --> A
```

Imagine uma pessoa que precisa acessar um serviço digital mas não está com o próprio dispositivo. O atendente encontra o serviço e abre uma janela temporária independente. Ao concluir o atendimento, a sessão temporária é encerrada, preservando o contexto de trabalho do atendente.

## Engenharia

**Stack:** Electron · React · TypeScript · Kotlin · Android · Google Apps Script.

A centralização do catálogo e a separação de sessões são as principais decisões desta arquitetura. A sincronização do catálogo com serviços de integração permite atualizar os itens sem reconstruir toda a lógica de navegação.

## Escopo da vitrine

Representação técnica pública, sem dados reais, links de sistemas internos, capturas institucionais ou credenciais. O código-fonte e as configurações operacionais permanecem privados. Este repositório não é um portal oficial nem distribui o aplicativo institucional.

[Ver perfil de Gabriel Barros](https://github.com/gbarrosn)
