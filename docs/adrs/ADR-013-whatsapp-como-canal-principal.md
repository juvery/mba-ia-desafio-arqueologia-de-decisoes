# ADR-013: WhatsApp pela Cloud API como canal principal, com SMS de reserva

- **Status:** Accepted
- **Data:** 2023-09-12
- **Amends:** [ADR-005](ADR-005-canal-de-lembrete-plugavel-com-sms.md)

## Contexto e problema

Os lembretes saíam por SMS, com um canal único para todas as clínicas. O SMS é caro por mensagem e o paciente lê bem menos que o WhatsApp, pedido pelas clínicas desde 2020. Num piloto com 40 clínicas, em julho e agosto de 2023, as faltas caíram de 18% para 11%.

## Opções consideradas

1. **Ficar só no SMS.** Descartada pelo custo por mensagem, pela leitura menor e pelo resultado do piloto.
2. **WhatsApp por um BSP.** Dois foram avaliados. Descartada: cobram por mensagem além do que a Meta cobra, e seriam mais um intermediário guardando dado de paciente.
3. **WhatsApp direto na Cloud API da Meta.** Ficou simples: um template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete.

## Decisão

Tornar o WhatsApp, pela Cloud API, o canal principal em todas as clínicas, com o SMS como reserva. O WhatsApp só vai para o paciente com `aceita_whatsapp` marcado. Sem o aceite, ou se a mensagem falhar, sai o SMS.

Esta decisão emenda a [ADR-005](ADR-005-canal-de-lembrete-plugavel-com-sms.md): a interface `CanalLembrete` continua valendo, com um método novo que diz se o canal aceita o paciente, mas o canal único configurado por variável de ambiente dá lugar a uma cadeia, que tenta os canais em ordem.

A data desta ADR é a do anúncio, feito às 10h. O commit que cria a cadeia (`16d93d2`) é das 16h do mesmo dia, embora a conversa das 10h05 já a descreva como pronta.

## Consequências

### Positivas

- No piloto, as faltas caíram de 18% para 11%.
- O job quase não mudou, porque o canal entrou como mais uma implementação da interface.
- O SMS cobre o paciente sem aceite e o erro na chamada à API do WhatsApp.

### Negativas

- O envio pelo WhatsApp depende do aceite de cada paciente, registrado no cadastro.
- O texto depende de um template aprovado pela Meta.
- O código não recebe o status de entrega: uma mensagem aceita pela Meta e não entregue não gera SMS.
- São dois provedores externos para configurar, em `config/lembretes.php`.

## O que falta saber

- **Needs Input:** quais BSPs foram avaliados e com que valores.
- **Needs Input:** como o piloto rodou. O anúncio fala em julho e agosto de 2023, mas o primeiro commit do canal na `main` (`174d1ba`) é de 05/09/2023.
- **Needs Input:** por que o e-mail não ficou nem como última reserva. Em 2020, ele perdeu o lugar de canal único porque o paciente não o lê. A cadeia criada em `16d93d2` já não o inclui, e o código do canal saiu em `5b4aca3`, sem explicação.
- **Needs Input:** se o aceite chegou ao app. A Beatriz o prometeu para "a próxima versão", mas a API atual não tem o campo.

## Evidências

- Commits: `174d1ba` (2023-09-05, canal pela Cloud API), `e1dc55f` (2023-09-06, aceite no cadastro), `16d93d2` (2023-09-12, canal principal com reserva), `0e38e8f` (2023-09-19, testes da cadeia), `5b4aca3` (2023-12-05, remove o e-mail).
- Arquivos: `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `app/Lembretes/Canais/WhatsAppCloud.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.
- Rastros: `contexto/slack/geral.md` (2023-09-12 10:00 a 10:32); `contexto/slack/arquitetura.md` (2020-03-10 10:02 a 10:27).
