# HLD da Horalis: estado atual

Retrato do sistema no commit `683762f`, conferido no código. O porquê de cada escolha está nas [ADRs](adrs/README.md), e os diagramas estão em `docs/c4/`.

O repositório descreve por inteiro o ambiente de desenvolvimento. Sobre a produção atual, na AWS, só há registros de 2021 a 2024 nas conversas e no postmortem. Quando este documento fala de produção, ele diz de onde veio a informação.

## 1. Objetivo técnico

A Horalis é um SaaS de agendamento para clínicas. O sistema precisa:

- dar à equipe da clínica um painel para agenda, pacientes, anexos e lista de espera;
- dar ao app do paciente uma API para ver horários, marcar, reagendar e cancelar;
- lembrar o paciente da consulta com até 24 horas de antecedência;
- manter os dados de cada clínica separados dos das outras, na mesma base;
- proteger, com criptografia de campo, o CPF dos pacientes e as notas clínicas, que são dados de saúde, como orientou a DPO ([ADR-011](adrs/ADR-011-criptografia-de-cpf-e-notas-clinicas.md)).

Eram 900 clínicas ativas em fevereiro de 2025 (`contexto/slack/geral.md`, 2025-02-03).

## 2. Arquitetura geral

É um monólito em PHP 8.2 com Laravel 10 ([ADR-002](adrs/ADR-002-monolito-laravel-com-blade.md)). A mesma imagem roda em três containers, com papéis diferentes: atender requisições, processar a fila e disparar o agendador.

| Container | Tecnologia | Papel |
|---|---|---|
| `nginx` | nginx 1.27 | Recebe o HTTP, entrega os arquivos de `public/` e repassa o resto por FastCGI |
| `app` | PHP-FPM 8.2, Laravel 10 | Painel e API |
| `worker` | Mesma imagem, `queue:work` | Consome as filas `notificacoes` e `default` |
| `scheduler` | Mesma imagem, `schedule:work` | Roda `lembretes:enfileirar` a cada 10 minutos |
| `postgres` | PostgreSQL 16 | Dados de todas as clínicas ([ADR-001](adrs/ADR-001-postgresql-como-banco-principal.md)) |
| `redis` | Redis 7.2 | Fila ([ADR-004](adrs/ADR-004-fila-no-redis-com-worker-dedicado.md)), sessão ([ADR-010](adrs/ADR-010-sessoes-no-redis.md)) e cache |
| `s3` | S3; no desenvolvimento, o Adobe S3Mock | Anexos ([ADR-009](adrs/ADR-009-anexos-no-s3-com-url-temporaria.md)) |

**Produção.** Roda na AWS ([ADR-008](adrs/ADR-008-migracao-da-vps-para-a-aws.md)). Os registros de 2021 e 2022 citam RDS, ElastiCache, S3, um balanceador e duas instâncias da aplicação (`contexto/slack/arquitetura.md`, 2021-06-07 e 2021-08-18; `docs/postmortems/2022-04-12-deploy-travado.md`). O repositório não tem a configuração desse ambiente, então o tamanho e o número atual de instâncias não podem ser confirmados aqui.

**Sistemas externos.** App do paciente (cliente da API), WhatsApp Cloud API da Meta, Twilio e Sentry.

## 3. Componentes

| Componente | Onde está | O que faz |
|---|---|---|
| Painel | `app/Http/Controllers/`, `resources/views/` | Telas em Blade: login, agenda, agendamentos, anexos, pacientes, profissionais e lista de espera |
| API do app | `app/Http/Controllers/Api/V1/`, `app/Http/Resources/AgendamentoResource.php` | Token, horários livres e agendamentos do paciente |
| Tenancy | `app/Tenancy/`, `app/Http/Middleware/IdentificarTenant.php` | Descobre a clínica da requisição, pelo usuário, pelo dono do token ou, na emissão do token, pelo slug enviado, e filtra os models por `tenant_id` ([ADR-012](adrs/ADR-012-schema-unico-com-tenant-id.md)) |
| Disponibilidade | `app/Agenda/Disponibilidade.php` | Calcula horários livres e verifica conflitos, bloqueios e feriados |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php` | Grava no S3 e gera a URL temporária |
| Criptografia | `app/Criptografia/HashCpf.php`, casts de `app/Models/Paciente.php` e `app/Models/Agendamento.php` | Cifra CPF e notas clínicas e gera o hash de busca ([ADR-011](adrs/ADR-011-criptografia-de-cpf-e-notas-clinicas.md)) |
| Lembretes | `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/` | Seleciona, enfileira e envia por WhatsApp, com SMS de reserva ([ADR-005](adrs/ADR-005-canal-de-lembrete-plugavel-com-sms.md) e [ADR-013](adrs/ADR-013-whatsapp-como-canal-principal.md)) |
| Mudança de status | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/` | Registra a mudança no log e marca as entradas da lista de espera quando há cancelamento |
| Comandos de apoio | `app/Console/Commands/RelatorioFaltas.php`, `app/Console/Commands/CriptografarDadosPacientes.php` | Taxa de faltas por profissional e conversão de dados gravados antes da criptografia |

