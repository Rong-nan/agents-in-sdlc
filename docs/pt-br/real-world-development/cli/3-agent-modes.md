---
title: "Lição 3 - Modos do agente: Plan e Autopilot"
description: "Use o modo Plan para concordar com uma abordagem, o modo Autopilot para criar a filtragem a partir de uma issue e o modo Interactive para revisar o resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Começamos adicionando um recurso pequeno ao projeto. Porém, alterações maiores exigem um processo mais robusto. Felizmente, o GitHub Copilot CLI foi criado para funcionar com o fluxo já existente em uma organização, garantindo que criemos as coisas certas da maneira certa. Esta é a primeira de várias lições nas quais você seguirá um processo típico de desenvolvimento orientado por agentes: começará usando uma issue para gerar um novo recurso, garantirá que o código seja válido, confirmará que o recurso se comporta como esperado e, por fim, o mesclará ao projeto.

> [!NOTE]
> Você usará a mesma conversa e branch durante todo o fluxo do recurso. Normalmente, haveria branches ou PRs diferentes para os diferentes tipos de arquivo trabalhados, mas usaremos um atalho para manter o foco nos conceitos principais.

Nesta lição, você:

- iniciará uma nova conversa do Copilot a partir de uma GitHub Issue;
- definirá os requisitos no modo Plan;
- implementará o novo recurso no modo Autopilot;
- revisará o código;
- validará manualmente o recurso em um navegador encaminhado.

À medida que continuar este recurso, atualizará as instruções do repositório, personalizará a habilidade existente `quality-checks`, adicionará validação MCP, criará um agente de QA e abrirá a PR do recurso.

## Cenário

O catálogo da Tailspin Toys está crescendo, e os visitantes precisam filtrar os jogos por categoria e editora. A issue do backlog descreve o recurso, mas detalhes como combinações de categorias precisam ser definidos antes da programação. Você usará o modo Plan para resolver essas decisões e, depois, autorizará uma implementação limitada no modo Autopilot.

## Contexto

A introdução de agentes de programação com IA ao fluxo de desenvolvimento não altera os fundamentos. Na prática, eles ficam ainda mais importantes. A maioria das pessoas desenvolvedoras segue um fluxo parecido com este:

1. Começar por uma issue registrada que descreva o trabalho.
2. Criar um plano do que deve ser construído.
3. Criar e revisar o código.
4. Executar testes para validar o código.
5. Validar manualmente o novo recurso.
6. Criar uma solicitação de pull.
7. Depois que o código for revisado e a integração contínua for aprovada, mesclá-lo.

> [!NOTE]
> Os detalhes exatos variam conforme a equipe e a organização, mas a maioria seguirá uma versão do fluxo acima.

Ao manter essa abordagem padrão, você garante que o código gerado por IA atenda aos requisitos e passe pelo mesmo processo de análise que o código escrito manualmente.

## Modos da conversa

O **modo da conversa** controla a autonomia do agente. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar entre os modos:

- **Interactive**: você e o agente trabalham juntos. O agente sugere alterações e aguarda sua entrada antes de continuar.
- **Plan**: o agente cria primeiro um plano e não pode editar arquivos do projeto.
- **Autopilot**: o agente trabalha de forma autônoma, escrevendo código, executando testes e iterando até concluir a tarefa.

Comece no modo Plan, revise o plano e use o modo Autopilot para implementá-lo.

## Comece pela issue

Antes de iniciar o trabalho de filtragem, retorne ao codespace e confirme que o repositório e o terminal estão prontos.

1. Retorne ao codespace. Se estiver parado, reinicie-o antes de continuar.
2. Confirme que a PR de avaliação por estrelas foi mesclada.
3. Se o terminal não estiver aberto, pressione <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
4. Atualize `main` e crie uma branch para o trabalho de filtragem:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicie o Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pressione <kbd>Tab</kbd> duas vezes para abrir a aba **Issues**.
7. Pressione <kbd>A</kbd> para exibir todas as issues.
8. Use as teclas de direção para destacar a issue chamada **Allow users to filter games by category and publisher**.
9. Pressione <kbd>C</kbd> para adicionar a issue ao prompt e retornar à aba **Session**.

