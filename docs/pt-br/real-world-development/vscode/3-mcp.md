---
title: "Exercício 3 - Testar seu recurso com o servidor Playwright MCP"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Modo de agente][previous-lesson] · [Próxima lição: Agentes personalizados →][next-lesson]

Você acabou de criar o recurso de filtragem com o modo de agente. Antes de abrir um pull request, confirme que ele funciona no navegador. Conecte o **servidor Playwright MCP** e peça ao Copilot que teste o recurso em um navegador real. Depois, publique sua branch e abra o pull request.

Neste exercício, você vai aprender o que é o Model Context Protocol (MCP), adicionar o servidor Playwright MCP ao workspace, pedir ao Copilot que teste a filtragem no navegador e publicar a branch.

## O que é Model Context Protocol (MCP)?

O Model Context Protocol é uma forma padronizada de conectar o agente do Copilot a ferramentas e serviços externos. Um servidor MCP faz a ponte entre o agente e essas ferramentas, como APIs existentes ou ferramentas locais instaladas como pacotes npm.

![Diagrama mostrando o funcionamento interno do modo de agente e como ele interage com contexto, LLM e ferramentas, incluindo ferramentas fornecidas por servidores MCP e extensões do VS Code](../../../_images/ex1-mcp-diagram.png)

Entre os servidores MCP conhecidos estão o [GitHub MCP Server](https://github.com/github/github-mcp-server), que permite gerenciar repositórios e issues do GitHub, e o [Playwright MCP Server](https://github.com/microsoft/playwright-mcp), que permite automatizar um navegador. O GitHub mantém um [registro de MCP](https://github.com/mcp) para facilitar a descoberta de servidores.

> [!CAUTION]
> Trate servidores MCP como qualquer outra dependência do projeto. Antes de usar um servidor, revise o código-fonte, verifique o publicador e avalie as implicações de segurança. Use apenas servidores confiáveis e tenha cuidado ao conceder acesso a recursos ou operações confidenciais.

## Revisar a configuração do MCP

O arquivo `.vscode/mcp.json` configura os servidores MCP disponíveis neste workspace.

1. Abra `.vscode/mcp.json` no codespace. Você verá um servidor `github` já configurado:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

2. Essa configuração vem do template do projeto e permite que o Copilot leia o backlog. O servidor remoto do GitHub usa HTTP; você só precisa se autenticar na primeira vez que o Copilot usar uma ferramenta.

## Adicionar o servidor Playwright MCP

1. No `.vscode/mcp.json`, adicione uma entrada `playwright` ao lado de `github`:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. Salve o arquivo.

O servidor `playwright` é local: o VS Code o inicia com `npx @playwright/mcp@latest`. A opção `--headless` executa o navegador sem uma janela visível, necessária no codespace.

> [!NOTE]
> O projeto Tailspin Toys já usa Playwright para testes de ponta a ponta, então o navegador necessário normalmente já está instalado. Se o Copilot informar que não há navegador, peça que execute `npx playwright install chromium` e tente novamente.

## Iniciar e confiar no servidor

O VS Code inicia servidores MCP sob demanda. Na primeira vez que o Copilot precisar das ferramentas, o VS Code inicia o servidor e pede que você confirme se confia nele.

1. No `.vscode/mcp.json`, selecione **Start** acima da entrada `playwright` para iniciar o servidor e conferir a configuração.
2. Se o VS Code pedir confirmação de confiança, revise a configuração e autorize o servidor.

É opcional iniciar o servidor manualmente; se você não fizer isso, o VS Code o iniciará quando o Copilot precisar das ferramentas.

## Testar o recurso de filtragem

O Playwright MCP controla um navegador real: o agente pode abrir uma página, navegar, aplicar filtros e relatar o resultado. O servidor usa a [árvore de acessibilidade][playwright-mcp-server], e não capturas de tela, para interagir com elementos estruturados e identificados. Assim, um teste funcional também oferece uma verificação básica de acessibilidade.

Com o servidor conectado e a aplicação em execução, envie ao Copilot:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

O Copilot abrirá o navegador pelo servidor Playwright MCP, percorrerá as etapas e apresentará um resumo. Compare-o com os critérios de aceitação da issue. Se algo estiver errado, faça perguntas ou peça a correção antes de abrir o pull request.

> [!NOTE]
> A aplicação precisa estar em execução em `http://localhost:4321`. Se você tiver parado o servidor de desenvolvimento, inicie-o novamente. Na primeira utilização, o Playwright MCP talvez precise baixar um navegador; se isso acontecer, peça ao Copilot que execute `npx playwright install chromium`.

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## Publicar a branch e abrir um pull request

1. No codespace, abra **Source Control** e revise as alterações feitas pelo Copilot.
2. Prepare as alterações selecionando o ícone **+**.
3. Gere uma mensagem de commit usando o botão **Sparkle**.
4. Selecione **Publish** para enviar a branch `filtering-vscode` ao repositório.

## Criar o pull request

1. No Copilot Chat, selecione **New Chat**.
2. Confirme que **Agent** está selecionado para permitir o uso das ferramentas do GitHub.
3. Peça ao Copilot que abra o pull request:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Selecione **Continue** quando necessário para autorizar as tarefas. Na primeira utilização de uma ferramenta do GitHub, talvez seja solicitado que você se autentique.
5. Confira a issue encontrada e o pull request criado.
6. Abra o link para revisar o pull request, mas **não faça o merge ainda**.

## Resumo e próximas etapas

Você aprendeu sobre MCP, adicionou o servidor Playwright MCP ao workspace, usou-o para testar o recurso de filtragem no navegador e abriu um pull request. Na próxima lição, você criará um [agente personalizado][next-lesson] para tarefas direcionadas, como revisões de acessibilidade.

## Recursos

- [O que é MCP e por que todo mundo está falando sobre isso?][mcp-blog-post]
- [Servidor Playwright MCP da Microsoft][playwright-mcp-server]
- [Servidor MCP do GitHub][github-mcp-server]
- [Registro de MCP do GitHub][mcp-registry]
- [Servidores MCP no VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
