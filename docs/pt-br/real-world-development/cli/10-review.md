---
title: "Lição 10 - Encerramento e próximas etapas"
description: "Recapitule o fluxo de trabalho do Copilot CLI, os pull requests e as personalizações reutilizáveis."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Você usou o GitHub Copilot CLI em um fluxo de trabalho contínuo na Tailspin Toys. Você:

- preparou um Codespace, instalou o Copilot CLI, explorou o projeto e encontrou a issue de filtragem do backlog;
- adicionou avaliações por estrelas, revisou o resultado no navegador encaminhado e fez merge manual do primeiro pull request;
- começou pela issue de filtragem, definiu a abordagem no modo Plan, implementou no Autopilot e revisou no modo Interactive;
- orientou o agente com instruções personalizadas, personalizou a skill `quality-checks` e a usou para executar testes unitários, lint e verificações de tipos;
- adicionou o servidor Playwright MCP e o usou para explorar a filtragem em um navegador;
- criou e selecionou um agente de QA personalizado para avaliar requisitos, cobertura, resultados da skill e evidências do navegador;
- revisou a alteração de filtragem completa e autorizou o Agent Merge;
- explorou comandos slash para contexto, modelos, compartilhamento e delegação opcional para a nuvem.

## O que você entregou

O workshop inclui dois marcos de pull request, cada um em sua própria branch criada a partir de `main` atualizada:

1. **Avaliações por estrelas:** exibir o `starRating` existente e um estado explícito para jogos sem avaliação nos cartões.
2. **Filtragem e fluxo de qualidade:** implementar a filtragem, atualizar e aplicar as instruções, personalizar o relatório da skill `quality-checks`, criar um perfil de QA e incluir os testes relacionados.

Desde o planejamento da filtragem até a abertura do pull request, você usou a mesma conversa e branch. O trabalho foi combinado em um único pull request para simplificar o workshop.

## Diferentes tipos de verificação

Você verificou o código com testes automatizados, inspeção manual no navegador e exploração pelo Copilot usando MCP. A skill `quality-checks` executou testes unitários, lint e verificações de tipos em um novo formato de relatório. O QA reuniu os resultados com a revisão dos requisitos e da cobertura de testes.

Os testes adicionados devem preencher lacunas reais; uma execução de QA sem novos testes também pode estar correta. Revise o código e as evidências antes de autorizar o merge e atualize as evidências depois de qualquer alteração.

## Práticas recomendadas

O contexto e as ferramentas fornecidos ao Copilot influenciam o trabalho. Neste workshop, você atualizou instruções, personalizou uma skill, criou um perfil de QA e configurou um servidor MCP. Reutilize essas personalizações em outras conversas e ajuste-as conforme as necessidades da equipe. Instruções definem padrões, skills descrevem tarefas repetíveis, agentes personalizados definem funções especializadas e servidores MCP conectam ferramentas externas. Revise as alterações e os resultados das ferramentas, não apenas o resumo do agente.

Escolha o **modo e o modelo** de acordo com a tarefa. Use **Plan** para avaliar a abordagem, **Interactive** para acompanhar alterações direcionadas e **Autopilot** para tarefas bem delimitadas. Um modelo mais rápido pode atender a edições rotineiras; tarefas complexas podem exigir um modelo mais capaz.

O contexto continua tão importante quanto a infraestrutura. Descrever com clareza *o que* você quer criar, *por que* e *como* influencia significativamente o resultado.

## Mais para explorar

O fluxo principal terminou. Outras funcionalidades do Copilot CLI que você pode explorar:

- `/review` para pedir ao agente de revisão de código que analise as alterações;
- `/rubber-duck` para conversar sobre um problema e obter outra perspectiva;
- `/fleet` para coordenar subtarefas independentes em paralelo;
- `/worktree` para isolar uma tarefa;
- `/delegate` para enviar uma tarefa ao agente na nuvem do Copilot.

## Próximas etapas

A melhor forma de aprender uma ferramenta é continuar usando-a. Experimente com código de produção, projetos pessoais ou um aplicativo que você gostaria de criar. Compartilhe o que aprender com a equipe, aprenda com as experiências dela e consulte a documentação.

Para ampliar o Tailspin Toys pelo terminal, continue com a série opcional [Foundry Backer Concierge][foundry]. Para comparar outros ambientes, explore os workshops de [VS Code][vscode], [aplicativo GitHub Copilot][app] e [agente na nuvem do Copilot][cloud].

## Recursos

- [Sobre o GitHub Copilot CLI][about-cli]
- [Referência de comandos do Copilot CLI][cli-reference]
- [Personalizar o Copilot CLI][customize-cli]
- [Gerenciar pull requests com o Copilot CLI][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
