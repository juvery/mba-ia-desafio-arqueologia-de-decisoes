# Decisões arquiteturais da Horalis

Estas ADRs foram reconstruídas em dezembro de 2026, a partir do código, do histórico do git e dos rastros em `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`. Cada uma cita as evidências em que se apoia. O que as fontes não respondem está marcado como **Needs Input**.

Para saber como o sistema é hoje, leia o [HLD](../HLD.md). Uma ADR com status Superseded conta como o sistema já foi, e não vale mais.

## Linha do tempo

| Nº | Título | Status | Data | Em aberto |
|---|---|---|---|---|
| 001 | [PostgreSQL como banco principal](ADR-001-postgresql-como-banco-principal.md) | Accepted | 2019-04-01 | Needs Input: motivo e alternativas |
| 002 | [Monólito em Laravel com telas em Blade](ADR-002-monolito-laravel-com-blade.md) | Accepted | 2019-04-02 | |
| 003 | [Um schema do banco por clínica](ADR-003-um-schema-por-clinica.md) | Superseded | 2019-04-02 | Divergência sobre a origem |
| 004 | [Fila no Redis com worker dedicado](ADR-004-fila-no-redis-com-worker-dedicado.md) | Accepted | 2020-02-12 | Needs Input: revisão da fila depois da AWS |
| 005 | [Canal de lembrete plugável, com SMS como primeiro canal novo](ADR-005-canal-de-lembrete-plugavel-com-sms.md) | Accepted | 2020-03-10 | Needs Input: outros provedores e início só nas parceiras |
| 006 | [API REST no monólito, com a versão na URL](ADR-006-api-rest-com-versao-na-url.md) | Accepted | 2021-02-17 | Needs Input: por que não GraphQL e o que pede uma v2 |
| 007 | [Sanctum com token opaco para autenticar o app do paciente](ADR-007-sanctum-para-autenticar-o-app.md) | Accepted | 2021-02-17 | Needs Input: alcance de "um token por dispositivo" |
| 008 | [Migração da VPS para a AWS](ADR-008-migracao-da-vps-para-a-aws.md) | Accepted | 2021-06-07 | Needs Input: motivo, alternativas, quem e quando |
| 009 | [Anexos no S3, com download por URL temporária](ADR-009-anexos-no-s3-com-url-temporaria.md) | Accepted | 2021-08-10 | Needs Input: alternativas |
| 010 | [Sessões do painel no Redis](ADR-010-sessoes-no-redis.md) | Accepted | 2021-08-10 | Needs Input: alternativas e mudança do cache |
| 011 | [Criptografia por campo de CPF e notas clínicas, com hash para busca](ADR-011-criptografia-de-cpf-e-notas-clinicas.md) | Accepted | 2022-05-04 | Needs Input: conclusão da conversão e busca por CPF anterior |
| 012 | [Schema único com `tenant_id` e escopo global na aplicação](ADR-012-schema-unico-com-tenant-id.md) | Accepted | 2022-05-20 | Divergência sobre o motivo; Needs Input: job sem `tenant_id` |
| 013 | [WhatsApp pela Cloud API como canal principal, com SMS de reserva](ADR-013-whatsapp-como-canal-principal.md) | Accepted | 2023-09-12 | Needs Input: BSPs, piloto, saída do e-mail e aceite no app |

## Relações entre as decisões

Há uma seta por par, no sentido em que a relação está escrita nos metadados.

```mermaid
graph LR
  ADR001["ADR-001<br/>PostgreSQL"]
  ADR002["ADR-002<br/>Monólito Laravel e Blade"]
  ADR003["ADR-003<br/>Schema por clínica<br/>(Superseded)"]
  ADR004["ADR-004<br/>Fila no Redis"]
  ADR005["ADR-005<br/>Canal plugável e SMS"]
  ADR006["ADR-006<br/>API REST /api/v1"]
  ADR007["ADR-007<br/>Sanctum"]
  ADR008["ADR-008<br/>AWS"]
  ADR009["ADR-009<br/>Anexos no S3"]
  ADR010["ADR-010<br/>Sessões no Redis"]
  ADR011["ADR-011<br/>Criptografia por campo"]
  ADR012["ADR-012<br/>Schema único com tenant_id"]
  ADR013["ADR-013<br/>WhatsApp com SMS de reserva"]

  ADR003 -->|depends on| ADR001
  ADR004 -.->|relates to| ADR003
  ADR005 -->|depends on| ADR004
  ADR006 -->|depends on| ADR002
  ADR007 -->|depends on| ADR006
  ADR007 -.->|relates to| ADR003
  ADR008 -.->|relates to| ADR004
  ADR009 -->|depends on| ADR008
  ADR010 -->|depends on| ADR004
  ADR010 -->|depends on| ADR008
  ADR010 -.->|relates to| ADR009
  ADR012 ==>|supersedes| ADR003
  ADR012 -->|depends on| ADR011
  ADR012 -.->|relates to| ADR007
  ADR013 ==>|amends| ADR005

  classDef superseded fill:#eeeeee,stroke:#888888,color:#555555,stroke-dasharray:5 5
  class ADR003 superseded
```

