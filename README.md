# Horalis: arqueologia de decisões

Este fork reconstrói as decisões arquiteturais da Horalis, de 2019 a 2025, e descreve o sistema como ele é hoje. Tudo saiu do código, do histórico do git e dos rastros que a empresa guardou. O que essas fontes não respondem está marcado como **Needs Input**, em vez de preenchido com um palpite.

É a entrega de um desafio do MBA em Engenharia de Software com IA da Full Cycle. O enunciado original está no [repositório base](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes).

## O que há na entrega e em que ordem ler

1. [`docs/HLD.md`](docs/HLD.md): o sistema hoje, com os riscos encontrados na leitura do código.
2. [`docs/c4/`](docs/c4/): os diagramas do mesmo sistema, em PlantUML. Comece pelo [contexto](docs/c4/horalis-c1.puml), siga para os [containers](docs/c4/horalis-c2.puml) e termine nos [componentes](docs/c4/horalis-c3.puml).
3. [`docs/adrs/README.md`](docs/adrs/README.md): a linha do tempo das 13 ADRs, o grafo de relações e o que foi avaliado e não virou ADR.
4. As ADRs, uma por decisão. Quem tem pouco tempo pode ler a [ADR-003](docs/adrs/ADR-003-um-schema-por-clinica.md) e a [ADR-012](docs/adrs/ADR-012-schema-unico-com-tenant-id.md), que contam a maior mudança do sistema: a decisão, o incidente e a substituição.

Para usar um agente de IA neste código, dê a ele o HLD primeiro. As ADRs explicam o porquê, e uma delas já não vale: a 003 está como Superseded.

## Ferramentas de IA

| Ferramenta | Papel |
|---|---|
| Claude Code com o modelo Opus 5.6 | Leitura das fontes, inventário, redação de todos os documentos, script de conferência e correções |
| Um segundo modelo, como consultor do Claude Code | Leitura crítica da lista de decisões antes da escrita |
| Três subagentes com o modelo Sonnet | Revisão independente, só leitura, contra as fontes. Não receberam o inventário nem as conclusões de quem escreveu |
| Plugins `adrs-management` e `diagrams-generator` do professor | Lidos como referência, sem instalar. Deles vieram a regra dos 3 Es como filtro, a marcação de lacunas e as regras de C4 em PlantUML |

Os plugins não foram usados como estão. O gerador de ADRs proíbe detalhes que o enunciado pede e detecta substituição por semelhança de palavras e intervalo de tempo, quando aqui só vale o que a fonte sustenta. O gerador de C4 parte de um FDD, que não existe neste repositório; no lugar dele, os diagramas partiram do código e do `docker-compose.yml`.

A pessoa que conduziu o trabalho decidiu o rumo: aprovou a lista de 13 decisões, os descartes e a permanência do Sentry fora das ADRs antes de qualquer documento ser escrito.

## Como o trabalho foi organizado

1. **Leitura das fontes.** Primeiro o `contexto/LEIA-ME.md`, que avisa o que se perdeu, depois o `git log` completo, os demais rastros, o código do HEAD e os diffs dos commits que implementam cada decisão.
2. **Critério do que é ADR.** As aulas sobre quando usar e quando não usar ADR foram lidas antes da lista, para que o filtro viesse do curso, e não do gosto da IA.
3. **Inventário.** Antes de qualquer documento, uma tabela com cada decisão, a data, a fonte que sustenta a data, as relações, as lacunas e as divergências entre fontes. A lista foi aprovada nesse ponto.
4. **Conferidor.** Um script fora do repositório repete os critérios verificáveis do desafio: hashes e caminhos no histórico, data de cada ADR contra os commits e rastros citados, numeração, relações nos dois lados e setas do grafo contra os metadados. Ele foi testado com erros plantados antes de ser usado. A checagem de caminhos evitou, por exemplo, citar a pasta local de anexos, que aparece no Slack e no documento de 2019, mas nunca esteve no git. No fim, uma segunda checagem comparou cada citação entre aspas com o texto das fontes e achou duas alteradas.
5. **Escrita.** Na ordem: ADRs, índice, HLD, C1, C2 e C3. Os diagramas foram compilados com o `-checkonly` do PlantUML assim que ficaram prontos, e também com um diagrama quebrado de propósito, para confirmar que o teste acusa erro.
6. **Revisão independente.** Cada achado dos revisores foi conferido no código ou no diff antes de virar correção.
7. **README**, por último, a partir de um diário mantido durante o trabalho.

## Prompts

O trabalho começou com um pedido curto, "Vamos iniciar o desafio 10", e a escrita foi liberada com "Pode criar e escrever", depois da leitura do inventário. Os prompts que mais pesaram no resultado foram os da revisão. Foram redigidos pelo próprio Claude Code, a partir dos critérios do desafio.

