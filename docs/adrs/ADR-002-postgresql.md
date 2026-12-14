# ADR-002 — PostgreSQL como banco de dados relacional

- **Status:** Accepted
- **Data:** 2019-04-02

## Contexto

No kickoff de 2019, o banco de dados do MVP já estava definido como PostgreSQL. O CTO registrou que a configuração estava pronta, e os primeiros commits confirmam o uso do banco. Em seguida, a estratégia inicial de isolamento entre clínicas passou a depender de recursos específicos do PostgreSQL, como schemas e `search_path`.

## Decisão

Usar o PostgreSQL como banco de dados relacional do Horalis.

## Opções consideradas

- **PostgreSQL (escolhida):** já configurado no início do projeto e mantido na evolução posterior do sistema.
- As fontes disponíveis não registram as alternativas avaliadas nessa decisão.

## Consequências

### Positivas

- A escolha permitiu adotar um schema por clínica, usando `search_path` para selecionar os dados de cada tenant — ver ADR-003.
- O banco permaneceu único ao longo do crescimento e da migração de tenancy, reduzindo a quantidade de tecnologias de dados em uso.

### Negativas

- O desenho de multi-tenancy ficou acoplado a recursos e comportamentos do PostgreSQL, o que aumenta o custo de uma eventual troca de banco.
- A ausência de um registro contemporâneo sobre os critérios impede explicar por que o PostgreSQL venceu outras opções.

## Evidências

- Commit `c5c258bd3a316b8e48b29a39dea2534a5dbe3a39` (2019-04-01) — "projeto inicial (laravel 5.8)".
- Arquivo: `config/database.php` — conexão principal PostgreSQL.
- Rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md` — seção 2, "Banco: Postgres (o Rafael já deixou configurado)".
- Arquivo: `docs/ARQUITETURA.md` — seção "Banco de dados e clínicas".

## Needs Input

- **Por que PostgreSQL e quais alternativas foram avaliadas?** As fontes registram apenas que a configuração já estava pronta. É necessário recuperar o racional original e confirmar se houve comparação com MySQL, outro banco relacional ou outra tecnologia.
