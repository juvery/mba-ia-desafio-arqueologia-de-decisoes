# ADR-003: Um schema do banco por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Superseded by:** [ADR-012](ADR-012-schema-unico-com-tenant-id.md)
- **Depends on:** [ADR-001](ADR-001-postgresql-como-banco-principal.md)

## Contexto e problema

O sistema guardaria dados de saúde de pacientes de várias clínicas, que a LGPD trata como sensíveis. O advogado da empresa recomendou que os dados de cada clínica ficassem isolados "da forma mais forte que for viável", para que um erro de programação não expusesse pacientes de uma clínica para outra.

## Opções consideradas

1. **Um schema por clínica no mesmo banco**, com as mesmas tabelas em cada um.
   - A favor: uma consulta esquecida não enxerga outra clínica.
   - Contra: exige um jeito de rodar as migrations em todos os schemas e de criar o schema de cada clínica nova.
2. **Banco único com uma coluna `clinica_id` em cada tabela.**
   - Contra: basta uma consulta sem o filtro para mostrar dados de outra clínica.

## Decisão

Cada clínica ganha o próprio schema, `clinica_<slug>`. A aplicação identifica a clínica pelo usuário logado e troca o `search_path` da conexão a cada requisição.

### Divergência entre as fontes

- `docs/ARQUITETURA.md`, de julho de 2019, atribui o isolamento por schema ao advogado: "Essa foi a orientação do advogado da empresa".
- A ata do kickoff separa as duas coisas: o advogado pediu o isolamento mais forte que fosse viável, e a reunião escolheu o schema por clínica depois de descartar a coluna `clinica_id`.

Esta ADR adota a ata. Ela foi escrita no dia da decisão e registra as opções comparadas; o documento de arquitetura é um resumo posterior.

## Consequências

### Positivas

- A separação valia mesmo para uma consulta sem filtro. A DPO descreveu essa proteção, em 2022, como a que vinha "de graça" pela separação.

### Negativas

- As migrations das clínicas precisaram de pasta e comando próprios, o `tenants:migrate`, que percorria os schemas um a um.
- O tempo de migração crescia com o número de clínicas. Em 12/04/2022, com 380 schemas, uma migration levou cerca de 5h30.
- Durante o deploy, clínicas migradas e não migradas conviviam com o mesmo código. No incidente de 2022, as não migradas receberam erro 500.

## Evidências

- Commits: `3b304c1` (2019-05-06), `7a4da6a` (2019-05-08, `search_path` no middleware), `797ec44` (2019-05-10, `tenants:migrate`), `47031f4` (2019-05-17, `tenants:criar`), `827b1b7` (2022-06-28, remove o modelo).
- Arquivos, hoje só no histórico: `app/Tenancy/GerenciadorSchemas.php`, `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Console/Commands/TenantsMigrate.php`, `database/migrations/tenant`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3); `docs/ARQUITETURA.md` (seção "Banco de dados e clínicas"); `docs/postmortems/2022-04-12-deploy-travado.md`; `contexto/emails/2022-05-03-dpo-criptografia.md`.
