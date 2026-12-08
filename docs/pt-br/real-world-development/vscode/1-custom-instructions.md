---
title: "Exercício 1 - Instruções personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Aula anterior: Pré-requisitos][previous-lesson] · [Próxima aula: Modo agente →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Se uma tarefa precisar ser concluída de uma forma específica — ou houver informações que o Copilot deva conhecer — você precisa garantir que esse contexto esteja acessível. Há várias formas de compartilhar contexto específico com o Copilot. Uma das principais são os [arquivos de instruções][instruction-files], que orientam a geração de código.

Neste exercício, você:

- explorará como contexto do projeto, diretrizes de programação e padrões de documentação chegam ao Copilot por meio de instruções personalizadas do repositório e arquivos de instruções com escopo de caminho;
- gerará a primeira fatia de dados para filtragem — um auxiliar de editoras — com as instruções atuais;
- adicionará um novo padrão global em `.github/copilot-instructions.md`;
- executará novamente o mesmo prompt e observará o código gerado adotando o novo padrão;
- confirmará a atualização das instruções e a fatia de filtragem em `main` para que o Copilot use as orientações atualizadas no próximo exercício.

> [!CAUTION]
> O código gerado pode divergir de alguns padrões definidos. O Copilot não é determinístico. O objetivo deste exercício é observar a tendência de mudança após atualizar as instruções, não corresponder exatamente ao exemplo caractere por caractere.

## Arquivos de instruções

### Cenário

Como toda boa equipe de desenvolvimento, a Tailspin Toys possui diretrizes e requisitos para suas práticas. Eles incluem:

- A camada de dados sempre precisa de testes unitários.
- A interface deve usar tema escuro e ter uma aparência moderna.
- A documentação deve ser adicionada ao código na forma de comentários TSDoc.
- Um bloco de comentários deve ser adicionado ao início de cada arquivo explicando o que ele faz.

Ao usar arquivos de instruções, você garantirá que o Copilot tenha as informações corretas para executar as tarefas conforme as práticas destacadas.

### Instruções personalizadas

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot, ajudando-o a entender melhor seu estilo de programação e seus requisitos. Esse recurso pode ajudá-lo a obter sugestões e trechos de código mais relevantes. Você pode especificar convenções de código, bibliotecas e até tipos de comentários. É possível criar instruções para todo o repositório ou para tipos específicos de arquivos.

Há dois tipos de arquivos de instruções:

- `.github/copilot-instructions.md`, enviado ao Copilot em **toda** solicitação feita ao repositório. Este arquivo deve conter informações relevantes ao projeto, como pilha tecnológica, visão geral do que está sendo criado, boas práticas e orientação geral.
- `.github/instructions/*.instructions.md`, criado para tarefas ou tipos de arquivo específicos. Use-os para fornecer diretrizes para linguagens como TypeScript ou Astro, ou tarefas como criar componentes de interface e testes unitários.

> [!NOTE]
> Quando você trabalha no IDE, os arquivos de instruções são usados apenas para geração de código no Copilot Chat — não para preenchimento automático ou sugestões de próxima edição.
>
> O Copilot Chat, o Copilot CLI e o Copilot cloud agent usam arquivos no nível do repositório e arquivos `*.instructions.md` com frontmatter `applyTo` ao gerar código.
>
> Por fim, o Copilot [oferece suporte a instruções em outros formatos][custom-instructions-support], incluindo `AGENTS.md` e `CLAUDE.md`.

### Melhores práticas para gerenciar arquivos de instruções

Uma conversa completa sobre como criar arquivos de instruções está além do escopo deste workshop. Os exemplos fornecidos no projeto mostram uma abordagem representativa:

- mantenha `copilot-instructions.md` concentrado em orientação do projeto, como uma descrição do que está sendo criado, a estrutura do projeto e padrões globais;
- use `*.instructions.md` para instruções específicas de tipos de arquivo ou tarefas;
- use linguagem natural, mantenha a orientação clara e forneça exemplos positivos e negativos.

Não existe uma única forma de criar arquivos de instruções, assim como não existe uma única forma de usar IA. A experimentação ajudará você a descobrir o que funciona melhor no projeto.

> [!TIP]
> Todo projeto que usa GitHub Copilot deve ter uma coleção robusta de arquivos de instruções. Ao explorar os arquivos deste projeto, observe que há instruções para vários tipos de tarefa, incluindo [atualizações de interface][ui-instructions] e [Astro][astro-instructions].
>
> O Copilot também pode ajudar a gerar arquivos de instruções. Cada interface expõe o recurso de forma diferente — por exemplo, **Configure Chat → Generate Agent Instructions** no VS Code ou `/init` no Copilot CLI.
>
> Procura templates ou um ponto de partida? Explore o [awesome-copilot][awesome-copilot], repositório com arquivos de instruções, agentes personalizados e outros recursos.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explore os arquivos de instruções personalizadas deste projeto

Reserve um momento para ler os arquivos fornecidos por este repositório: há um `copilot-instructions.md` central e uma coleção de `*.instructions.md` para várias tarefas. Abra-os no editor ou na interface web do GitHub.

1. Abra `.github/copilot-instructions.md`.
2. Observe a breve descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**. Em **Code standards**, observe a orientação aninhada de **GitHub Actions Workflows**.
3. Abra `.github/instructions` e examine os arquivos. Há instruções para arquivos Astro, camada de dados Drizzle, testes e muito mais.
4. Abra `.github/instructions/unit-tests.instructions.md`. Observe o campo `applyTo` no início: ele define um glob relativo à raiz do repositório. Arquivos de teste TypeScript que correspondam a `**/*.test.ts`, por exemplo, receberão essas instruções.
5. Observe as instruções específicas para criar testes unitários.
6. Por fim, abra `.github/instructions/drizzle.instructions.md` e role até o fim. Observe os links para outros arquivos de instruções e arquivos existentes no projeto. Isso permite dividir conjuntos maiores em arquivos menores e reutilizáveis e direcionar o Copilot a exemplos.

