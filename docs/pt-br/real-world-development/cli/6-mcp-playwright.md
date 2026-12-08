---
title: "Lição 6 - Valide a funcionalidade com Playwright MCP"
description: "Inspecione ou configure o Playwright MCP no Copilot CLI e use-o para explorar o recurso de filtragem em um navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como já destacamos, escrever código é apenas parte do trabalho. Precisamos lidar com dados, serviços externos e permitir automações adicionais no Copilot. É aí que entram os servidores MCP. Eles permitem que o Copilot vá além dos recursos integrados ao CLI e tenha acesso a outras ferramentas e serviços.

Nesta lição, você:

- entenderá o que é Model Context Protocol (MCP) e como o Copilot CLI o usa;
- adicionará o servidor MCP do Playwright se ele ainda não estiver disponível;
- pedirá ao agente que controle um navegador e explore o recurso de filtragem.

## Cenário

Embora testes unitários e ponta a ponta sejam importantes, validar atualizações da interface exige interagir com ela. Você deseja permitir que o Copilot use o site como uma pessoa usuária faria, automatizando ainda mais a avaliação das alterações e aumentando a confiança de que elas funcionam como esperado.

## O que é Model Context Protocol (MCP)?

O [Model Context Protocol (MCP)][mcp-blog-post] permite que agentes de IA se comuniquem com ferramentas e serviços externos. Com o MCP, eles podem acessar informações atualizadas e executar ações em seu nome.

Essas ferramentas e recursos são disponibilizados por um servidor MCP, que atua como ponte entre o agente de IA e os serviços externos. Cada servidor MCP representa um conjunto diferente de ferramentas e recursos acessíveis ao agente.

Dois servidores populares são:

- **[Servidor MCP do GitHub][github-mcp]**: oferece acesso a APIs para gerenciar repositórios, issues e solicitações de pull.
- **[Servidor MCP do Playwright][playwright-mcp-server]**: oferece automação de navegador usando Playwright.

Há muitos outros servidores MCP. O GitHub mantém um [registro MCP][mcp-registry] para facilitar sua descoberta e contribuição.

> [!CAUTION]
> Trate servidores MCP como qualquer outra dependência do projeto. Antes de usar um, revise o código-fonte, verifique o fornecedor e considere as implicações de segurança.

## Adicione o servidor MCP do Playwright

Se o servidor MCP do Playwright ainda não estiver disponível, adicione-o para que o Copilot possa interagir com o site como uma pessoa usuária faria.

> [!NOTE]
> Se o Playwright MCP já estiver configurado no Copilot CLI, pule estas etapas e continue na próxima seção.

1. Retorne ao codespace.
2. Abra o diálogo para adicionar um servidor MCP digitando no Copilot CLI:

   ```plaintext
   /mcp add
   ```

3. Em nome, digite `playwright` e pressione <kbd>Tab</kbd>.
4. Confirme o tipo de servidor **STDIO** pressionando <kbd>Enter</kbd> e depois <kbd>Tab</kbd>.
5. Cole o comando a seguir no diálogo **Command**:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. Pressione <kbd>Control</kbd>+<kbd>S</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) para salvar o servidor MCP.
7. Pressione <kbd>Esc</kbd> para sair do diálogo MCP.

## Peça ao Copilot que explore o recurso pelo Playwright

Você já confirmou manualmente que o recurso se comporta como esperado. Agora vamos usar o servidor MCP do Playwright disponível no Copilot para fazer a mesma verificação.

1. Use este prompt para pedir ao Copilot que use o Playwright MCP e valide o recurso:

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> Você não precisa dizer ao Copilot para usar MCP, pois ele normalmente identifica isso sozinho. Porém, como você sabe qual ferramenta deve usar, orientar o agente não é uma má ideia: isso ajuda a manter resultados mais consistentes e evita tokens desnecessários.

2. Observe o Copilot listar as etapas executadas no navegador para confirmar o funcionamento.
3. Leia o relatório e confirme que tudo se comporta como esperado.

O Copilot iniciará o servidor, usará o Playwright para interagir com o site, interromperá o servidor e fornecerá um relatório.

## Resumo e próximos passos

Parabéns: você usou o servidor MCP do Playwright para explorar o recurso em um navegador real pelo Copilot CLI. Em resumo, você:

- aprendeu o que é MCP e como o Copilot CLI o usa;
- adicionou o servidor MCP do Playwright quando ele não estava disponível;
- pediu ao agente que controlasse um navegador e explorasse o recurso de filtragem.

Em seguida, você [criará um agente personalizado de QA][next-lesson] que reúne habilidade e ferramentas de navegador em uma função especializada.

## Recursos

- [O que é MCP e por que todos estão falando sobre isso?][mcp-blog-post]
- [Servidor MCP do Microsoft Playwright][playwright-mcp-server]
- [Adicionar servidores MCP ao Copilot CLI][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
