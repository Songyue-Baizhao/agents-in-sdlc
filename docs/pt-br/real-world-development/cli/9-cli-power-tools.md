---
title: "Lição 9 - Comandos slash no GitHub Copilot CLI"
description: "Explore comandos slash para gerenciar contexto, escolher modelos, compartilhar sessões e delegar tarefas à nuvem."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como outras boas ferramentas de CLI, o GitHub Copilot CLI oferece comandos slash para expor recursos avançados, informações internas e opções de configuração. Você já usou comandos como `/diff`, `/mcp`, `/skills`, `/agent` e `/pr`. Nesta lição, você explorará outros comandos úteis.

Você vai usar `/context` e `/compact` para examinar o contexto, `/model` para ver os modelos disponíveis e `/share` para exportar ou compartilhar uma sessão. Também conhecerá comandos opcionais para tarefas paralelas, worktrees e delegação ao agente na nuvem.

## Cenário

Você concluiu o fluxo de trabalho principal do CLI. Agora, explore o gerenciamento de contexto, a seleção de modelos, o compartilhamento de sessões e a delegação opcional ao [agente na nuvem do Copilot][about-cloud-agent].

## Explorar o contexto do Copilot CLI

Em tarefas maiores ou mais complexas, você pode se aproximar do limite de contexto do modelo. O Copilot CLI compacta a conversa automaticamente quando necessário. Você também pode inspecionar ou compactar o contexto manualmente.

1. Volte ao Codespace e inicie o Copilot CLI na raiz do repositório, se ainda não estiver em execução.
2. Execute:

   ```plaintext
   /context
   ```

3. Observe o modelo, o uso atual de tokens e a divisão do contexto entre instruções do sistema, ferramentas, mensagens e espaço livre.
4. Compacte a conversa:

   ```plaintext
   /compact
   ```

5. Execute `/context` novamente e compare os resultados. Se a conversa já for pequena, talvez a diferença não seja significativa.

> [!NOTE]
> O Copilot CLI compacta o contexto automaticamente quando a janela está cheia. Use `/compact` para escolher o momento; use `/clear` ou `/new` ao mudar para uma tarefa sem relação e iniciar uma conversa limpa.

## Escolher um modelo

Os modelos têm pontos fortes diferentes. O Copilot CLI permite listar e selecionar o modelo que você quer usar.

1. Execute:

   ```plaintext
   /model
   ```

2. Explore os modelos disponíveis e as informações de uso.
3. Mantenha o modelo atual, selecione outro ou pressione <kbd>Esc</kbd> para fechar a lista.

## Compartilhar uma sessão

Compartilhar aprendizados ajuda toda a equipe. O comando `/share` pode exportar uma sessão como arquivo Markdown ou HTML, criar um link compartilhável ou publicar um gist do GitHub.

1. Execute `/help` e confira as opções de `/share` na versão instalada.
2. Se quiser compartilhar a sessão, escolha o destino apropriado, como `/share file` para exportar um arquivo Markdown local.
3. Revise o conteúdo exportado antes de enviar ou publicar. Exportações podem incluir prompts, respostas e detalhes do projeto.

Publicar um link ou gist é opcional. Não publique conteúdo do repositório ou da conversa que a equipe não tenha autorizado compartilhar.

## Opcional: ampliar ou delegar o trabalho

O fluxo principal do workshop terminou. O Copilot CLI também oferece comandos para tarefas maiores:

- `/fleet` divide subtarefas independentes entre subagentes e pode executá-las em paralelo.
- `/worktree` cria uma worktree isolada para outra tarefa.
- `/delegate` envia uma tarefa ao agente na nuvem do Copilot, que trabalha de forma assíncrona e pode abrir um pull request.

Esses comandos são opcionais, pois podem criar worktrees ou trabalho remoto adicional. Comece uma tarefa nova e bem delimitada e revise o resultado pelo fluxo normal. Para explorar o trabalho assíncrono, continue com o [workshop do agente na nuvem][cloud-workshop].

## Resumo e próximas etapas

Os comandos slash permitem configurar o Copilot CLI, compartilhar sessões e entender o que acontece nos bastidores. Você explorou `/context`, `/compact`, `/model`, `/share` e comandos opcionais de paralelismo, worktrees e delegação.

Há muitos outros comandos slash disponíveis. Para encerrar, [revise o que aprendeu][next-lesson] e veja as próximas etapas.

## Recursos

- [Referência de comandos do Copilot CLI][cli-reference]
- [Gerenciamento de contexto no Copilot CLI][context-management]
- [Sobre o agente na nuvem do Copilot][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
