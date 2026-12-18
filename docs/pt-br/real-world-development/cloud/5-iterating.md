---
title: "Exercício 5: Iterar sobre o trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revisar o trabalho

Durante este laboratório, você trabalhou com o GitHub Copilot em tarefas para melhorar a experiência e adicionar recursos: documentação para o código, jogos relacionados e recursos de acessibilidade, incluindo alternadores para os temas de alto contraste e claro. Agora, revise as alterações e, se necessário, dê feedback ao Copilot.

### Cenário

Os fundamentos de desenvolvimento de software e DevOps não mudam com a IA generativa. Revise o código gerado e siga o processo normal de DevOps. Antes de habilitar a revisão para o restante da equipe, confira as sugestões para documentação, jogos relacionados e acessibilidade.

## Segurança e agente na nuvem do GitHub Copilot

Como o agente na nuvem trabalha de forma assíncrona e sem supervisão direta, há restrições de segurança:

- o Copilot tem acesso de leitura ao repositório e acesso de escrita **somente** à branch que usa para o código;
- o agente executa no GitHub Actions em um ambiente separado e temporário;
- um ser humano precisa aprovar a execução de workflows do GitHub Actions;
- [o acesso a recursos externos é limitado por padrão](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), incluindo servidores MCP.

## Revisar a documentação gerada

Comece pelo pull request de documentação do código.

> [!NOTE]
> O pull request pode exibir um aviso de que o Copilot está bloqueado por um firewall. Isso é esperado, pois o acesso a recursos externos e servidores MCP é limitado por padrão. Se quiser, você pode [personalizar ou desabilitar o firewall do agente na nuvem][agent-firewall].

1. Volte ao repositório no github.com.
2. Selecione **Pull Requests** e abra o pull request com título semelhante a **Add missing documentation**.
3. Se ele ainda mostrar **[WIP]**, aguarde o Copilot terminar.
4. Abra **Files changed** e revise as alterações, como os comentários TSDoc e cabeçalhos de arquivo.
5. Volte à guia **Conversation**. Se houver workflows aguardando aprovação, selecione **Approve and run workflows**.
6. Confira os resultados na seção de verificações do pull request e confirme que passaram.

> [!NOTE]
> Se os workflows ainda estiverem em execução, aguarde. O agente pode levar alguns minutos para concluir a tarefa.

## Pedir alterações ao GitHub Copilot

Você também pode mencionar o Copilot em comentários do pull request ou em comentários no código. Ele usará esses comentários para iniciar outra sessão e atender às solicitações. Por exemplo, peça cabeçalhos de comentário nos arquivos, comentários TSDoc em arquivos TypeScript e Astro ou um README que descreva a estrutura do aplicativo.

1. Adicione um comentário ao pull request, marque **@copilot** e solicite uma alteração.
2. Selecione **View Session** para acompanhar a nova sessão.
3. Selecione **Back to pull request** para voltar ao pull request.
4. Quando o Copilot concluir as alterações, revise o novo commit na guia **Files changed**.

Continue iterando até ficar satisfeito. Depois, marque o pull request como pronto para revisão e faça o merge.

## Revisar o recurso de jogos relacionados

1. No repositório, selecione **Pull Requests**.
2. Abra o pull request com título semelhante a **Show related games on the game details page**.
3. Revise o código na guia **Files changed**.
4. Volte a **Conversation**. Se houver workflows aguardando aprovação, selecione **Approve and run workflows** e aguarde os checks.
5. **Opcional:** faça checkout da branch no Codespace para testar o recurso manualmente. Substitua `<branch-name>` pelo nome da branch criada pelo Copilot:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Você pode pedir ajustes ao Copilot com um comentário na guia **Conversation**. Por exemplo, solicite outra quantidade de jogos relacionados ou cabeçalhos e comentários TSDoc.

## Revisar os recursos de acessibilidade

Revise o pull request do agente de acessibilidade. Ele deve incluir o modo de alto contraste do Exercício 3 e o tema claro solicitado no Exercício 4.

1. Abra **Pull Requests** e selecione o pull request com título semelhante a **Add high contrast mode to website**.
2. Revise o código na guia **Files changed**, prestando atenção à interface dos alternadores, ao armazenamento local, às alterações de CSS e aos atributos de acessibilidade, como rótulos ARIA e navegação pelo teclado.
3. Na guia **Conversation**, selecione **Approve and run workflows** se houver workflows aguardando aprovação.
4. Confirme que os checks passaram.
5. **Opcional:** faça checkout da branch no Codespace para testar os alternadores. Substitua `<branch-name>` pelo nome da branch:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Inicie a aplicação e teste os modos de alto contraste e claro no navegador, incluindo a persistência após recarregar a página. Se encontrar problemas de acessibilidade, marque **@copilot** em um comentário e peça as alterações necessárias.

## Exercício opcional: continue delegando

O agente na nuvem é útil para tarefas reais do backlog. Crie outras issues e atribua-as ao Copilot. Algumas ideias:

- criar um formulário de interesse de apoiadores na página de detalhes do jogo;
- implementar paginação na lista de jogos;
- adicionar validação de entrada e tratamento de erros aos helpers de acesso a dados.

## Resumo

Você concluiu os exercícios do agente na nuvem. Você:

- inspecionou os arquivos de instruções do repositório e observou seu efeito no trabalho do agente;
- atribuiu issues ao agente na nuvem e acompanhou a preparação do ambiente, o planejamento e a execução assíncrona;
- criou e usou um agente personalizado para implementar recursos de acessibilidade;
- usou a página de agentes como centro de controle para acompanhar e direcionar a sessão;
- revisou e aprimorou pull requests do agente, solicitando alterações com **@copilot** e aprovando workflows.

## Revisão e próximas etapas

Você concluiu este conjunto de exercícios. Os outros ambientes complementam o que aprendeu:

- 🖥️ **[Conjunto do VS Code](../../vscode/)** — explore o modo de agente do Copilot Chat e a integração com MCP no IDE.
- 💻 **[Conjunto do CLI](../../cli/)** — faça duas alterações revisadas no terminal usando os modos Plan e Autopilot, skills, um agente de QA personalizado, Playwright MCP, Agent Merge e uma integração opcional `/delegate` com o agente na nuvem.

No seu repositório, experimente também:

- atribuir ao agente na nuvem uma tarefa de refatoração ou cobertura de testes;
- criar um agente personalizado para outro domínio;
- configurar `copilot-setup-steps.yml` para outra pilha tecnológica.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre os agentes do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas para o workflow de configuração do agente][cloud-agent-best-practices]
- [Configurar o firewall do agente na nuvem][agent-firewall]

---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
