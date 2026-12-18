---
title: "Lição 2 - Adicionar avaliações por estrelas: uma vitória rápida"
description: "Use o Copilot CLI para fazer uma pequena alteração nos cartões de jogos, revisar a mudança em um navegador encaminhado e integrar seu primeiro pull request."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Agora que você instalou o Copilot CLI e iniciou uma conversa, faça sua primeira alteração no projeto. O escopo será pequeno: os dados dos jogos já incluem uma avaliação por estrelas, mas os cartões da página inicial ainda não a mostram. Você pedirá ao agente que a exiba, revisará a alteração e fará o merge do seu primeiro pull request.

Nesta lição, você vai:

- iniciar uma conversa direcionada em uma branch de recurso;
- pedir ao agente uma pequena alteração no projeto;
- revisar a alteração com `/diff`;
- executar o aplicativo e verificar a mudança em um navegador encaminhado;
- abrir e fazer merge do primeiro pull request.

## Cenário

Cada jogo da Tailspin Toys pode ter uma avaliação por estrelas, que já aparece na página de detalhes. Os cartões da página inicial mostram apenas o título, a categoria, o publisher e a descrição. Como primeiro exercício, peça ao agente para mostrar a avaliação existente em cada cartão: uma alteração pequena e independente, ideal para sua primeira sessão.

## Como funciona uma conversa

Uma **conversa** é onde você trabalha com o Copilot CLI em uma tarefa. Diferentemente do aplicativo Copilot, uma conversa normal no CLI usa o repositório e a branch atualmente selecionados no terminal, em vez de criar uma worktree dedicada. Você pode voltar a conversas salvas; os arquivos e a branch continuam sendo o estado normal do Git no disco.

Em uma conversa, você vê os prompts e respostas, a atividade do agente enquanto explora e edita arquivos e as alterações que pode inspecionar com `/diff`.

## Iniciar uma conversa e solicitar a alteração

1. Volte ao Codespace.
2. Se o terminal não estiver aberto, pressione <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Inicie o Copilot, se necessário:

   ```bash
   copilot --yolo
   ```

4. Inicie uma nova sessão com `/new` e pressione <kbd>Enter</kbd>.
5. Envie o prompt:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

O Copilot explorará o projeto, encontrará os arquivos usados para exibir os detalhes dos jogos e criará o código necessário.

## Revisar o diff

Revise todas as alterações geradas por IA antes do merge.

1. Digite `/diff` e inspecione cada arquivo alterado.
2. Confirme que o cartão mostra a avaliação numérica quando ela está disponível e `No rating yet` quando `starRating` é `null`.
3. Confirme que os testes cobrem os dois casos.
4. Revise os resultados das verificações executadas pelo Copilot e peça correções se houver falhas.
5. Depois da revisão, pressione <kbd>Esc</kbd> para sair da tela de diff.

> [!NOTE]
> Como todas as ferramentas de IA generativa, o Copilot é probabilístico, não determinístico. O código pode variar. Revise o comportamento em vez de esperar uma implementação idêntica.

## Conferir as alterações

Peça ao Copilot que inicie o site para conferir a interface atualizada no navegador encaminhado pelo Codespaces.

1. Envie:

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Quando o Codespaces informar que a porta `4321` está disponível, selecione **Open in Browser**.
3. Confirme que os cartões mostram a avaliação de zero a cinco.
4. Volte ao Copilot e peça que pare o servidor:

   ```plaintext
   Stop the development server you started.
   ```

## Abrir e fazer merge do primeiro pull request

1. Peça ao agente padrão que faça commit da alteração:

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. Execute `/pr create`. O Copilot CLI enviará o commit existente ao criar o pull request e mostrará a URL.
3. Mantenha <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux) pressionado e selecione a URL mostrada pelo Copilot CLI.
4. Revise os arquivos alterados e as verificações.
5. Quando estiver tudo pronto, selecione **Merge pull request** e confirme.
6. Volte ao Codespace e saia do Copilot CLI com `/exit`.
7. Atualize sua branch `main` local:

   ```bash
   git checkout main
   git pull
   ```

## Resumo e próximas etapas

Parabéns! Você entregou sua primeira alteração usando o GitHub Copilot CLI. Você iniciou uma conversa direcionada, orientou o agente a alterar os cartões, revisou com `/diff`, conferiu o aplicativo no navegador e fez merge do primeiro pull request.

Em seguida, você vai [começar pela issue de filtragem e usar os modos Plan e Autopilot][next-lesson] para criar um recurso maior.

## Recursos

- [Sobre o GitHub Copilot CLI][about-copilot-cli]
- [Referência de comandos do Copilot CLI][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
