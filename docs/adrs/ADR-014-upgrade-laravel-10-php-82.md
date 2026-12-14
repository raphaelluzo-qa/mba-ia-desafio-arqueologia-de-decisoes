# ADR-014 — Upgrade para Laravel 10 e PHP 8.2

- **Status:** Accepted
- **Data:** 2023-07-11

## Contexto

Em 2023-07-05, Rafael relatou que o Laravel 10 com PHP 8.2 estava rodando em staging, com os testes passando, e que deixaria alguns dias antes de ir para produção. Beatriz confirmou que a API não mudou nada para fora.

## Decisão

Atualizar o framework para Laravel 10 e a linguagem para PHP 8.2, mantendo a API externa inalterada, e passar a versionar o `composer.lock`.

## Opções consideradas

- **Atualizar para Laravel 10 + PHP 8.2 (escolhida):** upgrade de dependência, sem mudança de comportamento externo.
- Nenhuma outra opção foi registrada nas fontes para este upgrade.

## Consequências

### Positivas

- Framework e linguagem atualizados, com os testes passando em staging antes da produção.
- O `composer.lock` passou a ser versionado, fixando as dependências.
- A API não mudou para fora: o app 3.0, em 2023-08-01, continuava usando `/api/v1`, sem precisar de v2.

### Negativas

- O upgrade exigiu ajustes de tipos de retorno depois dele (commit de 2023-07-13).

## Evidências

- Commit `40d1dc920a67d06ba275319ba5a08b52ea31e078` (2023-07-11) — "chore: upgrade para laravel 10 e php 8.2".
- Commit `9e96e89447e672286b52ab86c09ee7fcbeb11d02` (2023-07-13) — "fix: tipos de retorno depois do upgrade".
- Arquivo: `composer.json` — `"php": "^8.2"`, `"laravel/framework": "^10.10"`.
- Rastro: `contexto/slack/arquitetura.md` (2023-07-05) — Rafael relatando staging e Beatriz confirmando que a API não mudou.

## Needs Input

- **Por que atualizar agora, e por que para o Laravel 10?** As fontes registram que o upgrade foi feito e que os testes passaram, mas não registram o motivo do momento escolhido nem as alternativas avaliadas (ficar no Laravel 9, pular direto para outra versão, adiar). O que falta saber: o que motivou o upgrade em julho de 2023.
