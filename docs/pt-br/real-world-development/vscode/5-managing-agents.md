---
title: "Exercício 5 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Agentes personalizados][previous-lesson] |
|:--|

No modo de agente, o GitHub Copilot trabalha de forma autônoma: explora o código, propõe alterações, edita arquivos e executa comandos. Como isso acontece em tempo real na sua máquina, o Copilot Chat no VS Code mostra cada chamada de ferramenta e edição de arquivo. Você pode revisar cada diff, aceitar ou rejeitar alterações e orientar a conversa com prompts de acompanhamento sem sair do editor.

Neste exercício, você vai:

- acompanhar em tempo real o trabalho do agente de acessibilidade;
- revisar e aceitar as alterações propostas;
- pedir ao agente que adicione um alternador de tema claro junto ao modo de alto contraste.

## Cenário

O agente personalizado de acessibilidade do [Exercício 4][previous-lesson] está implementando o modo de alto contraste. Enquanto o trabalho acontece, a equipe de design solicita também uma opção de tema claro para quem considera o tema padrão escuro demais. Em vez de começar uma nova conversa, você direcionará a sessão existente.

## Acompanhar o progresso do Copilot

A visualização Copilot Chat mostra as etapas do agente, incluindo os arquivos explorados, os comandos executados e as alterações propostas. Cada edição aparece com um diff e os controles **Keep** e **Undo**.

1. Volte à visualização Copilot Chat do Exercício 4.
2. Acompanhe as chamadas de ferramentas, leituras de arquivos, edições e comandos de terminal solicitados.
3. Para cada edição, selecione **Keep** para aceitá-la ou **Undo** para revertê-la e permitir outra tentativa.
4. Abra **Files changed** na parte superior do chat para revisar todo o conjunto de arquivos alterados.

> [!NOTE]
> Se uma chamada de ferramenta exigir permissão, como a execução de um comando de terminal, o agente pausará e mostrará **Allow**. Aprove apenas comandos com os quais você se sinta confortável.

5. Aguarde o agente terminar o modo de alto contraste. Ele apresentará uma mensagem final que resume as alterações.

## Pedir ao agente que adicione o tema claro

Como você continuará na mesma conversa, o agente manterá o contexto do trabalho anterior, incluindo componentes, estilos e a abordagem de armazenamento local.

1. No campo de entrada do Copilot Chat, envie este prompt:

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. O agente examinará as alterações existentes e proporá as adições para o tema claro.
3. Revise cada nova edição e selecione **Keep** ou **Undo**.
4. Se o agente seguir uma direção indesejada, como refatorar a interface dos alternadores, interrompa-o com **Stop** ao lado do campo de entrada e envie uma instrução de esclarecimento.

> [!TIP]
> Direcionar uma sessão em andamento é mais rápido do que começar de novo. Peça ajustes ("simplifique o CSS — use variáveis CSS em vez de duplicar seletores"), corrija a abordagem ("não adicione um terceiro alternador; integre o tema claro ao painel de configurações existente") ou amplie o escopo ("adicione atalhos de teclado para os dois alternadores").

## Revisar as alterações

Antes de fazer commit, revise o trabalho do agente.

1. Abra **Source Control** no VS Code.
2. Revise a lista de arquivos alterados, que deve incluir componentes Astro, estilos e testes relacionados.
3. Abra alguns arquivos e confira os diffs. Verifique se as práticas de acessibilidade do agente estão presentes: atributos ARIA, navegação pelo teclado, HTML semântico e persistência com armazenamento local.
4. Quando estiver satisfeito, prepare e faça commit das alterações no painel Source Control. Você as publicará na [próxima lição][next-lesson].

## Resumo e próximas etapas

Você acompanhou e direcionou uma sessão em andamento no modo de agente, revisou as edições, aceitou ou rejeitou alterações e enviou prompts de acompanhamento sem perder o contexto.

Na [próxima lição][next-lesson], você publicará seu trabalho de acessibilidade como um pull request e revisará as alterações produzidas pelo agente personalizado local durante o laboratório.

## Recursos

- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Usar o modo de agente][agent-mode]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
