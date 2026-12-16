# ADR-003: Retry com backoff e DLQ em tabela separada

## Status

Aceito na reunião técnica ([09:17] Larissa).

## Contexto

O endpoint do cliente pode estar fora do ar ou lento. Já houve cliente com duas horas de indisponibilidade em manutenção planejada ([09:16] Diego). Também não serve deixar o evento pendurado para sempre quando o cliente some ([09:15] Diego).

## Decisão

- Cinco tentativas com espera de 1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas ([09:17] Larissa).
- Resposta que não chega em 10 segundos conta como falha ([09:42] Diego).
- Esgotadas as tentativas, o evento vai para a tabela `webhook_dead_letter`, com payload, motivo da falha e horário ([09:18] Diego).
- O reprocessamento é manual, por um endpoint administrativo que devolve o evento à outbox como pendente ([09:18] Diego). Ele exige o papel `ADMIN` ([09:36] Larissa) e registra quem executou ([09:36] Sofia).

**Como ler "5 tentativas".** A fala de [09:17] Diego fixa a janela: quase 15 horas entre a primeira falha e a última tentativa. As cinco esperas somam 14h36. Isso só acontece se as cinco forem usadas, ou seja, um envio inicial seguido de até cinco novas tentativas, seis chamadas no total. Com cinco chamadas ao todo, a espera de 12 horas nunca ocorreria e a janela cairia para 2h36. Este pacote adota a primeira leitura. Ela precisa do ok do time na sessão de revisão marcada em [09:50] Larissa.

## Alternativas Consideradas

### ADR-003-ALT-01: três tentativas

Descartada. Com uma indisponibilidade de manhã, o evento seria dado como perdido em cerca de 30 minutos ([09:16] Diego).

### ADR-003-ALT-02: retry sem limite

Descartada. O evento ficaria pendurado para sempre se o cliente sumisse ([09:15] Diego).

### ADR-003-ALT-03: marcar a falha definitiva na própria outbox

Descartada. A tabela separada deixa a leitura da outbox mais limpa e guarda a evidência para depuração e reprocessamento ([09:18] Diego).

## Consequências

**Positivas**

- Indisponibilidades de algumas horas se resolvem sem ação humana ([09:16] Diego).
- A falha definitiva fica registrada e pode ser reprocessada ([09:18] Diego).

**Negativas e trade-offs**

- **ADR-003-TO-01:** um cliente fora do ar por mais de 15 horas só recebe o evento se alguém acionar o replay. O produto aceitou ([09:17] Marcos).
- **ADR-003-TO-02:** o cliente não é avisado de que o webhook dele está falhando. O aviso por e-mail ficou para outra fase ([09:37] Larissa).
