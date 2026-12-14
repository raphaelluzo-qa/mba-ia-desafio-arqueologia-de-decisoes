# ADR-015 — WhatsApp como canal principal dos lembretes, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Relates to:** [ADR-007](ADR-007-interface-canal-lembrete-sms.md)

## Contexto

Desde 2020, o WhatsApp era pedido pelas clínicas, mas era burocrático; o SMS entrou primeiro (ADR-007) e o WhatsApp ficou como implementação futura da interface `CanalLembrete`. Em 2023-09-12, Rafael anunciou que, a partir daquele dia, o WhatsApp era o canal principal dos lembretes em todas as clínicas, com o SMS de fallback. Números do piloto (40 clínicas, julho e agosto de 2023): as faltas caíram de 18% para 11%.

## Decisão

O WhatsApp entrou como mais uma implementação da interface `CanalLembrete`, numa cadeia que tenta o WhatsApp e cai para o SMS. O WhatsApp só vai para paciente com `aceita_whatsapp` marcado; sem aceite, ou se a mensagem falhar, sai SMS como antes. A integração foi direto na Cloud API da Meta: template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete.

## Opções consideradas

- **WhatsApp pela Cloud API da Meta, direto (escolhida):** template aprovado e uma chamada HTTP por lembrete.
- **WhatsApp via BSP (descartada):** dois BSPs foram olhados; cobram por mensagem em cima do que a Meta já cobra, e seria mais um intermediário guardando dado de paciente.
- **Ficar só no SMS (descartada):** o SMS era o 18% do piloto — caro por mensagem e o paciente lê muito menos que WhatsApp.

## Consequências

### Positivas

- Faltas no piloto caíram de 18% para 11%.
- A interface de 2020 se pagou: entrou quase sem mexer no job de envio.
- O aceite fica no cadastro do paciente no painel; no app, entraria na próxima versão.

### Negativas

- Dependência da Cloud API da Meta e de template aprovado.
- O canal principal passou a depender do aceite do paciente (`aceita_whatsapp`), o que exige cadastro atualizado.

## Evidências

- Commit `174d1ba2171ab50deb1b0486cb7c47b5e2623919` (2023-09-05) — "feat: canal de whatsapp pela cloud api".
- Commit `e1dc55ffc4ed867224f84cf2c1d29d423871706f` (2023-09-06) — "feat: opt-in de whatsapp no cadastro do paciente".
- Commit `16d93d2f5ca9cd398f70e06a17c8811a35c29fab` (2023-09-12) — "feat: whatsapp como canal principal com fallback para sms".
- Arquivo: `app/Lembretes/Canais/WhatsAppCloud.php`.
- Arquivo: `app/Lembretes/CanalComFallback.php`.
- Arquivo: `app/Lembretes/CanalLembrete.php`.
- Arquivo: `app/Models/Paciente.php` — campo `aceita_whatsapp`.
- Rastro: `contexto/slack/geral.md` (2023-09-12) — anúncio, números do piloto e discussão BSP x Cloud API direta.
