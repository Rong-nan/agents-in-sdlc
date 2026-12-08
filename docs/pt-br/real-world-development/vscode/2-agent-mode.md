---
title: "Exercício 2 - Adicione novas funcionalidades com o modo agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Até pequenas atualizações em um aplicativo normalmente exigem alterações em vários arquivos e operações como a execução de testes. Como pessoa desenvolvedora, o fluxo envolve localizar todos os arquivos necessários, fazer alterações, executar testes, depurar, descobrir que um arquivo ficou de fora, fazer outra atualização... e assim por diante.

É aqui que entra o modo agente do Copilot.

O modo agente foi criado para atuar de forma mais autônoma no IDE. Ele se comporta de modo semelhante ao de uma pessoa desenvolvedora: começa explorando a estrutura existente, realiza as alterações necessárias, executa tarefas como testes e corrige automaticamente erros encontrados. Neste exercício, você verá como usar o modo agente para introduzir novas funcionalidades no site.

> [!NOTE]
> Embora os nomes sejam semelhantes, o modo agente e o cloud agent foram criados para experiências diferentes. O modo agente executa tarefas no IDE, permitindo ciclos rápidos de feedback e interação. O cloud agent foi concebido como um colega de programação assíncrono que trabalha como membro da equipe e interage por meio de issues e solicitações de pull.

Neste exercício, você aprenderá:

- como o modo agente explora o projeto, identifica arquivos relevantes e faz alterações coordenadas;
- como o modo agente implementa novos recursos na interface e na camada de dados;
- como revisar alterações e testes gerados pelo modo agente antes da fusão.

## Cenário

À medida que a lista de jogos cresce, você deseja permitir filtros por categoria e editora. No exercício anterior, você criou um auxiliar de editoras e agora concluirá o trabalho da camada de dados, da interface e dos testes com o modo agente.

## Execute o site da Tailspin Toys

Antes de fazer alterações, vamos explorar o site para entender sua funcionalidade atual.

O site é uma plataforma de financiamento coletivo para jogos de tabuleiro com temática voltada a desenvolvedores. Ele permite listar jogos e exibir detalhes. É um único aplicativo Astro que renderiza as páginas como HTML estático durante a compilação. As páginas consultam diretamente um banco SQLite local no frontmatter por meio do Drizzle ORM — não há API de backend separada nem framework de interface no cliente. Auxiliares reutilizáveis ficam em `src/lib/`, e a interatividade é adicionada por um pequeno `<script>` Astro com APIs DOM padrão.

### Inicie o site

1. Retorne ao codespace. Você deve estar em `main` após o exercício anterior.
2. Abra um novo terminal pressionando <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Crie uma branch para o trabalho de filtragem:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicie o site:

   ```bash
   npm run dev
   ```

   Quando o servidor estiver pronto, aparecerá um endereço semelhante a:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Se uma caixa de diálogo pedir para abrir `http://localhost:4321`, feche-a selecionando **x**.

5. Abra o site mantendo <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux) pressionado e selecionando o endereço `http://localhost:4321` no terminal.

> [!NOTE]
> Em um codespace, selecionar o endereço localhost no terminal redirecionará automaticamente para `https://<nome-do-codespace>-4321.app.github.dev/`. Esse é um túnel privado para o codespace que hospeda o servidor.

### Explore o site

Os recursos principais incluem:

- **Home Page**: exibe jogos com títulos, imagens e descrições.
- **Game Details Page**: ao selecionar um jogo, abre uma página com título, descrição, editora e categoria.

## Explore o backlog com o Copilot

> [!TIP]
> **Abra o Copilot Chat**
>
> Retorne ao codespace, abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa.

A implementação inicial funciona, mas você deseja ampliá-la com novos recursos. Comece revisando o backlog: ao configurar o projeto pelo template, uma lista de issues foi criada automaticamente. Peça ao GitHub Copilot que mostre esses itens.

