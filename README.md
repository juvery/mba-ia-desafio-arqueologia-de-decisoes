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
| Subagentes com o modelo Sonnet, três por rodada | Duas rodadas de revisão independente, só leitura, contra as fontes. Não receberam o inventário nem as conclusões de quem escreveu |
| Plugins `adrs-management` e `diagrams-generator` do professor | Lidos como referência, sem instalar. Deles vieram a regra dos 3 Es como filtro, a marcação de lacunas e as regras de C4 em PlantUML |

Os plugins não foram usados como estão. O gerador de ADRs proíbe detalhes que o enunciado pede e detecta substituição por semelhança de palavras e intervalo de tempo, quando aqui só vale o que a fonte sustenta. O gerador de C4 parte de um FDD, que não existe neste repositório; no lugar dele, os diagramas partiram do código e do `docker-compose.yml`.

A pessoa que conduziu o trabalho decidiu o rumo: aprovou a lista de 13 decisões, os descartes e a permanência do Sentry fora das ADRs antes de qualquer documento ser escrito. Também adaptou os prompts da última rodada de revisão, que estão abaixo.

## Como o trabalho foi organizado

1. **Leitura das fontes.** Primeiro o `contexto/LEIA-ME.md`, que avisa o que se perdeu, depois o `git log` completo, os demais rastros, o código do HEAD e os diffs dos commits que implementam cada decisão.
2. **Critério do que é ADR.** As aulas sobre quando usar e quando não usar ADR foram lidas antes da lista, para que o filtro viesse do curso, e não do gosto da IA.
3. **Inventário.** Antes de qualquer documento, uma tabela com cada decisão, a data, a fonte que sustenta a data, as relações, as lacunas e as divergências entre fontes. A lista foi aprovada nesse ponto.
4. **Conferidor.** Um script fora do repositório repete os critérios verificáveis do desafio: hashes e caminhos no histórico, data de cada ADR contra os commits e rastros citados, numeração, relações nos dois lados e setas do grafo contra os metadados. Ele foi testado com erros plantados antes de ser usado. A checagem de caminhos evitou, por exemplo, citar a pasta local de anexos, que aparece no Slack e no documento de 2019, mas nunca esteve no git. No fim, uma segunda checagem comparou cada citação entre aspas com o texto das fontes e achou duas alteradas.
5. **Escrita.** Na ordem: ADRs, índice, HLD, C1, C2 e C3. Os diagramas foram compilados com o `-checkonly` do PlantUML assim que ficaram prontos, e também com um diagrama quebrado de propósito, para confirmar que o teste acusa erro.
6. **Revisão independente.** Foram duas rodadas, a segunda com os prompts da seção seguinte. Cada achado dos revisores foi conferido no código ou no diff antes de virar correção.
7. **README**, por último, a partir de um diário mantido durante o trabalho.

## Prompts

O trabalho começou com um pedido curto, "Vamos iniciar o desafio 10", e a escrita foi liberada com "Pode criar e escrever", depois da leitura do inventário.

Adaptei os dois prompts abaixo a partir dos usados na primeira rodada de revisão, e eles conduziram a última. Eles pedem a leitura integral, frase por frase, a separação entre fato, inferência e falta de evidência e, no HLD, a tentativa de derrubar cada risco.

Para as ADRs e o índice, usado por dois revisores:

```text
Atue como revisor independente de ADRs (Architecture Decision Records) reconstruídas,
com o objetivo de validar a fidelidade de seu conteúdo às evidências disponíveis.
Trabalhe exclusivamente em modo de leitura: não edite, crie, exclua ou modifique
arquivos no repositório e não realize commits.

Utilize exclusivamente as seguintes fontes de evidência: código-fonte, histórico do Git
(`git log` e `git show <hash>`), conteúdo do diretório `contexto/`, arquivo
`docs/ARQUITETURA.md` e documentos do diretório `docs/postmortems/`.

Analise integralmente cada ADR, frase por frase, identificando e verificando as
evidências que sustentam cada afirmação. Não considere uma afirmação verdadeira apenas
por parecer tecnicamente coerente ou plausível. Diferencie rigorosamente fatos
documentados, inferências e informações sem sustentação nas fontes permitidas.

Identifique e reporte exclusivamente problemas concretos, incluindo motivos,
alternativas ou consequências sem sustentação documental; invenções ou inferências
apresentadas como fatos; citações, valores ou informações divergentes das fontes
originais; referências a hashes cujos diffs não comprovam as afirmações da ADR; datas ou
horários incorretos nos rastros históricos; divergências entre fontes que não foram
explicitamente registradas; lacunas de informação que deveriam estar classificadas como
`Needs Input`; itens classificados como `Needs Input` que já possuem respostas nas
fontes disponíveis; relações entre ADRs sem evidências que as sustentem; relações
comprovadas pelas fontes que não foram registradas; opiniões introduzidas pelo autor da
reconstrução; e inclusão de novas decisões que não correspondam às decisões
originalmente tomadas.

Para cada problema identificado, informe o caminho do arquivo da ADR, a frase exata
analisada, a descrição objetiva da inconsistência, o conteúdo da evidência encontrada, a
referência precisa à fonte (arquivo e horário do registro ou hash do commit), a correção
sugerida e a classificação de gravidade como alta, média ou baixa.

Nos casos de ausência de evidências, indique quais fontes foram consultadas e deixe
explícito que não foi encontrada sustentação para a afirmação, sem concluir que ela é
necessariamente falsa.

As correções sugeridas devem respeitar estritamente as evidências disponíveis, sem
introduzir novas interpretações, opiniões, decisões ou informações não comprovadas.

Garanta que todas as ADRs sejam revisadas integralmente e com o mesmo rigor, sem limitar
a análise a uma amostragem de documentos ou afirmações.

Apresente exclusivamente os problemas concretos identificados. Não inclua elogios,
resumos dos documentos, comentários genéricos ou avaliações positivas. Não realize
nenhuma alteração: sua responsabilidade limita-se à revisão independente e à
apresentação fundamentada dos achados e das respectivas sugestões de correção.
```

