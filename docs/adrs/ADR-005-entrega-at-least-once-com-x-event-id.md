# ADR-005: Entrega at-least-once com `X-Event-Id`

## Status

Aceito na reunião técnica ([09:26] Larissa).

## Contexto

Com novas tentativas ([ADR-003](ADR-003-retry-com-backoff-e-dlq.md)), um mesmo evento pode chegar duas vezes. Basta o cliente processar a chamada e a resposta dele se perder ou passar do tempo limite. O cliente precisa conseguir reconhecer a repetição ([09:25] Bruno).

## Decisão

- Garantir entrega at-least-once ([09:24] Diego).
- Enviar em `X-Event-Id` um UUID gerado quando o evento entra na outbox. Ele é único por evento ([09:25] Diego) e não muda entre as tentativas.
- A deduplicação é responsabilidade do cliente ([09:26] Larissa). O produto documenta isso com destaque no portal do desenvolvedor ([09:26] Marcos).

## Alternativas Consideradas

### ADR-005-ALT-01: entrega exactly-once

Descartada. Exigiria coordenação entre os dois lados e seria muito mais complexa ([09:25] Diego).

## Consequências

**Positivas**

- O modelo é conhecido: Stripe e GitHub foram citados como referência ([09:25] Diego).
- Na dúvida sobre uma entrega, o worker pode reenviar com segurança.

**Negativas e trade-offs**

- **ADR-005-TO-01:** a responsabilidade pela duplicata passa para o cliente ([09:25] Sofia). Quem não deduplicar pode processar a mesma mudança duas vezes.
