---
title: "Exercício 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

Os [agentes personalizados][custom-agents-concept] do GitHub Copilot são assistentes de IA especializados em tarefas ou domínios específicos do fluxo de desenvolvimento. Ao definir agentes em arquivos Markdown na pasta `.github/agents` do repositório, você fornece instruções direcionadas, práticas recomendadas, padrões de código e conhecimento do domínio. Uma equipe pode transformar sua experiência em agentes reutilizáveis: por exemplo, um agente de acessibilidade que aplica as diretrizes [WCAG][wcag], um agente de segurança ou um agente de testes.

Os agentes personalizados são definidos por arquivos Markdown em `.github/agents` ou globalmente em `~/.copilot/agents`. Cada arquivo tem frontmatter YAML com pelo menos `name` e `description`, seguido de um prompt Markdown que define o comportamento, a experiência e as instruções do agente.

### Agentes personalizados e skills de agente

Agentes personalizados e [skills de agente][agent-skills-concept] têm algumas semelhanças: ambos são definidos principalmente em arquivos Markdown e orientam uma IA na execução de tarefas. A distinção mais simples é: **o agente personalizado é quem executa o trabalho; as skills são as ferramentas**.

Agentes personalizados têm sua própria janela de contexto e podem orquestrar skills e até outros agentes. Neste laboratório, o agente de acessibilidade revisará e atualizará o site conforme as diretrizes de acessibilidade. Durante essa tarefa, ele poderia usar uma skill de fluxo de trabalho de pull request ou outra que execute e gerencie testes.

> [!NOTE]
> Não há uma única forma correta de criar um agente personalizado. Como em qualquer trabalho com IA, teste e itere para encontrar o que funciona no seu ambiente.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## Cenário

A Tailspin Toys quer garantir que sua plataforma de financiamento coletivo seja acessível a todas as pessoas, independentemente de suas habilidades ou preferências visuais. Pessoas usuárias relataram que o tema escuro atual é difícil de ler devido ao baixo contraste entre as cores do texto e do plano de fundo. A equipe de design pediu um modo de alto contraste que possa ser ativado e desativado.

Neste exercício, você vai revisar um agente personalizado de acessibilidade e usá-lo no Copilot Chat para implementar o modo de alto contraste.

## Revisar o agente personalizado de acessibilidade

O agente de acessibilidade já foi criado. Volte ao codespace e abra um terminal para criar uma branch nova a partir de `main`, mantendo o pull request de filtragem do Exercício 3 separado:

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. Abra `.github/agents/accessibility.md`.
2. Observe os campos `name` e `description` no frontmatter YAML.

> [!CAUTION]
> Os campos `name` e `description` são obrigatórios no frontmatter de agentes personalizados.

3. Leia as seções seguintes, que descrevem responsabilidades, práticas recomendadas, exemplos em HTML, CSS e JavaScript e erros comuns.

## Usar o agente personalizado no Copilot Chat

O VS Code mostra no menu de agentes da visualização Copilot Chat os agentes definidos em `.github/agents`. Você pode selecionar um agente para usar suas instruções e ferramentas na sessão.

> [!TIP]
> **Abrir o Copilot Chat**
>
> No codespace, abra o Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa. O modo e o modelo variam por exercício.

1. Na lista de agentes da visualização Chat, confirme que **Agent** está selecionado.
2. Abra o menu de agentes na parte inferior da visualização Chat. Por padrão, o agente ativo é **default**.
3. Selecione **Accessibility agent**.
4. Envie o prompt:

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. O Copilot Chat explorará o código, proporá alterações e editará os arquivos do projeto. Cada edição aparecerá no chat com o caminho e um diff para revisão.
6. A indicação **Files changed** será atualizada à medida que o agente alterar arquivos.

> [!NOTE]
> O processo pode levar alguns minutos. O Copilot fará alterações reais no repositório, como nos componentes Astro, CSS e testes relacionados.

Você revisará e direcionará o trabalho em andamento no próximo exercício.

## Resumo e próximas etapas

Você usou um agente personalizado para implementar recursos seguindo orientações específicas. Na próxima lição, você vai [acompanhar e direcionar o trabalho do agente][next-lesson], revisar as alterações e adicionar um alternador para o tema claro à mesma sessão.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Criar agentes personalizados no IDE][creating-custom-agents-ide]
- [Agentes personalizados no VS Code][custom-agents-vscode]
- [Configuração de agentes personalizados][custom-agents-config]
- [Agentes personalizados no awesome-copilot][awesome-copilot-agents]

---

| [← Lição anterior: Testar seu recurso com o servidor Playwright MCP][previous-lesson] | [Próxima lição: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
