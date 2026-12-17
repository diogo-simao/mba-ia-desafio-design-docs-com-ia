# FDD: Sistema de Webhooks de Notificação de Pedidos

Este documento detalha como construir a feature. O porquê de cada escolha está nos [ADRs](adrs/README.md), a visão geral no [RFC](RFC.md) e os requisitos (`PRD-FR-nn` e `PRD-NFR-nn`) no [PRD](PRD.md).

**Como ler as origens.** Trechos com `[hh:mm] Nome` vêm da [transcrição](../TRANSCRICAO.md). Itens `FDD-PI-nn` são propostas de implementação: a reunião não definiu o ponto, mas o código precisa de uma resposta. Elas ficam reunidas em [Propostas de implementação](#propostas-de-implementação) e precisam do ok do time na sessão de revisão ([09:50] Larissa).

**Convenção de arquivos.** Caminhos com link já existem no repositório. Caminhos marcados com "(novo)" serão criados na implementação.

## Contexto e motivação técnica

A mudança de status acontece no método `changeStatus` de [order.service.ts](../src/modules/orders/order.service.ts). Uma transação Prisma busca o pedido, valida a transição, ajusta o estoque, atualiza `orders` e grava `order_status_history`. Nada sai da aplicação depois disso, e os clientes descobrem a mudança consultando `GET /orders` ([09:00] Marcos).

Duas restrições guiam o desenho. A transação já é pesada e não comporta uma chamada HTTP ([09:04] Bruno). E não pode haver mudança de status sem o evento correspondente ([09:40] Bruno).

## Objetivos técnicos

| ID | Objetivo | Origem |
| --- | --- | --- |
| FDD-OBJ-01 | Gravar o evento na mesma transação da mudança de status | [09:06] Diego |
| FDD-OBJ-02 | Fazer o primeiro envio em menos de 10 segundos após a mudança, com o cliente disponível | [09:02] Marcos |
| FDD-OBJ-03 | Não chamar a rede dentro da transação do pedido | [09:04] Bruno |
| FDD-OBJ-04 | Preservar a ordem dos eventos de um mesmo pedido enquanto houver um worker | [09:13] Larissa |
| FDD-OBJ-05 | Reaproveitar os padrões do projeto, sem infraestrutura nova | [09:30] Larissa |

## Escopo e exclusões

**Incluído:** módulo de webhooks na API, gravação do evento no `changeStatus`, worker, novas tentativas, DLQ, replay, assinatura, rotação de secret e histórico de entregas.

| ID | Fora desta entrega | Origem |
| --- | --- | --- |
| FDD-EXC-01 | Aviso por e-mail ao cliente | [09:37] Larissa |
| FDD-EXC-02 | Limite de envios por cliente | [09:39] Larissa |
| FDD-EXC-03 | Painel visual | [09:40] Larissa |
| FDD-EXC-04 | Arquivamento das linhas entregues | [09:08] Diego |
| FDD-EXC-05 | Mais de um worker em paralelo | [09:13] Diego |
| FDD-EXC-06 | Recebimento de webhooks vindos dos clientes | [09:02] Marcos |

A criação do pedido também não gera evento (FDD-PI-22).

## Modelo de dados

Modelos a acrescentar em [schema.prisma](../prisma/schema.prisma). Seguem o padrão do arquivo: `id` em UUID `Char(36)` ([09:51] Larissa) e `@@map` para o nome da tabela. O modelo `Customer` ganha a relação inversa `webhookEndpoints WebhookEndpoint[]`.

```prisma
enum WebhookOutboxStatus {
  PENDING
  PROCESSING
  FAILED
  DELIVERED
}

model WebhookEndpoint {
  id                      String    @id @default(uuid()) @db.Char(36)
  customerId              String    @db.Char(36)
  url                     String    @db.VarChar(2048)
  statuses                Json
  active                  Boolean   @default(true)
  secret                  String    @db.VarChar(255)
  previousSecret          String?   @db.VarChar(255)
  previousSecretExpiresAt DateTime?
  createdAt               DateTime  @default(now())
  updatedAt               DateTime  @updatedAt

  customer   Customer          @relation(fields: [customerId], references: [id], onDelete: Cascade)
  outbox     WebhookOutbox[]
  deliveries WebhookDelivery[]

  @@index([customerId])
  @@map("webhook_endpoints")
}

model WebhookOutbox {
  id            String              @id @default(uuid()) @db.Char(36)
  webhookId     String              @db.Char(36)
  orderId       String              @db.Char(36)
  payload       String              @db.MediumText
  status        WebhookOutboxStatus @default(PENDING)
  attempts      Int                 @default(0)
  nextAttemptAt DateTime
  lastError     String?             @db.VarChar(500)
  deliveredAt   DateTime?
  createdAt     DateTime            @default(now())
  updatedAt     DateTime            @updatedAt

  webhook WebhookEndpoint @relation(fields: [webhookId], references: [id], onDelete: Cascade)

  @@index([status, createdAt])
  @@index([webhookId, orderId, createdAt])
  @@map("webhook_outbox")
}

model WebhookDeadLetter {
  id           String    @id @default(uuid()) @db.Char(36)
  eventId      String    @db.Char(36)
  webhookId    String    @db.Char(36)
  orderId      String    @db.Char(36)
  payload      String    @db.MediumText
  reason       String    @db.VarChar(500)
  attempts     Int
  failedAt     DateTime  @default(now())
  replayedAt   DateTime?
  replayedById String?   @db.Char(36)

  @@index([webhookId])
  @@map("webhook_dead_letter")
}

model WebhookDelivery {
  id             String   @id @default(uuid()) @db.Char(36)
  webhookId      String   @db.Char(36)
  eventId        String   @db.Char(36)
  attempt        Int
  success        Boolean
  payload        String   @db.MediumText
  responseStatus Int?
  responseBody   String?  @db.Text
  responseTimeMs Int
  errorCode      String?  @db.VarChar(64)
  createdAt      DateTime @default(now())

  webhook WebhookEndpoint @relation(fields: [webhookId], references: [id], onDelete: Cascade)

  @@index([webhookId, createdAt])
  @@map("webhook_deliveries")
}
```

Pontos que o código existente impõe:

- **`orderId` sem chave estrangeira.** O projeto permite apagar pedidos `CANCELLED`. Uma chave com restrição faria o `DELETE /orders/:id` falhar depois da feature.
- **`customerId` com `onDelete: Cascade`.** Hoje um cliente sem pedidos pode ser apagado. Sem a cascata, um webhook cadastrado bloquearia a remoção com um erro que o middleware não trata e devolve como 500. A limpeza de [tests/setup.ts](../tests/setup.ts), que apaga `customers`, também continua funcionando. Ela só não alcança `webhook_dead_letter`, que não tem chave estrangeira: os testes novos precisam limpar essa tabela.
- **`id` da outbox é o `event_id`.** O UUID nasce quando o evento entra na outbox ([09:25] Diego). Nas outras duas tabelas, a coluna `eventId` guarda esse valor.
- **`payload` como texto.** A assinatura depende dos bytes exatos. Uma coluna JSON do MySQL pode reordenar chaves.

## Fluxos detalhados

### FDD-FLUXO-01: criação do evento na outbox

```mermaid
sequenceDiagram
    participant A as API
    participant S as OrderService.changeStatus
    participant P as publishWebhookEvent
    participant DB as MySQL
    A->>S: PATCH /api/v1/orders/:id/status
    S->>DB: abre a transação
    S->>DB: valida transição, ajusta estoque, atualiza pedido e histórico
    S->>P: (tx, order, from, to)
    P->>DB: busca webhooks ativos do cliente
    alt algum webhook quer o status de destino
        P->>DB: insere uma linha por webhook
    else nenhum quer
        P-->>S: não grava nada
    end
    S->>DB: commit
```

1. `changeStatus` segue como hoje até gravar o histórico.
2. Chama `publishWebhookEvent(tx, order, from, to)` ([09:41] Bruno). Usa o `tx` recebido e nunca o cliente global.
3. A função busca os webhooks ativos do cliente e filtra por `toStatus`. Se nenhum quer o status, retorna sem gravar ([09:34] Bruno).
4. Para cada webhook interessado, gera um `event_id`, monta o payload ([09:52] Larissa) e grava uma linha (FDD-PI-02).
5. Qualquer erro sobe e desfaz a transação inteira ([09:40] Bruno).

Implementação de referência, em `src/modules/webhooks/webhook.publisher.ts` (novo):

```ts
import type { Order, OrderStatus, Prisma } from '@prisma/client';
import { v4 as uuidv4 } from 'uuid';

type WebhookOrder = Pick<Order, 'id' | 'orderNumber' | 'customerId' | 'totalCents'>;

export async function publishWebhookEvent(
  tx: Prisma.TransactionClient,
  order: WebhookOrder,
  fromStatus: OrderStatus,
  toStatus: OrderStatus,
): Promise<void> {
  const endpoints = await tx.webhookEndpoint.findMany({
    where: { customerId: order.customerId, active: true },
    select: { id: true, statuses: true },
  });
  const interested = endpoints.filter((e) => (e.statuses as OrderStatus[]).includes(toStatus));
  if (interested.length === 0) return;

  const now = new Date();
  await tx.webhookOutbox.createMany({
    data: interested.map((endpoint) => {
      const eventId = uuidv4();
      return {
        id: eventId,
        webhookId: endpoint.id,
        orderId: order.id,
        payload: JSON.stringify({
          event_id: eventId,
          event_type: 'order.status_changed',
          timestamp: now.toISOString(),
          order_id: order.id,
          order_number: order.orderNumber,
          from_status: fromStatus,
          to_status: toStatus,
          customer_id: order.customerId,
          total_cents: order.totalCents,
        }),
        nextAttemptAt: now,
        createdAt: now,
      };
    }),
  });
}
```

### FDD-FLUXO-02: processamento pelo worker

A cada 2 segundos ([09:09] Diego), o worker:

1. Agrupa por `webhookId` as linhas `PENDING`, `FAILED` ou `PROCESSING` com `nextAttemptAt` vencido, de webhooks ativos.
2. Para cada webhook que ainda não está em processamento, inicia um processamento próprio (FDD-PI-06). O controle é um conjunto de ids em memória, esvaziado em um `finally`.
3. Ao iniciar um webhook, devolve para `FAILED` as linhas dele que ficaram em `PROCESSING` (FDD-PI-07).
4. Dentro do webhook, busca um lote pequeno ([09:08] Diego), do mais antigo para o mais novo, sem os eventos que esperam um anterior do mesmo pedido (FDD-PI-05). Envia um por vez e busca o próximo lote até a consulta voltar vazia.

```sql
SELECT o.id
FROM webhook_outbox o
WHERE o.webhookId = ?
  AND o.status IN ('PENDING', 'FAILED')
  AND o.nextAttemptAt <= ?
  AND NOT EXISTS (
    SELECT 1
    FROM webhook_outbox e
    WHERE e.webhookId = o.webhookId
      AND e.orderId = o.orderId
      AND e.status <> 'DELIVERED'
      AND e.createdAt < o.createdAt
  )
ORDER BY o.createdAt ASC
LIMIT 20;
```

Para cada evento:

1. Relê o webhook, para usar `url`, `secret` e `active` atuais. Se ele ficou inativo, encerra o lote.
2. Confere o tamanho do payload. Acima de 64 KB não envia e vai direto para a DLQ (FDD-PI-09).
3. Se `attempts` já é 6, não envia e vai para a DLQ. Isso só acontece quando o último envio ficou sem resultado gravado.
4. Marca `PROCESSING`, soma 1 em `attempts` e já grava em `nextAttemptAt` a espera daquela tentativa (tabela do FDD-FLUXO-03; na sexta chamada, o próprio instante). Se o worker cair a partir daqui, o evento não volta antes da hora nem passa do teto de chamadas.
5. Assina o corpo e faz o `POST` com limite de 10 segundos ([09:42] Diego).
6. Em uma única transação, grava o resultado. Primeiro atualiza a outbox com `updateMany` pelo `id`. Se nenhuma linha mudou, o webhook foi removido durante o envio: descarta o resultado, registra `webhook_delivery_discarded` e segue. Se mudou, insere a entrega em `webhook_deliveries`. Com resposta 2xx, o evento fica `DELIVERED`. Nos outros casos, segue o FDD-FLUXO-03.

**Erro inesperado** (por exemplo, o banco cair na hora de gravar o resultado): é capturado por webhook, registrado como `webhook_worker_error` e encerra só o lote daquele webhook. O processo continua no ar. A linha que ficou em `PROCESSING` é recuperada no passo 3 da lista anterior.

```mermaid
stateDiagram-v2
    [*] --> PENDING: mudança de status
    PENDING --> PROCESSING: worker seleciona
    FAILED --> PROCESSING: espera vencida
    PROCESSING --> DELIVERED: resposta 2xx
    PROCESSING --> FAILED: falha
    PROCESSING --> DLQ: tentativas esgotadas
    PENDING --> DLQ: payload acima de 64 KB
    DLQ --> PENDING: replay por ADMIN
    DELIVERED --> [*]
```

`DLQ` no diagrama é a tabela `webhook_dead_letter`, e a linha sai da outbox ao entrar nela. Uma linha cujo envio ficou sem resultado gravado também passa de `PROCESSING` para `FAILED`.

Envio de referência, em `src/modules/webhooks/webhook.processor.ts` (novo):

```ts
import { createHmac } from 'node:crypto';

const REQUEST_TIMEOUT_MS = 10_000;

export function signPayload(body: string, secrets: string[]): string {
  return secrets
    .map((secret) => `sha256=${createHmac('sha256', secret).update(body, 'utf8').digest('hex')}`)
    .join(',');
}

type WebhookRequest = {
  url: string;
  webhookId: string;
  eventId: string;
  body: string;
  secrets: string[];
};

export function sendWebhook(request: WebhookRequest): Promise<Response> {
  return fetch(request.url, {
    method: 'POST',
    redirect: 'manual',
    signal: AbortSignal.timeout(REQUEST_TIMEOUT_MS),
    headers: {
      'Content-Type': 'application/json',
      'X-Event-Id': request.eventId,
      'X-Signature': signPayload(request.body, request.secrets),
      'X-Timestamp': new Date().toISOString(),
      'X-Webhook-Id': request.webhookId,
    },
    body: request.body,
  });
}
```

O `fetch` nativo existe no Node 20, versão mínima do [package.json](../package.json), então não há dependência nova.

O corpo da resposta é lido em partes, dentro do mesmo limite de 10 segundos. A leitura para em 65.535 bytes, para que uma resposta enorme não consuma a memória do worker.

### FDD-FLUXO-03: retry

`attempts` conta as chamadas feitas e é somado antes de cada envio. Na primeira chamada ele passa de 0 para 1. Ao falhar, indica a próxima espera ([09:17] Larissa):

| Chamada que falhou | Próxima em | Acumulado desde a primeira falha |
| --- | --- | --- |
| 1 (envio inicial) | 1 minuto | 1 min |
| 2 (1ª nova tentativa) | 5 minutos | 6 min |
| 3 (2ª) | 30 minutos | 36 min |
| 4 (3ª) | 2 horas | 2h36 |
| 5 (4ª) | 12 horas | 14h36 |
| 6 (5ª) | vai para a DLQ | |

O worker grava `status = FAILED`, `lastError` e `nextAttemptAt = agora + espera`. O acumulado ignora a duração de cada chamada. A contagem segue o [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) (FDD-PI-03).

### FDD-FLUXO-04: DLQ e replay

**Entrada na DLQ.** Em uma transação, o worker grava a entrega que falhou, se houve chamada, cria a linha em `webhook_dead_letter` com payload, motivo e horário ([09:18] Diego) e remove a linha da outbox.

**Replay.** Em uma transação, disparada pelo endpoint administrativo:

1. Busca o item. Se não existe, responde `WEBHOOK_DEAD_LETTER_NOT_FOUND`.
2. Confere se o webhook ainda existe. Se não, responde `WEBHOOK_NOT_FOUND`.
3. Marca `replayedAt` e `replayedById` com `updateMany` e a condição `replayedAt: null`. Se nenhuma linha mudou, alguém já reprocessou: responde `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`.
4. Insere o evento na outbox como `PENDING` ([09:18] Diego), com o mesmo `id` (o `event_id`) e o mesmo payload, `attempts = 0` e `nextAttemptAt` e `createdAt` no horário do replay.
5. Depois do commit, registra em log quem executou ([09:36] Sofia).

O evento reprocessado chega depois dos eventos seguintes do mesmo pedido, que já tinham sido liberados. O cliente percebe isso pelo `timestamp` do payload (veja o FDD-CONTRATO-08).

### FDD-FLUXO-05: rotação de secret

1. O cliente chama o endpoint de rotação.
2. A secret atual passa para `previousSecret`, com validade de 24 horas ([09:21] Sofia), e uma nova é gerada e devolvida. A gravação é um `updateMany` com duas condições: a secret ainda é a que foi lida, e não há rotação em curso. Se nenhuma linha mudou, responde 409. Sem isso, duas chamadas simultâneas devolveriam duas secrets e só uma valeria.
3. Durante as 24 horas, cada chamada leva as duas assinaturas (FDD-PI-10).
4. Depois do prazo, o worker assina só com a nova. A comparação é feita no envio e não precisa de tarefa agendada.

## Contratos públicos

Todos os caminhos usam o prefixo `/api/v1` de [app.ts](../src/app.ts) e exigem `Authorization: Bearer <token>`. A API usa `camelCase`, como os módulos atuais. O payload enviado ao cliente usa `snake_case`, como definido em [09:43] Diego.

Erros seguem o formato do middleware atual:

```json
{
  "error": {
    "code": "WEBHOOK_NOT_FOUND",
    "message": "Webhook not found"
  }
}
```

Além dos códigos listados em cada contrato, valem os genéricos do projeto: `400 VALIDATION_ERROR`, `401 UNAUTHORIZED` e `500 INTERNAL_SERVER_ERROR`.

### FDD-CONTRATO-01: cadastrar webhook

`POST /api/v1/webhooks`, qualquer usuário autenticado ([09:31] Marcos; papel em [09:37] Sofia).

Request:

```json
{
  "customerId": "8d0f2f5e-6f5b-4c0e-9f43-1a6f0c1b2d3e",
  "url": "https://integracao.cliente.example/webhooks/pedidos",
  "statuses": ["SHIPPED", "DELIVERED"]
}
```

Response `201 Created`:

```json
{
  "id": "3f1c9a52-7d7e-4a39-8f0b-5b2f6f1f9c11",
  "customerId": "8d0f2f5e-6f5b-4c0e-9f43-1a6f0c1b2d3e",
  "url": "https://integracao.cliente.example/webhooks/pedidos",
  "statuses": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "5f0c6d0e7b1a4c3f9e8d7c6b5a4938271605f4e3d2c1b0a99887766554433221",
  "createdAt": "2026-11-03T12:00:00.000Z",
  "updatedAt": "2026-11-03T12:00:00.000Z"
}
```

A `secret` é gerada por nós ([09:31] Marcos) e aparece só aqui e na rotação (FDD-PI-12).

| Status | Quando |
| --- | --- |
| 201 | Webhook criado |
| 400 `WEBHOOK_INVALID_URL` | URL inválida ou sem `https` |
| 404 `WEBHOOK_CUSTOMER_NOT_FOUND` | `customerId` não existe |

### FDD-CONTRATO-02: listar webhooks de um cliente

`GET /api/v1/webhooks?customerId=<uuid>&page=1&pageSize=20`, qualquer usuário autenticado ([09:33] Bruno). `customerId` é obrigatório. A paginação é a de [response.ts](../src/shared/http/response.ts). Não há corpo no request.

Response `200 OK`:

```json
{
  "data": [
    {
      "id": "3f1c9a52-7d7e-4a39-8f0b-5b2f6f1f9c11",
      "customerId": "8d0f2f5e-6f5b-4c0e-9f43-1a6f0c1b2d3e",
      "url": "https://integracao.cliente.example/webhooks/pedidos",
      "statuses": ["SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2026-11-03T12:00:00.000Z",
      "updatedAt": "2026-11-03T12:00:00.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

Cliente sem webhook, ou inexistente, devolve lista vazia, como a listagem de pedidos já faz.

### FDD-CONTRATO-03: editar webhook

`PATCH /api/v1/webhooks/:id`, qualquer usuário autenticado ([09:33] Bruno). Aceita `url`, `statuses` e `active`, todos opcionais.

Request:

```json
{
  "statuses": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true
}
```

Response `200 OK`:

```json
{
  "id": "3f1c9a52-7d7e-4a39-8f0b-5b2f6f1f9c11",
  "customerId": "8d0f2f5e-6f5b-4c0e-9f43-1a6f0c1b2d3e",
  "url": "https://integracao.cliente.example/webhooks/pedidos",
  "statuses": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true,
  "createdAt": "2026-11-03T12:00:00.000Z",
  "updatedAt": "2026-11-04T09:30:00.000Z"
}
```

| Status | Quando |
| --- | --- |
| 200 | Webhook atualizado |
| 400 `WEBHOOK_INVALID_URL` | URL inválida ou sem `https` |
| 404 `WEBHOOK_NOT_FOUND` | Webhook não existe |

Uma URL nova vale para os próximos envios, inclusive os pendentes. Uma lista de status nova vale só para as próximas mudanças, porque o filtro acontece na gravação ([09:34] Bruno).

### FDD-CONTRATO-04: remover webhook

`DELETE /api/v1/webhooks/:id`, qualquer usuário autenticado ([09:33] Bruno). Sem corpo no request e na resposta.

| Status | Quando |
| --- | --- |
| 204 | Webhook removido, com seus eventos pendentes e seu histórico (FDD-PI-13) |
| 404 `WEBHOOK_NOT_FOUND` | Webhook não existe |

### FDD-CONTRATO-05: rotacionar a secret

`POST /api/v1/webhooks/:id/rotate-secret`, qualquer usuário autenticado ([09:21] Sofia). Sem corpo no request. A reunião definiu a operação, mas não o caminho (FDD-PI-23).

Response `200 OK`:

```json
{
  "id": "3f1c9a52-7d7e-4a39-8f0b-5b2f6f1f9c11",
  "secret": "c2b1a09f8e7d6c5b4a39281706f5e4d3c2b1a0998877665544332211ffeeddcc",
  "previousSecretExpiresAt": "2026-11-05T09:30:00.000Z"
}
```

| Status | Quando |
| --- | --- |
| 200 | Nova secret gerada |
| 404 `WEBHOOK_NOT_FOUND` | Webhook não existe |
| 409 `WEBHOOK_SECRET_ROTATION_IN_PROGRESS` | A secret anterior ainda está nas 24 horas (FDD-PI-11) |

### FDD-CONTRATO-06: histórico de entregas

`GET /api/v1/webhooks/:id/deliveries?page=1&pageSize=100`, qualquer usuário autenticado ([09:34] Marcos). Ordem do mais recente para o mais antigo. O padrão e o máximo de `pageSize` são 100, para que a chamada sem parâmetros devolva os últimos 100 envios pedidos. Não há corpo no request.

Response `200 OK`:

```json
{
  "data": [
    {
      "id": "b7a4b0f6-0e57-4d0a-9c3e-2f7d6c5b4a39",
      "eventId": "0b9f4f0e-3a52-4a8c-9d6f-7c1e2d3f4a5b",
      "attempt": 1,
      "success": false,
      "payload": {
        "event_id": "0b9f4f0e-3a52-4a8c-9d6f-7c1e2d3f4a5b",
        "event_type": "order.status_changed",
        "timestamp": "2026-11-04T10:00:00.000Z",
        "order_id": "c1f0a3d2-5b6e-4f7a-8c9d-0e1f2a3b4c5d",
        "order_number": "ORD-000042",
        "from_status": "PROCESSING",
        "to_status": "SHIPPED",
        "customer_id": "8d0f2f5e-6f5b-4c0e-9f43-1a6f0c1b2d3e",
        "total_cents": 125000
      },
      "responseStatus": 503,
      "responseBody": "Service Unavailable",
      "responseTimeMs": 184,
      "errorCode": "WEBHOOK_DELIVERY_HTTP_ERROR",
      "createdAt": "2026-11-04T10:00:01.412Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 100, "total": 1, "totalPages": 1 }
}
```

| Status | Quando |
| --- | --- |
| 200 | Histórico devolvido |
| 404 `WEBHOOK_NOT_FOUND` | Webhook não existe |

### FDD-CONTRATO-07: replay de um item da DLQ

`POST /api/v1/admin/webhooks/dead-letter/:id/replay`, somente `ADMIN` ([09:35] Diego; papel em [09:36] Larissa). Sem corpo no request.

Response `202 Accepted`, porque o envio acontece depois, no worker (FDD-PI-23). O `:id` vem do log de entrada na DLQ (FDD-PI-21).

```json
{
  "deadLetterId": "e4d3c2b1-a098-4f7e-8d6c-5b4a39281706",
  "eventId": "0b9f4f0e-3a52-4a8c-9d6f-7c1e2d3f4a5b",
  "webhookId": "3f1c9a52-7d7e-4a39-8f0b-5b2f6f1f9c11",
  "status": "PENDING",
  "replayedAt": "2026-11-05T08:15:00.000Z"
}
```

| Status | Quando |
| --- | --- |
| 202 | Evento devolvido à outbox |
| 403 `FORBIDDEN` | Usuário sem papel `ADMIN` |
| 404 `WEBHOOK_DEAD_LETTER_NOT_FOUND` | Item não existe na DLQ |
| 404 `WEBHOOK_NOT_FOUND` | O webhook do evento foi removido |
| 409 `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | Item já reprocessado |

### FDD-CONTRATO-08: chamada enviada ao cliente

`POST` na URL cadastrada ([09:43] Diego; headers em [09:44] Diego e [09:44] Sofia).

```http
POST /webhooks/pedidos HTTP/1.1
Host: integracao.cliente.example
Content-Type: application/json
X-Event-Id: 0b9f4f0e-3a52-4a8c-9d6f-7c1e2d3f4a5b
X-Signature: sha256=0a4e7e352122436302cf47979a782790c6f3d3c8c7e9782fa15a16413452d364
X-Timestamp: 2026-11-04T10:00:01.228Z
X-Webhook-Id: 3f1c9a52-7d7e-4a39-8f0b-5b2f6f1f9c11

{"event_id":"0b9f4f0e-3a52-4a8c-9d6f-7c1e2d3f4a5b","event_type":"order.status_changed","timestamp":"2026-11-04T10:00:00.000Z","order_id":"c1f0a3d2-5b6e-4f7a-8c9d-0e1f2a3b4c5d","order_number":"ORD-000042","from_status":"PROCESSING","to_status":"SHIPPED","customer_id":"8d0f2f5e-6f5b-4c0e-9f43-1a6f0c1b2d3e","total_cents":125000}
```

A assinatura do exemplo é real: HMAC-SHA256 do corpo acima, sem quebra de linha no fim, com a secret do FDD-CONTRATO-01. A secret entra no cálculo como texto, do jeito que foi devolvida, sem decodificar o hexadecimal.

| Campo do payload | Significado |
| --- | --- |
| `event_id` | Identificador do evento, igual ao `X-Event-Id` e igual em todas as tentativas |
| `event_type` | Sempre `order.status_changed` nesta fase |
| `timestamp` | Momento em que o evento foi gravado, em ISO 8601 |
| `order_id`, `order_number` | Identificação do pedido |
| `from_status`, `to_status` | Status anterior e novo, com os valores de `OrderStatus` |
| `customer_id` | Cliente dono do pedido |
| `total_cents` | Valor total do pedido em centavos |

Os itens do pedido não vão no payload. Para detalhes, o cliente consulta `GET /orders/:id` ([09:43] Diego).

**O que o cliente precisa fazer:** responder 2xx em até 10 segundos, conferir `X-Signature` sobre o corpo bruto antes de interpretar o JSON e descartar `X-Event-Id` repetido ([09:25] Diego). Durante a rotação, aceitar a chamada se qualquer uma das assinaturas conferir. Para não voltar um pedido a um status antigo depois de um replay, comparar o `timestamp` com o do último evento aplicado àquele `order_id`.

## Matriz de erros

Todos os códigos do módulo usam o prefixo `WEBHOOK_` ([09:29] Larissa). `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL` e `WEBHOOK_SECRET_REQUIRED` foram citados na reunião ([09:28] Bruno). Os demais completam o "etc." daquela fala.

### Devolvidos pela API

| ID | Código | HTTP | Situação | Classe base |
| --- | --- | --- | --- | --- |
| FDD-ERRO-01 | `WEBHOOK_NOT_FOUND` | 404 | Webhook não existe | `AppError` |
| FDD-ERRO-02 | `WEBHOOK_INVALID_URL` | 400 | URL malformada ou sem `https` | `BadRequestError` |
| FDD-ERRO-03 | `WEBHOOK_CUSTOMER_NOT_FOUND` | 404 | Cliente do cadastro não existe | `AppError` |
| FDD-ERRO-04 | `WEBHOOK_SECRET_ROTATION_IN_PROGRESS` | 409 | Nova rotação durante as 24 horas | `ConflictError` |
| FDD-ERRO-05 | `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | Item não existe na DLQ | `AppError` |
| FDD-ERRO-06 | `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | 409 | Item já reprocessado | `ConflictError` |

### Registrados pelo worker

Não viram resposta HTTP. Aparecem em `lastError` e no `reason` da DLQ. O histórico traz o `errorCode` só quando houve chamada, ou seja, nos códigos 07 a 09.

| ID | Código | Situação | Tratamento |
| --- | --- | --- | --- |
| FDD-ERRO-07 | `WEBHOOK_DELIVERY_TIMEOUT` | Sem resposta completa em 10 segundos | Nova tentativa |
| FDD-ERRO-08 | `WEBHOOK_DELIVERY_HTTP_ERROR` | Resposta fora da faixa 2xx | Nova tentativa |
| FDD-ERRO-09 | `WEBHOOK_DELIVERY_NETWORK_ERROR` | Falha de DNS, conexão ou TLS | Nova tentativa |
| FDD-ERRO-10 | `WEBHOOK_PAYLOAD_TOO_LARGE` | Payload acima de 64 KB | DLQ direto, sem envio |
| FDD-ERRO-11 | `WEBHOOK_SECRET_REQUIRED` | Webhook sem secret utilizável na hora de assinar | Nova tentativa, sem envio |
| FDD-ERRO-12 | `WEBHOOK_DELIVERY_INTERRUPTED` | O worker caiu ou falhou antes de gravar o resultado | Nova tentativa |

`WEBHOOK_SECRET_REQUIRED` não faz sentido no cadastro, porque a secret é gerada por nós ([09:31] Marcos). Por isso ele aparece aqui como proteção do worker: nenhuma chamada sai sem assinatura.

## Estratégias de resiliência

| ID | Situação | Estratégia | Origem |
| --- | --- | --- | --- |
| FDD-RES-01 | Cliente lento | Limite de 10 segundos para a chamada inteira, contando a leitura da resposta | [09:42] Diego |
| FDD-RES-02 | Cliente fora do ar | Novas tentativas em 1m, 5m, 30m, 2h e 12h | [09:17] Larissa |
| FDD-RES-03 | Tentativas esgotadas | DLQ e replay manual. Este é o fallback da feature; não há canal alternativo, porque o e-mail ficou fora ([09:37] Larissa) | [09:18] Diego |
| FDD-RES-04 | Resposta perdida depois de processada | Reenvio com o mesmo `event_id` e deduplicação no cliente | [09:25] Diego |
| FDD-RES-05 | Falha ao gravar o evento | Rollback da mudança de status | [09:40] Bruno |
| FDD-RES-06 | Queda do worker ou erro ao gravar o resultado | A linha em `PROCESSING` volta para `FAILED` e respeita a espera já gravada (FDD-PI-07) | [09:08] Diego |
| FDD-RES-07 | Reinício da API | O worker é outro processo e continua enviando | [09:11] Diego |
| FDD-RES-08 | Encerramento do worker | Nos mesmos sinais tratados em [server.ts](../src/server.ts), `SIGINT` e `SIGTERM`, para de buscar eventos, espera os envios em andamento (no máximo 10 segundos cada) e só então fecha o banco. O `server.ts` de hoje não espera, então o trecho não pode ser só copiado | [src/server.ts](../src/server.ts) |

Se o evento for processado pelo cliente, mas o worker cair antes de gravar o resultado, ele será reenviado. É o comportamento esperado do at-least-once ([09:24] Diego).

## Observabilidade

O projeto usa Pino e não tem biblioteca de métricas nem de tracing. A decisão foi reaproveitar ao máximo o que existe ([09:30] Larissa), e este documento estende isso a métricas e tracing. A reunião não definiu indicadores nem limites de alerta. O conjunto abaixo é o mínimo para operar a feature com o que existe.

### Logs

Logs estruturados com nome de evento em `snake_case`, como `server_started` e `http_request` hoje. O worker usa `logger.child({ component: 'webhook-worker' })`.

| ID | Evento | Nível | Campos |
| --- | --- | --- | --- |
| FDD-OBS-01 | `webhook_delivery_succeeded` | info | `eventId`, `webhookId`, `orderId`, `attempt`, `responseStatus`, `responseTimeMs` |
| FDD-OBS-02 | `webhook_delivery_failed` | warn | os mesmos, mais `errorCode` e `nextAttemptAt` |
| FDD-OBS-03 | `webhook_moved_to_dead_letter` | error | `deadLetterId`, `eventId`, `webhookId`, `orderId`, `reason` |
| FDD-OBS-04 | `webhook_dead_letter_replayed` | info | `deadLetterId`, `eventId`, `userId`, `requestId` ([09:36] Sofia) |
| FDD-OBS-05 | `webhook_worker_started`, `webhook_worker_stopped` | info | `signal` na parada |
| FDD-OBS-13 | `webhook_delivery_discarded` | warn | `eventId`, `webhookId`. Webhook removido durante o envio |
| FDD-OBS-14 | `webhook_worker_error` | error | `err`, `webhookId`, `eventId`. Erro inesperado, com o processo no ar |

Secret, assinatura e payload nunca vão para o log. Já houve vazamento de secret por log, do lado de um cliente ([09:22] Diego).

### Métricas

Calculadas a partir dos logs e das tabelas.

| ID | Métrica | Como obter |
| --- | --- | --- |
| FDD-OBS-06 | Tempo entre a mudança e o primeiro envio, comparado à meta de 10 segundos ([09:02] Marcos) | Primeira linha de cada `eventId` em `webhook_deliveries`: `createdAt` menos `responseTimeMs` menos o `timestamp` do payload. Eventos que esperaram um anterior do mesmo pedido entram em uma conta à parte |
| FDD-OBS-07 | Taxa de sucesso por webhook | `webhook_deliveries`, por `success` |
| FDD-OBS-08 | Fila acumulada e idade do evento mais antigo | `webhook_outbox` com status diferente de `DELIVERED` |
| FDD-OBS-09 | Itens na DLQ sem replay | `webhook_dead_letter` com `replayedAt` nulo |
| FDD-OBS-10 | Envios por webhook por minuto, para decidir sobre o limite de envio ([09:39] Diego) | `webhook_deliveries`, por `createdAt` |

### Tracing

| ID | Trecho | Como rastrear |
| --- | --- | --- |
| FDD-OBS-11 | Do request até o evento | O log `http_request` de [request-logger.middleware.ts](../src/middlewares/request-logger.middleware.ts) traz `requestId` e o caminho com o id do pedido; a outbox traz `orderId` |
| FDD-OBS-12 | Do evento até o cliente | `eventId` liga outbox, entregas, DLQ, logs e o `X-Event-Id` recebido pelo cliente |

Tracing distribuído, com spans, exigiria uma dependência nova e não foi pedido.

## Integração com o sistema existente

| ID | Arquivo | O que muda |
| --- | --- | --- |
| FDD-INT-01 | [src/modules/orders/order.service.ts](../src/modules/orders/order.service.ts) | `changeStatus` chama `publishWebhookEvent(tx, order, from, to)` depois de gravar o histórico e antes de recarregar o pedido. O construtor não muda |
| FDD-INT-02 | [src/modules/orders/order.status.ts](../src/modules/orders/order.status.ts) | Sem mudança. A máquina de estados define quais status podem ser destino e, portanto, quais o cliente pode escolher |
| FDD-INT-03 | [prisma/schema.prisma](../prisma/schema.prisma) | Novos modelos, relação inversa em `Customer` e uma migration |
| FDD-INT-04 | [src/shared/errors/http-errors.ts](../src/shared/errors/http-errors.ts) e [src/shared/errors/index.ts](../src/shared/errors/index.ts) | Novas classes de erro `WEBHOOK_*` e sua exportação |
| FDD-INT-05 | [src/middlewares/error.middleware.ts](../src/middlewares/error.middleware.ts) | Sem mudança. Já trata qualquer `AppError` ([09:29] Bruno) |
| FDD-INT-06 | [src/middlewares/auth.middleware.ts](../src/middlewares/auth.middleware.ts) | Sem mudança. As rotas usam `authenticate`, e o replay usa também `requireRole('ADMIN')` ([09:36] Larissa) |
| FDD-INT-07 | [src/middlewares/validate.middleware.ts](../src/middlewares/validate.middleware.ts) | Sem mudança. Valida corpo, query e parâmetros com Zod |
| FDD-INT-08 | [src/app.ts](../src/app.ts) e [src/routes/index.ts](../src/routes/index.ts) | Montagem do módulo em `buildControllers` e registro de `/webhooks` e `/admin/webhooks` em `buildApiRouter` |
| FDD-INT-09 | [src/config/database.ts](../src/config/database.ts) | Sem mudança. O worker importa o módulo e, por ser outro processo, recebe a própria instância ([09:30] Bruno) |
| FDD-INT-10 | [src/shared/logger/index.ts](../src/shared/logger/index.ts) | Acrescentar `secret`, `previousSecret`, `*.secret` e `*.previousSecret` à lista `redactPaths`. O `*` cobre só um nível, por isso os dois formatos |
| FDD-INT-11 | [package.json](../package.json) | Script `worker` ([09:11] Larissa), como `node --env-file=.env dist/worker.js`, e `worker:dev` com `tsx watch` |

**`changeStatus`, com o ponto de inserção:**

```ts
await tx.orderStatusHistory.create({
  data: {
    orderId: id,
    fromStatus: from,
    toStatus: to,
    changedById: userId,
    reason: input.reason ?? null,
  },
});

await publishWebhookEvent(tx, order, from, to);

const refreshed = await tx.order.findUnique({
```

**Erros.** `NotFoundError` e `ValidationError` têm código fixo. Para devolver `WEBHOOK_NOT_FOUND`, a classe nova estende `AppError` direto:

```ts
export class WebhookNotFoundError extends AppError {
  constructor() {
    super('Webhook not found', 404, 'WEBHOOK_NOT_FOUND');
  }
}

export class WebhookInvalidUrlError extends BadRequestError {
  constructor(details?: ErrorDetails) {
    super('Webhook URL must be a valid https URL', 'WEBHOOK_INVALID_URL', details);
  }
}
```

**URL `https`.** A regra é um schema Zod ([09:23] Sofia), mas o `validate` transforma qualquer falha do Zod em `VALIDATION_ERROR`. Para devolver `WEBHOOK_INVALID_URL` ([09:28] Bruno), o schema do corpo aceita `url` como texto. O service aplica o `webhookUrlSchema`, que exige `https` e no máximo 2.048 caracteres (tamanho da coluna), com `safeParse`, e lança `WebhookInvalidUrlError`. Vale no cadastro e na edição.

**Arquivos a criar:**

| Arquivo | Conteúdo |
| --- | --- |
| `src/worker.ts` (novo) | Entrada do processo: partida, loop e encerramento |
| `src/modules/webhooks/webhook.routes.ts` (novo) | Rotas do cadastro e rotas administrativas |
| `src/modules/webhooks/webhook.controller.ts` (novo) | Adaptação HTTP |
| `src/modules/webhooks/webhook.service.ts` (novo) | Regras de cadastro, rotação, histórico e replay |
| `src/modules/webhooks/webhook.repository.ts` (novo) | Acesso às tabelas |
| `src/modules/webhooks/webhook.schemas.ts` (novo) | Schemas Zod |
| `src/modules/webhooks/webhook.publisher.ts` (novo) | `publishWebhookEvent` |
| `src/modules/webhooks/webhook.processor.ts` (novo) | Seleção, assinatura, envio, retry e DLQ |

A pasta, os cinco arquivos do padrão e a entrada do worker vêm de [09:27] Bruno e [09:28] Bruno.

## Dependências e compatibilidade

| ID | Item | Detalhe |
| --- | --- | --- |
| FDD-DEP-01 | Banco | Mesmo MySQL e mesma `DATABASE_URL` ([09:30] Bruno). A migration só cria tabelas e pode subir antes do código |
| FDD-DEP-02 | Ambiente do worker | [env.ts](../src/config/env.ts) encerra o processo se `JWT_SECRET` faltar. O worker não usa essa variável, mas precisa dela no ambiente |
| FDD-DEP-03 | Deploy | Um segundo processo, com exatamente uma instância ([09:12] Diego) |
| FDD-DEP-04 | Bibliotecas | Nenhuma nova. `fetch` e `crypto` são do Node 20; `uuid` e `zod` já estão no projeto |
| FDD-DEP-05 | API atual | Nenhuma rota ou resposta existente muda |
| FDD-DEP-06 | Revisão de segurança | Pelo menos dois dias úteis antes do deploy, com foco em HMAC e geração de secret ([09:46] Sofia) |
| FDD-DEP-07 | Portal do desenvolvedor | Documentar integração e deduplicação ([09:26] Marcos, [09:40] Marcos) |

**Ordem de implantação:** migration, API, worker. Se for preciso desfazer, pare o worker e volte a API. As tabelas podem ficar.

## Propostas de implementação

Nenhum item desta tabela foi decidido na reunião. Cada um resolve uma lacuna que a fala ou o arquivo da última coluna deixou.

| ID | Proposta | Motivo | Lacuna em |
| --- | --- | --- | --- |
| FDD-PI-01 | `customerId` no corpo do `POST` e na query do `GET` | A reunião deixou corpo ou caminho. O módulo de pedidos já faz assim em [order.schemas.ts](../src/modules/orders/order.schemas.ts) | [09:32] Larissa |
| FDD-PI-02 | Uma linha de outbox por webhook interessado, cada uma com o seu `event_id` | Um cliente pode ter vários webhooks, e cada um falha em ritmo próprio. Com um `event_id` repetido entre eles, quem deduplica só por `X-Event-Id` descartaria o segundo aviso | [09:44] Sofia |
| FDD-PI-03 | "5 tentativas" são cinco novas tentativas após o envio inicial | Só assim as cinco esperas são usadas e somam quase 15 horas | [09:17] Diego |
| FDD-PI-04 | `FAILED` na outbox significa "falhou e aguarda nova tentativa" | A falha definitiva sai da outbox, então o status "falhou" precisa de outro sentido | [09:08] Diego |
| FDD-PI-05 | Evento de um pedido espera o anterior do mesmo pedido ser entregue ou ir para a DLQ | Sem isso, uma nova tentativa chegaria depois do evento seguinte e quebraria a ordem por pedido | [09:13] Larissa |
| FDD-PI-06 | Envio simultâneo entre webhooks, um por vez dentro de cada webhook, no mesmo processo | Um cliente lento consumiria os 10 segundos dos demais. Continua sendo um único worker | [09:42] Diego |
| FDD-PI-07 | Linha em `PROCESSING` de um webhook que não está em processamento volta para `FAILED` | Com uma única instância, essa linha só pode ser de um envio interrompido. Vale na partida e com o worker no ar | [09:08] Diego |
| FDD-PI-08 | Sucesso é resposta 2xx. Redirecionamento não é seguido e conta como falha | Só o timeout foi definido como falha. Seguir redirecionamento permitiria sair do `https` | [09:42] Diego |
| FDD-PI-09 | O limite de 64 KB (65.536 bytes em UTF-8) é conferido no worker, e o evento vai direto para a DLQ | Conferir na gravação faria o erro desfazer a mudança de status. Tentar de novo não reduz o tamanho | [09:24] Larissa |
| FDD-PI-10 | `X-Signature` no formato `sha256=<hex>`; na rotação, duas assinaturas separadas por vírgula, a nova primeiro | A antiga precisa continuar conferindo por 24 horas, e só nós sabemos quando o prazo acaba | [09:21] Sofia |
| FDD-PI-11 | Nova rotação durante as 24 horas é recusada com 409 | Aceitar encurtaria o prazo prometido para a secret anterior | [09:21] Sofia |
| FDD-PI-12 | Secret de 32 bytes aleatórios do `crypto`, em hexadecimal, devolvida só na criação e na rotação | Geração e guarda não foram detalhadas. Passa pela revisão de segurança | [09:46] Sofia |
| FDD-PI-13 | Remover o webhook apaga seus eventos pendentes e seu histórico; a DLQ fica. Remover o cliente remove os webhooks dele | Sem cadastro não há para onde enviar. A DLQ serve de evidência | [09:33] Bruno |
| FDD-PI-14 | `statuses` exige ao menos um item e não aceita `PENDING` | Nenhuma transição leva a `PENDING`, então a inscrição nunca dispararia | [src/modules/orders/order.status.ts](../src/modules/orders/order.status.ts) |
| FDD-PI-15 | Webhook inativo não gera eventos novos, e os pendentes esperam a reativação | O estado ativo foi citado sem explicar o efeito | [09:21] Bruno |
| FDD-PI-16 | Tabela `webhook_deliveries`, uma linha por chamada. Resposta cortada em 65.535 bytes, limite da coluna `Text` | O histórico pede resposta e tempo, que a outbox não guarda | [09:34] Marcos |
| FDD-PI-17 | Cada item da DLQ é reprocessado uma vez, com o mesmo `event_id`. Se falhar de novo, vira outro item | Evita envio duplicado por clique repetido e mantém a deduplicação do cliente | [09:18] Diego |
| FDD-PI-18 | `X-Timestamp` em ISO 8601, UTC | Mesmo formato do payload | [09:44] Diego |
| FDD-PI-19 | Lote inicial de 20 eventos por webhook, em constante no código | "Batch pequeno" não tem número. Ajustar com a medição real | [09:08] Diego |
| FDD-PI-20 | Secret legível na coluna do banco, como no modelo acima, até a revisão de segurança definir a proteção | Para assinar é preciso recuperar o valor. A coluna pode mudar conforme a resposta da RFC-QA-07 | [09:46] Sofia |
| FDD-PI-21 | O administrador encontra o id da DLQ no log `webhook_moved_to_dead_letter` ou no banco | Resolve o replay sem criar um endpoint que ninguém pediu. A alternativa é uma listagem (RFC-QA-10) | [09:18] Diego |
| FDD-PI-22 | Criar um pedido não gera evento | A integração combinada fica no `changeStatus`. A criação não foi citada | [09:40] Bruno |
| FDD-PI-23 | Caminho `/rotate-secret`, resposta 202 no replay e paginação no histórico além dos 100 últimos | Detalhes de contrato que a reunião não fixou | [09:21] Sofia |

## Critérios de aceite técnicos

| ID | Critério | Requisito |
| --- | --- | --- |
| FDD-CA-01 | Dado um webhook que quer `PAID`, quando o pedido vai para `PAID`, então existe uma linha na outbox com `from_status` e `to_status` corretos | PRD-FR-01 |
| FDD-CA-02 | Dada uma falha na gravação da outbox, então o status, o estoque e o histórico do pedido não mudam | PRD-FR-01 |
| FDD-CA-03 | Dada uma transição recusada, por exemplo por falta de estoque, então nenhuma linha é criada na outbox | PRD-FR-01 |
| FDD-CA-04 | Dado que nenhum webhook do cliente quer o status, então nada é gravado | PRD-FR-02 |
| FDD-CA-05 | A chamada recebida tem os cinco headers e todos os campos do FDD-CONTRATO-08, sem os itens do pedido | PRD-FR-03, PRD-FR-04 |
| FDD-CA-06 | Com o corpo bruto e a secret, o receptor recalcula a mesma assinatura. Um byte alterado faz a conferência falhar | PRD-FR-05 |
| FDD-CA-07 | Com o receptor respondendo na hora, a primeira chamada chega em menos de 10 segundos | PRD-NFR-01 |
| FDD-CA-08 | Com o receptor falhando sempre, as chamadas seguem as esperas de 1m, 5m, 30m, 2h e 12h, e depois o evento está na DLQ e fora da outbox | PRD-FR-06, PRD-FR-07 |
| FDD-CA-09 | Um receptor que demora mais de 10 segundos gera `WEBHOOK_DELIVERY_TIMEOUT` e nova tentativa | PRD-NFR-03 |
| FDD-CA-10 | Com o primeiro evento de um pedido em espera, o segundo do mesmo pedido não é enviado, e eventos de outros pedidos são | PRD-NFR-05 |
| FDD-CA-11 | Com um webhook sem resposta, os demais continuam recebendo dentro da meta | PRD-NFR-01 |
| FDD-CA-12 | Replay por `OPERATOR` responde 403. Por `ADMIN`, responde 202, devolve o evento com o mesmo `event_id` e registra o usuário no log | PRD-FR-08, PRD-FR-09 |
| FDD-CA-13 | Cadastro com `http://` responde 400 `WEBHOOK_INVALID_URL` | PRD-FR-10, PRD-FR-16 |
| FDD-CA-14 | A secret aparece na criação e na rotação, e em nenhuma listagem, edição ou log | PRD-FR-10, PRD-FR-14 |
| FDD-CA-15 | Nas 24 horas após a rotação, as duas secrets validam a chamada. Depois, só a nova | PRD-FR-14 |
| FDD-CA-16 | O histórico mostra sucesso ou falha, payload, resposta e tempo, do mais recente para o mais antigo | PRD-FR-15 |
| FDD-CA-17 | Reiniciar o worker durante um envio não perde o evento | PRD-NFR-02, PRD-NFR-06 |
| FDD-CA-18 | Payload acima de 64 KB não é enviado e aparece na DLQ com `WEBHOOK_PAYLOAD_TOO_LARGE` | PRD-NFR-04 |
| FDD-CA-19 | Os testes atuais em [orders.test.ts](../tests/orders.test.ts) e [auth.test.ts](../tests/auth.test.ts) passam sem alteração | FDD-DEP-05 |
| FDD-CA-20 | A listagem devolve só os webhooks do cliente informado, paginados e sem secret | PRD-FR-11 |
| FDD-CA-21 | Edição com URL `http` responde 400. Com `active: false`, o webhook para de gerar eventos, e os pendentes só saem depois da reativação | PRD-FR-12, PRD-FR-16 |
| FDD-CA-22 | Remover um webhook com evento pendente ou em envio responde 204, e o worker continua atendendo os demais | PRD-FR-13 |
| FDD-CA-23 | Com falha ao gravar o resultado de um envio, o evento volta a ser tentado depois da espera, sem reiniciar o worker e sem passar de seis chamadas | PRD-FR-06, PRD-NFR-02 |
| FDD-CA-24 | Duas rotações simultâneas: uma responde 200 e a outra 409 | PRD-FR-14 |

## Riscos e mitigação

A probabilidade e o impacto são avaliação deste documento. A reunião não classificou riscos.

| ID | Risco | Prob. | Impacto | Mitigação |
| --- | --- | --- | --- | --- |
| FDD-RISCO-01 | Erro ou lentidão em `publishWebhookEvent` trava a mudança de status ([09:40] Bruno) | Média | Alto | Só uma leitura e uma gravação na função; FDD-CA-02 e FDD-CA-03 |
| FDD-RISCO-02 | Duas instâncias do worker no ar, por exemplo durante o deploy, enviam duplicado e fora de ordem ([09:12] Diego) | Média | Médio | Parar a antiga antes de subir a nova; o cliente deduplica pelo `event_id` |
| FDD-RISCO-03 | Um evento em falha segura os próximos do mesmo pedido, efeito da FDD-PI-05 ([09:13] Larissa). As esperas se somam: com o cliente fora do ar, o quarto evento de um pedido só teria o primeiro envio após cerca de 44 horas | Média | Médio | Confirmar a escolha com Diego; a outra opção é entregar fora de ordem |
| FDD-RISCO-04 | URL `https` que aponta para a rede interna faz o worker chamar serviços internos. A validação combinada cobre só o protocolo ([09:23] Sofia) | Média | Alto | Levar à revisão de segurança antes do deploy |
| FDD-RISCO-05 | Usuário autenticado gerencia o webhook de outro cliente: não há vínculo entre `User` e `Customer` em [schema.prisma](../prisma/schema.prisma) | Média | Alto | Decidir em RFC-QA-08; a permissão ampla foi aceita "por enquanto" ([09:37] Sofia) |
| FDD-RISCO-06 | O registro público aceita `role: ADMIN` ([auth.schemas.ts](../src/modules/auth/auth.schemas.ts)), e assim qualquer pessoa alcança o replay | Média | Alto | Corrigir o registro em tarefa separada, antes de expor o endpoint |
| FDD-RISCO-07 | Duas mudanças simultâneas no mesmo pedido leem o mesmo status inicial, porque `changeStatus` não bloqueia a linha ([order.service.ts](../src/modules/orders/order.service.ts)). Os dois eventos sairiam com o mesmo `from_status` | Baixa | Médio | Comportamento que já existe; tratar em tarefa separada |
| FDD-RISCO-08 | Outbox e histórico crescem sem limpeza, já que o arquivamento ficou fora ([09:08] Diego) | Alta | Baixo | Acompanhar o tamanho e planejar o arquivamento |
| FDD-RISCO-09 | Um webhook removido no instante entre a leitura e a gravação em `publishWebhookEvent` faz a chave estrangeira recusar a linha e desfaz a mudança de status ([09:40] Bruno) | Baixa | Médio | A repetição da chamada funciona, porque o webhook já não existe. Se aparecer na prática, ler os webhooks com `FOR SHARE` |
