# ADR-004 — Lembrete por e-mail enviado de forma síncrona pelo comando agendado

- **Status:** Superseded
- **Data:** 2019-06-04
- **Superseded by:** [ADR-006](ADR-006-lembretes-assincronos-fila-redis.md)

## Contexto

O MVP precisava lembrar o paciente da consulta por e-mail, com até 24 horas de antecedência. No kickoff, o envio ficou com Juliana Prado: um comando agendado no cron. Eram três clínicas parceiras e o volume era pequeno.

## Decisão

O comando `lembretes:enviar`, agendado para rodar a cada 10 minutos (`app/Console/Kernel.php`), passa por todas as clínicas, busca os agendamentos das próximas 24 horas que ainda não tiveram lembrete, envia o e-mail na hora, de forma síncrona, pelo SMTP configurado no `.env`, e grava `lembrete_enviado_em`.

## Opções consideradas

- **Envio síncrono dentro do comando (escolhida):** simples, sem infraestrutura nova; suficiente para três clínicas.
- Nenhuma outra opção foi registrada nas fontes para este momento. O envio assíncrono só foi avaliado em 2020, quando o modelo síncrono quebrou — ver ADR-006.

## Consequências

### Positivas

- Entregue rápido no MVP, sem fila, worker ou serviço novo.
- Com três clínicas, o comando rodava em cerca de 20 segundos.

### Negativas

- O tempo do comando crescia com o número de clínicas e de agendamentos: em 2020-02-11 o comando levou 14 minutos, mais que o intervalo de 10 minutos do cron, e a execução seguinte começava antes da anterior acabar, pegando os mesmos agendamentos — pacientes receberam o lembrete duas ou três vezes.
- Uma conexão SMTP por e-mail, lenta à tarde na VPS, piorava o tempo total.

## Evidências

- Commit `2187466d07265a1f018c23af82235832e0d99297` (2019-06-04) — "lembrete de consulta por email".
- Arquivo: `docs/ARQUITETURA.md` — seção "Lembretes".
- Rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md` — seção 2, "Lembretes: comando agendado no cron (detalhes com a Juliana)".
- Rastro: `contexto/slack/arquitetura.md` (2020-02-11) — Marcos Teixeira relatando a duplicação e Juliana confirmando que o comando rodava em 20 segundos com três clínicas.

## Needs Input

- **Por que 24 horas de antecedência e por que e-mail, e não outro canal?** As fontes registram o que foi feito, mas não registram quem definiu a janela de 24 horas nem se outro canal foi avaliado no MVP. O que falta saber: a origem da regra das 24 horas.
