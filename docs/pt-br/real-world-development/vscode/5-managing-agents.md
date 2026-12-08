---
title: "Exercício 5 - Monitoramento e gerenciamento de agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Aula anterior: Agentes personalizados][previous-lesson] |
|:--|

Quando o GitHub Copilot é colocado no modo agente, ele trabalha de forma autônoma: explora a base de código, propõe alterações, edita arquivos e executa comandos. Como esse trabalho acontece na máquina em tempo real, o Copilot Chat no VS Code mostra cada chamada de ferramenta e edição de arquivo à medida que ocorre. Você pode revisar diffs, aceitar ou rejeitar alterações individuais e direcionar a conversa com prompts de acompanhamento sem sair do editor.

Neste exercício, você:

- monitorará o trabalho do agente de acessibilidade em tempo real;
- revisará e aceitará as edições propostas;
- direcionará o agente no meio da sessão para adicionar o modo claro junto ao modo de alto contraste.

## Cenário

O agente personalizado de acessibilidade usado no [Exercício 4][previous-lesson] está implementando o modo de alto contraste. Enquanto o trabalho está em andamento, a equipe pediu um recurso adicional: um modo claro para pessoas que consideram o tema padrão muito escuro. Em vez de começar uma conversa do zero, você direcionará a sessão existente para ampliar o trabalho.

## Monitore o progresso do Copilot

A visualização do Copilot Chat mostra cada etapa realizada pelo agente: arquivos explorados, comandos executados e edições propostas. Cada edição aparece em linha no chat com um diff e controles **Keep** / **Undo**.

1. Retorne à visualização do Copilot Chat do Exercício 4.
2. Enquanto o agente trabalha, role o chat e acompanhe cada chamada de ferramenta. Você verá leituras e edições de arquivos e comandos de terminal.
3. Quando o agente propor uma edição:
    - selecione **Keep** para aceitar;
    - selecione **Undo** para desfazer e permitir outra passagem.
4. Abra o indicador **Files changed** no topo do chat para ver todos os arquivos modificados nesta sessão.

> [!NOTE]
> Se uma chamada de ferramenta pedir permissão — por exemplo, para executar um comando no terminal — o agente exibirá um aviso **Allow**. Aprove apenas comandos com os quais você esteja confortável.

5. Aguarde o agente concluir o modo de alto contraste e exibir uma mensagem final resumindo as alterações.

## Direcione o agente para adicionar o modo claro

Agora que o modo de alto contraste está implementado, você ampliará a mesma conversa para adicionar o modo claro. Como continuará na mesma sessão, o agente manterá todo o contexto, incluindo componentes, estilos e padrão de armazenamento local.

1. No campo do Copilot Chat, envie:

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. O agente retomará o trabalho, revisará as alterações já feitas e proporá adições para o modo claro.
3. Revise cada nova edição usando **Keep** ou **Undo**.
4. Se o agente seguir uma direção indesejada — por exemplo, tentar refatorar os controles de forma inadequada — interrompa-o com o botão **Stop** e envie uma mensagem de esclarecimento.

> [!TIP]
> Direcionar uma sessão em andamento é mais rápido do que recomeçar. Use prompts de acompanhamento para ajustar o CSS, corrigir a direção ou ampliar o escopo.

## Revise o conjunto de arquivos alterados

Antes de confirmar o trabalho, faça uma revisão rápida de tudo que o agente alterou.

1. Abra a visualização **Source Control** no VS Code.
2. Revise a lista completa de arquivos alterados. Você deverá ver atualizações em componentes Astro, estilos e testes relacionados.
3. Abra alguns arquivos alterados e examine os diffs. Confirme atributos ARIA, navegação pelo teclado, HTML semântico e persistência via armazenamento local.
4. Quando estiver satisfeito, prepare e confirme as alterações. Elas serão publicadas na [próxima lição][next-lesson].

## Resumo e próximos passos

Você usou o modo agente do Copilot Chat para monitorar e direcionar uma sessão em andamento: revisou cada edição, aceitou ou rejeitou alterações e enviou prompts adicionais sem perder o contexto.

Nesta lição, você explorou:

- monitoramento do trabalho de um agente em tempo real;
- aceitação e rejeição de edições individuais;
- direcionamento de uma sessão com prompts de acompanhamento.

Na [próxima lição][next-lesson], você publicará o trabalho de acessibilidade como solicitação de pull e revisará as alterações produzidas pelo agente personalizado.

## Recursos

- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Uso do modo agente][agent-mode]

---

| [← Aula anterior: Agentes personalizados][previous-lesson] | [Próxima aula: Iteração no trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
