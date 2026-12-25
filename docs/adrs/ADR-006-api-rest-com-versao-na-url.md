# ADR-006: API REST no monólito, com a versão na URL

- **Status:** Accepted
- **Data:** 2021-02-17
- **Depends on:** [ADR-002](ADR-002-monolito-laravel-com-blade.md)

## Contexto e problema

O escopo do app do paciente foi fechado em fevereiro de 2021: ver horários livres, marcar, ver os agendamentos e cancelar. As telas do sistema eram todas em Blade, e nenhuma API oferecia essas funções. O `routes/api.php` só tinha a rota de exemplo do Laravel, `GET /api/user`, de `c5c258b`. Ela dependia do guard `api`, retirado de `config/auth.php` em `2069974`.

O documento de arquitetura de 2019 previa, em "Próximos passos", um app do paciente que consumiria uma API GraphQL. A conversa de 2021 não menciona GraphQL.

App de loja não permite forçar atualização, e parte dos pacientes ficaria meses com a versão antiga instalada. O contrato não podia quebrar.

## Opções consideradas

Para o estilo da API, a única opção discutida foi **REST**, proposta pela Beatriz e aceita na conversa.

**Needs Input:** nenhuma fonte explica por que REST, nem por que o plano de GraphQL de 2019 foi abandonado.

Para a versão:

1. **Versão na URL, `/api/v1`.** É mais fácil de enxergar no log e de rotear, e no app muda só a URL base.
2. **Versão no cabeçalho.** O Marcos perguntou se "não seria mais 'correto'". A Beatriz concordou em parte, e a URL ficou pela simplicidade.

## Decisão

Expor uma API REST em `/api/v1`, dentro do mesmo monólito, em `routes/api.php`. Uma mudança grande de contrato vira `/api/v2`, e a v1 continua viva até os usuários atualizarem.

## Consequências

### Positivas

- Uma versão só bastou até aqui: em agosto de 2023, o app 3.0 ainda usava `/api/v1`, sem precisar de v2.
- A atualização para o Laravel 10 não mudou a API para fora, segundo o Rafael.

### Negativas

- Uma eventual v2 obriga a manter a v1 no ar ao mesmo tempo, até os pacientes atualizarem o app.

## Diferença entre a conversa e o código

A Beatriz justificou a versão na URL dizendo que "a gente não pode quebrar contrato". O histórico mostra que as respostas da v1 mudaram depois da publicação, sem virar v2:

- `7be0a67` (2021-04-06) trocou de 422 para 409 a resposta de horário ocupado;
- `1cd87ff` (2021-07-13) pôs paginação na lista de agendamentos;
- `5da94bb` (2021-10-05) trocou `profissional_id` e `servico_id` por objetos `profissional` e `servico`;
- `c982411` (2024-10-08) trocou de 403 para 404 o cancelamento de agendamento de outro paciente;
- `8cd4f7d` (2025-02-18) passou a recusar, com 422, a marcação fora da agenda do profissional;
- `9b91cf8` (2025-06-10) passou a recusar a busca de horários em data passada.

**Needs Input:** se essas mudanças foram combinadas com as versões do app já instaladas, e o que o time considera mudança grande o bastante para uma v2.

## Evidências

- Commits: `c5c258b` (2019-04-01, traz a rota de exemplo), `2069974` (2021-01-12, retira o guard `api`), `e75f608` (2021-03-04, troca a rota de exemplo pelo prefixo `v1`, com a rota de token), `c1f87bc` (2021-03-09, horários livres), `5d1b376` (2021-03-11, agendamentos), `b267361` (2021-03-17, cancelamento), `4f09b9c` (2021-03-23, testes da v1), `7be0a67` (2021-04-06), `1cd87ff` (2021-07-13), `5da94bb` (2021-10-05), `c982411` (2024-10-08), `8cd4f7d` (2025-02-18), `9b91cf8` (2025-06-10).
- Arquivos: `routes/api.php`, `config/auth.php`, `app/Http/Controllers/Api/V1/HorarioController.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Resources/AgendamentoResource.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17 10:00 a 10:30, 2021-03-24 10:05, 2023-07-05 10:04 a 10:05 e 2023-08-01 14:30); `docs/ARQUITETURA.md` (seção "Próximos passos").
