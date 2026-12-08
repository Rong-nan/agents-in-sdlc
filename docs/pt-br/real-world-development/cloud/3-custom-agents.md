---
title: "Exercício 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

Os [agentes personalizados][custom-agents-concept] do GitHub Copilot permitem criar assistentes de IA especializados para tarefas ou áreas específicas do fluxo de desenvolvimento. Ao definir agentes por meio de arquivos Markdown na pasta `.github/agents` do repositório, você fornece ao Copilot instruções focadas, boas práticas, padrões de programação e conhecimento específico do domínio para executar determinados tipos de trabalho com mais eficiência. As equipes podem codificar sua experiência em agentes reutilizáveis — um agente de acessibilidade que aplica a conformidade com [WCAG][wcag], um agente de segurança que segue práticas de programação segura ou um agente de testes que mantém padrões consistentes de testes.

Os agentes personalizados são definidos por arquivos Markdown na pasta `.github/agents` do projeto ou globalmente em `~/.copilot/agents`. Cada arquivo possui frontmatter YAML com, no mínimo, `name` e `description`, seguido de um prompt Markdown que define o comportamento, a expertise e as instruções do agente.

### Agentes personalizados comparados a habilidades de agentes

Há alguma sobreposição lógica entre agentes personalizados e [habilidades de agentes][agent-skills-concept]. Ambos são definidos principalmente por arquivos Markdown e informam a uma IA como realizar operações. A forma mais clara de separá-los: um **agente personalizado** é o trabalhador, e as **habilidades** são suas ferramentas.

Os agentes personalizados possuem sua própria janela de contexto e foram criados para orquestrar habilidades — e até outros agentes — durante o trabalho. Neste laboratório, o agente personalizado de acessibilidade revisa e atualiza o site de acordo com as diretrizes de acessibilidade; para isso, ele pode chamar habilidades como uma habilidade de fluxo de pull request ou outra que executa e gerencia testes.

> [!NOTE]
> Não existe uma única forma “correta” de criar um agente personalizado. Como em qualquer atividade de IA, teste e itere para descobrir o que funciona nos seus ambientes e cenários.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

Você explorará os seguintes aspectos dos agentes personalizados:

- como os agentes personalizados são definidos;
- como atribuir uma tarefa a um agente personalizado.

## Cenário

A Tailspin Toys está comprometida em garantir que sua plataforma de financiamento coletivo seja acessível a todas as pessoas, independentemente de capacidades ou preferências visuais. Comentários recentes de usuários destacaram que algumas pessoas consideram difícil ler o tema escuro atual devido ao contraste insuficiente entre texto e fundo. Para resolver essa questão de acessibilidade, a equipe de design solicitou a implementação de um modo de alto contraste que possa ser ativado e desativado.

Como a acessibilidade é essencial, você deseja garantir que esse recurso seja implementado o mais rápido possível. Usará um agente personalizado para gerar a funcionalidade.

## Revisão do agente personalizado de acessibilidade

Já existe um agente personalizado de acessibilidade criado para você. Vamos revisar seu conteúdo para entender como ele orientará o Copilot.

Retorne ao seu codespace e revise o arquivo do agente personalizado de acessibilidade:

1. Abra `.github/agents/accessibility.md`.
2. Observe o frontmatter YAML com os campos `name` e `description`.

> [!CAUTION]
> Os campos `name` e `description` no frontmatter são obrigatórios para agentes personalizados.

3. Em seguida, examine e revise as próximas seções, que destacam:
   - principais responsabilidades ao gerar código para um site acessível;
   - melhores práticas de acessibilidade;
   - exemplos de código em HTML, CSS e JavaScript;
   - uma lista de armadilhas e erros comuns.

## Crie e atribua uma issue

O Mission Control é o local central para trabalhar com todos os agentes do seu ambiente. Você pode atribuir tarefas ao Copilot cloud agent, monitorar tarefas e até redirecioná-las e fornecer orientações adicionais. Vamos começar atribuindo uma tarefa para criar o modo de alto contraste ao Copilot.

1. Navegue até seu repositório.
2. Selecione a aba **Issues**.
3. Selecione **New issue** para abrir o diálogo da nova issue.
4. Selecione **Blank issue** para criar a nova issue.
5. Defina o **Title** como `Add high contrast mode to website`.
6. Defina o **Description** como:

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. Selecione **Create** para criar a issue.
8. No lado direito, selecione **Assign to Copilot** para abrir o diálogo de atribuição.
9. Selecione **Accessibility agent** na lista de agentes personalizados.

    ![Captura de tela da atribuição no cloud agent, com o agente personalizado e o agente de acessibilidade destacados](../../../_images/ex5-select-custom-agent.png)

10. Selecione **Assign**.
11. O Copilot começa a trabalhar na tarefa em segundo plano.

## Resumo e próximos passos

Esta lição apresentou os [agentes personalizados][custom-agents] do GitHub Copilot, assistentes de IA especializados em tarefas e áreas específicas. Com agentes personalizados, você pode codificar a experiência e os padrões da equipe em agentes reutilizáveis que orientam o Copilot para executar determinados tipos de trabalho com mais eficiência.

Você explorou estes conceitos:

- como os agentes personalizados são definidos;
- como atribuir uma tarefa a um agente personalizado.

Com o Copilot trabalhando na implementação do modo de alto contraste, podemos agora voltar nossa atenção ao [monitoramento e à direção da sessão do agente][next-lesson] pelo Mission Control.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Preparação para usar agentes personalizados em sua organização][org-custom-agents]
- [Preparação para usar agentes personalizados em sua empresa][enterprise-custom-agents]

---

| [← Aula anterior: GitHub Copilot cloud agent][previous-lesson] | [Próxima aula: Monitoramento e gerenciamento de agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