## Candidatos avaliados que não viraram ADR

O filtro é a regra dos 3 Es do curso. A decisão precisa ser **estrutural** (afeta como o sistema é construído ou integrado), **evidente** (outras pessoas vão precisar entender o porquê) e **estável** (deve durar meses ou anos).

| Candidato | Evidência | Por que ficou de fora |
|---|---|---|
| Busca de pacientes com Scout e Meilisearch | Commits `a08461f`, `0494bd3` e `8629f57`, revertidos em `a9de541`, `307e564` e `c99efbb`; `contexto/slack/geral.md`, 2023-05-09 a 2023-06-07 | **Não é estável.** Nasceu como teste de duas semanas. A busca do painel usou o Scout por cerca de três semanas, e os três commits foram revertidos com a conclusão de que "não compensou". |
| Troca do php-cs-fixer pelo Pint | Commits `d179407` e `97ab0bf`; `contexto/slack/geral.md`, 2023-01-10 | **Não é estrutural.** Formatador muda como o time escreve, não como o sistema funciona. |
| Correção dos lembretes 3 horas adiantados | Commit `81c9949`; `contexto/slack/geral.md`, 2022-11-08 | **Não é estrutural.** É correção de bug, e o registro dela é o commit e o teste. |
| Timeout, tentativas e espera do job de lembrete | Commit `83763e2`; `contexto/slack/arquitetura.md`, 2024-03-12 | **Não é estrutural.** Ajusta valores de operação. A estratégia de fila já está na [ADR-004](ADR-004-fila-no-redis-com-worker-dedicado.md). |
| Upgrades de Laravel, PHP, Postgres e Redis | Commits `5f57d55`, `2069974`, `ea99585`, `9cae2ef`, `3962b4f`, `40d1dc9` e `c83bd4a` | **Não são estruturais nem estáveis.** Mantêm as mesmas escolhas em versão nova, e a versão muda a cada um ou dois anos. |
| Serviço de disponibilidade da agenda | Commits `e3b2252` e `8cd4f7d` | **Não é estrutural.** Refatoração interna, que reúne a regra da agenda num lugar só. De passagem, a marcação pela API passou a recusar horário fora da agenda (422), o que é regra de negócio. |
| Evento de mudança de status do agendamento | Commits `8aad4ed`, `9c5c3ab` e `3f24942` | **Não é estrutural.** Padrão local, síncrono, dentro do mesmo processo e sem contrato público. |
| Remoção do código do canal de e-mail | Commit `5b4aca3` | **Não é estrutural.** Limpeza de código que já estava fora da cadeia de canais desde `16d93d2`. A mudança de canal está na [ADR-013](ADR-013-whatsapp-como-canal-principal.md). |
| Rota de health check | Commit `3f8c39d` | **Não é estrutural.** Uma rota fixa, sem dependentes no repositório além do próprio teste. |
| Sentry para captura de erros | Commit `2bc64ae` | **Não é estrutural.** É um pacote e uma chamada no tratador de erros, sem efeito sobre os outros componentes nem sobre os contratos do sistema. |
| Hospedagem inicial numa VPS | `contexto/atas/2019-04-02-kickoff-tecnico.md`; `docs/ARQUITETURA.md`; commit `cad4e26` | **Não é estrutural.** Era o servidor onde o sistema rodava. O que o repositório tinha de próprio dela eram o script de deploy, o crontab e a configuração do supervisor, removidos em `cad4e26`. O que mudou a arquitetura foi a saída, com serviços gerenciados e balanceador, registrada na [ADR-008](ADR-008-migracao-da-vps-para-a-aws.md). |

O documento de 2019 previa ainda um microsserviço de agenda para 2020 (`docs/ARQUITETURA.md`, "Próximos passos"). Não há sinal dele no código nem no histórico: foi intenção, não decisão.
