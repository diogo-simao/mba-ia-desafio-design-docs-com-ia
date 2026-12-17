# Architecture Decision Records

Decisões arquiteturais da feature de webhooks de notificação de pedidos. Cada arquivo segue o nome `ADR-NNN-titulo-em-kebab-case.md` e o formato MADR.

| ADR | Decisão |
| --- | --- |
| [ADR-001](ADR-001-outbox-no-mysql.md) | Outbox no MySQL existente |
| [ADR-002](ADR-002-worker-separado-em-polling.md) | Worker em processo separado, com polling de 2 segundos |
| [ADR-003](ADR-003-retry-com-backoff-e-dlq.md) | Retry com backoff e DLQ em tabela separada |
| [ADR-004](ADR-004-hmac-sha256-com-secret-por-endpoint.md) | Assinatura HMAC-SHA256 com secret por endpoint |
| [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md) | Entrega at-least-once com `X-Event-Id` |
| [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md) | Reuso dos padrões existentes do projeto |
| [ADR-007](ADR-007-snapshot-do-payload-na-insercao.md) | Snapshot do payload na inserção |
