# ADR-005: Canal de lembrete plugável, com SMS como primeiro canal novo

- **Status:** Accepted
- **Data:** 2020-03-10
- **Amended by:** [ADR-013](ADR-013-whatsapp-como-canal-principal.md)
- **Depends on:** [ADR-004](ADR-004-fila-no-redis-com-worker-dedicado.md)

## Contexto e problema

O lembrete só saía por e-mail. A Helena ouviu de seis clínicas que o paciente não lê e-mail, e a Odonto Vila Mariana mediu faltas de 22% em fevereiro de 2020. As clínicas pediam SMS, e muitas pediam WhatsApp.

## Opções consideradas

1. **Continuar no e-mail, melhorando texto e horário**, com um envio 24 horas antes e outro 2 horas antes. Descartada: o paciente não abre o e-mail, "não é questão de horário".
2. **WhatsApp.** Adiada: segundo a Juliana, "whatsapp oficial hoje é bem burocrático". Ficou o pedido de deixar o sistema preparado.
3. **SMS por provedor externo**, com o Twilio, pela API simples e pelo número brasileiro.

Para ligar o canal ao job, a alternativa descartada foi chamar o Twilio diretamente de dentro dele.

**Needs Input:** as fontes não dizem se outro provedor de SMS foi comparado com o Twilio.

## Decisão

Criar a interface `CanalLembrete`, usada pelo job da fila. O e-mail vira uma implementação e o SMS pelo Twilio, outra. O canal é um só para todas as clínicas, configurado por variável de ambiente.

O SMS entrou em produção em 16/03/2020 só nas três clínicas parceiras, com o resto previsto para a semana seguinte. **Needs Input:** como ele ficou restrito a elas, se o canal era o mesmo para todas.

## Consequências

### Positivas

- O canal novo entrou sem o job conhecer o provedor.
- Em 2023, o WhatsApp entrou como mais uma implementação e "quase não mexemos no job". Nas palavras da Juliana, "a interface de 2020 se pagou".

### Negativas

- O SMS é caro por mensagem e o paciente lê bem menos que o WhatsApp, segundo o Rafael em 2023.
- O canal era um só para todas as clínicas, sem reserva em caso de falha. A [ADR-013](ADR-013-whatsapp-como-canal-principal.md) trocou essa regra por uma cadeia de canais, também igual para todas.

## Evidências

- Commits: `850b301` (2020-03-10, interface de canal), `8aad430` (2020-03-12, SMS pelo Twilio e canal escolhido por variável de ambiente), `ecca671` (2020-03-16, SMS como canal padrão), `4c4d6a8` (2020-05-06, testes dos canais).
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`; `app/Lembretes/Canais/EmailCanal.php`, hoje só no histórico.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10 10:02 a 2020-03-16 11:47); `contexto/slack/geral.md` (2023-09-12 10:05 a 10:18).
