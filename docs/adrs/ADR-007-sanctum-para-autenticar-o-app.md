# ADR-007: Sanctum com token opaco para autenticar o app do paciente

- **Status:** Accepted
- **Data:** 2021-02-17
- **Depends on:** [ADR-006](ADR-006-api-rest-com-versao-na-url.md)
- **Relates to:** [ADR-003](ADR-003-um-schema-por-clinica.md), [ADR-012](ADR-012-schema-unico-com-tenant-id.md)

## Contexto e problema

A API do app do paciente precisava de autenticação própria: o login por sessão era só da equipe da clínica. O time queria poder derrubar o acesso de um aparelho, por exemplo quando o paciente perde o celular ou a clínica o bloqueia.

## Opções consideradas

1. **JWT com o pacote jwt-auth, da Tymon**, proposta pela Beatriz, que já havia usado a biblioteca.
   - Contra: um token sem estado é difícil de revogar. As saídas seriam uma lista de bloqueio no cache ou um token curto com renovação, o que o Rafael resumiu como reinventar sessão em cima de JWT.
2. **Laravel Sanctum**, com token opaco guardado no banco.
   - A favor: revogar é apagar a linha; é oficial do Laravel, uma dependência de terceiro a menos.

## Decisão

Autenticar a API com o Sanctum, com um token por dispositivo.

## Consequências

### Positivas

- O mecanismo permite revogar cada token em separado, apagando a linha dele no banco. No código atual, nenhuma rota ou comando faz isso.
- A autenticação não depende de biblioteca de terceiro.

### Negativas

- O paciente entra antes de o sistema saber a clínica, e a tabela de tokens ficava no schema de cada clínica ([ADR-003](ADR-003-um-schema-por-clinica.md)). O app teve de enviar a clínica no login e no cabeçalho `X-Clinica`, e o middleware ajustava o `search_path` antes do Sanctum. Com o schema único da [ADR-012](ADR-012-schema-unico-com-tenant-id.md), a clínica passou a vir do dono do token, e o cabeçalho saiu em `9356b12`. O login ainda envia a clínica.
- Apagar um token não garante que o aparelho perdeu o acesso, porque ele pode ter outros (veja a seção seguinte).

## Diferença entre a conversa e o código

A conversa fechou em "Sanctum com um token por dispositivo". O código não liga o token a um aparelho. Desde `e75f608`, cada login válido chama `createToken` e cria mais um token, sem apagar os anteriores. O campo `dispositivo` é opcional, vale `app` quando não vem, e serve só de nome: na tabela, o único valor que não pode repetir é o do próprio token. Dois logins com o mesmo nome deixam dois tokens ativos.

**Needs Input:** se "um token por dispositivo" queria dizer um único token ativo por aparelho, ou só um token emitido para cada um.

## Evidências

- Commits: `4381c6b` (2021-03-02, instala o Sanctum), `e75f608` (2021-03-04, login do paciente por token), `9356b12` (2022-07-12, a clínica passa a vir do dono do token).
- Arquivos: `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17 10:20 a 10:30 e 2021-02-18 15:12 a 15:20); `docs/ARQUITETURA.md` (seção "Autenticação").
