# ADR-006 — Lembretes assíncronos com fila Redis e worker dedicado

- **Status:** Accepted
- **Data:** 2020-02-12
- **Supersedes:** [ADR-004](ADR-004-lembrete-sincrono-por-email.md)

## Contexto

Em 2020-02-11, a Clínica Movimento relatou que pacientes recebiam o lembrete duas vezes, às vezes três. O `lembretes:enviar` tinha levado 14 minutos na véspera, mais que o intervalo de 10 minutos do cron, e a execução seguinte começava antes da anterior acabar, pegando os mesmos agendamentos. O envio era síncrono, uma conexão SMTP por e-mail, e o SMTP da VPS ficava lento à tarde.

## Decisão

Tirar o envio de dentro do comando: o comando virou `lembretes:enfileirar`, que só seleciona o que tem que sair e despacha um job por lembrete, e o envio passou a ser feito por um worker dedicado. A fila escolhida foi o Redis, com o job `EnviarLembreteAgendamento` na fila `notificacoes`, separada da `default`. O agendamento ganhou `withoutOverlapping` junto, e um lock no cache por agendamento evita despachar o mesmo lembrete duas vezes se o worker atrasar. O worker roda num contêiner separado, com supervisor reiniciando se cair.

## Opções consideradas

- **Fila com driver database (descartada):** a mais fácil, sem subir nada novo, só a tabela `jobs`. Rafael descartou: o worker ficaria fazendo polling e lock na tabela `jobs` o tempo todo, pesando no Postgres, que já ficava apertado na VPS à tarde, e ainda havia a dúvida de em qual schema a tabela ficaria.
- **Fila com SQS (descartada):** o time nem estava na AWS; Rafael não quis abrir conta na AWS só para ter fila, com revisão se um dia fossem para lá.
- **Fila com Redis (escolhida):** subir um contêiner de Redis na VPS e rodar o worker num contêiner separado; o Laravel já tinha tudo pronto para isso.

## Consequências

### Positivas

- O `enfileirar` passou a rodar em 3 segundos, contra 14 minutos do comando síncrono.
- Nenhuma reclamação de lembrete duplicado desde o dia seguinte à entrada em produção (2020-02-17/18).
- A fila separou a seleção do envio, o que permitiu, depois, trocar o canal de envio sem mexer no job — ver ADR-007 e ADR-015.

### Negativas

- Mais um serviço para operar: Redis, worker e supervisor.
- Foi preciso um lock no cache por agendamento para não despachar o mesmo lembrete duas vezes.

## Evidências

- Commit `e4cf1d529e4d30ee85d420fffeab644f8dae13a1` (2020-02-12) — "redis e worker no docker-compose".
- Commit `2fb26b9ebbc342e65fed1f6393d6ac6b0b666f3d` (2020-02-13) — "job de envio do lembrete".
- Commit `d79772dcc23b7b2158cfb6e051cba7285b812311` (2020-02-17) — "lembretes:enviar vira lembretes:enfileirar".
- Arquivo: `app/Jobs/EnviarLembreteAgendamento.php` — job na fila `notificacoes`, com `$tries`, `$timeout` e `$backoff` (ajustados depois, em 2024).
- Arquivo: `app/Console/Kernel.php` — `lembretes:enfileirar` a cada 10 minutos com `withoutOverlapping`.
- Arquivo: `config/queue.php` — conexão padrão `redis`, `retry_after` 90.
- Rastro: `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18) — relato do problema, avaliação das três opções e confirmação do resultado.