1. Selecione **Agent** no seletor de agentes da visualização Chat.

   ![Captura de tela mostrando o seletor de agentes na visualização Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecione **Claude Sonnet 4.5** entre os modelos disponíveis.

> [!CAUTION]
> Os autores não indicam preferência por um modelo específico. Claude Sonnet 4.5 foi usado ao criar o workshop e é mencionado nas instruções para tornar as sugestões relativamente consistentes. Como os LLMs são probabilísticos, o resultado pode divergir do mostrado.

> [!NOTE]
> Devido à natureza probabilística dos LLMs, o Copilot pode usar outro comando MCP, mas ainda deverá concluir a tarefa.

3. Peça ao Copilot que liste o backlog:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecione **Continue** para executar o comando que lista todas as issues.
5. Revise a lista gerada.

Observe que o Copilot priorizou os itens com base no que acredita ser mais útil para a pessoa usuária.

## Revise os arquivos de instruções

Antes de iniciar o agente para gerar código, revise o arquivo de instruções que fornecerá contexto ao Copilot. Aproveite o arquivo de [interface (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md), que explica como adicionar funcionalidades ao site.

1. No codespace, navegue até `.github/instructions/ui.instructions.md`.
2. Observe:
   - uma visão geral da arquitetura;
   - princípios de componentes, testabilidade e acessibilidade;
   - links para instruções específicas de Astro, Tailwind CSS e Drizzle.

> [!TIP]
> Arquivos de instruções podem referenciar outros arquivos e arquivos do projeto. Os caminhos são relativos ao arquivo atual, permitindo reutilização e divisão de instruções complexas em partes menores.

## Implemente a funcionalidade de filtragem

Para concluir a filtragem, serão necessárias pelo menos três atualizações:

- adicionar ou ajustar a lógica na camada de dados em `src/lib/`;
- adicionar ou atualizar testes do comportamento;
- atualizar a página de listagem para incluir os controles de filtro.

Os testes precisam passar antes da fusão. O modo agente pode executar essas tarefas.

1. Continue no chat atual ou inicie um novo selecionando **New Chat**.
2. Selecione **Add Context**, **Instructions** e o arquivo `ui`.

   ![Captura de tela mostrando como selecionar o arquivo de instruções da UI](../../../_images/ex3-select-instructions-file.png)

3. Confirme que **Agent** está selecionado.
4. Confirme que **Claude Sonnet 4.5** continua selecionado.
5. Peça ao Copilot que implemente a funcionalidade conforme a issue relacionada:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observe o Copilot explorar o projeto, localizar os auxiliares da camada de dados e da interface e iniciar as alterações e os testes.

   ![Captura de tela mostrando o Copilot explorando arquivos do projeto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> O Copilot pode explorar arquivos, modificar código e executar testes. Isso pode levar alguns minutos. Os botões **Keep** e **Undo** aparecerão no editor. Não é necessário selecioná-los enquanto o trabalho estiver em andamento.

7. Quando solicitado, selecione **Continue** para executar os testes.

   ![Captura de tela mostrando o Copilot perguntando se pode executar testes](../../../_images/ex3-agent-mode-run-tests.png)

8. Pode haver pausas e até falhas temporárias. Isso é normal. O Copilot alternará entre geração de código e testes até concluir sem detectar erros.

   ![Captura de tela mostrando uma sessão completa no modo agente](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Explore o código gerado em busca de problemas.

> [!CAUTION]
> Sempre revise o código gerado pelo Copilot ou por qualquer ferramenta de IA.

10. Retorne ao navegador com o site em execução e teste o novo recurso.
11. Depois de confirmar que tudo funciona e revisar o código, selecione **Keep** no Copilot Chat.

## Resumo e próximos passos

Parabéns: neste exercício você usou o modo agente do GitHub Copilot para adicionar recursos ao site da Tailspin Toys e aprendeu:

- como o modo agente implementa recursos coordenados na interface e na camada de dados;
- como ele explora o projeto e identifica arquivos relevantes;
- como revisar alterações e testes antes da fusão.

Agora, [teste o recurso com o servidor MCP do Playwright][next-lesson] e abra uma solicitação de pull.

### Exploração opcional — implemente paginação

À medida que a lista de jogos cresce, será necessário habilitar paginação. Use as habilidades deste exercício e peça ao Copilot que implemente paginação. Considere as práticas existentes, o tamanho da página e o uso dos arquivos de instruções.

## Recursos

- [Modos ask, edit e agent do Copilot: diferenças e usos][choose-mode]
- [Modo agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
