---
title: "Exercício 4 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos últimos exercícios, você pediu ao agente na nuvem do Copilot que executasse três tarefas para melhorar a experiência e adicionar funcionalidades. Embora o agente trabalhe de forma assíncrona e autônoma, ainda é importante acompanhar as tarefas.

O GitHub oferece várias ferramentas para gerenciar as tarefas atribuídas ao agente, incluindo a [página de agentes][agents-page]. Nela, você pode ver tarefas com pull requests abertos, explorar as operações realizadas e direcionar uma sessão em andamento.

Neste exercício, você vai:

- explorar a página de agentes para acompanhar as tarefas do agente na nuvem;
- direcionar uma sessão em andamento para solicitar outra funcionalidade.

## Cenário

Depois de pedir um modo de alto contraste, a equipe decidiu adicionar também um tema claro. Como o agente já está trabalhando nos estilos e nos controles de alternância, você pedirá que inclua o novo tema.

## Revisar as tarefas do agente na nuvem

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Examine as tarefas nas áreas principal e lateral. Você deve ver as tarefas atribuídas, como atualizar a documentação, gerar APIs para modificar jogos e adicionar o modo de alto contraste.
3. Selecione uma tarefa em andamento e revise as operações feitas pelo Copilot: por exemplo, obter o código, preparar o ambiente, configurar servidores MCP e executar etapas para concluir a tarefa.

> [!NOTE]
> As etapas exatas dependem do estado da tarefa e da abordagem adotada pelo Copilot.

4. Confira também o painel de pull request à direita, que mostra o pull request e os arquivos alterados.

## Direcionar o agente na nuvem

1. Selecione a sessão de alto contraste e acompanhe-a até que o Copilot termine a configuração e comece a trabalhar.
2. Na caixa de diálogo **Steer active session while Copilot is working**, adicione:

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Captura de tela da tarefa do agente na nuvem na página de agentes, com a caixa de diálogo de direcionamento da sessão ativa destacada](../../../_images/ex6-steer-cloud-agent-task.png)

3. Pressione <kbd>Enter</kbd> para enviar o prompt.
4. Observe que o Copilot confirma a solicitação e a incorpora ao trabalho.

O Copilot integrará a solicitação depois de concluir a etapa atual. Enquanto isso, você pode revisar o que aprendeu.

## Resumo e próximas etapas

Você usou a página de agentes como centro de controle para acompanhar tarefas, revisar o trabalho e direcionar uma sessão em andamento. Na próxima lição, você vai [iterar sobre os pull requests criados pelo Copilot][next-lesson].

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
