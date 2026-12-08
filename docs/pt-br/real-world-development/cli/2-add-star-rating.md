---
title: "Lição 2 - Adicionar avaliações por estrelas: uma conquista rápida"
description: "Use o Copilot CLI para fazer uma pequena alteração nos cartões de jogos, revise-a em um navegador encaminhado e mescle-a como sua primeira solicitação de pull."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Agora que você instalou o Copilot CLI e tentou uma conversa, é hora de fazer sua primeira alteração no projeto. Vamos mantê-la pequena: os jogos já têm uma avaliação por estrelas nos dados, mas os cartões de jogos na página inicial ainda não a mostram. Você pedirá ao agente que a apresente, revisará a alteração e mesclará sua primeira solicitação de pull.

Nesta lição, você:

- iniciará uma conversa focada do Copilot em uma branch de recurso;
- pedirá ao agente que faça uma pequena alteração no projeto;
- revisará a alteração com `/diff`;
- executará o aplicativo para confirmar a alteração em um navegador encaminhado;
- abrirá e mesclará sua primeira solicitação de pull.

## Cenário

Cada jogo da Tailspin Toys pode ter uma avaliação por estrelas, que já aparece na página de detalhes. Porém, os cartões de jogos da página inicial mostram apenas o título, a categoria, a editora e a descrição. Como aquecimento, você fará o agente exibir a avaliação existente em cada cartão — uma alteração pequena e independente, perfeita para sua primeira sessão.

## Anatomia de uma conversa

Uma **conversa** é o espaço no qual você trabalha com o Copilot CLI em uma tarefa. Ao contrário do aplicativo Copilot, uma conversa normal no CLI usa o repositório e a branch Git atualmente selecionados no terminal, em vez de criar um worktree dedicado. Conversas salvas permitem retornar à mesma discussão depois, enquanto os arquivos e a branch continuam sendo estado Git comum no disco.

Dentro de uma conversa, você verá três elementos: seus prompts e as respostas do agente, a atividade das ferramentas do agente enquanto ele explora e edita arquivos e as alterações que pode inspecionar com `/diff`.

## Inicie uma conversa e solicite a alteração

Vamos iniciar uma nova conversa para começar a implementar o recurso.

1. Retorne ao codespace.
2. Se o terminal não estiver aberto, pressione <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Caso ainda não tenha iniciado o Copilot, execute:

   ```bash
   copilot --yolo
   ```

4. Certifique-se de que uma nova sessão foi iniciada com o comando `/new` e pressione <kbd>Enter</kbd>.
5. Use o seguinte prompt para solicitar a alteração:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

O Copilot explora o projeto, localiza os arquivos usados para exibir detalhes dos jogos e cria o código necessário. Você acabou de adicionar um novo recurso com o Copilot CLI.

## Revise o diff

Todas as alterações geradas por IA merecem revisão antes da fusão, mesmo as pequenas. Vamos explorar as alterações aqui no Copilot CLI.

1. Digite `/diff` e inspecione todos os arquivos alterados.
2. Confirme que o cartão exibe a avaliação numérica quando ela estiver presente e `No rating yet` quando `starRating` for `null`.
3. Confirme que os testes cobrem os dois estados.
4. Revise os resultados das verificações executadas pelo Copilot e peça que ele corrija qualquer falha.
5. Após concluir a revisão, pressione <kbd>Esc</kbd> para sair da tela de diff.

> [!NOTE]
> Como o Copilot, assim como todas as ferramentas de IA generativa, é probabilístico e não determinístico, o código exato pode variar. Revise o comportamento em vez de esperar uma implementação específica.

## Verifique as alterações

É claro que não devemos apenas ler o código e assumir que ele funciona. Vamos pedir ao Copilot que inicie o site para examinarmos a interface atualizada no navegador encaminhado pelos Codespaces.

1. Peça ao Copilot que inicie o aplicativo:

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Quando os Codespaces informarem que a porta `4321` está disponível, selecione **Open in Browser**.
3. Confirme que os cartões exibem a avaliação de cada jogo em uma escala de cinco.
4. Retorne ao Copilot e peça que ele interrompa o servidor iniciado:

   ```plaintext
   Stop the development server you started.
   ```

## Abra e mescle sua primeira solicitação de pull

O recurso foi criado. Agora é hora de criar uma solicitação de pull para mesclar o novo código ao projeto.

1. Peça ao agente padrão que confirme a alteração:

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. Digite `/pr create`. O Copilot CLI envia o commit existente ao criar a PR e mostra a URL da PR.
3. Abra a PR mantendo <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux) pressionado e selecionando a URL exibida pelo Copilot CLI.
4. Revise os arquivos alterados e as verificações.
5. Quando estiver pronto, selecione **Merge pull request** e confirme a fusão.
6. Retorne ao codespace e saia do Copilot CLI com `/exit`.
7. Atualize sua `main` local:

   ```bash
   git checkout main
   git pull
   ```

## Resumo e próximos passos

Parabéns: você publicou sua primeira alteração usando o GitHub Copilot CLI. Especificamente, você:

- iniciou uma conversa focada do Copilot em uma branch de recurso;
- orientou o agente a fazer uma pequena alteração nos cartões de jogos;
- revisou a alteração com `/diff`;
- executou o aplicativo para confirmar a avaliação por estrelas no navegador encaminhado;
- abriu e mesclou sua primeira solicitação de pull.

Em seguida, você [começará a partir da issue de filtragem e usará os modos Plan e Autopilot][next-lesson] para criar um recurso maior.

## Recursos

- [Sobre o GitHub Copilot CLI][about-copilot-cli]
- [Referência de comandos do Copilot CLI][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
