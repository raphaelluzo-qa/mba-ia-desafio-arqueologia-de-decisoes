# ADR-008 — API REST versionada /api/v1 com autenticação Sanctum

- **Status:** Accepted
- **Data:** 2021-02-17
- **Relates to:** [ADR-003](ADR-003-schema-por-clinica.md)

## Contexto

Em 2021-02-17, Rafael e Beatriz fecharam o escopo da primeira versão do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Até então tudo era Blade, e o app precisava de uma API. O app de loja não permite forçar atualização, e há pacientes que ficam meses com a versão velha instalada, então o contrato da API não poderia quebrar.

## Decisão

API REST morando no mesmo monólito, em `routes/api.php`, com a versão na URL: `/api/v1/...`. Se mudar muito, vira `/api/v2` e a v1 continua viva até o pessoal atualizar. Autenticação com Laravel Sanctum, com um token opaco por dispositivo, guardado no banco — revogar é apagar a linha.

## Opções consideradas

- **Versão na URL (escolhida):** mais fácil de enxergar no log e de rotear, e no app é só a base URL.
- **Versão no header (descartada):** Marcos Teixeira reconheceu que seria mais "correto", mas a URL ganhou pela simplicidade de operação.
- **JWT com tymon/jwt-auth (descartada):** proposta inicial de Beatriz, que usava no emprego anterior. Juliana apontou que JWT stateless é chato de revogar — paciente perde o celular, clínica bloqueia o paciente, como derrubar o token? Seria preciso blacklist no cache ou token curto com refresh, ou seja, reinventar sessão em cima de JWT.
- **Sanctum (escolhida):** token opaco guardado no banco, revogação por apagar a linha, e oficial do Laravel, menos uma dependência de terceiro.

## Consequências

### Positivas

- A v1 entrou em produção em 2021-03-24 e o app foi enviado para as lojas.
- Em 2023-08-01, o app 3.0 continuava usando `/api/v1`, sem precisar de v2 — o contrato se manteve.
- Revogação de token é uma operação de banco, sem blacklist.

### Negativas

- A tabela `personal_access_tokens` precisou de uma decisão de onde ficava: o paciente loga antes de o sistema saber a clínica, então o app manda o slug da clínica no login e no header `X-Clinica`, e o middleware ajusta o `search_path` antes do Sanctum — um acoplamento entre autenticação e tenancy que só existia por causa do modelo de schema por clínica (ADR-003).
- A API vive no mesmo processo do painel; qualquer mudança no monólito é deploy dos dois.

## Evidências

- Commit `4381c6bdf5612e4cd1f7d14a301e9133456816bc` (2021-03-02) — "feat(api): instala sanctum".
- Commit `e75f6080ff8b83a1ecdb9754a02260f4eaa3c467` (2021-03-04) — "feat(api): login do paciente por token".
- Arquivo: `routes/api.php` — prefixo `v1`, `auth:sanctum` e middleware `tenant`.
- Arquivo: `composer.json` — `laravel/sanctum ^3.3`.
- Rastro: `contexto/slack/arquitetura.md` (2021-02-17 a 2021-03-24) — escopo do app, discussão URL x header, JWT x Sanctum e entrada em produção.
