---
title: "Lição 6 - Validar funcionalidades com o Playwright MCP"
description: "Inspecione ou configure o Playwright MCP no Copilot CLI e use-o para explorar o recurso de filtragem no navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Escrever código é apenas parte do trabalho. Também precisamos usar dados e serviços externos e oferecer automações adicionais ao Copilot. Os servidores MCP ampliam os recursos integrados ao CLI, oferecendo ferramentas e serviços extras.

Nesta lição, você vai:

- entender o que é Model Context Protocol (MCP) e como o Copilot CLI o usa;
- adicionar o servidor Playwright MCP, se ainda não estiver disponível;
- pedir ao agente que controle um navegador e explore o recurso de filtragem.

## Cenário

Testes unitários e de ponta a ponta são importantes, mas validar alterações na interface exige interagir com ela. Você permitirá que o Copilot use o site como uma pessoa usuária, automatizando a validação e aumentando a confiança de que o recurso funciona como esperado.

## O que é Model Context Protocol (MCP)?

O [Model Context Protocol (MCP)][mcp-blog-post] permite que agentes de IA se comuniquem com ferramentas e serviços externos em tempo real, acessem informações atualizadas e executem ações em seu nome. Um servidor MCP faz a ponte entre o agente e as ferramentas; cada servidor oferece um conjunto próprio de ferramentas e recursos.

- O **[GitHub MCP Server][github-mcp]** oferece APIs para gerenciar repositórios, issues e pull requests.
- O **[Playwright MCP Server][playwright-mcp-server]** automatiza navegadores com o Playwright.

O GitHub mantém um [registro de MCP][mcp-registry] para facilitar a descoberta de servidores.

> [!CAUTION]
> Trate servidores MCP como qualquer outra dependência. Antes de usar um servidor, revise o código-fonte, verifique o publicador e considere as implicações de segurança.

## Adicionar o servidor Playwright MCP

Se o Playwright MCP ainda não estiver disponível no Copilot CLI, adicione-o. Se ele já estiver configurado, pule para a próxima seção.

1. Volte ao Codespace e, no Copilot CLI, execute:

   ```plaintext
   /mcp add
   ```

2. No campo de nome, digite `playwright` e pressione <kbd>Tab</kbd>.
3. Confirme o tipo **STDIO** com <kbd>Enter</kbd> e pressione <kbd>Tab</kbd>.
4. No campo **Command**, digite:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

5. Pressione <kbd>Control</kbd>+<kbd>S</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) para salvar o servidor.
6. Pressione <kbd>Esc</kbd> para fechar a caixa de diálogo MCP.

## Pedir ao Copilot que explore o recurso usando o Playwright

Você já conferiu o comportamento manualmente. Agora, peça ao Copilot que use o servidor Playwright MCP para repetir a validação:

```plaintext
Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
```

O Copilot normalmente identifica o servidor MCP sozinho, mas indicar qual ferramenta usar ajuda a obter resultados mais consistentes.

1. Acompanhe as etapas executadas no navegador.
2. Leia o relatório e confirme que o comportamento está correto.

O Copilot iniciará o servidor, usará o Playwright para interagir com o site, encerrará o servidor e apresentará um relatório.

## Resumo e próximas etapas

Você usou o Playwright MCP para explorar seu recurso em um navegador real a partir do Copilot CLI. Em seguida, vai [criar um agente de QA personalizado][next-lesson] que combina a skill e as ferramentas do navegador.

## Recursos

- [O que é MCP e por que todo mundo está falando sobre isso?][mcp-blog-post]
- [Servidor Playwright MCP da Microsoft][playwright-mcp-server]
- [Adicionar servidores MCP ao Copilot CLI][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