Observe que o prompt agora começa com `#7` ou número semelhante. O `#` permite trazer uma issue ou solicitação de pull do GitHub para o contexto.

## Planeje o recurso de filtragem

O planejamento permite definir a abordagem para implementar o recurso ou executar tarefas antes de entregá-las ao Copilot. Para qualquer trabalho complexo, vale reservar um tempo para planejar. Vamos mudar para o modo Plan e pedir ao Copilot que crie o plano.

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar no modo Plan. Confirme que o indicador abaixo do prompt mostra **Plan**.
2. Depois da referência à issue adicionada na etapa anterior, informe:

   ```plaintext
   Create a plan for implementing this feature.
   ```

O Copilot começa a criar o plano: primeiro explora o projeto e depois determina a melhor abordagem.

3. Durante o processo, o Copilot pode fazer perguntas sobre o funcionamento dos filtros. Responda com base nas suas decisões. Não há respostas erradas aqui.
4. Quando o plano estiver concluído, pressione <kbd>Control</kbd>+<kbd>E</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para expandi-lo.
5. Role para cima e para baixo para revisar o plano.
6. Peça ao Copilot que revise qualquer parte que não corresponda às suas decisões.

## Aprove o Autopilot

Com o plano definido e revisado, é hora de implementá-lo. Vamos permitir que o Copilot execute o plano no Autopilot.

O Autopilot permite que o Copilot itere até considerar que a tarefa está concluída.

1. Selecione **Accept plan and build on autopilot (recommended)** ou a opção com rótulo semelhante na versão instalada.
2. Confirme que o indicador abaixo do prompt mostra **Autopilot**.
3. Observe o Copilot percorrer o plano, gerar código e executar testes.

> [!NOTE]
> A aprovação pode iniciar a implementação imediatamente; por isso, revise o plano antes. Se o Copilot informar dependências ausentes ou conflito de porta, resolva o ambiente antes de considerar as verificações concluídas.

## Revise e valide a implementação

Depois de o código ser gerado, ele deve ser revisado antes da fusão, assim como qualquer outro código. Vamos revisar o código e executar o site para confirmar que tudo está correto.

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar no modo Interactive. Confirme que o indicador não mostra mais **Plan** nem **Autopilot**.
2. Digite `/diff` e inspecione a implementação e os testes dos filtros.
3. Compare o resultado com a issue e com suas decisões durante o planejamento.
4. Depois de revisar o código, pressione <kbd>Esc</kbd> para sair da visualização de diff.
5. Revise a saída das verificações do projeto e peça ao Copilot que resolva qualquer falha.

## Explore o novo recurso

O código parece correto — mas será que funciona? Vamos iniciar o aplicativo como antes e abrir o site pela porta encaminhada dos Codespaces.

1. Peça ao Copilot que inicie o aplicativo:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Quando os Codespaces informarem que a porta `4321` está disponível, selecione **Open in Browser**.
3. Teste filtros de categoria, filtros de editora e combinações definidas no plano.
4. Confirme que o comportamento de redefinição e de resultados vazios corresponde à issue e às suas decisões.
5. Retorne ao codespace e peça ao Copilot que interrompa o servidor iniciado.

## Resumo e próximos passos

Você usou diferentes modos de conversa para criar e revisar um recurso. Nesta lição, você:

- iniciou uma nova conversa do Copilot a partir de uma GitHub Issue;
- definiu requisitos no modo Plan;
- implementou o novo recurso no modo Autopilot;
- revisou o código;
- validou manualmente o recurso em um navegador encaminhado.

Em seguida, vamos aprofundar a geração de código e garantir que ela siga práticas documentadas, [usando instruções personalizadas][next-lesson].

## Recursos

- [Autopilot no GitHub Copilot CLI][autopilot]
- [Referência de comandos do Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
