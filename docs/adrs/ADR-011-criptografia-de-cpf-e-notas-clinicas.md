# ADR-011: Criptografia por campo de CPF e notas clínicas, com hash para busca

- **Status:** Accepted
- **Data:** 2022-05-04

## Contexto e problema

Depois do incidente de abril de 2022, o time avaliava juntar os dados de todas as clínicas numa base só. A DPO, Paula Mendes, respondeu à consulta em 03/05/2022: a LGPD não proíbe, mas a mudança altera o nível de proteção que vinha "de graça" pela separação. CPF e notas clínicas ficariam em texto claro ao lado dos de outras clínicas.

A DPO escreveu também que a recepção busca paciente por CPF "o tempo todo" e que isso precisava continuar funcionando. O código não mostra essa busca: até ali, o painel só buscava por nome, e a busca por CPF nasceu com o hash, em `98ff77d`.

**Needs Input:** como a recepção buscava por CPF antes de `98ff77d`.

## Opções consideradas

1. **Contar com a criptografia em repouso do banco gerenciado.** Descartada pela DPO: protege contra a perda do disco ou de um backup, mas não contra acesso pela aplicação nem contra uma consulta mal escrita.
2. **Unificar primeiro e criptografar depois**, ou fazer as duas coisas juntas. A DPO não recomendou.
3. **Criptografar CPF e notas clínicas campo a campo na aplicação**, com um hash com chave do CPF para a busca, antes de qualquer unificação.

## Decisão

Gravar `cpf` e `notas_clinicas` já criptografados pela aplicação. Ao lado do CPF, guardar um hash com chave própria, o `cpf_hash`, usado na busca. O Rafael aceitou a orientação em 04/05/2022.

## Consequências

### Positivas

- Quem lê a tabela diretamente vê só o texto cifrado.
- O painel passou a ter busca por CPF, pela comparação do hash.
- Abriu caminho para o schema único, que tinha esta decisão como condição ([ADR-012](ADR-012-schema-unico-com-tenant-id.md)).

### Negativas

- O CPF cifrado não pode ser pesquisado diretamente: a busca exige a coluna `cpf_hash`.
- Há duas chaves para guardar fora do banco, a da criptografia e a do hash.
- Os dados existentes precisaram ser convertidos em todos os schemas (`1896d92`), e a coluna `cpf` mudou para `text`.

**Needs Input:** a confirmação de que a conversão rodou em todos os schemas. A ata de 20/05/2022 a deixou pendente, com prazo em 27/05, e nenhuma fonte registra a conclusão.

## Evidências

- Commits: `1be1d22` (2022-05-10, criptografia dos campos), `98ff77d` (2022-05-12, busca por hash), `1896d92` (2022-05-17, conversão dos dados existentes), `0b019de` (2022-05-24, testes).
- Arquivos: `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`.
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md` (mensagens de 2022-05-03 e 2022-05-04); `contexto/atas/2022-05-20-reuniao-tenancy.md` (seção "Condição para a migração").
