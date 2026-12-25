# ADR-008: Migração da VPS para a AWS

- **Status:** Accepted
- **Data:** 2021-06-07
- **Relates to:** [ADR-004](ADR-004-fila-no-redis-com-worker-dedicado.md)

## Contexto e problema

Desde 2019, a produção rodava numa única VPS: nginx, PHP-FPM, PostgreSQL e o cron no mesmo servidor, com o Redis e o worker a partir de 2020.

As fontes mostram sinais de aperto nesse servidor, sem ligá-los à decisão: o Postgres ficava "apertado na VPS de tarde" (12/02/2020), e o disco chegou a 85% (06/05/2020), problema resolvido dias depois com a limpeza de dumps antigos. Em fevereiro de 2020, o Rafael não quis abrir conta na AWS só para ter fila, e deixou em aberto rever isso "se um dia a gente for pra lá".

**Needs Input:** o que levou à migração. O único registro é o anúncio de 07/06/2021, uma segunda-feira, de que ela "terminou na sexta". Os sinais acima são anteriores, e nenhuma fonte diz que foram o motivo.

## Opções consideradas

- **AWS**, com RDS, ElastiCache, aplicação e worker, a opção adotada.
- **Needs Input:** as alternativas avaliadas. Falta saber se foram considerados continuar na VPS, outro provedor ou outro desenho dentro da AWS.

## Decisão

Mover a produção para a AWS: banco no RDS, Redis no ElastiCache, aplicação e worker. A VPS seria desligada em 30/06/2021.

A data desta ADR é a do anúncio, o primeiro registro explícito da migração. O commit `69b2887`, de 11/05/2021, já preparava a aplicação para ficar atrás de um balanceador. Essa configuração de proxies se perdeu em `40d1dc9`, no upgrade para o Laravel 10, sem que o commit cite a mudança; o efeito está nos riscos do [HLD](../HLD.md).

**Needs Input:** quando a decisão foi tomada e por quem.

## Consequências

### Positivas

- Banco e Redis passaram a ser serviços gerenciados.
- Dois meses depois, em agosto de 2021, uma segunda instância da aplicação entrou atrás do balanceador nesse ambiente.

### Negativas

- A segunda instância expôs o que dependia do servidor único: anexos em disco local e sessão em arquivo pararam de funcionar entre instâncias ([ADR-009](ADR-009-anexos-no-s3-com-url-temporaria.md) e [ADR-010](ADR-010-sessoes-no-redis.md)).

## Evidências

- Commits: `69b2887` (2021-05-11, configuração para o balanceador), `cad4e26` (2021-06-08, remove o deploy da VPS), `d93c79b` (2021-06-15, scheduler em contêiner próprio no `docker-compose.yml`), `40d1dc9` (2023-07-11, desfaz a configuração de proxies).
- Arquivos: `app/Http/Middleware/TrustProxies.php`, `docker-compose.yml`; `scripts/deploy.sh` e `scripts/crontab`, hoje só no histórico.
- Rastros: `contexto/slack/arquitetura.md` (2020-02-12 10:15 a 10:19, 2020-05-06 14:20, 2021-06-07 09:35 e 2021-08-10 09:12); `docs/ARQUITETURA.md` (seção "Infraestrutura"); `docs/postmortems/2022-04-12-deploy-travado.md` (seção "Contexto da infraestrutura").
