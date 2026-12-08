---
title: "Lição 9 - Comandos de barra no GitHub Copilot CLI"
description: "Explore comandos de barra para gerenciar contexto, selecionar modelos, compartilhar sessões e delegar opcionalmente ao cloud agent."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como qualquer boa ferramenta de CLI, o GitHub Copilot CLI inclui vários comandos de barra para interação. Esses comandos expõem funcionalidades avançadas, informações internas e opções adicionais de configuração. Você já usou comandos como `/diff`, `/mcp`, `/skills`, `/agent` e `/pr`. Vamos explorar alguns outros úteis.

Nesta lição, você:

- usará `/context` e `/compact` para entender como o Copilot gerencia o contexto da conversa;
- usará `/model` para explorar os modelos disponíveis;
- aprenderá como `/share` exporta ou compartilha uma sessão;
- explorará comandos opcionais para trabalho paralelo, worktrees e delegação ao cloud agent.

## Cenário

Você concluiu o fluxo principal no CLI. Agora veremos recursos adicionais: gerenciamento de contexto, troca de modelos, compartilhamento de sessões e, opcionalmente, delegação ao [Copilot cloud agent][about-cloud-agent].

## Explore o contexto do Copilot CLI

Em tarefas maiores ou mais complexas, você pode atingir o limite da janela de contexto do modelo. O Copilot CLI compacta automaticamente a conversa quando necessário, e você pode inspecioná-la ou compactá-la com comandos de barra.

1. Retorne ao codespace e inicie o Copilot CLI na raiz do repositório, caso ainda não esteja aberto.
2. Digite:

   ```plaintext
   /context
   ```

3. Observe o modelo, o uso atual de tokens e como o contexto é dividido entre instruções do sistema, ferramentas, mensagens e espaço livre.
4. Compacte a conversa:

   ```plaintext
   /compact
   ```

5. Digite `/context` novamente e compare o resultado. Pode não haver mudança significativa se a conversa já estiver pequena.

> [!NOTE]
> O Copilot CLI compacta automaticamente o contexto à medida que a janela se ocupa. Use `/compact` quando quiser escolher o momento. Use `/clear` ou `/new` ao mudar para uma tarefa não relacionada e desejar uma conversa limpa.

## Escolha seu modelo

Modelos diferentes têm pontos fortes diferentes, assim como pessoas desenvolvedoras têm preferências diferentes. O Copilot CLI permite listar e selecionar o modelo desejado.

1. Digite:

   ```plaintext
   /model
   ```

2. Explore os modelos disponíveis e as informações de uso.
3. Mantenha o modelo atual, selecione outro ou pressione <kbd>Esc</kbd> para fechar a lista.

## Compartilhe uma sessão

Trabalhar em equipe e compartilhar aprendizados ajuda todos a melhorar o uso das ferramentas de IA. O comando `/share` pode exportar uma sessão para Markdown ou HTML, criar um link compartilhável ou publicar um gist do GitHub.

1. Digite `/help` e revise as opções de `/share` disponíveis na versão instalada.
2. Para compartilhar a sessão, escolha o destino adequado, como `/share file` para exportação local em Markdown.
3. Revise o conteúdo exportado antes de enviá-lo ou publicar. Exportações podem incluir prompts, respostas e detalhes do projeto.

A publicação de um link ou gist é opcional. Não publique conteúdo do repositório ou da conversa que sua equipe não pretenda compartilhar.

## Opcional: escale ou delegue

O workshop principal está concluído. O Copilot CLI também oferece comandos para tarefas maiores:

- `/fleet` pode dividir subtarefas independentes entre subagentes e executá-las em paralelo;
- `/worktree` pode criar um worktree Git isolado para uma tarefa separada;
- `/delegate` pode enviar uma tarefa ao Copilot cloud agent, que trabalha de forma assíncrona e pode abrir uma solicitação de pull.

Esses comandos são opcionais porque podem criar worktrees ou trabalho remoto adicional. Comece uma nova tarefa bem delimitada antes de usá-los e revise o resultado pelo fluxo normal. Se quiser aprofundar o trabalho assíncrono, continue com o [workshop do cloud agent][cloud-workshop].

## Resumo e próximos passos

Os comandos de barra permitem configurar o Copilot CLI, compartilhar sessões e visualizar o que ocorre nos bastidores. Nesta lição, você:

- usou `/context` e `/compact` para entender o gerenciamento de contexto;
- usou `/model` para explorar os modelos disponíveis;
- aprendeu como `/share` exporta ou compartilha uma sessão;
- explorou opções para trabalho paralelo, worktrees e delegação ao cloud agent.

Há mais comandos de barra disponíveis para explorar com o Copilot CLI. Vamos concluir a jornada [revisando o que aprendemos][next-lesson] e planejando próximos passos.

## Recursos

- [Referência de comandos do Copilot CLI][cli-reference]
- [Gerenciamento de contexto no Copilot CLI][context-management]
- [Sobre o Copilot cloud agent][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
