# ADR-002: Monólito em Laravel com telas em Blade

- **Status:** Accepted
- **Data:** 2019-04-02

## Contexto e problema

O MVP tinha de estar em produção nas três clínicas parceiras no começo de julho de 2019, três meses depois do kickoff, e o prazo era inegociável. O time técnico era de duas pessoas, Rafael Lima e Juliana Prado. As telas do escopo eram formulários e listagens.

## Opções consideradas

1. **Monólito em PHP com Laravel, com telas renderizadas no servidor em Blade.**
   - A favor: o time domina PHP e Laravel e já entregou projetos assim; não é preciso manter dois projetos (API e front-end); as telas do MVP não pedem interface muito dinâmica.
2. **Back-end em Node com uma SPA em React.**
   - Contra: ninguém do time tinha experiência real com a combinação, e o prazo não comportava a curva de aprendizado.
   - O Rafael comentou que poderia fazer sentido rever "se houver app ou front mais rico".

## Decisão

Construir um monólito em PHP com Laravel, com as telas em Blade e sem front-end separado. A escolha se apoia no domínio do time e no prazo de três meses, como registra a ata.

O código é um dia anterior à ata: em 01/04/2019, o projeto já nasceu em Laravel (`c5c258b`) e trocou o front-end do esqueleto por "blade puro" (`92b00f0`). A data desta ADR é a da ata, onde a decisão, os motivos e a alternativa estão registrados.

## Consequências

### Positivas

- O MVP entrou no ar para as três parceiras em 01/07/2019, dentro do prazo.
- O sistema ficou num projeto só, sem build de JavaScript: o visual vem de `public/css/painel.css`.

### Negativas

- Quando o app do paciente entrou no escopo, em 2021, não havia API para ele: "hoje tudo é Blade". O `routes/api.php` só tinha a rota de exemplo do Laravel, `GET /api/user`, que veio com o projeto (`c5c258b`). A API precisou ser criada dentro do monólito ([ADR-006](ADR-006-api-rest-com-versao-na-url.md)).

## Evidências

- Commits: `c5c258b` (2019-04-01, projeto inicial em Laravel 5.8), `92b00f0` (2019-04-01, remove o front-end do esqueleto), `5a498bb` (2019-04-04, layout base do painel).
- Arquivos: `composer.json`, `routes/web.php`, `routes/api.php`, `resources/views/layouts/painel.blade.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seções 1 e 2); `contexto/slack/arquitetura.md` (2019-07-01 09:00 e 2021-02-17 10:02); `docs/ARQUITETURA.md` (seção "Visão geral").
