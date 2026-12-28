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

## Idealização da solução

O projeto surgiu da necessidade de reunir em uma única área de trabalho ferramentas de atendimento que antes exigiam alternar entre portais e atalhos. A ideia foi centralizar o acesso sem substituir os serviços externos: organizar um catálogo atualizado, facilitar a busca e abrir o serviço no contexto apropriado. A separação entre a sessão do atendente e a sessão temporária de atendimento assistido complementa essa proposta, reduzindo a mistura de contextos de navegação.

## Demonstração desktop: fluxo de atendimento

As imagens abaixo são capturas da interface em execução local, com dados, unidades e registros fictícios. Identificações foram ocultadas e nenhum portal, conta ou banco de produção foi acessado. Não são métricas reais de operação.

### 1. Painel do atendente
O operador parte de um único painel e escolhe o serviço ou a consulta que precisa realizar, sem depender de vários atalhos.

![Painel do atendente](assets/01-painel-atendimento.png)

### 2. Catálogo organizado
Os serviços são agrupados em categorias. O catálogo tem atualização centralizada e suporte a uma cópia local.

![Catálogo organizado](assets/02-catalogo-atendimento.png)

### 3. Busca e seleção
Ao pesquisar um assunto, o atendente encontra os serviços correspondentes e seleciona o acesso desejado. O catálogo desta demonstração é fictício.

![Busca e seleção](assets/03-busca-servico.png)

## Escopo da vitrine

Representação técnica pública, sem dados reais, links de sistemas internos, capturas de ambientes de produção ou credenciais. O código-fonte e as configurações operacionais permanecem privados. Este repositório não é um portal oficial nem distribui o aplicativo institucional.

[Ver perfil de Gabriel Barros](https://github.com/gbarrosn)
