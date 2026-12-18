---
title: "Exercício 2 - Adicionar funcionalidades com o modo de agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Até uma alteração simples costuma afetar vários arquivos e exigir testes. O modo de agente do Copilot pode explorar a estrutura do projeto, fazer alterações coordenadas, executar tarefas como testes e corrigir problemas encontrados.

> [!NOTE]
> Apesar dos nomes parecidos, o modo de agente e o agente na nuvem oferecem experiências diferentes. O modo de agente trabalha no IDE, com ciclos rápidos de feedback e interação. O agente na nuvem trabalha de forma assíncrona, como parte da equipe, interagindo por issues e pull requests.

Neste exercício, você verá como o modo de agente pode explorar o projeto, encontrar arquivos relevantes, implementar recursos na interface e na camada de dados e executar testes. Você revisará as alterações antes de integrá-las ao código.

## Cenário

À medida que a lista de jogos cresce, você quer permitir que as pessoas filtrem por categoria e publisher. No exercício anterior, você adicionou um helper de publishers. Agora, terminará as alterações restantes na camada de dados, na interface e nos testes.

## Executar o site Tailspin Toys

Antes de alterar o projeto, explore o site para conhecer o comportamento atual. A aplicação é um site de financiamento coletivo para jogos de tabuleiro com tema de desenvolvimento. É uma única aplicação Astro que gera páginas HTML estáticas. As páginas consultam um banco de dados SQLite local com Drizzle ORM; não há uma API de back-end separada nem framework de interface executado no cliente. Os helpers reutilizáveis de acesso a dados ficam em `src/lib/`, e a interatividade usa pequenos elementos `<script>` do Astro com APIs padrão do DOM.

1. Volte ao codespace. Você deve estar na branch `main` depois do exercício anterior.
2. Abra um terminal e crie uma branch para a filtragem:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

3. Inicie o site:

   ```bash
   npm run dev
   ```

   Quando o servidor Astro estiver pronto, ele exibirá uma URL, por exemplo `http://localhost:4321`.
4. Se aparecer uma caixa de diálogo perguntando se deve abrir essa URL, feche-a.
5. Mantenha <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux) pressionado e selecione o endereço do servidor Astro no terminal.

> [!NOTE]
> Em um codespace, abrir o link `localhost` redireciona para `https://<your-codespace-name>-4321.app.github.dev/`, um túnel privado para o servidor do codespace.

Explore a página inicial, que mostra os jogos, e as páginas de detalhes, que mostram informações como título, descrição, publisher e categoria.

## Explorar o backlog com o Copilot

> [!TIP]
> **Abrir o Copilot Chat**
>
> No codespace, abra o Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa. O modo e o modelo variam por exercício.

1. No menu de agentes da visualização Chat, selecione **Agent**.
2. Selecione **Claude Sonnet 4.5** na lista de modelos.

> [!CAUTION]
> A inclusão de um modelo não representa preferência dos autores. Ele foi usado na criação deste workshop para manter as sugestões relativamente consistentes. Como modelos de linguagem são probabilísticos, os resultados podem ser diferentes; isso é normal.

> [!NOTE]
> O Copilot pode usar um comando MCP diferente, mas ainda deve conseguir concluir a tarefa.

3. Envie o prompt:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecione **Continue** para listar as issues e revise a lista priorizada.

## Revisar os arquivos de instruções

Antes de pedir ao agente que gere código, leia `.github/instructions/ui.instructions.md`, que explica como adicionar funcionalidades ao site.

1. No codespace, abra `.github/instructions/ui.instructions.md`.
2. Observe as orientações sobre arquitetura, componentes, capacidade de teste e acessibilidade, além dos links para instruções de Astro, Tailwind CSS e Drizzle.

> [!TIP]
> Os arquivos de instruções podem referenciar outros arquivos de instruções e arquivos do projeto. Como os caminhos são relativos ao arquivo de instruções, é possível reutilizar orientações, dividir conjuntos complexos e fornecer exemplos.

## Implementar a filtragem

Para concluir a filtragem, o projeto precisa de alterações na camada de dados (`src/lib/`), testes do comportamento e uma interface de filtragem na página de listagem de jogos. Os testes devem passar antes do merge.

1. Continue a conversa atual ou selecione **New Chat**.
2. Selecione **Add Context**, **Instructions** e **ui** como arquivo de instruções.
3. Confirme que **Agent** continua selecionado e que **Claude Sonnet 4.5** é o modelo escolhido.
4. Peça a implementação com este prompt:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

5. Acompanhe a exploração do projeto, as alterações nos helpers, na interface e nos testes.
6. Se o Copilot pedir autorização para executar os testes, selecione **Continue**. É normal que ele faça várias tentativas e corrija falhas durante a tarefa.
7. Revise o código gerado, confira o site no navegador e selecione **Keep** no Copilot Chat somente depois de verificar as alterações.

> [!CAUTION]
> Revise sempre o código gerado pelo Copilot ou por qualquer outra ferramenta de IA.

## Resumo e próximas etapas

Você usou o modo de agente do GitHub Copilot para explorar o projeto e implementar filtragem na interface e na camada de dados. Na próxima etapa, você vai [testar o recurso com o servidor Playwright MCP][next-lesson] e abrir um pull request.

### Exercício extra: implementar paginação

Use o que aprendeu para pedir ao Copilot que adicione paginação à lista de jogos. Siga os arquivos de instruções existentes, decida se as pessoas poderão escolher o tamanho da página ou se ele será fixo e forneça contexto suficiente. Iterar e pedir ajustes é parte normal do trabalho com o Copilot.

## Recursos

- [Modos ask, edit e agent do Copilot: o que fazem e quando usar cada um][choose-mode]
- [Modo de agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