## 4. Fluxo de requisição

### Painel

1. O navegador chama o nginx, que repassa ao PHP-FPM.
2. A sessão é lida do Redis, e o middleware `auth` exige login. Sem sessão autenticada, o navegador é redirecionado para `/login`.
3. O middleware `tenant` busca a clínica do usuário e a guarda no `TenantContext`. Se a clínica não existir, responde 403.
4. O controlador consulta os models. O `TenantScope` acrescenta o filtro por `tenant_id`.
5. A resposta é uma página em Blade.

O download de anexo responde com um redirecionamento: o navegador busca o arquivo direto no S3, com uma URL que vale 10 minutos.

### API: marcar consulta

```mermaid
sequenceDiagram
  participant P as App do paciente
  participant N as nginx
  participant A as app (Laravel)
  participant B as PostgreSQL
  P->>N: POST /api/v1/agendamentos (Bearer)
  N->>A: FastCGI
  A->>B: valida o token (Sanctum)
  A->>B: busca a clínica do dono do token
  A->>B: abre a transação e trava o profissional
  A->>B: verifica conflito e horário livre
  alt horário ocupado
    A-->>P: 409
  else fora da agenda do profissional
    A-->>P: 422
  else horário livre
    A->>B: grava o agendamento
    A-->>P: 201
  end
```

No reagendamento, o app manda `reagendar_de` no mesmo POST. O agendamento anterior é cancelado na mesma transação.

### Lembretes

1. A cada 10 minutos, o scheduler roda `lembretes:enfileirar`. Para cada clínica, o comando seleciona as consultas das próximas 24 horas, no fuso dela, que estão agendadas ou confirmadas e ainda sem lembrete.
2. Uma trava de uma hora no cache, por agendamento, evita enfileirar de novo dentro desse período. Depois dele, uma consulta ainda sem lembrete volta à fila, mesmo que o job anterior tenha esgotado as tentativas.
3. O worker consome a fila `notificacoes`. O job tem 3 tentativas, limite de 30 segundos e esperas de 30 e 120 segundos entre elas. O código declara ainda uma espera de 300 segundos, que 3 tentativas não chegam a usar.
4. O envio tenta o WhatsApp, se o paciente aceitou. Sem o aceite, ou se falhar, tenta o SMS.
5. Quando o canal retorna sem erro, o job grava `lembrete_enviado_em`. O campo indica que o canal concluiu o processamento, não que o paciente recebeu a mensagem. No `.env.example`, os dois canais usam o driver `log`: a mensagem vai só para o log, e o campo é preenchido do mesmo jeito.

## 5. Modelo de dados

Há um schema só. Todas as tabelas de clínica têm `tenant_id`, com chave estrangeira para `tenants`. A exceção é `users`, que tem a coluna sem a chave. Os tokens do app não têm `tenant_id`: a clínica vem do paciente dono do token.

```mermaid
erDiagram
  tenants ||--o{ users : "equipe"
  tenants ||--o{ profissionais : ""
  tenants ||--o{ servicos : ""
  tenants ||--o{ pacientes : ""
  profissionais ||--o{ disponibilidades : ""
  profissionais |o--o{ bloqueios : ""
  pacientes ||--o{ agendamentos : ""
  profissionais ||--o{ agendamentos : ""
  servicos ||--o{ agendamentos : ""
  agendamentos ||--o{ anexos : ""
  pacientes ||--o{ lista_espera : ""
  profissionais |o--o{ lista_espera : ""
  servicos |o--o{ lista_espera : ""
  pacientes ||--o{ personal_access_tokens : "tokens do app"
```

