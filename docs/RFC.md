# RFC: Sistema de Webhooks de Notificação de Pedidos

## Metadados

| Campo | Valor |
| --- | --- |
| Autor | Diogo Simão, a partir das decisões da reunião conduzida por Larissa (Tech Lead) |
| Status | Em revisão |
| Data | 16/12/2026, dia da redação. A transcrição diz só "quinta-feira, 09:00", então os prazos citados são relativos à reunião |
| Revisores | Larissa (Tech Lead), Bruno (Pedidos), Diego (Plataforma), Sofia (Segurança), Marcos (Produto) |
| Próximo passo | Sessão de revisão de Larissa com Bruno e Diego antes do início do código ([09:50] Larissa) |

## Resumo executivo (TL;DR)

Propomos avisar os clientes B2B por webhook quando o status de um pedido mudar. O evento é gravado em uma tabela de outbox no MySQL, na mesma transação da mudança de status. Um worker em processo separado lê a tabela a cada 2 segundos e chama o endpoint do cliente, com assinatura HMAC-SHA256. Falhas geram novas tentativas por quase 15 horas e, depois disso, vão para uma tabela de DLQ com replay manual. A estimativa é de três sprints ([09:46] Larissa).

Pedimos revisão em especial nos pontos que a reunião não fechou, listados em [Questões em aberto](#questões-em-aberto).

## Contexto e problema

Atlas Comercial, MaxDistribuição e Nova Cargo pediram formalmente notificação em tempo real. Hoje eles consultam `GET /orders` de tempos em tempos, o que deixa a integração lenta e cara. A Atlas sinalizou que pode migrar para um concorrente ([09:00] Marcos). Para esses clientes, abaixo de 10 segundos já é tempo real ([09:02] Marcos).

A aplicação não tem nenhum mecanismo de evento, fila ou notificação externa. A mudança de status se concentra no método `changeStatus` de [order.service.ts](../src/modules/orders/order.service.ts), dentro de uma transação que já é pesada ([09:04] Bruno).

## Proposta técnica

```mermaid
flowchart LR
    A[API: changeStatus] -->|mesma transação| B[(MySQL: webhook_outbox)]
    W[Worker: processo separado] -->|polling a cada 2s| B
    W -->|HTTPS assinado| C[Endpoint do cliente]
    W -->|tentativas esgotadas| D[(MySQL: webhook_dead_letter)]
    D -->|replay por ADMIN| B
```

1. **Registro do evento.** A mudança de status e o evento são confirmados juntos ou desfeitos juntos. Só entram eventos que algum webhook do cliente quer receber ([09:34] Bruno). O conteúdo é guardado pronto, como retrato daquele momento ([09:52] Larissa).
2. **Entrega.** Um único worker envia os eventos na ordem em que foram criados. A ordem vale por pedido, sem promessa entre pedidos diferentes ([09:13] Larissa).
3. **Falha.** Cliente fora do ar ou lento entra em novas tentativas com espera crescente. Esgotadas as tentativas, o evento vai para a DLQ, e um administrador pode reprocessá-lo.
4. **Garantia.** A entrega é at-least-once. O cliente usa `X-Event-Id` para descartar repetições ([09:26] Larissa).
5. **Segurança.** Cada endpoint tem a sua secret, com rotação e 24 horas de convivência entre a antiga e a nova. Só aceitamos URL `https` ([09:23] Sofia).
6. **Código.** A feature é um módulo como os outros, com os padrões de erro, validação e log que já existem ([09:30] Larissa).

A API ganha o cadastro de webhooks, a troca de secret, o histórico de entregas e o replay administrativo. Contratos, modelo de dados e fluxos detalhados estão no [FDD](FDD.md).

## Alternativas consideradas

| ID | Alternativa | Por que saiu | O que abrimos mão |
| --- | --- | --- | --- |
| RFC-ALT-01 | Chamar o cliente de forma síncrona no `changeStatus` | Cliente lento travaria outros pedidos; cliente fora do ar forçaria rollback ([09:04] Bruno) | Entrega imediata, sem a espera do polling |
| RFC-ALT-02 | Redis Streams | Mais infraestrutura para um time pequeno operar ([09:07] Larissa, [09:07] Diego) | Uma fila pronta, sem construir a leitura da tabela |
| RFC-ALT-03 | Trigger do banco em vez de polling | Trigger no MySQL não avisa processo externo ([09:09] Diego) | Reação mais rápida que 2 segundos |
| RFC-ALT-04 | Garantia exactly-once | Exige coordenação dos dois lados ([09:25] Diego) | O cliente fica responsável por deduplicar |

As demais alternativas, menores, estão nos ADRs.

## Questões em aberto

### Levantadas na reunião

| ID | Questão | Situação |
| --- | --- | --- |
| RFC-QA-01 | Limitar a quantidade de envios por cliente? Cinquenta pedidos mudando em um minuto geram cinquenta chamadas ([09:38] Diego) | Observar e decidir depois ([09:39] Larissa) |
| RFC-QA-02 | Como escalar além de um worker sem perder a ordem por pedido? | Adiado. Caminhos citados: particionar por `order_id` ou lock pessimista ([09:13] Diego) |
| RFC-QA-03 | Restringir quem pode gerenciar webhooks? | Por enquanto, qualquer usuário autenticado. Pode endurecer depois ([09:37] Sofia) |
| RFC-QA-04 | Avisar o cliente por e-mail quando o webhook dele falha? | Fora desta fase; reavaliar após medir o impacto ([09:37] Larissa) |

### Encontradas ao escrever os documentos

Estas lacunas apareceram no cruzamento da transcrição com o código. Ninguém decidiu sobre elas na reunião. Quando a implementação depende da resposta, o FDD traz uma proposta marcada como tal.

| ID | Questão | Para quem |
| --- | --- | --- |
| RFC-QA-05 | "5 tentativas" são cinco novas tentativas após o primeiro envio? Só assim a conta de quase 15 horas fecha ([09:17] Diego). O [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) adota essa leitura | Diego, Larissa |
| RFC-QA-06 | Durante as 24 horas de convivência, com qual secret assinamos ([09:21] Sofia)? O FDD propõe enviar as duas assinaturas | Sofia |
| RFC-QA-07 | Como proteger a secret no banco, o que fazer com secret vazada e como impedir URL que aponte para a rede interna? A reunião citou um vazamento ([09:22] Diego), mas não a revogação imediata nem os outros dois pontos; a revisão de segurança já está prevista ([09:46] Sofia) | Sofia |
| RFC-QA-08 | Há usuários que representam o cliente ([09:32] Marcos), mas o modelo `User` em [schema.prisma](../prisma/schema.prisma) não tem vínculo com `Customer`. Hoje um usuário poderia gerenciar webhooks de qualquer cliente | Marcos, Sofia |
| RFC-QA-09 | O cadastro público em [auth.schemas.ts](../src/modules/auth/auth.schemas.ts) aceita `role: ADMIN`. Qualquer pessoa pode se registrar como administrador, o que esvazia a proteção do replay | Sofia |
| RFC-QA-10 | Como o administrador encontra o id de um item na DLQ? A reunião definiu o replay ([09:18] Diego), mas nenhuma listagem | Diego |

## Impacto e riscos

**Impacto no que existe.** A mudança sensível é uma chamada nova dentro da transação do `changeStatus` ([09:40] Bruno). O banco ganha tabelas novas, e o deploy ganha um segundo processo. Os contratos atuais da API não mudam.

| ID | Risco | Como tratamos |
| --- | --- | --- |
| RFC-RISCO-01 | Erro no código de webhooks impede a mudança de status, já que tudo está na mesma transação ([09:40] Bruno) | Manter o trecho mínimo e cobri-lo com testes de ponta a ponta |
| RFC-RISCO-02 | Um cliente lento atrasa os demais, porque há um único worker e cada chamada pode levar 10 segundos ([09:42] Diego) | O FDD propõe isolar o envio por webhook dentro do mesmo processo |
| RFC-RISCO-03 | Cliente não deduplica e processa o evento duas vezes ([09:25] Sofia) | Destaque na documentação do portal ([09:26] Marcos) |
| RFC-RISCO-04 | O prazo não fecha: a Atlas espera para o fim de novembro ([09:45] Marcos), e a revisão de segurança precisa de ao menos dois dias úteis ([09:46] Sofia) | Agendar a revisão já no início e tratá-la como condição para o deploy |

## Decisões relacionadas

- [ADR-001: Outbox no MySQL existente](adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002: Worker em processo separado, com polling de 2 segundos](adrs/ADR-002-worker-separado-em-polling.md)
- [ADR-003: Retry com backoff e DLQ em tabela separada](adrs/ADR-003-retry-com-backoff-e-dlq.md)
- [ADR-004: Assinatura HMAC-SHA256 com secret por endpoint](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)
- [ADR-005: Entrega at-least-once com `X-Event-Id`](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)
- [ADR-006: Reuso dos padrões existentes do projeto](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)
- [ADR-007: Snapshot do payload na inserção](adrs/ADR-007-snapshot-do-payload-na-insercao.md)
