# ADR-005 — Anexos de agendamento em disco local do servidor

- **Status:** Superseded
- **Data:** 2019-06-07
- **Superseded by:** [ADR-010](ADR-010-anexos-no-s3-com-url-temporaria.md)

## Contexto

A recepção envia exames e documentos dos pacientes, que precisam ficar associados ao agendamento e ser baixados depois, com o login conferido antes da entrega. Em 2019 a produção rodava numa única VPS.

## Decisão

Guardar os anexos no disco local do servidor, em `storage/app/anexos` (disco `anexos` em `config/filesystems.php`), separados por agendamento. O download passa pelo Laravel (`GET /anexos/{id}`), que confere o login antes de entregar o arquivo.

## Opções consideradas

- **Disco local (escolhida):** simples, sem serviço externo, suficiente com um só servidor.
- As fontes não registram outras opções avaliadas para o armazenamento em 2019. A alternativa externa só foi discutida em 2021, quando a segunda instância da aplicação expôs o problema — ver ADR-010.

## Consequências

### Positivas

- Sem dependência externa e sem custo adicional no MVP.
- O download com conferência de login já existia no caminho do Laravel.

### Negativas

- O arquivo só existia no servidor onde o upload caiu: quando uma segunda instância entrou atrás do balanceador, em 2021-08-10, o download alternava entre funcionar e dar 404.
- O disco local não escala com mais instâncias e mistura dados de pacientes com o disco do servidor de aplicação.

## Evidências

- Commit `33e9bfbf232e493b626f3cb807611058848d71d4` (2019-06-07) — "upload de anexos no agendamento".
- Arquivo: `docs/ARQUITETURA.md` — seção "Anexos".
- Rastro: `contexto/slack/arquitetura.md` (2021-08-10) — Juliana Prado explicando que o anexo ia para `storage/app/anexos` e que "upload caiu numa instância e o download na outra".

## Needs Input

- **Por que disco local em 2019?** As fontes confirmam a escolha, mas não registram o racional nem as alternativas avaliadas naquele momento. Falta confirmar se houve comparação com object storage ou outro armazenamento compartilhado.
