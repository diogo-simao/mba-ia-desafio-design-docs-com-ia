# ADR-001: Outbox no MySQL existente

## Status

Aceito na reunião técnica ([09:08] Larissa).

## Contexto

Três clientes B2B querem ser avisados quando o status dos pedidos muda ([09:00] Marcos). O ponto em que isso acontece no código é o método `changeStatus`, em [order.service.ts](../../src/modules/orders/order.service.ts). Ele roda em uma transação Prisma que valida a transição, ajusta o estoque quando a transição pede, atualiza o pedido e grava o histórico.

Essa transação já é pesada ([09:04] Bruno). O aviso ao cliente precisa sair sempre que a mudança for confirmada ([09:40] Bruno) e nunca quando ela for desfeita ([09:06] Diego).

## Decisão

Gravar o evento em uma tabela `webhook_outbox`, no mesmo MySQL e dentro da mesma transação que muda o status ([09:06] Diego). Um processo separado lê a tabela e faz as chamadas HTTP ([ADR-002](ADR-002-worker-separado-em-polling.md)).

- Se a gravação na outbox falhar, a mudança de status sofre rollback ([09:40] Bruno).
- O filtro por status de interesse acontece na gravação. Se nenhum webhook do cliente quer aquele status, nada é gravado ([09:34] Bruno).
- A chave primária é UUID, como no restante do projeto ([09:51] Larissa; modelos em [schema.prisma](../../prisma/schema.prisma)).

## Alternativas Consideradas

### ADR-001-ALT-01: chamada HTTP síncrona dentro do `changeStatus`

Descartada. Um cliente lento travaria a mudança de status de outros pedidos ([09:04] Bruno). Com o cliente fora do ar, restaria desfazer uma mudança de status legítima ([09:04] Bruno).

### ADR-001-ALT-02: Redis Streams ou fila dedicada

Descartada. Exigiria subir mais infraestrutura ([09:07] Larissa), o que é desproporcional para um time pequeno ([09:07] Diego).

## Consequências

**Positivas**

- Evento e mudança de status são confirmados ou desfeitos juntos ([09:06] Diego).
- Nenhuma infraestrutura nova para operar ([09:07] Diego).

**Negativas e trade-offs**

- **ADR-001-TO-01:** trocamos isolamento por consistência. Uma falha no código de webhooks dentro da transação passa a impedir a mudança de status ([09:40] Bruno). Por isso, o código que roda ali deve ser mínimo.
- **ADR-001-TO-02:** a tabela cresce. A leitura usa índice em status e `created_at`, e o arquivamento das linhas entregues, estimado em 30 dias, ficou fora desta entrega ([09:08] Diego).
