# ADR-012: Schema único com `tenant_id` e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Supersedes:** [ADR-003](ADR-003-um-schema-por-clinica.md)
- **Depends on:** [ADR-011](ADR-011-criptografia-de-cpf-e-notas-clinicas.md)
- **Relates to:** [ADR-007](ADR-007-sanctum-para-autenticar-o-app.md)

## Contexto e problema

Em 12/04/2022, uma migration que criava uma coluna e um índice levou cerca de 5h30 para passar pelos 380 schemas de clínica. Enquanto isso, as clínicas ainda não migradas receberam erro 500. O postmortem pediu a avaliação do modelo de multi-tenancy.

A reunião de 20/05/2022 fixou dois problemas que qualquer opção tinha de resolver:

1. o tempo de migration cresce com o número de clínicas, com previsão de passar de 600 até o fim de 2023;
2. durante o deploy há um estado misto, com parte das clínicas no schema novo e parte no antigo.

## Opções consideradas

1. **Manter um schema por clínica, com migrations em paralelo.** Um protótipo baixaria o tempo para perto de 50 minutos. Descartada: só reduz o tempo; ele continua crescendo, o estado misto continua, e o paralelismo é limitado pela carga do banco.
2. **Um banco por clínica.** Descartada: piora a migração e complica custo e conexões, num RDS cujo limite já preocupava.
3. **Schema único com Row Level Security do Postgres.** Descartada: conflita com o pool de conexões, em que uma requisição poderia herdar a clínica da anterior, e ninguém do time dominava RLS. Pode ser revisitada.
4. **Schema único com `tenant_id` e escopo global na aplicação.** A migration roda uma vez, para qualquer número de clínicas, e o deploy deixa de ter estado misto.

## Decisão

Juntar as clínicas num schema só. As tabelas de clínica ganham `tenant_id`, a trait `BelongsToTenant` aplica o filtro global e preenche o campo na criação, e um middleware identifica a clínica pelo usuário logado ou pelo dono do token na API. O `tenants:migrate` deixa de existir.

A unificação só começaria com a criptografia da [ADR-011](ADR-011-criptografia-de-cpf-e-notas-clinicas.md) em produção e os dados existentes convertidos.

### Divergência entre as fontes

- **Ata de 20/05/2022:** o motivo é o deploy. A economia com um RDS menor foi citada como efeito colateral e "não foi motivo da escolha"; o Rafael pediu para não vender a mudança como economia.
- **Canal #geral, 17/10/2023:** a Helena escreve que "a unificação do banco foi pra economizar no RDS". O Thiago responde: "sim, a conta caiu bastante depois disso".

Esta ADR adota a ata. Ela é do dia da decisão, foi escrita por quem participou, compara as opções e nega a economia de forma expressa. A mensagem de 2023 veio 17 meses depois, de quem não estava na reunião. O Thiago estava, e o "sim" dele confirma a queda da conta, sem deixar claro se vale também para o motivo. Na ata, foi ele quem citou o RDS menor, como efeito colateral. O postmortem reforça a ata: a avaliação nasceu do incidente de deploy.

## Consequências

### Positivas

- A migration voltou a ser o `php artisan migrate` normal, uma vez só para todas as clínicas.
- A janela de migração terminou com as contagens batendo em todas as tabelas.
- A conta de infraestrutura caiu depois da unificação. É efeito, não motivo.

### Negativas

- A separação física deixou de existir. Uma consulta que fuja do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica. A mitigação combinada foram testes de isolamento e revisão obrigatória desses usos.
- O escopo só filtra quando há clínica no contexto, que o middleware define na requisição. O job de lembrete e os comandos consultam sem ele e dependem de filtro próprio.
- O comando de cópia não leva os tokens do app e avisa que os pacientes "vão precisar entrar de novo" (`f60eb60`).
- A reescrita do comando de lembretes, na unificação, passou a comparar horários em UTC. Os lembretes saíram 3 horas adiantados até a correção de 08/11/2022 (`81c9949`).

## Diferenças entre as fontes e o código

- **Clínica na API.** A ata prevê a identificação pelo token. Na unificação (`827b1b7`), a API ainda usava o cabeçalho `X-Clinica`. O dono do token só passou a valer em `9356b12`, de 12/07/2022.
- **Jobs.** A ata prevê que carreguem o `tenant_id` no payload. O job de lembrete já levava a clínica, e a unificação a retirou: `app/Jobs/EnviarLembreteAgendamento.php` leva só o identificador do agendamento.
- **Testes.** A ata pede testes de que nenhuma rota, consulta ou job veja dados de outra clínica. Os testes de isolamento cobrem rotas do painel e da API e a criação de paciente. Nenhum cobre o job.
- **Datas.** O Thiago deu a janela de migração como concluída em 27/06/2022, e o commit que remove o schema por clínica (`827b1b7`) é do dia seguinte. As fontes não dizem que versão estava em produção na janela.

**Needs Input:** por que a clínica foi retirada do job, em vez de mantida como previa a ata.

## Evidências

- Commits: `396964c` (2022-06-07, escopo global), `e75b0d0` (2022-06-08, middleware), `08fab1a` (2022-06-09, `tenant_id` nas tabelas), `f60eb60` (2022-06-14, cópia dos dados), `f61f605` (2022-06-21, testes de isolamento), `827b1b7` (2022-06-28, remove o schema por clínica), `9356b12` (2022-07-12, clínica pelo dono do token).
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- Rastros: `contexto/atas/2022-05-20-reuniao-tenancy.md`; `docs/postmortems/2022-04-12-deploy-travado.md`; `contexto/emails/2022-05-03-dpo-criptografia.md`; `contexto/slack/arquitetura.md` (2022-06-27 09:10); `contexto/slack/geral.md` (2022-11-08 21:12 a 23:41 e 2023-10-17 15:00 a 15:05).
