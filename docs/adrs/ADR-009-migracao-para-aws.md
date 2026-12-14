# ADR-009 — Migração da VPS para a AWS (RDS, ElastiCache, aplicação e worker)

- **Status:** Accepted
- **Data:** 2021-06-07

## Contexto

Até 2021, a produção rodava numa única VPS: nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor, com backup diário do banco feito pelo provedor. Em 2021-06-07, Rafael anunciou que a migração para a AWS tinha terminado na sexta-feira anterior: RDS, ElastiCache, aplicação e worker rodando lá, e a VPS desligaria no dia 30 daquele mês. Thiago Fonseca, que tinha começado naquele dia para cuidar de infra, passaria a semana lendo o que havia de infra.

## Decisão

Migrar a produção da VPS para a AWS: banco gerenciado (RDS), Redis gerenciado (ElastiCache) para fila e sessões, e aplicação e worker rodando na AWS. O script de deploy da VPS foi removido.

## Opções consideradas

- **Migrar para a AWS (escolhida):** banco e Redis gerenciados, aplicação e worker na nuvem.
- Nenhuma outra opção foi registrada nas fontes para esta migração.

## Consequências

### Positivas

- Banco e Redis passaram a ser gerenciados, em vez de rodarem na mesma VPS da aplicação.
- A mudança viabilizou os passos seguintes: segunda instância da aplicação atrás de balanceador (2021-08-10), anexos no S3 (ADR-010) e sessão no Redis (ADR-011).

### Negativas

- A migração introduziu dependência da AWS e de seus serviços gerenciados.
- O deploy pela pipeline passou a depender da infraestrutura da AWS.

## Evidências

- Commit `cad4e262aea79e3908d6ed40c086e6c8707fd116` (2021-06-08) — "chore: remove script de deploy da vps".
- Commit `69b2887b6af87ae28086a233c1d35914f7a477fa` (2021-05-11) — "chore: configuração para rodar atrás do load balancer".
- Arquivo: `docker-compose.yml` — serviços `postgres` (PostgreSQL 16) e `redis` (Redis 7.2) no ambiente de desenvolvimento, espelhando RDS e ElastiCache.
- Arquivo: `config/database.php` — conexão PostgreSQL.
- Rastro: `contexto/slack/arquitetura.md` (2021-06-07) — Rafael anunciando o fim da migração e o desligamento da VPS no dia 30.
- Rastro: `docs/postmortems/2022-04-12-deploy-travado.md` — "Postgres gerenciado na AWS (RDS), uma instância" e "Redis gerenciado (ElastiCache) para fila e sessões".

## Needs Input

- **Por que migrar, e por que a AWS?** As fontes registram que a migração aconteceu e o que passou a rodar onde, mas não registram o motivo da migração nem as alternativas avaliadas (ficar na VPS, outro provedor, outro desenho). O que falta saber: o que motivou a saída da VPS e se outros provedores foram considerados.
- **Quando exatamente ocorreu o corte?** O anúncio é de 2021-06-07, dizendo que a migração "terminou na sexta" (2021-06-04). A data desta ADR é a do anúncio, primeiro registro da decisão nas fontes; a data exata do corte não está registrada.
