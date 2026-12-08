---
title: "Exercício 0: Pré-requisitos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de iniciar os exercícios do VS Code, prepare tudo necessário. Você criará sua própria cópia do repositório Tailspin Toys, iniciará um [codespace][codespaces] para trabalhar e confirmará que o GitHub Copilot Chat está funcionando no editor.

## Configuração do repositório do laboratório

Para criar uma cópia do repositório que contém o código que você desenvolverá, crie uma instância a partir do [template][template-repository]. A nova instância conterá todos os arquivos necessários para o laboratório e será usada ao concluir os exercícios.

1. Em uma nova janela do navegador, navegue até o [template da Tailspin Toys][tailspin-template].
2. Crie sua própria cópia do repositório selecionando o botão **Use this template** na página do repositório do laboratório. Depois, selecione **Create a new repository**.

    ![Botão Use this template](../../../_images/ex0-use-template.png)

3. Se estiver concluindo o workshop como parte de um evento conduzido pelo GitHub ou pela Microsoft, siga as instruções dos mentores. Caso contrário, crie o repositório em uma organização na qual tenha acesso ao GitHub Copilot.

    ![Configurações do repositório criado a partir do template](../../../_images/ex0-repository-settings.png)

4. Anote o caminho do repositório criado (**organization-or-user-name/repository-name**), pois você o usará posteriormente no laboratório.

> [!NOTE]
> **Seu backlog está pronto**
>
> Ao criar seu repositório a partir do template, um backlog de GitHub Issues será criado automaticamente. Você trabalhará com essas issues durante todo o workshop — não precisará criar nenhuma manualmente.

## Criação de um codespace

Em seguida, use um codespace para concluir os exercícios do laboratório.

O [GitHub Codespaces][codespaces] é um ambiente de desenvolvimento baseado em nuvem que permite escrever, executar e depurar código diretamente no navegador. Ele oferece um IDE completo com suporte a várias linguagens de programação, extensões e ferramentas.

1. Navegue até o repositório recém-criado.
2. Selecione o botão verde **Code**.

    ![Selecione o botão Code](../../../_images/ex0-code-button.png)

3. Selecione a aba **Codespaces** e o botão **+** para criar um novo Codespace.

    ![Crie um novo codespace](../../../_images/ex0-create-codespace.png)

A criação do codespace levará alguns minutos, mas ainda será muito mais rápida do que instalar manualmente todos os serviços. Aproveite esse tempo para explorar outros recursos do GitHub Copilot.

> [!CAUTION]
> Você retornará ao codespace em um exercício futuro. Por enquanto, deixe-o aberto em uma aba do navegador.

> [!NOTE]
> Este workshop foi criado para executar em um codespace ou em um [dev container][dev-containers] local. Ambos garantem que o ambiente tenha todos os pré-requisitos necessários para uma experiência tranquila. Se preferir executar localmente, abra o repositório clonado no VS Code e selecione **Reopen in Container** quando solicitado — o VS Code criará o mesmo dev container usado pelo codespace.

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## Uso do GitHub Copilot Chat e do modo agente

Para acessar o modo agente do GitHub Copilot Chat, a extensão GitHub Copilot Chat precisa estar instalada no IDE. Isso já deve ser verdadeiro ao usar um GitHub Codespace.

> [!TIP]
> Se a extensão GitHub Copilot Chat não estiver instalada, você pode [instalá-la no Visual Studio Code Marketplace][copilot-chat-extension]. Outra opção é abrir a visualização de Extensões no Visual Studio Code, pesquisar por **GitHub Copilot Chat** e selecionar **Install**.

Depois de instalar a extensão, talvez seja necessário autenticar sua conta do GitHub para habilitá-la.

1. Retorne ao codespace.
2. Se não visualizar o Copilot Chat no lado direito do editor, selecione o ícone **Copilot Chat** na parte superior do codespace.
3. Digite uma mensagem como “Hello world” na janela do Copilot Chat e pressione Enter. Isso deve ativar o Copilot Chat.
4. Se não estiver autenticado, siga as instruções para entrar na sua conta do GitHub.

    ![Exemplo de aviso de autenticação do Copilot Chat](../../../_images/ex1-copilot-authentication.png)

5. Após a autenticação, a janela do Copilot Chat deve aparecer.

## Resumo

Parabéns: você criou uma cópia do repositório do laboratório e iniciou o codespace que usará ao começar a escrever código.

## Próximo passo

Vamos começar a colocar o Copilot para trabalhar. Continue para o [Exercício 1 - Instruções personalizadas][next-lesson], onde ensinará ao Copilot as convenções do projeto.

## Recursos

- [Visão geral do GitHub Codespaces][codespaces]
- [Criar um repositório a partir de um template][template-repository]
- [Introdução ao Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