Para não poluir, o diagrama liga `tenants` só às tabelas principais.

| Tabela | Pontos que importam |
|---|---|
| `tenants` | Nome, `slug` único e fuso da clínica |
| `users` | Equipe da clínica, com papel (admin, recepção ou profissional); e-mail único em todo o sistema |
| `pacientes` | `cpf` cifrado, `cpf_hash` indexado, `senha` do app, `aceita_whatsapp`; e-mail único por clínica |
| `profissionais`, `servicos` | Quem atende e o que é oferecido; a duração do serviço define o fim da consulta |
| `disponibilidades`, `bloqueios` | Faixas por dia da semana e períodos sem atendimento; um bloqueio sem profissional vale para a clínica toda |
| `agendamentos` | Início, fim, status (agendado, confirmado, cancelado, faltou ou realizado), convênio, link de teleconsulta, `notas_clinicas` cifradas e `lembrete_enviado_em` |
| `anexos` | Caminho no S3, nome original, tipo e tamanho |
| `lista_espera` | Data desejada e `avisado_em` |
| `personal_access_tokens` | Tokens do app |
| `failed_jobs` | Jobs que esgotaram as tentativas |
| `password_resets` | Existe na migration, mas nenhuma tela de recuperação de senha a usa |

Os horários dos agendamentos são gravados no horário local da clínica, sem fuso na coluna.

## 6. Interfaces públicas

### API do app, v1

REST, com a versão na URL ([ADR-006](adrs/ADR-006-api-rest-com-versao-na-url.md)). Todas as rotas, menos a do token, exigem `Authorization: Bearer` ([ADR-007](adrs/ADR-007-sanctum-para-autenticar-o-app.md)). Nelas, uma requisição JSON sem token válido recebe 401.

| Método e rota | O que faz | Respostas próprias |
|---|---|---|
| `POST /api/v1/auth/token` | Troca e-mail, senha e slug da clínica por um token | 201, 422 |
| `GET /api/v1/horarios` | Horários livres de um profissional, para um serviço e uma data | 200, 404, 422 |
| `GET /api/v1/agendamentos` | Agendamentos do paciente, 20 por página | 200 |
| `POST /api/v1/agendamentos` | Marca ou, com `reagendar_de`, reagenda | 201, 404, 409, 422 |
| `DELETE /api/v1/agendamentos/{id}` | Cancela | 204, 404 |

### Painel e operação

- Painel web, com login por sessão em `/login`. As páginas são `/agenda`, `/agendamentos/novo`, `/pacientes`, `/pacientes/{id}`, `/profissionais` e `/lista-espera`.
- Ações do painel: `POST /logout`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status`, `POST /agendamentos/{id}/anexos`, `GET /anexos/{id}`, `POST /pacientes` e `GET /pacientes/busca`.
- `GET /health`, que responde `{"status":"ok"}` sem consultar o banco. A rota está no grupo `web`, que abre sessão, então depende do Redis.

## 7. Escalabilidade

- **Aplicação.** Não guarda estado local: sessão no Redis e anexos no S3 permitem várias instâncias atrás de um balanceador. Produção rodava com duas em 2021 e 2022.
- **Banco.** Uma migration roda uma vez para todas as clínicas. As tabelas crescem com a soma das clínicas, e há índice em `tenant_id`, em `(profissional_id, inicio)` e em `cpf_hash`.
- **Lembretes.** O envio é assíncrono, e a fila `notificacoes` pode ter mais workers. O enfileiramento percorre as clínicas em sequência, num comando só.
- **Redis.** Fila, sessão e cache dividem o mesmo serviço.
- **Limite da API.** 60 requisições por minuto: por paciente nas rotas autenticadas e por IP na emissão do token. Uma requisição recusada com 401 não entra na conta, porque a autenticação vem antes.

## 8. Segurança

- **Separação entre clínicas.** Filtro global por `tenant_id`, com testes em `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- **Dados pessoais.** O CPF é dado pessoal; as notas clínicas, por serem dados de saúde, são dados pessoais sensíveis pela LGPD. A aplicação cifra os dois. A busca por CPF usa HMAC-SHA256 com chave própria (`CPF_HASH_KEY`).
- **Autenticação.** Sessão para a equipe e token opaco para o paciente. As senhas são guardadas com hash.
- **Anexos.** Para produção, o combinado foi um bucket com bloqueio de acesso público e criptografia, dado como pronto dois dias depois (`contexto/slack/arquitetura.md`, 2021-08-10 e 2021-08-12). O repositório não tem essa configuração. O acesso é por URL assinada de 10 minutos, gerada depois de verificar a clínica. O upload aceita PDF, JPG, PNG e TXT de até 10 MB.
- **Formulários.** O painel usa a proteção contra CSRF do Laravel.