Para as ADRs:

```text
Você é revisor independente de ADRs reconstruídas. Só leitura: não edite, não crie
arquivos no repositório, não faça commit.

Fontes permitidas: o código, o histórico (`git log`, `git show <hash>`), contexto/,
docs/ARQUITETURA.md e docs/postmortems/.

Para cada ADR, pegue frase por frase e procure a fonte que a sustenta. Aponte só
problemas concretos:
1. motivo, alternativa ou consequência que nenhuma fonte diz (invenção ou inferência
   apresentada como fato);
2. citação ou número que não confere com a fonte, ou hash cujo diff não mostra o que
   a ADR afirma;
3. horário ou data de rastro errado;
4. divergência entre fontes que a ADR não registrou;
5. lacuna que deveria estar como Needs Input e não está, ou Needs Input que uma fonte
   responde;
6. relação entre ADRs sem sustentação, ou relação sustentada que falta;
7. opinião do autor ou decisão nova.

Para cada problema: arquivo, frase exata, o que a fonte diz (arquivo e horário, ou
hash) e a correção sugerida, com gravidade alta, média ou baixa. Não elogie nem
resuma os documentos.
```

Para o HLD e os diagramas:

```text
Você é revisor independente de documentação de arquitetura. Só leitura: não edite,
não crie arquivos no repositório, não faça commit, não suba containers.

Confira cada afirmação no código do HEAD (app/, config/, routes/,
database/migrations/, docker/, docker-compose.yml, tests/) e, quando o documento
falar de produção, nos rastros de contexto/ e docs/. Aponte só problemas concretos:
1. afirmação falsa ou imprecisa sobre o código (status HTTP, limites, tabelas,
   colunas, índices, comportamento de middleware, fila, cache, transação);
2. mecanismo, componente ou tecnologia que não existe mais e aparece como atual;
3. container, sistema externo, componente ou relação que existe hoje e está
   faltando, ou protocolo errado no C2;
4. risco da seção 10 cuja evidência não se confirma no código: tente derrubar cada um;
5. contradição entre o HLD e os diagramas.
```

Os dois blocos trazem o texto usado, sem os caminhos locais e sem a lista de arquivos de cada revisor.

## Onde a IA errou

**1. "O contrato se manteve."** A primeira versão da [ADR-006](docs/adrs/ADR-006-api-rest-com-versao-na-url.md) dizia isso sobre a API v1. A fonte só diz que o app 3.0 continuou na v1 e não precisou de uma v2.

- **Evidência:** o diff de `5da94bb` troca `profissional_id` e `servico_id` por objetos na resposta da v1, e `1cd87ff` põe paginação na lista.
- **Correção:** a frase saiu, e a ADR passou a registrar a diferença entre a intenção de não quebrar contrato e o que o histórico mostra, com um Needs Input.

**2. O `/health` que não dependeria do Redis.** O HLD dizia que a rota responde sem consultar banco nem Redis, porque a função só devolve um JSON.

- **Evidência:** a rota está em `routes/web.php`, no grupo `web`. O `app/Http/Kernel.php` põe `StartSession` nesse grupo, e a sessão fica no Redis. O teste não mostra isso, porque o `phpunit.xml` usa sessão em memória.
- **Correção:** o HLD agora diz que a rota não verifica o banco, mas depende do Redis.

**3. A ordem do limite de requisições.** Ao completar o C3, a IA desenhou o limite da API antes da autenticação, na ordem em que os dois aparecem no projeto.

- **Evidência:** o limite conta por usuário, o que não fecharia com essa ordem. O código do Laravel v10.50.3, a versão do `composer.lock`, lista a autenticação antes em `$middlewarePriority`.
- **Correção:** as setas do [C3](docs/c4/horalis-c3.puml) foram refeitas.

**4. A clínica na API, "pelo dono do token".** A primeira versão da [ADR-012](docs/adrs/ADR-012-schema-unico-com-tenant-id.md) descrevia a unificação como a ata a planejou, como se o código tivesse saído igual.

- **Evidência:** no diff de `827b1b7`, a API ainda identifica a clínica pelo cabeçalho `X-Clinica`. O dono do token só vale a partir de `9356b12`, duas semanas depois.
- **Correção:** a ADR ganhou uma seção com as diferenças entre a ata e o código.

## Como conferir

```bash
# O histórico do base está intacto
git merge-base --is-ancestor 683762f main && echo ok

# Nada mudou fora da entrega (não deve listar nada)
git diff --stat 683762f main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'

# Os diagramas compilam (exige Java)
java -jar plantuml.jar -checkonly "docs/c4/*.puml"
```

Aqui a compilação foi feita com a imagem oficial `plantuml/plantuml:1.2026.10`, por Docker, com o mesmo parâmetro.