Para o HLD e os diagramas, usado por um revisor:

```text
Atue como revisor independente de documentação de arquitetura, com o objetivo de
verificar a fidelidade dos documentos à implementação atual do sistema. Trabalhe
exclusivamente em modo de leitura: não edite, crie, exclua ou modifique arquivos no
repositório, não realize commits e não suba containers.

Verifique individualmente cada afirmação da documentação, confrontando-a com o código
correspondente ao HEAD atual do repositório, especialmente com os diretórios `app/`,
`config/`, `routes/`, `database/migrations/`, `docker/` e `tests/`, além do arquivo
`docker-compose.yml`. Quando a documentação apresentar afirmações relacionadas ao
ambiente de produção, utilize também os rastros históricos e as evidências disponíveis
nos diretórios `contexto/` e `docs/`.

Identifique e reporte exclusivamente problemas concretos, incluindo afirmações falsas ou
imprecisas sobre a implementação, como códigos de status HTTP, limites, tabelas,
colunas, índices, comportamento de middlewares, filas, cache e transações; mecanismos,
componentes ou tecnologias que não existem mais, mas continuam documentados como atuais;
containers, sistemas externos, componentes ou relações existentes na arquitetura atual
que não foram documentados; protocolos incorretamente representados no diagrama C2;
riscos descritos na seção 10 cujas evidências não se confirmam no código; e contradições
entre o HLD (High-Level Design) e os diagramas de arquitetura.

Analise individualmente todos os riscos descritos na seção 10, procurando ativamente
evidências que possam refutá-los. Não se limite a buscar elementos que confirmem os
riscos documentados. Verifique se existem mecanismos, controles ou comportamentos
implementados que invalidem, reduzam ou alterem as condições descritas.

Diferencie rigorosamente o comportamento comprovado pelo código, o comportamento
documentado do ambiente de produção e as inferências. Não trate configurações locais,
configurações padrão ou comportamentos previstos no código como evidências suficientes
do funcionamento efetivo em produção.

Para cada problema identificado, informe o caminho do documento, a seção correspondente,
a afirmação exata ou o elemento do diagrama questionado, a descrição objetiva da
inconsistência, as evidências encontradas com referências precisas aos arquivos e às
linhas correspondentes, a correção sugerida e a classificação de gravidade como alta,
média ou baixa.

Quando não houver evidências suficientes para confirmar ou refutar uma afirmação,
explicite essa limitação, sem apresentar suposições como fatos.

Garanta que toda a documentação de arquitetura, incluindo o HLD, os diagramas e os
riscos da seção 10, seja revisada integralmente, sem limitar a análise a uma amostragem.

Apresente exclusivamente os problemas concretos identificados e devidamente
fundamentados. Não inclua elogios, resumos dos documentos, comentários genéricos,
sugestões de evolução arquitetural ou propostas de novas funcionalidades. Não realize
nenhuma alteração: sua responsabilidade limita-se à revisão independente e à
apresentação dos achados e das respectivas sugestões de correção.
```

O texto é o usado, só com as linhas quebradas para caber na página. Cada revisor recebeu junto a lista de arquivos do seu escopo e a orientação de não ler este README nem outras revisões.

A rodada trouxe 36 apontamentos: 27 sobre as ADRs e o índice, e 9 sobre o HLD e os diagramas. Conferidos um a um, 35 procediam, no todo ou em parte, e viraram correção. O recusado pedia para registrar no índice um detalhe de configuração que coube melhor na [ADR-008](docs/adrs/ADR-008-migracao-da-vps-para-a-aws.md).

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
- **Correção:** a ADR ganhou uma seção com as diferenças entre as fontes e o código.

**5. A busca por CPF que "continua funcionando".** A [ADR-011](docs/adrs/ADR-011-criptografia-de-cpf-e-notas-clinicas.md) repetia a DPO, como se o painel já tivesse essa busca antes da criptografia. A segunda rodada de revisão apontou o erro.

- **Evidência:** antes de `98ff77d`, o painel só filtrava pacientes por nome. A rota e o formulário de busca por CPF nascem nesse commit, junto com o hash.
- **Correção:** a frase passou a ser atribuída à DPO, a diferença para o código ficou registrada, e entrou um Needs Input sobre como a recepção buscava antes.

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
