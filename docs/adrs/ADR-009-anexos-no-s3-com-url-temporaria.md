# ADR-009: Anexos no S3, com download por URL temporária

- **Status:** Accepted
- **Data:** 2021-08-10
- **Depends on:** [ADR-008](ADR-008-migracao-da-vps-para-a-aws.md)
- **Relates to:** [ADR-010](ADR-010-sessoes-no-redis.md)

## Contexto e problema

Exames e documentos enviados pela recepção ficavam no disco local do servidor. Quando a segunda instância da aplicação entrou atrás do balanceador, o upload caía numa instância e o download na outra: o anexo dava 404 "uma vez sim uma vez não". A segunda instância foi retirada até a solução.

## Opções consideradas

1. **Manter os anexos no disco local, com uma instância só.** Foi o paliativo de 10 a 18/08/2021. Nenhuma fonte mostra que tenha sido avaliado como solução definitiva.
2. **Mover os anexos para o S3**, com download por URL pré-assinada.

**Needs Input:** as fontes não registram outra alternativa de armazenamento compartilhado. O Rafael já trouxe o S3 como solução.

Há uma diferença de horário entre as fontes: o commit que cria o disco S3 (`72295a3`) é das 10h40 de 10/08/2021, e a mensagem que propõe o S3 é das 11h05. Nada nas fontes a explica.

## Decisão

Guardar os anexos no S3. O download usa uma URL pré-assinada que expira em poucos minutos, e o arquivo nunca fica público. O bucket bloqueia acesso público, usa criptografia e é acessado por uma role da aplicação que só grava e lê nele.

## Consequências

### Positivas

- Upload e download funcionam em qualquer instância. As duas voltaram ao balanceador em 18/08/2021, com o teste alternando instâncias aprovado.
- O arquivo não fica público, e a URL perde a validade.

### Negativas

- Foi preciso copiar cerca de 41 mil arquivos e atualizar o caminho de cada um no banco (`220dd2e`).
- O ambiente de desenvolvimento passou a precisar de um serviço compatível com S3 (`72295a3`).

## Evidências

- Commits: `72295a3` (2021-08-10, disco e serviço S3 local), `1eec607` (2021-08-11, anexos no S3 com URL temporária), `220dd2e` (2021-08-12, comando de cópia), `d7a7363` (2022-08-09, remove o comando já executado).
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `docker-compose.yml`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 09:12 a 2021-08-19 11:40); `docs/ARQUITETURA.md` (seção "Anexos").
