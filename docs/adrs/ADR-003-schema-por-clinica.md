# ADR-003 — Um schema por clínica no PostgreSQL

- **Status:** Superseded
- **Data:** 2019-05-08
- **Depends on:** [ADR-002](ADR-002-postgresql.md)
- **Superseded by:** [ADR-013](ADR-013-schema-unico-com-tenant-id.md)

## Contexto

O Horalis guarda dados de saúde de pacientes, que a LGPD trata como dados sensíveis. Na reunião de kickoff de 2019-04-02, Helena Duarte trouxe a orientação do advogado da empresa (Dr. Otávio): os dados de cada clínica deveriam ficar isolados uns dos outros da forma mais forte que fosse viável, para que um erro de programação não expusesse pacientes de uma clínica para outra.

## Decisão

Isolar os dados por um schema por clínica no PostgreSQL: o schema `public` guarda só o que é comum a todas (tabela `tenants` e `users`), e cada clínica ganha seu próprio schema `clinica_<slug>` com as tabelas do dia a dia (profissionais, serviços, disponibilidades, bloqueios, pacientes, agendamentos e anexos). A aplicação identifica a clínica pelo usuário logado e troca o `search_path` da conexão em cada requisição, por meio do middleware `DefinirSchemaTenant`. As migrations das tabelas da clínica ficam em `database/migrations/tenant` e rodam em todos os schemas com `php artisan tenants:migrate`; clínica nova é criada com `php artisan tenants:criar`.

## Opções consideradas

- **Um schema por clínica (escolhida):** separação física; uma consulta esquecida sem filtro não enxerga outra clínica.
- **Banco único com coluna `clinica_id` em cada tabela, filtrando por ela nas consultas:** descartada pelo risco de vazamento entre clínicas — bastaria uma consulta sem o filtro para mostrar dados de outra clínica.

## Consequências

### Positivas

- Isolamento forte por construção: o filtro esquecido não vaza dados de outra clínica.
- Atendeu à orientação do advogado e à LGPD no momento do MVP.

### Negativas

- O tempo de migration passou a crescer com o número de clínicas: em 2022, com 380 schemas, o `tenants:migrate` levou 5h30 no deploy de 12/04/2022 e clínicas ficaram com erro 500 enquanto seus schemas não eram migrados — ver `docs/postmortems/2022-04-12-deploy-travado.md`.
- Durante o deploy existia estado misto, com parte das clínicas no schema novo e parte no antigo.
- Foi preciso manter comandos próprios (`tenants:migrate`, `tenants:criar`) e a regra de que toda migration nova de tabela da clínica vai para `database/migrations/tenant`.

## Evidências

- Commit `7a4da6ad5a62eb8a38caf923518d32ca734cfd84` (2019-05-08) — "schema por clinica: migrations da clinica separadas e search_path no middleware".
- Commit `797ec444b306458bb6173a1cbd97143ba98c6a5b` (2019-05-10) — "comando tenants:migrate".
- Commit `47031f49b5fb8c2cf8b915da8a0f3ad6a994fb21` (2019-05-17) — "comando pra criar clinica nova (tenants:criar)".
- Arquivo: `docs/ARQUITETURA.md` — seção "Banco de dados e clínicas".
- Rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md` — seção 3, orientação do advogado e alternativa descartada.
