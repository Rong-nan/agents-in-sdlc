---
title: "Exercício 3 - Teste seu recurso com o servidor MCP do Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Aula anterior: Modo agente][previous-lesson] · [Próxima aula: Agentes personalizados →][next-lesson]

Você acabou de criar o recurso de filtragem no modo agente. Antes de abrir uma solicitação de pull, confirme que ele realmente funciona no navegador. Em vez de navegar pelo aplicativo manualmente, você conectará o **servidor MCP do Playwright** e permitirá que o Copilot controle um navegador real para testar o recurso, publicar a branch e abrir a PR.

Neste exercício, você:

- aprenderá o que é Model Context Protocol (MCP) e como servidores MCP ampliam o Copilot;
- adicionará o servidor MCP do Playwright ao workspace;
- pedirá ao Copilot que use o servidor para testar manualmente a filtragem em um navegador;
- publicará a branch e abrirá uma solicitação de pull.

## O que é Model Context Protocol (MCP)?

O modo agente fica muito mais poderoso quando pode acessar recursos além do editor. O Model Context Protocol (MCP) é o mecanismo usado pelo Copilot para isso: um padrão pelo qual o agente conversa com ferramentas e serviços externos.

![Diagrama mostrando o funcionamento interno do modo agente e sua interação com contexto, LLM e ferramentas, incluindo ferramentas fornecidas por servidores MCP e extensões do VS Code](../../../_images/ex1-mcp-diagram.png)

O [Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) permite que agentes de IA se comuniquem com ferramentas e serviços externos. Com o MCP, eles podem acessar informações atualizadas por meio de recursos e executar ações em seu nome por meio de ferramentas.

Essas ferramentas e recursos são acessados por meio de um servidor MCP, que funciona como ponte entre o agente e os serviços externos. O servidor gerencia a comunicação com ferramentas externas, como APIs existentes ou ferramentas locais como pacotes npm. Cada servidor representa um conjunto diferente de ferramentas e recursos acessíveis ao agente.

Servidores MCP populares incluem:

