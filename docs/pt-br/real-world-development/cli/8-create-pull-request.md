---
title: "Lição 8 - Crie e mescle a PR do recurso"
description: "Revise a filtragem, instruções, atualização da habilidade, perfil de QA e testes juntos, depois crie uma PR e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Sua implementação de filtragem, atualizações das instruções, atualização da habilidade, perfil de garantia de qualidade e testes estão salvos em uma branch. É hora de revisá-los juntos e abrir uma solicitação de pull. Você mesclou a solicitação de avaliação por estrelas manualmente; desta vez, permitirá que o **Agent Merge** gerencie o processo.

> [!NOTE]
> Normalmente, separaríamos o recurso, as atualizações de instruções, a atualização da habilidade e o agente de QA em várias PRs. Para otimizar o workshop, mantivemos todo o fluxo de filtragem e qualidade em uma conversa e branch, e todo o trabalho será incluído nesta PR.

Nesta lição, você:

- entenderá o que é Agent Merge e como ele automatiza o ciclo de vida da fusão;
- inspecionará a alteração completa do recurso e as evidências de verificação;
- criará a PR de filtragem;
- habilitará o Agent Merge somente depois da revisão e confirmará a fusão da PR.

## Cenário

Ao longo do fluxo de filtragem, você usou o Copilot para planejar, implementar e verificar um recurso. Agora a Tailspin Toys deseja automatizar o trabalho restante da PR sem retirar de você a autorização da fusão.

## Introdução ao Agent Merge

O **Agent Merge** automatiza o trabalho necessário para concluir uma solicitação de pull. Ao habilitá-lo, o Copilot resolve bloqueios da PR — corrige verificações de integração contínua com falha, responde a comentários de revisão e faz rebase quando necessário — e depois habilita a fusão automática do GitHub quando permitida pelo repositório.

Até agora, você mesmo selecionou **Merge pull request**. O Agent Merge pode assumir essa responsabilidade. Revise o trabalho e confirme que ele está pronto antes de habilitar o recurso.

## Use o Agent Merge para gerenciar a PR

Com todo o código criado, vamos revisá-lo, criar a PR e permitir que o Agent Merge gerencie o restante.

1. Retorne ao codespace.
2. Abra o diálogo de agentes digitando `/agent`.
3. Selecione **Default** na lista e pressione <kbd>Enter</kbd>.
4. Crie uma nova PR com `/pr create`.
5. Ative o Agent Merge com `/pr agentmerge`.
6. O Copilot acompanhará o processo de integração contínua da PR. Quando tudo passar, ele realizará a fusão.
7. Confirme que apareceu uma mensagem semelhante a “PR #14 was squash-merged successfully.”

> [!IMPORTANT]
> O Agent Merge não contorna aprovações obrigatórias, proteções de branch, filas de fusão, configurações do repositório ou permissões ausentes. Se ele estiver bloqueado, leia o motivo informado e conclua manualmente a fusão revisada quando seu repositório permitir.

## Resumo e próximos passos

Você automatizou várias partes do processo de desenvolvimento, incluindo a geração e validação de código e agora o processo de solicitação de pull. Nesta lição, você:

- aprendeu o que é Agent Merge e como ele automatiza o ciclo de vida da fusão;
- inspecionou a alteração completa do recurso e as evidências de verificação;
- criou a PR de filtragem;
- habilitou o Agent Merge somente após a revisão e confirmou a fusão.

Em seguida, você [explorará outros comandos de barra úteis do Copilot CLI][next-lesson] para contexto, modelos, compartilhamento e delegação opcional à nuvem.

## Recursos

- [Gerenciar solicitações de pull com o Copilot CLI][manage-prs]
- [Referência de comandos do Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
