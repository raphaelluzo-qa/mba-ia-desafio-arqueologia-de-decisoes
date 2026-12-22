# ADR-007 — Interface CanalLembrete e SMS via Twilio

- **Status:** Accepted
- **Data:** 2020-03-10
- **Relates to:** [ADR-006](ADR-006-lembretes-assincronos-fila-redis.md)
- **Amended by:** [ADR-015](ADR-015-whatsapp-canal-principal-com-fallback.md)

## Contexto

Em 2020-03-10, Helena Duarte relatou que seis clínicas diziam a mesma coisa: o paciente não lê e-mail. A Odonto Vila Mariana mediu faltas de 22% em fevereiro. Melhorar o texto ou o horário do e-mail não resolveria, porque o paciente não abria o e-mail. As clínicas pediam SMS e muitas pediam WhatsApp, mas o WhatsApp oficial era burocrático naquele momento.

## Decisão

Criar a interface `CanalLembrete` com `enviar($paciente, $mensagem)`, de modo que o e-mail virasse só uma implementação dela e o SMS fosse outra. O SMS foi implementado com a API do Twilio, provedor externo, sem inventar nada próprio. Por enquanto, um único canal para todo mundo, configurado no `.env`. O WhatsApp ficou preparado: quando viesse, seria só mais uma implementação.

## Opções consideradas

- **Interface de canal + SMS via Twilio (escolhida):** o job não chama o provedor direto; cada canal é uma implementação da interface.
- **Continuar só no e-mail e melhorar texto/horário (descartada):** Marcos Teixeira levantou a hipótese, e Helena e Rafael descartaram — o problema era o paciente não abrir o e-mail, não o horário.
- **WhatsApp já em 2020 (adiado):** burocrático na época; ficou como implementação futura da mesma interface.

## Consequências

### Positivas

- O SMS entrou em produção nas três parceiras em 2020-03-16, e no resto na semana seguinte.
- A interface se pagou em 2023: o WhatsApp entrou como mais uma implementação, com uma cadeia que tenta o WhatsApp e cai para o SMS, quase sem mexer no job — ver ADR-015.

### Negativas

- Custo por SMS (uns centavos por mensagem) e dependência de um provedor externo, com credenciais em produção.
- Um único canal para todas as clínicas, sem escolha por clínica naquele momento.

## Evidências

- Commit `850b301b9730bc3157ab30506e9cbb5809d42bc2` (2020-03-10) — "interface de canal pros lembretes".
- Commit `8aad430050f5c92105c156df9f0f32b597241d66` (2020-03-12) — "canal de sms (twilio)".
- Arquivo: `app/Lembretes/CanalLembrete.php` — interface com `nome()`, `aceita()` e `enviar()`.
- Arquivo: `app/Lembretes/Canais/SmsTwilio.php` — implementação SMS.
- Rastro: `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16) — relato das faltas, decisão da interface e entrada do SMS em produção.
