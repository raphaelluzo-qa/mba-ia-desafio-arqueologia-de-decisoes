# ADR-012 — Criptografia de campo de CPF e notas clínicas, com hash para busca por CPF

- **Status:** Accepted
- **Data:** 2022-05-10

## Contexto

A equipe avaliava unificar os dados das clínicas, deixando de separar cada clínica no seu próprio schema (ADR-003). A DPO, Paula Mendes, foi consultada em 2022-05-03: a unificação não é proibida pela LGPD, mas muda o nível de proteção que até então vinha "de graça" pela separação. A orientação dela foi que, se os dados fossem unificados, as notas clínicas (dado de saúde, sensível) e o CPF dos pacientes deveriam ser gravados já criptografados pela aplicação, campo a campo, e que a criptografia em repouso do banco gerenciado não bastava — ela protege contra roubo de disco ou backup, não contra acesso pela aplicação nem contra consultas. A busca por CPF precisava continuar funcionando, e a migração só deveria acontecer depois que a criptografia estivesse em produção e os dados existentes convertidos.

## Decisão

Criptografar, campo a campo, o CPF e as notas clínicas, com o cast `encrypted` do Laravel, e guardar ao lado do CPF uma coluna `cpf_hash` (HMAC-SHA256 com chave própria, separada do banco) para a busca por CPF: a busca compara o hash, que sempre dá o mesmo resultado para o mesmo CPF, mas não permite voltar ao número. Os dados existentes foram convertidos com um comando próprio. A unificação só começaria depois disso — ver ADR-013.

## Opções consideradas

- **Criptografia de campo + `cpf_hash` HMAC (escolhida):** orientação da DPO, aceita por Rafael em 2022-05-04.
- **Só a criptografia em repouso do banco gerenciado (descartada pela DPO):** não protege contra acesso pela aplicação nem contra consultas que tragam registros de outra clínica.
- **Criptografar depois de unificar (descartada pela DPO):** a recomendação foi não fazer as duas coisas ao mesmo tempo nem "criptografar depois".

## Consequências

### Positivas

- Quem olhar diretamente a tabela vê apenas texto embaralhado; só a aplicação, com a chave, consegue ler.
- A busca por CPF continuou funcionando, pelo hash.
- A criptografia entrou em produção em 2022-05-17, antes da unificação, como condição para ela.

### Negativas

- A busca por CPF passou a depender de uma chave separada (`CPF_HASH_KEY`), que precisa ser gerenciada fora do banco.
- Foi preciso converter os dados existentes em todos os schemas antes da unificação.

## Evidências

- Commit `1be1d2263713a962e87f4fadc2d13e584cc94b6c` (2022-05-10) — "feat: criptografia de cpf e notas clínicas".
- Commit `98ff77d5258c648f8b977eb64405bfd9fa09739f` (2022-05-12) — "feat: busca de paciente por cpf com hash".
- Commit `1896d92` (2022-05-17, no histórico) — "chore: comando para criptografar dados existentes".
- Commit `0b019dedcf2340e775915175c5a0a1acc6f916c3` (2022-05-24) — "test: criptografia de campos e busca por cpf".
- Arquivo: `app/Models/Paciente.php` — cast `'cpf' => 'encrypted'` e geração de `cpf_hash` ao salvar.
- Arquivo: `app/Criptografia/HashCpf.php`.
- Rastro: `contexto/emails/2022-05-03-dpo-criptografia.md` — orientação da DPO e aceite de Rafael em 2022-05-04.
- Rastro: `contexto/atas/2022-05-20-reuniao-tenancy.md` — "Condição para a migração" e confirmação de que os casts e o `cpf_hash` já estavam em produção desde 17/05.
