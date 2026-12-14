# ADR-010 — Anexos no S3 com URL temporária

- **Status:** Accepted
- **Data:** 2021-08-11
- **Supersedes:** [ADR-005](ADR-005-anexos-em-disco-local.md)
- **Relates to:** [ADR-009](ADR-009-migracao-para-aws.md)

## Contexto

Em 2021-08-10, Thiago subiu a segunda instância da aplicação atrás do balanceador. No mesmo dia, a Clínica Movimento relatou que um anexo "sumiu": o exame subido de manhã dava 404 quando aberto, e o problema era reproduzível uma vez sim, uma vez não. Juliana identificou a causa: o anexo ia para `storage/app/anexos`, disco local do servidor, e o upload caía numa instância e o download na outra.

## Decisão

Mover os anexos para o S3, com download por URL pré-assinada (`temporaryUrl`) de curta validade e sem acesso público ao arquivo. Thiago criou o bucket com bloqueio de acesso público e criptografia, uma role para a aplicação apenas com `put`/`get`, o disco S3 e o comando para copiar o conteúdo existente de `storage/app/anexos`.

## Opções consideradas

- **S3 com URL temporária (escolhida):** armazenamento compartilhado entre instâncias e acesso mediado pela aplicação.
- **Voltar para uma instância só (paliativo, aplicado na hora):** Rafael mandou tirar a segunda instância até resolver; não era a solução definitiva.

## Consequências

### Positivas

- Em 2021-08-18, cerca de 41 mil anexos estavam no S3 e os testes de upload e download alternando instância passaram.
- Os arquivos locais foram conferidos e apagados em 2021-08-19.
- O S3 com URL temporária manteve o download com conferência de acesso e expiração curta.

### Negativas

- Dependência do S3 e de bucket/role gerenciados.
- Foi preciso um comando de migração dos arquivos existentes e conferência de contagens antes de apagar o disco local.

## Evidências

- Commit `72295a38d27795c98bbb8ef6b4d4945ca217c90e` (2021-08-10) — "feat: disco s3 e serviço s3 local no compose".
- Commit `1eec607b7224b31120340e53d9a06d750b6213fa` (2021-08-11) — "feat: anexos no s3 com url temporária".
- Arquivo: `app/Anexos/ArmazenamentoAnexos.php` — disco `s3`, caminho `tenants/{tenant_id}/agendamentos/{id}/...`, `temporaryUrl` com validade de 10 minutos.
- Arquivo: `config/filesystems.php` — disco `s3`.
- Arquivo: `docker-compose.yml` — serviço `s3` (s3mock) no ambiente de desenvolvimento.
- Rastro: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19) — relato do 404, decisão de S3, migração e confirmação.

## Needs Input

- **Por que S3 em vez de outro armazenamento compartilhado?** Os rastros registram a escolha do S3, mas não mostram avaliação de EFS, volume compartilhado ou outro object storage. Falta recuperar os critérios que levaram o time ao S3.
