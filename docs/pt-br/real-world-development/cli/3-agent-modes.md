---
title: "Lição 3 - Modos de agente: Plan e Autopilot"
description: "Use Plan para definir uma abordagem, Autopilot para implementar a filtragem de uma issue e Interactive para revisar o resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Você começou com uma pequena funcionalidade. Alterações maiores exigem um processo mais robusto. O GitHub Copilot CLI funciona com o fluxo de trabalho da organização para ajudar a criar os recursos certos da maneira adequada. Nesta lição, você iniciará um processo de desenvolvimento com agentes: usará uma issue para gerar um recurso, verificará o código e o comportamento e, por fim, fará merge das alterações.

> [!NOTE]
> Você continuará o fluxo de trabalho do recurso na mesma conversa e branch. Em geral, cada tipo de arquivo teria sua própria branch ou pull request; aqui, vamos simplificar para focar nos conceitos.

Nesta lição, você vai iniciar uma conversa a partir de uma issue do GitHub, definir requisitos no modo Plan, implementar o recurso no modo Autopilot, revisar o código e validar a funcionalidade manualmente em um navegador encaminhado.

## Cenário

O catálogo da Tailspin Toys está crescendo e as pessoas precisam filtrar os jogos por categoria e publisher. A issue do backlog descreve o recurso, mas decisões como combinar filtros precisam ser definidas antes de começar. Use o modo Plan para decidir a abordagem e depois autorize uma implementação com escopo definido no Autopilot.

## Processo de desenvolvimento

A introdução de agentes de programação com IA não muda os fundamentos do desenvolvimento. Um fluxo comum é:

1. Começar por uma issue que descreva o trabalho.
2. Criar um plano de implementação.
3. Desenvolver e revisar o código.
4. Executar testes.
5. Validar manualmente a nova funcionalidade.
6. Criar um pull request.
7. Depois da revisão e da aprovação da integração contínua, fazer merge.

> [!NOTE]
> Os detalhes variam de acordo com a equipe e a organização, mas muitos fluxos seguem etapas semelhantes.

## Modos de conversa

O **modo de conversa** controla o nível de autonomia do agente. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar:

- **Interactive**: você e o agente trabalham em conjunto. O agente sugere alterações e espera sua orientação.
- **Plan**: o agente cria um plano e não pode editar os arquivos do projeto.
- **Autopilot**: o agente trabalha de forma autônoma, escreve código, executa testes e itera até concluir a tarefa.

Comece no modo Plan, revise o plano e use Autopilot para implementá-lo.

## Começar pela issue

1. Volte ao Codespace. Se estiver parado, reinicie-o.
2. Confirme que o pull request de avaliação por estrelas foi integrado.
3. Abra um terminal e atualize `main`; depois, crie uma branch:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

4. Inicie o Copilot CLI:

   ```bash
   copilot --yolo
   ```

5. Pressione <kbd>Tab</kbd> duas vezes para abrir a guia **Issues**.
6. Pressione <kbd>A</kbd> para mostrar todas as issues.
7. Use as setas para selecionar **Allow users to filter games by category and publisher**.
8. Pressione <kbd>C</kbd> para adicionar a issue ao prompt e voltar à guia **Session**.

O prompt começará com `#7` ou um número semelhante. O prefixo `#` adiciona ao contexto uma issue ou um pull request do GitHub.

## Planejar o recurso de filtragem

Planejar permite definir a abordagem antes de delegar a implementação. Para tarefas complexas, reserve um momento para criar o plano.

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar no modo Plan e confirme o indicador **Plan**.
2. Depois da referência à issue, envie:

   ```plaintext
   Create a plan for implementing this feature.
   ```

O Copilot explorará o projeto e proporá uma abordagem. Responda às perguntas sobre o comportamento dos filtros, conforme suas preferências.

3. Quando o plano estiver pronto, pressione <kbd>Control</kbd>+<kbd>E</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para expandi-lo.
4. Revise o plano e peça ajustes para qualquer decisão que não corresponda ao que você definiu.

## Autorizar o Autopilot

1. Selecione **Accept plan and build on autopilot (recommended)** ou a opção equivalente na sua versão.
2. Confirme que o indicador mostra **Autopilot**.
3. Acompanhe o Copilot enquanto implementa o plano, gera código e executa testes.

> [!NOTE]
> A aprovação pode iniciar a implementação imediatamente, portanto revise o plano primeiro. Se o Copilot informar dependências ausentes ou conflito de porta, resolva o problema de configuração antes de considerar as verificações concluídas.

## Revisar e verificar a implementação

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar no modo Interactive.
2. Execute `/diff` e inspecione a implementação e os testes.
3. Compare o resultado com a issue e com as decisões do plano.
4. Pressione <kbd>Esc</kbd> para sair da visualização de diff.
5. Revise os resultados das verificações e peça ao Copilot que corrija falhas.

## Explorar a nova funcionalidade

1. Peça ao Copilot que inicie o aplicativo:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Quando a porta `4321` estiver disponível no Codespaces, selecione **Open in Browser**.
3. Teste os filtros de categoria e publisher e as combinações definidas no plano.
4. Confirme que a redefinição dos filtros e os resultados vazios correspondem aos requisitos.
5. Volte ao Codespace e peça ao Copilot que pare o servidor.

## Resumo e próximas etapas

Você usou vários modos de conversa para criar e revisar um recurso: começou em uma issue, definiu requisitos no Plan, implementou no Autopilot, revisou o código e testou a funcionalidade no navegador.

Em seguida, você vai [usar instruções personalizadas][next-lesson] para que o código siga as práticas documentadas.

## Recursos

- [Autopilot no GitHub Copilot CLI][autopilot]
- [Referência de comandos do Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
