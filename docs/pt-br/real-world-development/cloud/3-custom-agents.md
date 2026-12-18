---
title: "Exercício 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

Os [agentes personalizados][custom-agents-concept] do GitHub Copilot são assistentes de IA especializados em tarefas ou domínios do fluxo de desenvolvimento. Arquivos Markdown na pasta `.github/agents` permitem fornecer instruções, práticas recomendadas, padrões de código e conhecimento específico. Por exemplo, uma equipe pode definir um agente de acessibilidade que siga as diretrizes [WCAG][wcag], um agente de segurança ou um agente de testes.

Os agentes são definidos por arquivos Markdown em `.github/agents` ou globalmente em `~/.copilot/agents`. Cada arquivo tem frontmatter YAML com pelo menos `name` e `description`, seguido de um prompt Markdown que define o comportamento, a experiência e as instruções do agente.

### Agentes personalizados e skills de agente

Agentes personalizados e [skills de agente][agent-skills-concept] têm algumas semelhanças: ambos são definidos principalmente em arquivos Markdown e orientam uma IA na execução de tarefas. A distinção mais simples é: **o agente personalizado executa o trabalho; as skills são ferramentas**.

Os agentes personalizados têm uma janela de contexto própria e podem orquestrar skills ou outros agentes. Neste laboratório, o agente de acessibilidade revisará e atualizará o site conforme as diretrizes de acessibilidade; ele também poderia usar uma skill de fluxo de trabalho de pull request ou uma que execute testes.

> [!NOTE]
> Não há uma única forma correta de criar um agente. Teste e itere para encontrar o que funciona no seu ambiente e nos seus cenários.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## Cenário

A Tailspin Toys quer garantir que sua plataforma de financiamento coletivo seja acessível a todas as pessoas, independentemente de suas habilidades ou preferências visuais. Pessoas usuárias relataram que o tema escuro é difícil de ler devido ao contraste insuficiente. A equipe de design pediu um modo de alto contraste que possa ser ativado e desativado.

Neste exercício, você revisará um agente personalizado de acessibilidade e usará o agente para implementar o modo.

## Revisar o agente personalizado de acessibilidade

Um agente de acessibilidade já foi criado.

1. Volte ao codespace e abra `.github/agents/accessibility.md`.
2. Observe os campos `name` e `description` no frontmatter YAML.

> [!CAUTION]
> Os campos `name` e `description` são obrigatórios no frontmatter de agentes personalizados.

3. Leia as seções seguintes, que apresentam responsabilidades, práticas recomendadas, exemplos de HTML, CSS e JavaScript e erros comuns.

## Criar e atribuir uma issue

O painel de agentes é um centro de controle para monitorar tarefas e fornecer orientações adicionais. Vamos atribuir uma issue para criar o modo de alto contraste.

1. No repositório, selecione **Issues** e depois **New issue**.
2. Selecione **Blank issue**.
3. Defina o título como `Add high contrast mode to website`.
4. Em **Description**, informe:

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

5. Selecione **Create**, depois **Assign to Copilot**.
6. No menu de agentes personalizados, selecione **Accessibility agent** e depois **Assign**.

    ![Captura de tela da atribuição do agente na nuvem, com o agente personalizado e Accessibility destacados](../../../_images/ex5-select-custom-agent.png)

O Copilot começará a trabalhar na tarefa em segundo plano.

## Resumo e próximas etapas

Você explorou [agentes personalizados][custom-agents] e atribuiu uma tarefa ao agente de acessibilidade. Com eles, é possível transformar o conhecimento e os padrões da equipe em agentes reutilizáveis.

Na próxima lição, você vai [acompanhar e direcionar a sessão do agente][next-lesson] pelo centro de controle.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Preparar sua organização para usar agentes personalizados][org-custom-agents]
- [Preparar sua empresa para usar agentes personalizados][enterprise-custom-agents]

---

| [← Lição anterior: Agente na nuvem do GitHub Copilot][previous-lesson] | [Próxima lição: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
