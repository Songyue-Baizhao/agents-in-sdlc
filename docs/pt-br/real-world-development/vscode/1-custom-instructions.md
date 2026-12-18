---
title: "Exercício 1 - Instruções personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Modo de agente →][next-lesson]

Contexto é essencial ao trabalhar com IA generativa. Os [arquivos de instruções][instruction-files] permitem fornecer ao Copilot orientações sobre geração de código, padrões do projeto e contexto relevante.

Neste exercício, você vai:

- explorar como as instruções personalizadas do repositório e os arquivos associados a caminhos fornecem contexto ao Copilot;
- gerar a primeira parte da camada de dados para filtragem, um helper de publishers, com as instruções atuais;
- adicionar um novo padrão geral em `.github/copilot-instructions.md`;
- executar o mesmo prompt novamente e observar o código gerado seguir o novo padrão;
- fazer commit das instruções e do helper na branch `main` para que o Copilot use essas orientações no próximo exercício.

> [!CAUTION]
> O código gerado pode não seguir todos os padrões definidos. O Copilot é não determinístico. O objetivo é observar a *tendência* de mudança no comportamento após atualizar as instruções, não obter uma saída idêntica caractere por caractere.

## Arquivos de instruções

### Cenário

A Tailspin Toys tem diretrizes e requisitos de desenvolvimento:

- a camada de dados sempre precisa de testes unitários.
- a interface deve usar o tema escuro e ter uma aparência moderna.
- o código deve incluir documentação em comentários TSDoc.
- cada arquivo deve começar com um bloco de comentários que descreva sua finalidade.

Com arquivos de instruções, você fornecerá ao Copilot contexto para trabalhar de acordo com essas práticas.

### Instruções personalizadas

As instruções personalizadas fornecem contexto e preferências para orientar o estilo de código e os requisitos. Elas podem especificar convenções, bibliotecas e comentários preferidos, e podem valer para todo o repositório ou para tipos específicos de arquivo.

- `.github/copilot-instructions.md` é enviado ao Copilot em **todas** as solicitações do repositório. Use-o para informações gerais, como a pilha tecnológica, o projeto, as práticas recomendadas e as orientações globais.
- `.github/instructions/*.instructions.md` contém instruções para tarefas ou tipos de arquivo, como TypeScript, componentes Astro, interfaces e testes.

> [!NOTE]
> No IDE, os arquivos de instruções afetam a geração de código no Copilot Chat, não as complementações de código nem as sugestões de próxima edição. O Copilot Chat, o Copilot CLI e o agente na nuvem usam instruções do repositório e arquivos `*.instructions.md` com frontmatter `applyTo`. O Copilot também reconhece outros formatos, incluindo AGENTS.md e CLAUDE.md.

Mantenha `copilot-instructions.md` focado nas orientações gerais do projeto. Use arquivos `*.instructions.md` para tarefas específicas. Escreva instruções claras, em linguagem natural, e inclua exemplos do que fazer e evitar. Não existe uma única forma correta; experimente e adapte.

> [!TIP]
> O projeto inclui instruções para várias tarefas, como [atualizações de interface][ui-instructions] e [Astro][astro-instructions]. O Copilot também pode gerar instruções: por exemplo, use **Configure Chat → Generate Agent Instructions** no VS Code ou `/init` no Copilot CLI. Para modelos e exemplos, explore o [awesome-copilot][awesome-copilot].

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot

## Explorar os arquivos de instruções do projeto

1. Abra `.github/copilot-instructions.md` e leia a descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**. Observe também as orientações **GitHub Actions Workflows** dentro de **Code standards**.
2. Explore `.github/instructions`. Há instruções para Astro, a camada de dados Drizzle, testes e outros arquivos.
3. Abra `.github/instructions/unit-tests.instructions.md`. O campo `applyTo` define o padrão glob relativo à raiz do repositório; neste caso, abrange arquivos de teste TypeScript, como `**/*.test.ts`.
4. Leia as orientações para criar testes unitários.
5. Abra `.github/instructions/drizzle.instructions.md` e vá até o final. Observe os links para outros arquivos de instruções e arquivos do projeto. Os caminhos são relativos ao próprio arquivo de instruções.

> [!NOTE]
> **Code formatting requirements** em `copilot-instructions.md` descreve os padrões atuais, mas ainda não exige documentação no código. Você adicionará essa regra nas próximas etapas.

## Criar uma branch para as alterações

1. Volte ao codespace do exercício anterior.
2. Abra um terminal com <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Crie e selecione uma branch:

   ```bash
   git checkout -b custom-instructions
   ```

