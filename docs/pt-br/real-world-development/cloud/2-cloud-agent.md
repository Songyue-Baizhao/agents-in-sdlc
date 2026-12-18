---
title: "Exercício 2 - Agente na nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

É comum que equipes tenham dívida técnica: problemas de segurança não resolvidos, código legado que precisa de atualização ou recursos adiados por falta de tempo. O agente na nuvem do GitHub Copilot pode atualizar código e adicionar funcionalidades de forma autônoma. Ao terminar, ele abre um pull request de rascunho para revisão humana. Assim, você pode delegar tarefas repetitivas e se concentrar em trabalho de maior impacto.

Neste exercício, você vai personalizar o ambiente de geração de código, considerar a segurança das operações, entender a importância de issues bem definidas e atribuir issues ao Copilot.

## Cenários

A Tailspin Toys quer reduzir a dívida técnica. A documentação do código está ausente; como primeira etapa, a equipe quer comentários TSDoc em todas as funções exportadas.

A equipe de design também quer melhorar a descoberta de jogos. Cada página de detalhes deve mostrar outros jogos da mesma categoria, para permitir testes de aceitação da experiência. A implementação não precisa estar finalizada, e esse trabalho tem prioridade menor do que outras issues. Esses são bons exemplos de tarefas que podem ser delegadas ao agente na nuvem, que trabalha de forma assíncrona enquanto você cuida de outras atividades.

## Conhecer o agente na nuvem do GitHub Copilot

O [agente na nuvem do GitHub Copilot][copilot-agents] executa tarefas em segundo plano, de forma semelhante a uma pessoa desenvolvedora. Você pode, por exemplo, [atribuir uma issue do GitHub ao Copilot][assign-issue]. O Copilot cria um pull request de rascunho para acompanhar o progresso, prepara um ambiente e começa a trabalhar. Você pode acompanhar a sessão durante a execução ou depois que ela terminar. Quando a solução estiver pronta para revisão, o Copilot marcará você no pull request.

## A importância de instruções bem delimitadas

O GitHub Copilot não elimina a necessidade de pensar. Até operações aparentemente simples podem ter complexidade. Defina o escopo cuidadosamente seguindo as [práticas recomendadas para o agente na nuvem][cloud-agent-best-practices]. Trate o Copilot como uma pessoa parceira de programação: trabalhe por etapas, aprenda, experimente e adapte a abordagem.

## Instruções personalizadas neste repositório

Antes de atribuir trabalho, leia os arquivos de instruções já incluídos no repositório:

- `.github/copilot-instructions.md`: confira **Code standards**, especialmente as convenções de TypeScript e os comentários TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observe o frontmatter `applyTo`, que aplica as instruções a arquivos `**/*.test.ts`.

Ao atribuir a issue `Code lacks documentation`, confira se o pull request resultante segue as convenções de TypeScript, inclui comentários TSDoc e cabeçalhos de arquivo.

## Configurar o ambiente de desenvolvimento do agente

O agente na nuvem usa o [GitHub Actions][github-actions]. Você pode personalizar o ambiente usando o workflow de configuração em `.github/workflows/copilot-setup-steps.yml`. O template deste laboratório já o configura para oferecer Node.js, dependências do projeto, navegadores do Playwright para testes de ponta a ponta e um banco de dados SQLite migrado e preenchido.

```yaml
name: "Copilot Setup Steps"

# Permite testar as etapas de configuração na guia "Actions" do repositório
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Defina as permissões mínimas necessárias para *suas etapas*. O Copilot receberá o próprio token para suas operações.
    permissions:
      # Para clonar o repositório como parte da configuração, por exemplo, para instalar dependências, você precisa da permissão `contents: read`. Caso contrário, o Copilot fará isso automaticamente depois que as etapas forem concluídas.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Configuração do front-end/aplicativo - Node.js (todo o aplicativo agora usa Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migra e preenche o banco de dados SQLite local para que builds e testes tenham dados.
      - name: Set up the database
        run: npm run db:setup
```

O workflow tem um único job, `copilot-setup-steps`, executado antes de o Copilot começar a trabalhar. O gatilho `workflow_dispatch` permite testá-lo manualmente na guia **Actions**, sem esperar que o Copilot o execute.

## Adicionar documentação ao código

Documentação desatualizada ou ausente é uma dívida técnica comum. Atribua ao agente na nuvem a issue que pede comentários TSDoc:

1. Abra o repositório em uma nova guia do navegador.
2. Selecione **Issues** e depois **New issue**.
3. Escolha **Blank issue**.
4. No campo **Title**, digite `Code lacks documentation`.
5. Em **Description**, use:

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

6. Selecione **Create** e, no painel à direita, selecione **Assign to Copilot** e depois **Assign**.
7. Abra **Pull Requests** e localize o pull request gerado, com título semelhante a `[WIP]: Code lacks documentation`. Se ele ainda não aparecer, aguarde e atualize a página.
8. Quando a lista de tarefas aparecer no pull request, revise o plano. A preparação do ambiente e a análise do projeto podem levar alguns minutos.
9. No cronograma do pull request, selecione **View session** para acompanhar a sessão do Copilot.

> [!CAUTION]
> Talvez seja necessário atualizar a página para ver o indicador de sessão. A execução pode levar alguns minutos; esse trabalho assíncrono permite que você cuide de outra tarefa enquanto o agente trabalha.

## Atribuir a issue de jogos relacionados

O agente pode trabalhar em outra tarefa enquanto você cuida de outras atividades.

1. No repositório, selecione **Issues** > **New issue** > **Blank issue**.
2. Defina o título como `Show related games on the game details page`.
3. Use esta descrição:

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

4. Selecione **Create** e atribua a issue ao Copilot usando **Assign to Copilot**.
5. A issue mostrará um indicador 👀 quando o Copilot começar a trabalhar.

O agente na nuvem trabalha de forma assíncrona, então você não precisa monitorar a execução continuamente. Revise o resultado quando estiver pronto; agora você pode criar e usar agentes personalizados.

## Resumo e próximas etapas

Você explorou o agente na nuvem, preparou o ambiente e atribuiu issues para documentação e jogos relacionados. Também revisou como instruções personalizadas orientam o trabalho. O agente na nuvem também pode usar [servidores MCP][cloud-agent-mcp].

Na próxima lição, você criará e usará [agentes personalizados][next-lesson].

## Recursos

- [Sobre o agente na nuvem do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas para o workflow de configuração do agente][cloud-agent-best-practices]

| [Próxima lição: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
