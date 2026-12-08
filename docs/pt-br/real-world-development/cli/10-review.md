---
title: "Lição 10 - Encerramento e próximos passos"
description: "Recapitule o fluxo do Copilot CLI, duas solicitações de pull, personalizações reutilizáveis e recursos adicionais."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Você usou o GitHub Copilot CLI em um fluxo contínuo da Tailspin Toys. Você:

- preparou um codespace, instalou o Copilot CLI, explorou o projeto e encontrou a issue de filtragem preenchida;
- adicionou avaliações por estrelas, revisou o resultado em um navegador encaminhado e mesclou manualmente sua primeira solicitação de pull;
- começou pela issue de filtragem, definiu a abordagem no modo Plan, criou-a no modo Autopilot e a revisou no modo Interactive;
- orientou o agente com instruções personalizadas, personalizou a habilidade `quality-checks` e a usou para executar testes unitários, lint e verificações de tipos;
- adicionou o servidor Playwright Model Context Protocol (MCP) e o usou para explorar a filtragem em um navegador real;
- criou e selecionou um agente personalizado de garantia de qualidade para avaliar requisitos, cobertura, resultados da habilidade e evidências do navegador;
- revisou a alteração completa de filtragem e autorizou o Agent Merge da PR correspondente;
- explorou comandos de barra para contexto, modelos, compartilhamento e delegação opcional ao cloud agent.

## O que você entregou

O workshop tem dois marcos de PR, cada um em sua própria branch a partir da `main` atualizada:

1. **Avaliações por estrelas:** exibir o `starRating` existente e um estado explícito de não avaliado nos cartões de jogos.
2. **Fluxo de filtragem e qualidade:** implementar a filtragem, atualizar as instruções e aplicá-las ao recurso, personalizar o relatório de `quality-checks`, criar um perfil de QA e incluir os testes associados.

Da fase de planejamento da filtragem até a abertura da PR, você usou a mesma conversa e branch. O trabalho foi reunido em uma única PR para simplificar o workshop.

## Diferentes formas de verificação

Você verificou o código de várias maneiras: testes automatizados, inspeção própria no navegador e exploração do navegador pelo Copilot via MCP. A habilidade `quality-checks` executou testes unitários, lint e verificações de tipos e apresentou os resultados no novo formato. O QA reuniu esses resultados com uma revisão dos requisitos e da cobertura de testes antes da PR.

Os testes adicionados devem fechar lacunas reais; uma execução de QA que não exija novos testes pode estar correta. Revise o código e as evidências antes de autorizar a fusão e atualize evidências afetadas após alterações.

## Melhores práticas

O contexto e as ferramentas fornecidos ao Copilot moldam seu trabalho. Neste workshop, você atualizou instruções, personalizou uma habilidade, criou um perfil de QA e configurou um servidor MCP. Reutilize essas personalizações em conversas e ajuste-as conforme as necessidades da equipe. Instruções definem padrões, habilidades descrevem tarefas repetíveis, agentes personalizados definem funções especialistas e servidores MCP conectam ferramentas externas. Revise as alterações reais e os resultados das ferramentas, não apenas o resumo do agente.

Associe o **modo e o modelo** à tarefa. Use **Plan** para definir uma abordagem antes da construção, **Interactive** para permanecer no controle de alterações focadas e **Autopilot** para tarefas bem delimitadas. Escolha um modelo mais rápido para edições rotineiras e um modelo mais capaz para trabalho complexo.

O contexto continua tão importante quanto a infraestrutura. Descrever claramente *o que* deve ser criado, *por que* e *como* muda significativamente o resultado.

## Mais para explorar

Você percorreu o fluxo principal. Há outros recursos do CLI que valem a pena conhecer:

- `/review`, para pedir ao agente de revisão de código que analise alterações;
- `/rubber-duck`, para discutir um problema e obter outra perspectiva;
- `/fleet`, para orquestrar subtarefas independentes em paralelo;
- `/worktree`, para isolar uma tarefa separada;
- `/delegate`, para enviar uma tarefa ao Copilot cloud agent.

## Próximos passos

A melhor forma de aprimorar o uso de uma ferramenta é continuar usando-a. Use-a em código de produção, em projetos pessoais e naquele aplicativo pequeno que você imagina há anos. Compartilhe seus aprendizados com a equipe e aprenda com ela. E, como sempre, consulte a documentação.

Para ampliar a Tailspin Toys pelo terminal, continue com a série opcional [Foundry Backer Concierge][foundry]. Para comparar outros ambientes, explore o [workshop do VS Code][vscode], o [workshop do GitHub Copilot app][app] ou o [workshop do Copilot cloud agent][cloud].

## Recursos

- [Sobre o GitHub Copilot CLI][about-cli]
- [Referência de comandos do Copilot CLI][cli-reference]
- [Personalizar o Copilot CLI][customize-cli]
- [Gerenciar solicitações de pull com o Copilot CLI][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
