# ADR-006: Reuso dos padrões existentes do projeto

## Status

Aceito na reunião técnica ([09:30] Larissa).

## Contexto

O projeto já tem um padrão claro: cada domínio é um módulo com controller, service, repository, routes e schemas ([09:27] Bruno). Um exemplo completo é o módulo de clientes, com [customer.routes.ts](../../src/modules/customers/customer.routes.ts) e [customer.service.ts](../../src/modules/customers/customer.service.ts).

O código também já resolve as preocupações transversais:

| Necessidade | O que já existe |
| --- | --- |
| Erros com código | `AppError` em [app-error.ts](../../src/shared/errors/app-error.ts) e as subclasses em [http-errors.ts](../../src/shared/errors/http-errors.ts) |
| Resposta de erro padronizada | [error.middleware.ts](../../src/middlewares/error.middleware.ts), que trata `AppError`, Zod e Prisma |
| Validação de entrada | `validate` em [validate.middleware.ts](../../src/middlewares/validate.middleware.ts) com schemas Zod |
| Autenticação e papéis | `authenticate` e `requireRole` em [auth.middleware.ts](../../src/middlewares/auth.middleware.ts) |
| Logs | Pino em [logger/index.ts](../../src/shared/logger/index.ts) |

## Decisão

- Criar o módulo `src/modules/webhooks` (a criar) com a mesma estrutura dos outros ([09:27] Bruno).
- Reaproveitar `AppError`, Pino, o middleware de erro, os schemas Zod e o padrão de códigos de erro ([09:30] Larissa).
- Usar o prefixo `WEBHOOK_` em todos os códigos de erro do módulo ([09:29] Larissa).
- Proteger o replay com o `requireRole` que já existe ([09:36] Larissa).
- Integrar com pedidos por uma função `publishWebhookEvent(tx, order, fromStatus, toStatus)`, que recebe o cliente da transação atual ([09:41] Bruno).

## Alternativas Consideradas

### ADR-006-ALT-01: injetar um repository de webhooks no `OrderService`

Descartada. Uma função que recebe a transação resolve, sem injetar um repository inteiro ([09:41] Diego). O construtor do `OrderService` fica como está.

### ADR-006-ALT-02: adotar bibliotecas novas para log ou tratamento de erro

Descartada. O que existe já cobre a necessidade ([09:29] Bruno).

## Consequências

**Positivas**

- O middleware de erro atende ao módulo novo sem mudança, desde que os erros estendam `AppError` ([09:29] Bruno).
- Quem já conhece um módulo do projeto consegue navegar no de webhooks ([09:27] Bruno).

**Negativas e trade-offs**

- **ADR-006-TO-01:** o reuso traz junto os limites atuais. `NotFoundError` e `ValidationError` têm código fixo em [http-errors.ts](../../src/shared/errors/http-errors.ts), então os erros `WEBHOOK_*` equivalentes precisam de classes próprias.
- **ADR-006-TO-02:** o projeto não tem biblioteca de métricas nem de tracing ([package.json](../../package.json)). Sem dependência nova, a observabilidade desta fase se apoia em logs estruturados e consultas ao banco.
