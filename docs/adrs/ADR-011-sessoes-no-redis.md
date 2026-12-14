# ADR-011 — Sessões da aplicação no Redis

- **Status:** Accepted
- **Data:** 2021-08-17
- **Relates to:** [ADR-009](ADR-009-migracao-para-aws.md), [ADR-010](ADR-010-anexos-no-s3-com-url-temporaria.md)

## Contexto

Ao subir uma segunda instância da aplicação atrás do balanceador, o time constatou que a sessão padrão ainda era gravada no disco local de cada servidor. Uma requisição que chegava a uma instância diferente da que autenticou o usuário não encontrava os arquivos da sessão, deslogando a pessoa sem explicação.

## Decisão

Armazenar as sessões do painel no Redis compartilhado pelo ElastiCache, configurando `SESSION_DRIVER=redis` e reutilizando a conexão Redis já usada pela fila e pelo cache.

## Opções consideradas

- **Redis compartilhado (escolhida):** eliminava o estado local sem criar outra infraestrutura, pois o Redis já existia.
- **Manter sessões em arquivo e apenas uma instância (paliativo, aplicado na hora):** preservava o comportamento, mas impedia a escalabilidade horizontal pretendida.

## Consequências

### Positivas

- Qualquer instância da aplicação passou a recuperar a mesma sessão do usuário.
- O Redis já usado pela fila e pelo cache passou a atender também a sessão, sem introduzir outro serviço.
- As duas instâncias puderam voltar ao balanceador em 2021-08-18.

### Negativas

- Uma indisponibilidade do Redis passou a afetar sessões, cache e processamento assíncrono.
- O comportamento de logout e validade da sessão depende do estado e da retenção do Redis.

## Evidências

- Commit `4e96d46f731cf5273a2774d0e6f9f52b987d6af6` (2021-08-17) — "feat: sessões no redis".
- Arquivo: `config/session.php` — driver padrão `redis`.
- Arquivo: `.env.example` — `SESSION_DRIVER=redis`.
- Rastro: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-18) — diagnóstico da sessão em arquivo e decisão de usar a conexão Redis existente.

## Needs Input

- **O Redis já era o melhor store possível para sessão?** Não há registro de avaliação de sessão em banco ou outro mecanismo. O racional disponível documenta apenas a escolha de reaproveitar o Redis já existente.