> [!NOTE]
> A seção **Code formatting requirements** em `copilot-instructions.md` documenta os padrões de código do projeto, mas ainda não exige documentação no código. Nas próximas etapas, você adicionará regras para comentários TSDoc e cabeçalhos de comentário.

## Crie uma branch para as alterações

Vamos seguir boas práticas e criar uma branch.

1. Retorne ao codespace usado no exercício anterior.
2. Abra um novo terminal pressionando <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Crie e alterne para uma nova branch:

   ```bash
   git checkout -b custom-instructions
   ```

## Use o Copilot Chat antes de atualizar as instruções

> [!TIP]
> **Abra o Copilot Chat**
>
> Antes de começar, retorne ao codespace, abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa.

Para observar o efeito das instruções personalizadas, envie um prompt com o arquivo de instruções atual. Depois, você o atualizará e enviará o mesmo prompt para comparar o resultado.

1. Feche abas abertas em exercícios anteriores para que o Copilot receba apenas o contexto desejado.
2. Abra `src/lib/publishers.ts` para indicar onde o auxiliar deve ficar.
3. Selecione **Agent** no seletor de agentes da visualização Chat.

   ![Captura de tela mostrando o seletor de agentes na visualização Chat](../../../_images/shared-chat-mode-selector.png)

4. Envie:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. O Copilot explorará o projeto e aplicará atualizações no auxiliar e possivelmente nos testes.
6. Observe que o auxiliar proposto é uma função tipada que recebe `db` como primeiro argumento e retorna um array tipado de editoras. Isso vem das convenções da camada de dados em `.github/instructions/drizzle.instructions.md`.
7. Observe que o código proposto não possui comentários TSDoc nem cabeçalho no nível do arquivo.

> [!CAUTION]
> Como o Copilot é probabilístico, ele pode adicionar comentários de documentação mesmo sem essa instrução. Nesse caso, a melhora de consistência após a atualização das instruções continua sendo o ponto principal.

## Adicione um novo padrão de repositório

1. Abra novamente `.github/copilot-instructions.md`.
2. Localize a seção **Code formatting requirements**, perto da linha 27.
3. Observe que ela documenta padrões de código, mas ainda não tem uma regra de documentação no código.
4. Adicione imediatamente abaixo dos padrões existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

5. Salve `copilot-instructions.md`.

> [!TIP]
> Os arquivos de instruções podem ficar no nível do repositório para orientação global ou como `*.instructions.md` para linguagens, tipos de arquivo e tarefas específicas. O arquivo global é o lugar certo para padrões como a regra de comentários de documentação.

## Execute novamente o prompt

1. No Copilot Chat, selecione **New Chat**.
2. Retorne a `src/lib/publishers.ts` para que o Copilot foque no arquivo correto.
3. Envie o mesmo prompt de antes.
4. Observe que o arquivo começa com um bloco semelhante a:

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. Observe que a função inclui um comentário TSDoc semelhante a:

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Você acabou de orientar o Copilot a seguir um novo padrão e aplicá-lo a código real usado no próximo exercício.

## Confirme e envie as instruções

1. Abra um novo terminal pressionando <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
2. Confira as alterações:

   ```bash
   git status
   ```

3. Prepare e confirme o arquivo de instruções e os arquivos alterados pelo auxiliar:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. Envie a branch:

   ```bash
   git push -u origin custom-instructions
   ```

## Crie e mescle uma solicitação de pull

Com a branch publicada, crie uma solicitação de pull associada à issue de atualização das instruções no backlog. O Copilot pode localizar a issue e criar a PR usando as ferramentas do GitHub já conectadas ao projeto.

> [!NOTE]
> Esta é a primeira atividade em que o Copilot atua no GitHub por você. O template já integra essas ferramentas ao workspace.

1. Abra o Copilot Chat no codespace.
2. Pressione <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) e confirme que **Agent** está selecionado.
3. Peça ao Copilot que encontre a issue e crie a PR:

   ```text
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Revise o comando e permita que o Copilot execute ações no GitHub quando solicitado.
5. Depois que a PR for criada, peça ao Copilot que a mescle e retorne a branch local para `main`:

   ```text
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

6. Permita as ações no GitHub e os comandos no terminal quando solicitado.

## Resumo e próximos passos

Você explorou como o Copilot obtém contexto dos arquivos de instruções e usou o Copilot Chat no VS Code para:

- enviar um prompt de geração de código e observar o resultado com as instruções existentes;
- adicionar um novo padrão global;
- executar novamente o mesmo prompt e observar o código adotando o padrão;
- confirmar a atualização das instruções e a base do auxiliar em `main`.

Em seguida, você colocará essas instruções em prática no [modo agente][next-lesson] enquanto o Copilot adiciona um novo recurso à base de código.

## Recursos

- [Arquivos de instruções para personalizar o GitHub Copilot][instruction-files]
- [Melhores práticas para criar instruções personalizadas][instructions-best-practices]
- [5 dicas para escrever melhores instruções personalizadas][copilot-instructions-five-tips]
- [Instruções personalizadas pessoais][personal-instructions]
- [Awesome Copilot — coleção de arquivos de instruções][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
