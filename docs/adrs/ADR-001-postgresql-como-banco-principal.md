# ADR-001: PostgreSQL como banco principal

- **Status:** Accepted
- **Data:** 2019-04-01

## Contexto e problema

O Horalis começou como um MVP de agendamento para três clínicas parceiras, com prazo de três meses. O sistema precisava de um banco para agenda, pacientes e agendamentos.

A ata do kickoff, de 02/04/2019, não registra discussão sobre a escolha. Diz apenas: "Banco: Postgres (o Rafael já deixou configurado)". O primeiro commit do projeto, da véspera, já traz a conexão `pgsql` como padrão.

## Opções consideradas

- **PostgreSQL**, a opção adotada.
- **Needs Input:** nenhuma fonte cita outro banco. Falta saber se houve alternativa avaliada e qual.

## Decisão

Usar o PostgreSQL como banco relacional do sistema.

**Needs Input:** o motivo da escolha não está em nenhuma fonte. A ata mostra quem configurou (Rafael Lima) e que a escolha já estava feita. Falta saber por que foi Postgres.

## Consequências

Nenhuma fonte discute as consequências desta escolha. As que seguem são observadas no código e no histórico.

### Positivas

- O isolamento por schema decidido no dia seguinte ([ADR-003](ADR-003-um-schema-por-clinica.md)) foi feito dentro de um banco só, com a troca do `search_path` da conexão, recurso do Postgres (`7a4da6a`).
- O banco continuou o mesmo quando o modelo de isolamento mudou, em 2022, e nas trocas de versão do ambiente de desenvolvimento até a 16 (`c83bd4a`).

### Negativas

- O código usa recursos próprios do Postgres, que uma troca de banco obrigaria a reescrever, como o `ilike` na busca por nome em `app/Http/Controllers/PacienteController.php` e o `ALTER COLUMN ... TYPE` escrito à mão em `database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`.

## Evidências

- Commits: `c5c258b` (2019-04-01, projeto inicial com `pgsql`), `7a4da6a` (2019-05-08), `c83bd4a` (2024-05-14).
- Arquivos: `config/database.php`, `.env.example`, `docker-compose.yml`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2, "Outros pontos de stack"); `docs/ARQUITETURA.md` (seção "Banco de dados e clínicas").
