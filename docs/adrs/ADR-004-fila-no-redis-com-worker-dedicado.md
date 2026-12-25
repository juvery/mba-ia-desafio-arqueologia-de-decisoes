# ADR-004: Fila no Redis com worker dedicado

- **Status:** Accepted
- **Data:** 2020-02-12
- **Relates to:** [ADR-003](ADR-003-um-schema-por-clinica.md), [ADR-008](ADR-008-migracao-da-vps-para-a-aws.md)

## Contexto e problema

Os lembretes saíam de forma síncrona, por e-mail, dentro de um comando que o cron chamava a cada 10 minutos. Com o crescimento da base, uma execução chegou a levar 14 minutos. A seguinte começava antes de a anterior acabar, as duas pegavam os mesmos agendamentos, e pacientes recebiam o lembrete duas ou três vezes.

## Opções consideradas

1. **Só `withoutOverlapping` no agendamento.** Evita a duplicação, mas a execução seguinte é pulada e os lembretes atrasam: "resolve a duplicação, não o tempo".
2. **Fila com o driver `database`.** É a mais fácil, sem serviço novo. Descartada porque o polling e o lock na tabela `jobs` pesariam no Postgres, que já ficava apertado na VPS à tarde, e pela dúvida sobre em qual schema a tabela ficaria, no modelo da [ADR-003](ADR-003-um-schema-por-clinica.md).
3. **Fila no SQS.** Descartada porque a empresa não estava na AWS, e o Rafael não quis abrir conta só para ter fila. Ficou para rever "se um dia a gente for pra lá".
4. **Fila no Redis, com worker em contêiner separado.** O Redis foi considerado leve.

## Decisão

Usar o Redis como fila, com um worker dedicado. O comando do cron passa a só selecionar o que deve sair e despachar um job por lembrete, na fila `notificacoes`. O `withoutOverlapping` entra junto.

## Consequências

### Positivas

- O comando de enfileirar passou a rodar em 3 segundos, e não houve reclamação de duplicidade no dia seguinte ao deploy.
- No incidente de abril de 2022, os jobs de lembrete ficaram no Redis e puderam ser reprocessados. Ainda assim, o postmortem estima cerca de 1.900 lembretes atrasados e 300 que não saíram.

### Negativas

- O ambiente ganhou dois serviços, o Redis e o worker (`e4cf1d5`).
- Foi preciso uma trava por agendamento para não despachar o mesmo lembrete duas vezes se o worker atrasasse (`8142e75`).
- Os limites do job e do worker precisam combinar. Em março de 2024, com o job em 120 s e o worker em 60 s, houve job preso e SMS repetido; os valores foram ajustados em `83763e2`.

**Needs Input:** se a escolha entre Redis e SQS foi revista depois da migração para a AWS ([ADR-008](ADR-008-migracao-da-vps-para-a-aws.md)).

## Diferença entre a conversa e o código

A conversa fala num worker em contêiner separado também na VPS, "com supervisor reiniciando se cair". O commit `e4cf1d5` tem as duas coisas em lugares diferentes: o contêiner `worker` está no `docker-compose.yml`, e a configuração da VPS é um programa do supervisor que roda o `artisan` direto no servidor.

## Evidências

- Commits: `e4cf1d5` (2020-02-12, Redis e worker), `2fb26b9` (2020-02-13, job de envio), `d79772d` (2020-02-17, `lembretes:enfileirar`), `8142e75` (2020-02-27, trava contra duplicidade).
- Arquivos: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `config/queue.php`, `docker-compose.yml`; `scripts/supervisor/horalis-worker.conf`, hoje só no histórico.
- Rastros: `contexto/slack/arquitetura.md` (2020-02-11 09:14 a 2020-02-18 09:05 e 2024-03-12 09:50 a 09:58); `docs/postmortems/2022-04-12-deploy-travado.md` (seções "Impacto" e "O que funcionou").
