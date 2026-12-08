---
title: "Lição 7 - Crie e use um agente de QA"
description: "Crie um agente personalizado de QA que combine requisitos da issue, a habilidade quality-checks e o Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Você usou a habilidade `quality-checks` para executar verificações automatizadas e o Playwright MCP para observar a experiência de filtragem no navegador. Agora reunirá esses recursos em um agente personalizado com um processo de QA claramente definido.

Nesta lição, você:

- entenderá como um agente personalizado trabalha com instruções, habilidades e ferramentas MCP;
- criará e inspecionará um perfil reutilizável de garantia de qualidade;
- selecionará o agente de QA e revisará suas conclusões em relação à issue de filtragem.

## Cenário

A Tailspin Toys deseja uma revisão consistente dos requisitos, da qualidade do código, das verificações automatizadas, da cobertura de testes e do comportamento no navegador antes de abrir uma solicitação de pull. Um agente personalizado pode coordenar esse processo e fornecer um relatório reutilizável.

## O que é um agente personalizado?

Um agente personalizado é uma versão especializada do Copilot definida em um perfil Markdown. O perfil descreve o propósito, as instruções e as ferramentas disponíveis do agente. Neste workshop, você definirá uma função de QA em `.github/agents/qa.agent.md` e a selecionará no Copilot CLI.

As personalizações usadas têm funções diferentes. As instruções do repositório descrevem os padrões da equipe. A habilidade `quality-checks` agrupa verificações repetíveis. O Playwright MCP fornece ferramentas de navegador. O perfil de QA orienta o Copilot a usar esses recursos para avaliar requisitos e reportar conclusões. Ele não substitui os recursos nem exige outra conversa.

## Crie o perfil de QA

Antes de abrir a PR do recurso, você pedirá ao Copilot que crie um perfil reutilizável de QA. Esse perfil definirá tanto as verificações realizadas quanto os limites que o agente deve respeitar.

1. Retorne ao codespace e confirme que a conversa de filtragem está no modo Interactive.
2. Peça ao agente padrão que crie o novo agente personalizado:

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Inspecione o perfil

Antes de usar o agente, revise o perfil para confirmar que o Copilot capturou o fluxo de QA e os limites pretendidos. Isso impede que um agente incompleto ou amplo demais altere o recurso quando você deseja apenas verificá-lo.

1. Digite `/diff` e abra `.github/agents/qa.agent.md`.
2. Leia o frontmatter. O campo `description` é obrigatório; `name` é opcional, mas incluí-lo dá ao agente um nome de exibição claro.
3. Leia as instruções do perfil e confirme que o QA começa pelos requisitos, segue as instruções do repositório, executa a habilidade `quality-checks` e usa o Playwright MCP.
4. Confirme que o QA reporta evidências, solicita autorização antes de alterar código de implementação e não confirma alterações nem abre solicitações de pull.
5. Se o perfil gerado não cobrir alguma responsabilidade ou limite, peça ao agente padrão que revise-o antes de continuar.

## Execute o QA contra a issue

O Copilot CLI carrega os agentes do projeto quando uma conversa começa. Retome a mesma conversa de filtragem após criar o perfil e selecione o QA para usar a issue e as decisões de planejamento já presentes no contexto.

1. Ative o agente com:

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> Como você acabou de criar o agente, talvez ele ainda não apareça na lista disponível. Ele está presente, e o comando acima o ativará.

2. Use este prompt para pedir ao agente de QA que revise o recurso:

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. O agente de QA começa a trabalhar.
4. Leia o relatório fornecido ao terminar.

## Resumo e próximos passos

Você adicionou uma função especializada reutilizável ao fluxo e revisou seu trabalho. Nesta lição, você:

- entendeu como um agente personalizado trabalha com instruções, habilidades e ferramentas MCP;
- criou e inspecionou um perfil reutilizável de garantia de qualidade;
- selecionou o agente de QA e revisou suas conclusões contra a issue de filtragem.

Agora você tem implementação, atualização da habilidade, perfil de QA, testes e relatório de verificação prontos para revisão. Em seguida, [reunirá tudo em uma PR de recurso e usará o Agent Merge][next-lesson].

## Recursos

- [Criar agentes personalizados para o Copilot CLI][create-agents]
- [Configuração de agente personalizado][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