## Usar o Copilot Chat antes de atualizar as instruções

> [!TIP]
> **Abrir o Copilot Chat**
>
> No codespace, abra o painel Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa. O modo e o modelo variam por exercício; cada etapa informa o que selecionar.

Primeiro, envie um prompt com o arquivo de instruções atual. Depois de atualizá-lo, você enviará o mesmo prompt para comparar o resultado.

1. Feche as guias de editor abertas em exercícios anteriores para controlar o contexto.
2. Abra `src/lib/publishers.ts` para indicar onde o helper deve ficar.
3. No menu de agentes da visualização Chat, selecione **Agent** para permitir que o Copilot altere arquivos.
4. Envie este prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. O Copilot explora o projeto e aplica as alterações, que podem incluir o helper e seus testes.
6. Observe que a função tipada recebe um cliente `db` e retorna uma matriz tipada de publishers; essas convenções vêm de `.github/instructions/drizzle.instructions.md`, aplicável a `src/lib/*.ts`.
7. Observe que o código sugerido não inclui comentários TSDoc nem um cabeçalho de arquivo.

> [!CAUTION]
> Como as respostas do Copilot são probabilísticas, ele pode incluir comentários mesmo sem essa orientação. Tudo bem: o objetivo é observar a melhora de consistência após atualizar as instruções.

## Adicionar um padrão ao repositório

1. Reabra `.github/copilot-instructions.md`.
2. Localize **Code formatting requirements**, próxima da linha 27.
3. Logo abaixo dos padrões existentes, adicione estas linhas:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve o arquivo.

> [!TIP]
> Instruções no nível do repositório são adequadas para padrões gerais, como a regra de comentários TSDoc. Use arquivos `*.instructions.md` para linguagens, tipos de arquivo ou tarefas específicas.

## Executar novamente o prompt e observar a diferença

1. No Copilot Chat, selecione **New Chat** para limpar o contexto da conversa.
2. Volte a `src/lib/publishers.ts`.
3. Envie o mesmo prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Agora o arquivo sugerido deve começar com um bloco semelhante a:

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. A função também deve incluir um comentário TSDoc semelhante a:

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Você orientou o Copilot a seguir um novo padrão e aplicá-lo a código que será usado no próximo exercício.

## Fazer commit das instruções e enviar a branch

1. Abra um terminal com <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
2. Confira se as instruções e o helper estão presentes:

   ```bash
   git status
   ```

3. Prepare e faça commit das instruções e dos arquivos alterados pelo Copilot:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. Envie a branch:

   ```bash
   git push -u origin custom-instructions
   ```

## Criar e fazer merge de um pull request

Crie um pull request associado à issue sobre os padrões de documentação do backlog. O Copilot pode encontrar a issue, abrir o pull request e depois fazer o merge.

> [!NOTE]
> Este é o primeiro exercício em que o Copilot executa ações no GitHub. O template já configura as ferramentas do GitHub no workspace. Na primeira utilização, o VS Code talvez peça que você entre na conta; siga as instruções. Você aprenderá sobre essa conexão (Model Context Protocol) em um exercício posterior.

1. Abra o Copilot Chat no codespace e selecione **Agent**.
2. Use <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) para abrir a visualização do chat.
3. Peça ao Copilot que encontre a issue sobre os arquivos de instruções e crie um pull request a partir da branch atual, descrevendo as instruções e o helper:

   ```text
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Quando o Copilot solicitar autorização para executar ações no GitHub, revise o comando e selecione **Allow** se estiver de acordo.
5. Depois da criação do pull request, peça ao Copilot que faça o merge e retorne à branch `main`:

   ```text
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

6. Revise e autorize as ações do GitHub e os comandos de shell quando solicitado.

## Resumo e próximas etapas

Você observou como o Copilot usa os arquivos de instruções e, no VS Code:

- enviou um prompt de geração de código com as instruções existentes;
- adicionou um padrão ao `.github/copilot-instructions.md`;
- repetiu o prompt e observou o código seguir o novo padrão;
- integrou as instruções e o helper à branch `main`.

Na próxima lição, você usará o [modo de agente][next-lesson] para implementar um recurso em várias partes do projeto.

## Recursos

- [Arquivos de instruções para personalizar o GitHub Copilot][instruction-files]
- [Práticas recomendadas para instruções personalizadas][instructions-best-practices]
- [5 dicas para escrever instruções melhores para o Copilot][copilot-instructions-five-tips]
- [Instruções personalizadas pessoais para o GitHub Copilot][personal-instructions]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
