# ADR-007: Snapshot do payload na inserção

## Status

Aceito na reunião técnica, na conversa final entre Larissa, Diego e Bruno ([09:52] Bruno). Marcos e Sofia já tinham saído e o ponto não entrou no resumo de [09:48] Larissa, então os dois precisam ser avisados.

## Contexto

Entre gravar o evento e entregá-lo podem passar quase 15 horas, por causa das novas tentativas ([09:17] Diego). Nesse intervalo o pedido pode mudar de novo. Faltava definir se a outbox guarda o conteúdo pronto ou só o `order_id`, para montar o conteúdo no envio ([09:51] Bruno).

## Decisão

Guardar na outbox o payload já renderizado, no momento da inserção ([09:52] Larissa).

O conteúdo é enxuto: identificação do evento, dados da mudança e campos básicos do pedido, como `total_cents`. Os itens do pedido ficam de fora ([09:43] Diego). O formato completo está no [FDD](../FDD.md).

## Alternativas Consideradas

### ADR-007-ALT-01: guardar só o `order_id` e renderizar no envio

Descartada. Se o pedido mudasse depois, o evento mostraria um estado diferente daquele que o gerou ([09:52] Larissa).

## Consequências

**Positivas**

- O evento reflete o pedido no momento em que o status mudou ([09:52] Larissa).
- Todas as tentativas enviam o mesmo corpo, e o worker não precisa consultar o pedido para montar a chamada.

**Negativas e trade-offs**

- **ADR-007-TO-01:** a outbox ocupa mais espaço do que se guardasse só uma referência. O payload enxuto reduz esse custo ([09:44] Bruno).
- **ADR-007-TO-02:** o cliente pode receber um dado que já mudou. Quem precisa do estado atual ou dos itens consulta `GET /orders/:id` ([09:43] Diego).
