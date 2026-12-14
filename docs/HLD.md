# HLD — Horalis (estado atual, HEAD)

Retrato da Horalis como ela está no HEAD do repositório, conferido no código. Nada do que deixou de existir aparece aqui como atual. As escolhas com ADR vigente linkam para ela.

## Objetivo técnico

O Horalis é um SaaS de agendamento para clínicas, no ar desde 2019, hoje com centenas de clínicas ativas (900 clínicas ativas em 2025-02-03, segundo o Slack #geral). Ele oferece: painel para a recepção e os profissionais marcarem consultas, uma API para o app do paciente e lembretes automáticos de consulta. O objetivo técnico do sistema, hoje, é sustentar muitas clínicas num único monólito, com isolamento de dados entre clínicas, sem que o deploy dependa do número de clínicas.

## Arquitetura geral

Monólito em PHP 8.2 com Laravel 10, com as telas renderizadas no servidor em Blade e uma API REST versionada no mesmo processo — [ADR-001](adrs/ADR-001-monolito-laravel-blade.md), [ADR-008](adrs/ADR-008-api-v1-sanctum.md) e [ADR-014](adrs/ADR-014-upgrade-laravel-10-php-82.md).

```
recepção/profissional (navegador) ─┐
paciente → app mobile (externo) ───┼─> nginx ─> PHP-FPM (Laravel)
                                  │               ├─> painel Blade
                                  │               └─> API /api/v1
                                  │
scheduler (Artisan) ─> Redis ─> worker (Laravel) ─> Twilio / Meta Cloud API
                                  │
                         PostgreSQL │ Redis │ S3 │ Sentry
                             dados   fila,
                                    sessão e
                                    cache
```

Em desenvolvimento, o `docker-compose.yml` sobe nginx, app, worker, scheduler, PostgreSQL, Redis e s3mock. Em produção, segundo o postmortem de 2022 e os rastros, o banco é um RDS, o Redis é um ElastiCache, há duas instâncias da aplicação atrás de um balanceador e um contêiner de worker para as filas — [ADR-009](adrs/ADR-009-migracao-para-aws.md).

## Componentes

| Componente | O que faz | Onde está |
|---|---|---|
| Painel Blade | Telas da recepção e dos profissionais: agenda, pacientes, profissionais, serviços, disponibilidades, bloqueios, anexos, lista de espera, relatórios | `resources/views`, `routes/web.php`, `app/Http/Controllers` |
| API v1 | App do paciente: login por token, horários livres, agendamentos, cancelamento | `routes/api.php`, `app/Http/Controllers/Api/V1` |
| Agenda / Disponibilidade | Regras de horários livres, bloqueios e sobreposição de agendamentos | `app/Agenda/Disponibilidade.php`, `app/Models/Agendamento.php`, `app/Models/Disponibilidade.php`, `app/Models/Bloqueio.php` |
| Tenancy | Escopo global por clínica e identificação do tenant por requisição | `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php` — [ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md) |
| Lembretes | Seleção de agendamentos, enfileiramento e envio por canal | `app/Console/Commands` (`lembretes:enfileirar`), `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/` — [ADR-006](adrs/ADR-006-lembretes-assincronos-fila-redis.md), [ADR-007](adrs/ADR-007-interface-canal-lembrete-sms.md), [ADR-015](adrs/ADR-015-whatsapp-canal-principal-com-fallback.md) |
| Anexos | Upload e download de exames/documentos por URL temporária | `app/Anexos/ArmazenamentoAnexos.php`, `app/Models/Anexo.php` — [ADR-010](adrs/ADR-010-anexos-no-s3-com-url-temporaria.md) |
| Criptografia | Criptografia de campo de CPF e notas, e hash do CPF para busca | `app/Criptografia/HashCpf.php`, `app/Models/Paciente.php`, `app/Models/Agendamento.php` — [ADR-012](adrs/ADR-012-criptografia-de-campo-cpf-e-notas.md) |
| Lista de espera | Aviso à lista de espera quando um agendamento é cancelado | `app/Listeners/AvisarListaEspera.php`, `app/Models/ListaEspera.php` |
| Eventos / listeners | Registro de mudança de status do agendamento | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/RegistrarMudancaDeStatus.php` |
| Worker | Processa as filas `notificacoes` e `default` no Redis | `docker-compose.yml` (serviço `worker`: `queue:work redis --queue=notificacoes,default --tries=3 --timeout=60`) |
| Scheduler | Dispara o `lembretes:enfileirar` a cada 10 minutos, com `withoutOverlapping` | `docker-compose.yml` (serviço `scheduler`), `app/Console/Kernel.php` |

## Fluxo de requisição

### Painel (navegador)

1. O navegador chama o nginx, que repassa ao PHP-FPM (Laravel).
2. A sessão é lida do Redis ([ADR-011](adrs/ADR-011-sessoes-no-redis.md)) e o usuário da equipe é autenticado por e-mail e senha, com sessão do Laravel.
3. O middleware identifica a clínica do usuário logado e guarda o tenant atual; os models com `BelongsToTenant` aplicam o escopo global por `tenant_id` ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)).
4. A resposta é uma view Blade renderizada no servidor.

### API do app do paciente

1. O app chama `POST /api/v1/auth/token` com o slug da clínica e as credenciais do paciente; o Sanctum emite um token opaco, um por dispositivo ([ADR-008](adrs/ADR-008-api-v1-sanctum.md)).
2. As demais rotas passam por `auth:sanctum` e pelo middleware `tenant`, que identifica a clínica pelo token.
3. Rotas: `GET /api/v1/horarios`, `GET /api/v1/agendamentos`, `POST /api/v1/agendamentos`, `DELETE /api/v1/agendamentos/{id}`.

### Lembrete

1. A cada 10 minutos, o scheduler roda `lembretes:enfileirar` (com `withoutOverlapping`).
2. O comando seleciona os agendamentos das próximas 24 horas sem lembrete e despacha um job `EnviarLembreteAgendamento` por agendamento, na fila `notificacoes` do Redis.
3. O worker processa o job: a cadeia de canais tenta o WhatsApp (paciente com `aceita_whatsapp`) e cai para o SMS se não houver aceite ou se a mensagem falhar ([ADR-015](adrs/ADR-015-whatsapp-canal-principal-com-fallback.md)). O job marca `lembrete_enviado_em` depois de enviar.

### Anexo

1. A recepção faz upload pelo painel; o arquivo vai para o S3 no caminho `tenants/{tenant_id}/agendamentos/{id}/{uuid}.{extensão}`.
2. O download é feito por URL pré-assinada com validade de 10 minutos; o arquivo nunca fica público ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-temporaria.md)).

## Modelo de dados

Banco único, PostgreSQL, com schema único ([ADR-002](adrs/ADR-002-postgresql.md)). As tabelas de clínica têm `tenant_id`, filtrado pelo escopo global. Tabelas principais, pelos models em `app/Models/`:

- `tenants` — as clínicas (nome, slug e dados da clínica).
- `users` — login da equipe (admin, recepção, profissional).
- `pacientes` — nome, `cpf` (criptografado, cast `encrypted`), `cpf_hash` (HMAC-SHA256 para busca), telefone, e-mail, data de nascimento, senha, `aceita_whatsapp`.
- `profissionais`, `servicos`, `disponibilidades`, `bloqueios` — quem atende, o quê, quando está disponível e quando não atende.
- `agendamentos` — paciente, profissional, serviço, início, fim, status (agendado, confirmado ou cancelado), convênio, link de teleconsulta e `lembrete_enviado_em`.
- `anexos` — agendamento, caminho no S3, nome original, tipo e tamanho.
- `lista_espera` — pacientes aguardando vaga.
- `personal_access_tokens` — tokens Sanctum do app do paciente.

## Interfaces públicas

- **Painel web (Blade):** usado pela recepção e pelos profissionais, no navegador. Login por e-mail e senha.
- **API REST `/api/v1`:** usada pelo app do paciente. Endpoints: `POST /api/v1/auth/token`, `GET /api/v1/horarios`, `GET /api/v1/agendamentos`, `POST /api/v1/agendamentos`, `DELETE /api/v1/agendamentos/{id}`. Autenticação por token Sanctum; a versão fica na URL para não quebrar o contrato com versões velhas do app ([ADR-008](adrs/ADR-008-api-v1-sanctum.md)).
- **Provedores externos:** Twilio (SMS), Meta Cloud API (WhatsApp), S3 (anexos) e Sentry (erros).

## Escalabilidade

- O deploy não depende mais do número de clínicas: a migration roda uma vez só no schema único ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)).
- A aplicação roda em duas instâncias atrás de balanceador; sessão no Redis ([ADR-011](adrs/ADR-011-sessoes-no-redis.md)) e anexos no S3 ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-temporaria.md)) removem o estado necessário da instância local.
- Os lembretes são assíncronos: o comando só enfileira e o worker processa, com retries e backoff ([ADR-006](adrs/ADR-006-lembretes-assincronos-fila-redis.md)).
- Limite conhecido: o envio de lembretes ainda é um job por agendamento, e o painel e a API vivem no mesmo processo do monólito, então um pico num deles afeta o outro.

## Segurança

- Isolamento entre clínicas pelo escopo global de `tenant_id`, com testes de isolamento entre clínicas. O risco conhecido é uma consulta que fuja do escopo (`withoutGlobalScopes`, `DB::table`, SQL cru) trazer dados de outra clínica ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)).
- CPF e notas clínicas criptografados campo a campo, com `cpf_hash` (HMAC-SHA256, chave separada) para busca; a criptografia em repouso do banco não é tratada como suficiente ([ADR-012](adrs/ADR-012-criptografia-de-campo-cpf-e-notas.md)).
- Anexos no S3 com bloqueio de acesso público e download só por URL temporária de 10 minutos ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-temporaria.md)).
- API com token opaco por dispositivo, revogável por apagar a linha ([ADR-008](adrs/ADR-008-api-v1-sanctum.md)).
- Sessão com cookie `http_only` e `same_site` `lax` (`config/session.php`).

## Observabilidade

- Sentry para erros (`sentry/sentry-laravel` em `composer.json`; o postmortem de 2022 registra que o Sentry detectou o incidente em dois minutos).
- Logs do Laravel (canal `stderr` no `.env.example`).
- Não há, nas fontes lidas, um painel de métricas ou alertas descritos como parte do sistema atual, além do Sentry e dos logs — ver "Riscos".

## Riscos

- **Fuga do escopo global de tenant:** uma consulta sem o escopo pode expor dados de outra clínica. Mitigação atual: testes de isolamento e revisão obrigatória de `withoutGlobalScopes`/`DB::table` (ADR-013).
- **Chaves de criptografia e de hash:** a leitura de CPF/notas e a busca por CPF dependem de chaves separadas do banco; a perda ou o vazamento dessas chaves compromete os dados ou a busca (ADR-012).
- **Provedores de lembrete:** WhatsApp (Meta Cloud API) e SMS (Twilio) são dependências externas; uma instabilidade do provedor prende ou duplica jobs — o ajuste de timeout/tries/backoff de 2024 foi uma resposta a isso.
- **Monólito único:** painel e API compartilham o mesmo processo e o mesmo deploy; uma falha ou um pico num deles afeta o outro.
- **Observabilidade limitada nas fontes:** além de Sentry e logs, não há evidência nas fontes lidas de métricas, tracing ou alertas formais no sistema atual. Se existirem, não foram encontrados nas fontes — registrado aqui em vez de inventado.
- **Conhecimento perdido:** o CTO fundador e a primeira desenvolvedora saíram; decisões de 2019 a 2024 dependem deste conjunto de ADRs, do código e dos rastros — o motivo original deste trabalho.
