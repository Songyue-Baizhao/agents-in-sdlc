---
title: "Lição 8 - Criar e fazer merge do pull request do recurso"
description: "Revise a filtragem, as instruções, a skill, o perfil de QA e os testes; depois crie um pull request e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

A implementação da filtragem, as atualizações de instruções, a skill, o perfil de garantia de qualidade (QA) e os testes estão salvos em uma branch. Agora, revise tudo em conjunto e abra um pull request. No pull request anterior, você fez o merge manualmente; desta vez, deixe o **Agent Merge** gerenciar o processo.

> [!NOTE]
> Em geral, seria melhor separar o recurso, as instruções, a skill e o agente de QA em alguns pull requests. Para simplificar o workshop, todo o fluxo de filtragem e qualidade permaneceu em uma conversa e branch.

Nesta lição, você vai conhecer o Agent Merge, inspecionar as alterações e evidências, criar o pull request e ativar o Agent Merge depois da revisão.

## Conhecer o Agent Merge

O **Agent Merge** automatiza as tarefas necessárias para integrar um pull request. Quando ativado, o Copilot trabalha nos bloqueios — corrigindo verificações de integração contínua (CI) com falha, respondendo a comentários de revisão e fazendo rebase quando necessário — e habilita o merge automático do GitHub se o repositório permitir.

Até agora, você selecionou **Merge pull request** manualmente. Revise as alterações e confirme que estão prontas antes de ativar o Agent Merge.

## Usar o Agent Merge para gerenciar o pull request

1. Volte ao Codespace.
2. Abra a lista de agentes com `/agent`.
3. Selecione **Default** e pressione <kbd>Enter</kbd>.
4. Crie o pull request com `/pr create`.
5. Ative o Agent Merge com `/pr agentmerge`.
6. O Copilot acompanhará as verificações de CI e fará o merge quando tudo passar.
7. Confirme que o Copilot informa uma mensagem semelhante a "PR #14 was squash-merged successfully."

> [!IMPORTANT]
> O Agent Merge não ignora aprovações obrigatórias, proteção de branch, filas de merge, configurações do repositório ou permissões ausentes. Se houver um bloqueio, leia o motivo e faça o merge manualmente depois da revisão, quando permitido pelo repositório.

## Resumo e próximas etapas

Você automatizou etapas do processo de desenvolvimento: geração de código, testes, validação e gerenciamento do pull request. Na próxima lição, vai [explorar outros comandos slash úteis do Copilot CLI][next-lesson] para contexto, modelos, compartilhamento e delegação opcional para a nuvem.

## Recursos

- [Gerenciar pull requests com o Copilot CLI][manage-prs]
- [Referência de comandos do Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
