# ADR-010: Sessões do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Depends on:** [ADR-004](ADR-004-fila-no-redis-com-worker-dedicado.md), [ADR-008](ADR-008-migracao-da-vps-para-a-aws.md)
- **Relates to:** [ADR-009](ADR-009-anexos-no-s3-com-url-temporaria.md)

## Contexto e problema

A sessão do painel ficava em arquivo, no servidor. Com a segunda instância atrás do balanceador, quem trocava de instância perdia a sessão, e chegou a reclamação de "gente sendo deslogada do nada". O problema apareceu junto com o dos anexos ([ADR-009](ADR-009-anexos-no-s3-com-url-temporaria.md)), pela mesma causa.

## Opções consideradas

1. **Manter a sessão em arquivo, com uma instância só.** Foi o paliativo de 10 a 18/08/2021. Nenhuma fonte mostra que tenha sido avaliado como solução definitiva.
2. **Guardar a sessão no Redis**, que já existia no ElastiCache.

**Needs Input:** as fontes não registram outra alternativa, como sessão no banco ou afinidade de sessão no balanceador.

## Decisão

Guardar as sessões no Redis já usado pela fila, com `SESSION_DRIVER=redis` e a conexão existente.

## Consequências

### Positivas

- A sessão vale em qualquer instância, e as duas voltaram ao balanceador em 18/08/2021.
- A mudança foi só de configuração, sem serviço novo.

### Negativas

- Fila e sessão passaram a depender do mesmo Redis. O commit `4e96d46` levou também o cache.

**Needs Input:** por que o cache mudou junto. A conversa só trata da sessão.

## Evidências

- Commits: `4e96d46` (2021-08-17, sessões no Redis).
- Arquivos: `config/session.php`, `config/cache.php`, `.env.example`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 10:46 a 11:13 e 2021-08-18 08:50); `docs/ARQUITETURA.md` (seção "Autenticação").
