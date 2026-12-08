---
title: "Exercício 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

Os [agentes personalizados][custom-agents-concept] do GitHub Copilot permitem criar assistentes de IA especializados em tarefas ou áreas específicas do fluxo de desenvolvimento. Ao definir agentes por meio de arquivos Markdown na pasta `.github/agents` do repositório, você fornece ao Copilot instruções focadas, boas práticas, padrões de código e conhecimento específico do domínio. As equipes podem codificar sua experiência em agentes reutilizáveis: um agente de acessibilidade que aplica [WCAG][wcag], um agente de segurança que segue práticas seguras ou um agente de testes que mantém padrões consistentes.

Agentes personalizados são definidos por arquivos Markdown na pasta `.github/agents` do projeto ou globalmente em `~/.copilot/agents`. Cada arquivo possui frontmatter YAML com `name` e `description`, seguidos por um prompt que define o comportamento, a expertise e as instruções do agente.

### Agentes personalizados comparados a habilidades de agentes

Há alguma sobreposição lógica entre agentes personalizados e [habilidades de agentes][agent-skills-concept]. Ambos são definidos principalmente por arquivos Markdown e mostram à IA como executar operações. A separação mais clara é: um **agente personalizado** é o trabalhador e as **habilidades** são ferramentas.

Os agentes personalizados têm sua própria janela de contexto e foram criados para orquestrar habilidades e até outros agentes. Neste laboratório, o agente personalizado de acessibilidade revisa e atualiza o site segundo diretrizes de acessibilidade e pode usar habilidades como uma habilidade de fluxo de PR ou outra que executa e gerencia testes.

> [!NOTE]
> Não existe uma única forma correta de criar um agente personalizado. Como em qualquer atividade de IA, teste e itere para descobrir o que funciona no seu ambiente e cenário.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## Cenário

A Tailspin Toys está comprometida em garantir que sua plataforma seja acessível a todas as pessoas, independentemente de capacidades ou preferências visuais. Comentários recentes indicaram que algumas pessoas consideram o tema escuro atual difícil de ler devido ao contraste insuficiente entre texto e fundo. Para resolver essa questão, a equipe solicitou um modo de alto contraste que possa ser ativado e desativado.

Como a acessibilidade é essencial, você deseja implementar o recurso o mais rapidamente possível. Usará um agente personalizado para gerar a funcionalidade.

Neste exercício, você:

- revisará um agente personalizado de acessibilidade existente;
- usará o agente no Copilot Chat para implementar o modo de alto contraste.

## Revise o agente personalizado de acessibilidade

Um agente personalizado de acessibilidade já foi criado para você. Vamos revisar seu conteúdo para entender como ele orientará o Copilot.

Retorne ao codespace e abra um terminal. Depois, crie uma branch limpa a partir de `main`:

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. Abra `.github/agents/accessibility.md`.
2. Observe o frontmatter YAML com os campos `name` e `description`.

> [!CAUTION]
> Os campos `name` e `description` no frontmatter são obrigatórios para agentes personalizados.

3. Examine as próximas seções, que destacam:
   - principais responsabilidades ao gerar código acessível;
   - melhores práticas de acessibilidade;
   - exemplos de HTML, CSS e JavaScript;
   - armadilhas e erros comuns.

## Use o agente personalizado no Copilot Chat

O VS Code apresenta cada agente definido em `.github/agents` no seletor de agentes na parte inferior da visualização do Copilot Chat. Ao selecionar um agente, a sessão fica limitada às instruções e ferramentas dele.

> [!TIP]
> **Abra o Copilot Chat**
>
> Retorne ao codespace, abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa.

1. Se **Agent** ainda não estiver selecionado no seletor da visualização Chat, selecione-o.

   ![Captura de tela mostrando o seletor de agentes na visualização Chat](../../../_images/shared-chat-mode-selector.png)

2. Abra o seletor de agentes na parte inferior do chat. Por padrão, ele mostra **default**.
3. Selecione **Accessibility agent**.
4. Envie ao agente:

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. O Copilot Chat começará a trabalhar: explorará a base de código, proporá alterações e editará os arquivos do projeto. Cada edição aparecerá em linha no chat com o caminho do arquivo e um diff.
6. À medida que as edições forem feitas, o indicador **Files changed** será atualizado.

> [!NOTE]
> Esse processo pode levar alguns minutos. O Copilot fará alterações reais no repositório, como editar componentes Astro, CSS e testes relacionados.

O trabalho em andamento será revisado e direcionado no próximo exercício.

## Resumo e próximos passos

Esta lição apresentou os [agentes personalizados][custom-agents] do GitHub Copilot, assistentes especializados em tarefas e áreas específicas. Com agentes personalizados, você pode codificar a expertise da equipe em agentes reutilizáveis que orientam o Copilot.

Você explorou:

- como agentes personalizados são definidos;
- como usar um agente personalizado no modo agente do Copilot Chat.

Em seguida, você [monitorará e direcionará o trabalho do agente][next-lesson], revisando as alterações e adicionando um modo claro à mesma sessão.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Criar agentes personalizados no IDE][creating-custom-agents-ide]
- [Agentes personalizados no VS Code][custom-agents-vscode]
- [Configuração de agentes personalizados][custom-agents-config]
- [Agentes personalizados no awesome-copilot][awesome-copilot-agents]

---

| [← Aula anterior: Teste com o servidor MCP do Playwright][previous-lesson] | [Próxima aula: Monitoramento e gerenciamento de agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