- **[Servidor MCP do GitHub](https://github.com/github/github-mcp-server)**: permite gerenciar repositórios, issues e solicitações de pull por APIs.
- **[Servidor MCP do Playwright](https://github.com/microsoft/playwright-mcp)**: fornece automação de navegador por meio do Playwright, permitindo navegar em páginas, preencher formulários e selecionar controles.

Há muitos outros servidores MCP. O GitHub mantém um [registro MCP](https://github.com/mcp) para facilitar descoberta e contribuições ao ecossistema.

> [!CAUTION]
> Em relação à segurança, trate servidores MCP como qualquer outra dependência do projeto. Antes de usar um servidor, revise o código-fonte, verifique o fornecedor e considere as implicações de segurança. Use apenas servidores confiáveis e tenha cautela ao conceder acesso a recursos sensíveis ou operações críticas.

## Revise a configuração do MCP

O arquivo `.vscode/mcp.json` configura os servidores MCP disponíveis neste workspace do VS Code.

1. Abra `.vscode/mcp.json` no codespace.
2. Você deverá ver um servidor `github` já configurado:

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

Esta entrada já está configurada no template e permite que o Copilot leia o backlog no exercício anterior. Ela usa o [servidor remoto MCP do GitHub][remote-github-mcp-server]; não há instalação local. O VS Code se conecta por HTTP e você autentica com o GitHub na primeira vez que o Copilot usa uma de suas ferramentas.

## Adicione o servidor MCP do Playwright

Agora você adicionará um segundo servidor. O [servidor MCP do Playwright][playwright-mcp-server] fornece ao Copilot um navegador que ele pode controlar — exatamente o necessário para testar o recurso.

1. Em `.vscode/mcp.json`, adicione uma entrada `playwright` junto a `github`:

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

Ao contrário do servidor remoto `github`, `playwright` é um servidor **local**: o VS Code o inicia com `npx @playwright/mcp@latest`. O sinalizador `--headless` faz o navegador executar sem uma janela visível, requisito dentro de um codespace.

> [!NOTE]
> O projeto Tailspin Toys já usa Playwright para testes ponta a ponta, então o navegador necessário normalmente já está instalado. Se o Copilot informar que falta um navegador, peça que execute `npx playwright install chromium` e tente novamente.

## Inicie e confie no servidor

O VS Code inicia servidores MCP sob demanda — na primeira vez que o Copilot precisar das ferramentas, ele inicia o servidor e pede que você confirme a confiança.

1. Em `.vscode/mcp.json`, uma ação **Start** aparece acima da entrada `playwright`. Selecione-a para iniciar o servidor e confirmar a configuração.
2. Se o VS Code pedir confirmação, revise a configuração e escolha confiar no servidor.

O início manual é opcional. Se você não fizer isso, o VS Code iniciará o servidor e solicitará confiança na primeira vez que o Copilot usar suas ferramentas.

## Teste o recurso de filtragem

O [servidor MCP do Playwright][playwright-mcp-server] fornece ao Copilot um navegador real. Em vez de você clicar no aplicativo para verificar o trabalho, o agente pode abrir uma página, navegar, aplicar filtros e ler o resultado.

Internamente, o servidor usa a [árvore de acessibilidade da página][playwright-mcp-server], não apenas capturas de tela. Assim, o agente usa elementos estruturados e rotulados — botões, links e itens de lista — da mesma forma que uma tecnologia assistiva.

Com o servidor conectado e o aplicativo em execução, peça ao Copilot que teste o recurso:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

O Copilot abrirá o navegador, percorrerá as etapas e reportará os resultados. Compare o resumo com os critérios da issue. Se algo estiver incorreto, faça perguntas de acompanhamento ou envie o código de volta para correção antes de abrir a PR.

> [!NOTE]
> O aplicativo precisa estar em execução em `http://localhost:4321`. Se o servidor de desenvolvimento tiver sido interrompido, reinicie-o antes do prompt. Na primeira utilização, o Playwright pode precisar baixar o navegador; nesse caso, execute `npx playwright install chromium`.

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## Publique a branch e crie uma solicitação de pull

Agora que o recurso foi confirmado, abra uma solicitação de pull para que a equipe revise. Primeiro, publique a branch `filtering-vscode`.

1. Abra o painel **Source Control** no codespace e revise as alterações feitas pelo Copilot.
2. Prepare as alterações selecionando o ícone **+**.
3. Gere uma mensagem de commit usando o botão **Sparkle**.

   ![Captura de tela do painel Source Control mostrando as alterações](../../../_images/ex3-source-control-changes.png)

4. Selecione **Publish** para enviar a branch ao repositório.

## Crie a solicitação de pull

Você pode criar uma PR pelo github.com ou pela CLI, mas, como já está usando o GitHub Copilot, vamos pedir que ele crie a PR.

1. Abra o Copilot Chat e selecione **New Chat**.
2. Confirme que **Agent** está selecionado.
3. Peça ao Copilot que crie a PR:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Selecione **Continue** quando solicitado para permitir que o Copilot reúna informações e execute ações. Na primeira utilização de uma ferramenta do GitHub, autentique-se conforme solicitado.
5. Observe o Copilot localizar a issue correta e criar a PR.
6. Selecione o link criado pelo Copilot para revisar a solicitação de pull, mas **não a mescle ainda**.

## Resumo e próximos passos

Parabéns: neste exercício você:

- aprendeu o que é MCP e como servidores MCP ampliam o Copilot;
- adicionou o servidor MCP do Playwright ao workspace;
- usou o navegador para testar manualmente o recurso antes da entrega;
- publicou a branch e abriu uma solicitação de pull.

Você usou MCP para *testar* um recurso. Em seguida, [crie um agente personalizado][next-lesson] para tarefas focadas como revisão de acessibilidade.

## Recursos

- [O que é MCP e por que todos estão falando sobre isso?][mcp-blog-post]
- [Servidor MCP do Microsoft Playwright][playwright-mcp-server]
- [Servidor MCP do GitHub][github-mcp-server]
- [Registro MCP do GitHub][mcp-registry]
- [Servidores MCP no VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