## 9. Observabilidade

- **Erros.** Exceções não tratadas vão para o Sentry (`app/Exceptions/Handler.php`). O rastreamento de desempenho vem desligado no `.env.example`.
- **Logs.** Saem em `stderr` com a configuração do `.env.example`. Sem a variável `LOG_CHANNEL`, vão para arquivo local. Há registro próprio para mudança de status, falha de canal de lembrete e marcação da lista de espera.
- **Saúde.** O `/health` cobre o PHP e, por causa da sessão, o Redis. Não verifica o banco.
- **Fila.** Jobs que falham ficam em `failed_jobs`.
- **O que não existe no repositório.** Métricas de negócio ou de fila, painéis e alertas. O postmortem de 2022 menciona alertas no Sentry, que são configurados fora do código.

## 10. Riscos

Observações da leitura do código em dezembro de 2026. Nenhuma foi corrigida, porque o escopo do trabalho é documentar.

| Risco | Evidência | Efeito possível |
|---|---|---|
| O filtro de clínica só age quando há clínica definida | `app/Tenancy/TenantScope.php` | No worker e no scheduler não há clínica no contexto. Uma consulta nova que esqueça o filtro manual lê dados de todas |
| `tenant_id` aceita nulo nas tabelas migradas em 2022 | `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php` | Uma linha criada sem clínica some das telas e não é barrada pelo banco |
| A confiança no balanceador se perdeu no upgrade para o Laravel 10 | `40d1dc9` trocou `$proxies = '*'` por `$proxies` vazio em `app/Http/Middleware/TrustProxies.php`, sem citar a mudança | Atrás de um balanceador, a aplicação enxerga o IP dele: o limite por IP do login da API passa a ser dividido por todos, e as URLs podem sair com `http` |
| O painel verifica conflito de horário sem trava | `app/Http/Controllers/AgendamentoController.php`; a API usa `lockForUpdate` | Duas marcações simultâneas podem ocupar o mesmo horário. Reativar uma consulta cancelada, pela mudança de status, também não verifica conflito |
| Os papéis da equipe não restringem nada | `ehAdmin()` em `app/Models/User.php` não é usado | Qualquer usuário da clínica acessa todas as telas, inclusive notas clínicas |
| Os tokens do app não expiram, e o código não tem como revogá-los | `expiration` nulo em `config/sanctum.php`; nenhuma rota ou comando apaga tokens | Um celular perdido continua com acesso até alguém apagar no banco todos os tokens dele, que o nome do dispositivo não basta para identificar |
| O login do painel não tem limite de tentativas | `routes/web.php` | Tentativas de senha em série |
| A lista de espera não avisa ninguém | `app/Listeners/AvisarListaEspera.php` só grava `avisado_em` e um log | A tela mostra um aviso que não chegou ao paciente |
| Nenhuma tela ou rota cria entrada na lista de espera | Só o seeder cria registros | A função depende de inserção manual |
| Os feriados móveis param em 2020 | `config/feriados.php` | A agenda oferece horários em feriados como Carnaval e Sexta-feira Santa |
| Nenhum comando cria clínica nova | Só os seeders criam registros em `tenants` | A entrada de clientes depende de um processo fora do repositório |
| O driver `log` grava telefone e mensagem | `app/Lembretes/Canais/LogCanal.php` | É o padrão quando a variável de ambiente falta: os lembretes não saem, mas ficam marcados como enviados, e dados de pacientes vão para o log |
| A subida do container de aplicação roda as migrations e o seed | `docker/entrypoint.sh` | Serve ao desenvolvimento. Se a mesma imagem for para produção, cada instância migra o banco ao subir. O seed só age num banco sem clínicas, e aí cria contas de demonstração com senha fixa |
| O job de lembrete não leva a clínica, embora a ata de 2022 previsse isso | `app/Jobs/EnviarLembreteAgendamento.php` | O isolamento no worker depende só do identificador do agendamento |
