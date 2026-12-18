---
title: "Lição 7 - Criar e usar um agente de QA"
description: "Crie um agente personalizado de QA que combine os requisitos da issue, a skill quality-checks e o Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Você usou a skill `quality-checks` para executar verificações automatizadas e o Playwright MCP para observar o recurso de filtragem no navegador. Agora, combine esses recursos em um agente personalizado com um processo de QA bem definido.

Nesta lição, você vai explorar como um agente personalizado usa instruções, skills e ferramentas MCP; criar e revisar um perfil reutilizável de garantia de qualidade; e selecionar o agente de QA para comparar os resultados com a issue de filtragem.

## Cenário

A Tailspin Toys quer revisar requisitos, qualidade do código, verificações automatizadas, cobertura de testes e comportamento no navegador antes de abrir um pull request. Um agente personalizado pode coordenar o processo e produzir um relatório reutilizável.

## O que é um agente personalizado?

Um agente personalizado é uma configuração especializada do Copilot definida em um perfil Markdown. O perfil descreve a finalidade, as instruções e as ferramentas disponíveis. Neste workshop, você criará uma função de QA em `.github/agents/qa.agent.md` e a selecionará no Copilot CLI.

As personalizações têm funções diferentes: as instruções do repositório descrevem os padrões da equipe; a skill `quality-checks` agrupa verificações repetíveis; o Playwright MCP fornece ferramentas de navegador; e o perfil de QA orienta o Copilot a avaliar os requisitos e relatar os resultados.

## Criar o perfil de QA

Antes de abrir o pull request do recurso, peça ao Copilot que crie um perfil reutilizável com as verificações e limites do agente.

1. Volte ao Codespace e confirme que a conversa de filtragem está no modo Interactive.
2. Peça ao agente padrão que crie o agente personalizado:

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Inspecionar o perfil

Antes de usar o agente, confirme se o perfil contém o fluxo de QA e os limites esperados.

1. Execute `/diff` e abra `.github/agents/qa.agent.md`.
2. Leia o frontmatter. `description` é obrigatório; `name` é opcional, mas fornece um nome claro no seletor.
3. Confirme que o perfil começa pelos requisitos, segue as instruções do repositório, executa a skill `quality-checks` e usa Playwright MCP.
4. Confirme que o agente apresenta evidências, pede autorização antes de alterar o código de implementação e não faz commit nem abre pull requests.
5. Se faltar uma responsabilidade ou um limite, peça ao agente padrão que revise o perfil.

## Executar o QA para a issue

O Copilot CLI carrega agentes do projeto no início de uma conversa. Retome a conversa de filtragem e selecione o agente QA para aproveitar o contexto da issue e do plano.

1. Ative o agente:

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> Como o agente acabou de ser criado, ele talvez ainda não apareça na lista. O comando acima o ativa mesmo assim.

2. Peça ao agente que revise o recurso:

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. Aguarde o agente concluir e leia o relatório.

## Resumo e próximas etapas

Você criou uma função especializada reutilizável e revisou os resultados. Agora tem a implementação, a atualização da skill, o perfil de QA, os testes e o relatório de verificação prontos para revisão. Na próxima lição, você vai [juntá-los em um pull request e usar o Agent Merge][next-lesson].

## Recursos

- [Criar agentes personalizados para o Copilot CLI][create-agents]
- [Configuração de agentes personalizados][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
