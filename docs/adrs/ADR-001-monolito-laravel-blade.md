# ADR-001 — Monólito em PHP com Laravel e telas em Blade, sem front-end separado

- **Status:** Accepted
- **Data:** 2019-04-02

## Contexto

O Horalis nasceu como um MVP de três meses para três clínicas parceiras (Clínica Movimento, Odonto Vila Mariana e Clínica Integrar), com prazo inegociável: as parceiras começariam a usar em produção no começo de julho de 2019 e a primeira mensalidade passava a contar em julho. O escopo do MVP era agenda por profissional com bloqueio de horários, cadastro de pacientes, marcação/remarcação/cancelamento pela recepção, lembrete por e-mail e relatório simples de atendimentos do mês. As telas do MVP eram formulários e listagens, sem necessidade de interface muito dinâmica. O time era Rafael Lima (CTO) e Juliana Prado (desenvolvedora), que dominavam PHP e Laravel e já tinham entregue projetos assim.

## Decisão

Construir o Horalis como um monólito em PHP com Laravel, com as telas renderizadas no servidor em Blade, sem front-end separado nem build de JavaScript.

## Opções consideradas

- **Monólito Laravel + Blade (escolhida):** um único projeto, telas no servidor, time já dominava a stack.
- **Back-end em Node com SPA em React:** descartada porque ninguém do time tinha experiência real com essa combinação e o prazo de três meses não comportava a curva de aprendizado nem a manutenção de dois projetos (API + front). Rafael registrou que poderia fazer sentido rever no futuro se houvesse app ou front mais rico, mas não naquele momento.

## Consequências

### Positivas

- O MVP foi entregue no prazo: o projeto inicial foi criado em 2019-04-01 e o MVP entrou no ar para as três parceiras em 2019-07-01.
- Um só projeto para manter, sem build de front-end e sem contrato API/front no MVP.
- Telas de formulários e listagens saíram rápido em Blade.

### Negativas

- Quando o app do paciente surgiu (2021), foi preciso criar uma API dentro do mesmo monólito (`routes/api.php`), em vez de já existir uma separação — ver ADR-008.
- Toda a lógica de apresentação e de domínio vive no mesmo processo, o que acopla mudanças de tela a deploys da aplicação inteira.

## Evidências

- Commit `c5c258bd3a316b8e48b29a39dea2534a5dbe3a39` (2019-04-01) — "projeto inicial (laravel 5.8)".
- Commit `92b00f0e34422d1bbdec3530c7f7677bfaa929cc` (2019-04-01) — "remove frontend do skeleton, vamos de blade puro".
- Commit `4cef92a` (2019-04-08, no histórico) — "login do painel".
- Arquivo: `docs/ARQUITETURA.md` — "É um monólito Laravel (5.8) com as telas renderizadas no servidor em Blade. Não existe front-end separado nem build de JavaScript".
- Rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md` — seção 2, motivos registrados e alternativa descartada.
