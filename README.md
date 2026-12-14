# Arqueologia de Decisões: Horalis

Entrega do desafio técnico de reconstrução das decisões arquiteturais da Horalis entre 2019 e 2025. O trabalho parte do código, do histórico Git completo e dos rastros mantidos em `docs/` e `contexto/`; afirmações sem evidência permanecem marcadas como **Needs Input**.

O [enunciado original do desafio](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes) permanece disponível no repositório base.

## Entrega

Ordem sugerida de leitura:

1. [`docs/adrs/README.md`](docs/adrs/README.md) — linha do tempo, relações entre decisões e candidatos descartados pela regra dos 3 Es.
2. [`docs/adrs/ADR-001-...`](docs/adrs/README.md) a `ADR-015-...` — 15 ADRs em ordem cronológica.
3. [`docs/HLD.md`](docs/HLD.md) — arquitetura do estado atual.
4. [`docs/c4/`](docs/c4/) — diagramas C4 de contexto, containers e componentes da aplicação.
5. Este README — método, ferramentas, prompts e correções feitas durante a revisão.

## Ferramentas usadas

| Ferramenta | Papel |
|---|---|
| Muse (Mestre) | Coordenação inicial da investigação e geração dos primeiros rascunhos documentais. |
| GitHub Copilot | Auditoria final da entrega, conferência de critérios, correções de estrutura e revisão do README. |
| Git e API do GitHub | Leitura dos 163 commits, validação de hashes e associação entre decisões e mudanças no repositório. |
| PlantUML + Java | Compilação de checagem dos três diagramas C4. |

Os rascunhos da IA foram tratados como hipóteses. Cada decisão foi aceita somente depois de cruzar data, commit, arquivo e rastros disponíveis. Esta documentação foi materialmente apoiada por IA e revisada contra as fontes do repositório.

## Como organizei o trabalho

1. **Fixei o histórico de referência:** confirmei que o clone completo contém os 163 commits e que o commit final do repositório base continua ancestral da `main`.
2. **Li os rastros antes do código atual:** atas, e-mail da DPO, postmortem e conversas do Slack fornecem motivos; o código mostra o que foi implementado; o histórico mostra quando mudou.
3. **Mapeei decisões e não decisões:** usei os 3 Es — estrutural, evidente e estável — para separar arquitetura de funcionalidades, hotfixes, ajustes operacionais e ferramentas de estilo.
4. **Produzi uma ADR por decisão:** numeração contínua, data sustentada, contexto, opções, decisão, consequências, evidências e **Needs Input** quando necessário.
5. **Reconstruí o estado atual separadamente:** o HLD e os diagramas C4 foram conferidos no `HEAD`, sem reapresentar componentes que já saíram.
6. **Validei a entrega:** hashes e caminhos foram testados no Git, relações foram comparadas com o índice e os diagramas PlantUML passaram pelo `checkonly`.

## Prompts usados ou adaptados

Prompt para levantar evidências sem depender da memória da IA:

```text
Liste os commits do repositório em ordem cronológica, com hash
completo, data e mensagem. Não resuma os hashes. Para cada decisão
candidata, informe o primeiro registro da discussão, o commit que
implementa a mudança e o arquivo do HEAD que comprova o estado atual.
```

Prompt para redigir cada ADR sem preencher lacunas por plausibilidade:

```text
Analise somente uma decisão arquitetural por ADR. Confronte código,
histórico Git e rastros para registrar contexto, alternativas,
decisão e consequências. Cite um commit e um arquivo existente.
Se a fonte não explicar o motivo ou uma alternativa, escreva
Needs Input. Se houver conflito, registre as versões e justifique
qual fonte foi adotada.
```

## Erros da IA identificados na revisão

### 1. Duas decisões foram agrupadas em uma única ADR

A primeira versão registrava anexos no S3 e sessões no Redis na mesma ADR. Os commits `1eec607b7224b31120340e53d9a06d750b6213fa` (2021-08-11) e `4e96d46f731cf5273a2774d0e6f9f52b987d6af6` (2021-08-17) comprovam mudanças independentes em armazenamento de arquivos e estado de sessão. O agrupamento foi corrigido nas ADR-010 e ADR-011.

### 2. O status contradizia o tipo de relação

A troca do envio síncrono pelo worker assíncrono aparecia como `Amends`, enquanto a ADR anterior tinha status `Superseded`. A decisão nova deixou de preservar o modelo síncrono; por isso a relação foi corrigida para `Supersedes` na ADR-006 e `Superseded by` na ADR-004.

### 3. O HLD incluía comportamento histórico como atual

Uma revisão inicial descrevia `tenants:migrate` na observabilidade e SMTP entre os provedores atuais. Os commits `827b1b71a4f067c7df7db0d2d6683b90d9a07422` e `5b4aca3d6165cd03e1c2420f945091cd2bd2686f` comprovam, respectivamente, a remoção do modelo por schemas e do canal de e-mail. Esses itens foram removidos do retrato do `HEAD`.

## Escopo e rastreabilidade

Somente `README.md`, `docs/adrs/`, `docs/HLD.md` e `docs/c4/` fazem parte desta entrega. O código, os testes, a configuração e os rastros do repositório base não foram alterados.
