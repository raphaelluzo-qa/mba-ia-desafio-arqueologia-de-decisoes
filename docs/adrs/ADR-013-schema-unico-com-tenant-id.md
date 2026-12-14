# ADR-013 — Schema único com `tenant_id` e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Supersedes:** [ADR-003](ADR-003-schema-por-clinica.md)
- **Depends on:** [ADR-012](ADR-012-criptografia-de-campo-cpf-e-notas.md)

## Contexto

O postmortem do deploy de 12/04/2022 deixou a ação "Avaliar o modelo de multi-tenancy" para Rafael. Naquele dia, a release 2.14 exigia uma coluna nova na tabela `agendamentos` de todos os schemas, e o `tenants:migrate` levou 5h30 para passar pelos 380 schemas; clínicas ficaram com erro 500 enquanto seus schemas não eram migrados. A reunião de 2022-05-20 foi para cumprir essa ação. Rafael lembrou os dois problemas que qualquer opção precisava resolver: o tempo de migration cresce com o número de clínicas (380, com previsão comercial de passar de 600 até o fim de 2023) e, durante o deploy, existe um estado misto, com parte das clínicas no schema novo e parte no antigo.

## Decisão

Unificar num schema único: todas as tabelas de clínica passam a ter `tenant_id`; uma trait nos models (`BelongsToTenant`) aplica um escopo global que filtra por `tenant_id` e preenche o campo na criação; um middleware identifica a clínica do usuário logado (ou do token, na API) e guarda o tenant atual para a requisição; os jobs carregam o `tenant_id` no payload; o comando `tenants:migrate` deixa de existir e volta a ser o `php artisan migrate` normal. A migration passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto. A unificação só começaria depois que a criptografia de campo estivesse em produção (ADR-012).

## Opções consideradas

- **Manter um schema por clínica, com migrations em paralelo por schema (descartada):** protótipo de Juliana com um job por schema e vários workers reduziria 5h30 para cerca de 50 minutos em teste, mas só reduz o tempo; não muda a natureza do problema — o tempo continua crescendo com o número de clínicas, o estado misto continua existindo (por menos tempo) e o paralelismo é limitado pela carga que o banco aguenta em horário de uso.
- **Um banco por clínica (descartada):** piora a migração (380 bancos em vez de 380 schemas, com conexão separada para cada um) e complica custo e gestão de conexões.
- **Schema único com Row Level Security (RLS) do Postgres (descartada):** conflita com o pool de conexões — seria preciso setar uma variável de sessão com a clínica a cada request/transação e garantir que ela seja limpa, com risco de uma requisição herdar a variável da anterior e enxergar dados de outra clínica; e ninguém do time dominava RLS, cujos erros são difíceis de perceber em testes.
- **Schema único com `tenant_id` e escopo global na aplicação (escolhida):** proposta de Rafael e Marcos.

## Consequências

### Positivas

- A migration passou a rodar uma vez só, e o deploy deixou de ter estado misto.
- A janela de migração em produção foi concluída em 2022-06-27, com contagens batendo em todas as tabelas.
- Efeito colateral: com um schema só, o número de conexões e o volume de metadados caíram.

### Negativas

- Uma consulta que fuja do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica. Mitigação: testes de isolamento entre clínicas e revisão obrigatória de qualquer uso de `withoutGlobalScopes` ou `DB::table`.
- A separação física deixou de existir, o que aumenta o peso dos dados sensíveis em texto claro. Mitigação: a criptografia de campo da ADR-012, condição para a migração.

## Divergência registrada

Há duas versões sobre o motivo desta decisão, e elas discordam:

- **Versão adotada — a ata de 2022-05-20:** o motivo é o deploy. A ata registra que o efeito colateral de usar uma instância de RDS menor depois da migração "não foi motivo da escolha" e que Rafael pediu para não vender a mudança internamente como economia, "porque o motivo é o deploy".
- **Versão divergente — Slack #geral, 2023-10-17:** Helena Duarte, montando uma apresentação para o conselho, disse que "a unificação do banco foi pra economizar no RDS", e Thiago Fonseca concordou que "a conta caiu bastante depois disso".

Adoto a ata de 2022-05-20. Ela é contemporânea à decisão, registra a discussão e os responsáveis, e traz a ressalva explícita de Rafael contra a leitura econômica. A mensagem de 2023 é posterior, num canal geral, no contexto de uma apresentação para o conselho — ou seja, uma releitura retrospectiva, não o registro da decisão. A economia no RDS é um efeito colateral real, registrado na própria ata, mas não foi o motivo da escolha.

## Evidências

- Commit `396964c118618412a1348f5e32f91c7936a3d59d` (2022-06-07) — "feat: escopo global de tenant nos models".
- Commit `08fab1a32bdad056719035be7f9ff32346cc3092` (2022-06-09) — "feat: tabelas da clínica no schema public com tenant_id".
- Commit `f60eb60863b5805ba133ad1a2eb58d95ac4f8961` (2022-06-14) — "chore: comando para copiar os dados dos schemas".
- Commit `827b1b71a4f067c7df7db0d2d6683b90d9a07422` (2022-06-28) — "refactor: remove schema por clínica".
- Arquivo: `app/Tenancy/BelongsToTenant.php` — escopo global e preenchimento de `tenant_id` na criação.
- Arquivo: `app/Http/Middleware/IdentificarTenant.php`.
- Rastro: `contexto/atas/2022-05-20-reuniao-tenancy.md` — opções avaliadas, escolha, riscos, condição e responsáveis.
- Rastro: `docs/postmortems/2022-04-12-deploy-travado.md` — o incidente que motivou a avaliação.
- Rastro: `contexto/slack/geral.md` (2023-10-17) — versão divergente sobre economia no RDS.
- Rastro: `contexto/slack/arquitetura.md` (2022-06-27) — "janela de sábado concluída, contagens batendo em todas as tabelas".
