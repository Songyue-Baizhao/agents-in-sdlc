---
title: "Lição 4 - Orientar o Copilot com instruções personalizadas"
description: "Explore as instruções do repositório, adicione um padrão de documentação e aplique-o ao código de filtragem."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Contexto é essencial ao trabalhar com IA generativa. Os [arquivos de instruções][instruction-files] descrevem não apenas *que* código você quer, mas também *como* ele deve ser estruturado. Agora que você implementou a filtragem, explore as instruções usadas pelo Copilot, adicione um padrão de documentação e aplique-o ao código.

Nesta lição, você vai:

- explorar como as instruções do repositório e os arquivos associados a caminhos chegam ao agente;
- atualizar o arquivo de instruções para que os padrões de código sejam seguidos;
- observar o impacto das instruções no código.

## Cenário

A Tailspin Toys tem diretrizes de desenvolvimento: comentários devem explicar a intenção e decisões não óbvias, não repetir o código; funções exportadas em `db/` e `src/lib/` devem documentar finalidade, parâmetros e valores de retorno com TSDoc/JSDoc; componentes Astro reutilizáveis devem documentar seus contratos `Props`; comentários devem acompanhar alterações relacionadas; as orientações de formatação e lint devem ser preservadas.

## Arquivos de instruções

As instruções personalizadas fornecem contexto e preferências sobre estilo de código e requisitos. Elas podem especificar convenções, bibliotecas e comentários preferidos.

- `.github/copilot-instructions.md`: um arquivo enviado ao Copilot em **todas** as solicitações do repositório, com orientações gerais do projeto.
- `.github/instructions/*.instructions.md`: arquivos com diretrizes para linguagens, tipos de arquivo ou tarefas específicas.

> [!NOTE]
> O suporte a outros formatos de instrução varia por ambiente. Consulte a [referência sobre suporte a instruções personalizadas][custom-instructions-support] antes de depender de um formato específico.

## Explorar as instruções personalizadas do projeto

1. Volte ao Codespace e, no editor do Codespaces (não no terminal), abra `.github/copilot-instructions.md`.
2. Leia a descrição do projeto e as orientações de código. Elas se aplicam a todas as interações com o Copilot neste repositório.
3. Explore `.github/instructions`, que contém instruções para Astro, a camada de dados Drizzle, testes e outros arquivos.
4. Abra `.github/instructions/unit-tests.instructions.md` e observe o campo `applyTo`, que define um glob para os arquivos aos quais as instruções se aplicam.
5. Abra `.github/instructions/drizzle.instructions.md` e confira os links para outros arquivos de instruções e arquivos do projeto. Esses links permitem dividir orientações em arquivos menores e reutilizáveis.

## Atualizar as instruções para refletir os padrões da equipe

1. Em `.github/copilot-instructions.md`, localize a seção **Code formatting guidance**, próxima da linha 35.
2. Adicione este item ao final:

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

O arquivo será salvo automaticamente.

## Usar as instruções atualizadas

O Copilot CLI carrega as instruções do repositório quando uma conversa começa. Depois de salvar as instruções, feche e retome a conversa de filtragem para carregá-las sem perder o contexto do recurso.

1. Se a conversa ainda estiver aberta, execute `/exit`. O Copilot CLI salva conversas automaticamente.
2. Na raiz do repositório e na branch `game-filters-cli`, retome a conversa:

   ```bash
   copilot --resume
   ```

   Se solicitado, selecione a conversa de filtragem e confirme que a branch `game-filters-cli` está selecionada.
3. Peça ao Copilot que aplique as orientações atualizadas:

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. Execute `/diff` e revise os arquivos TypeScript. Confira se os comentários TSDoc recém-gerados descrevem o código corretamente.

## Resumo e próximas etapas

Você explorou como o Copilot CLI recebe contexto dos arquivos de instruções e aplicou um novo padrão ao recurso. Em seguida, vai [personalizar e executar a skill reutilizável `quality-checks`][next-lesson] para executar lint e testes de forma consistente.

## Recursos

- [Adicionar instruções personalizadas ao Copilot CLI][instruction-files]
- [Suporte a instruções personalizadas][custom-instructions-support]
- [Práticas recomendadas para instruções personalizadas][instructions-best-practices]
- [Awesome Copilot: coleção de arquivos de instruções][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
