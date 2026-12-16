# Tracker de Rastreabilidade

Cada item com identificador nos documentos tem uma linha aqui, com a origem na [transcrição](../TRANSCRICAO.md) ou no código.

| Total de linhas | Fonte `TRANSCRICAO` | Fonte `CODIGO` |
| --- | --- | --- |
| 260 | 228 (88%) | 32 (12%) |

**Como ler:**

- A localização aponta para a fala ou o arquivo principal. Outras falas que apoiam o item estão citadas no próprio documento.
- **Proposta a confirmar** (`FDD-PI-nn`) não foi decidida na reunião. A localização mostra a fala ou o arquivo que deixou a lacuna.
- Os nomes exatos de alguns códigos de erro, logs e métricas são do FDD. A localização mostra a regra ou a necessidade que os motivou.
- Probabilidade e impacto dos riscos são avaliação dos documentos. A localização mostra de onde vem o risco.

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-BR-01 | `docs/PRD.md` | Requisito de Negócio | Cliente sabe da mudança de status sem consultar a API | TRANSCRICAO | [09:00] Marcos |
| PRD-BR-02 | `docs/PRD.md` | Requisito de Negócio | Nenhuma mudança confirmada fica sem aviso registrado | TRANSCRICAO | [09:40] Bruno |
| PRD-BR-03 | `docs/PRD.md` | Requisito de Negócio | Cliente confirma origem e integridade do aviso | TRANSCRICAO | [09:19] Sofia |
| PRD-BR-04 | `docs/PRD.md` | Requisito de Negócio | Cliente configura e acompanha os webhooks pela API | TRANSCRICAO | [09:31] Marcos |
| PRD-CEN-01 | `docs/PRD.md` | Cenário de uso | Cliente acompanha só SHIPPED e DELIVERED | TRANSCRICAO | [09:33] Marcos |
| PRD-CEN-02 | `docs/PRD.md` | Cenário de uso | Cliente volta de manutenção de duas horas e recebe os avisos | TRANSCRICAO | [09:16] Diego |
| PRD-CEN-03 | `docs/PRD.md` | Cenário de uso | Cliente vazou a secret em log e pede outra | TRANSCRICAO | [09:22] Diego |
| PRD-CEN-04 | `docs/PRD.md` | Cenário de uso | Cliente consulta o histórico de entregas | TRANSCRICAO | [09:34] Marcos |
| PRD-CEN-05 | `docs/PRD.md` | Cenário de uso | Administrador reprocessa aviso que esgotou as tentativas | TRANSCRICAO | [09:18] Diego |
| PRD-OBJ-01 | `docs/PRD.md` | Objetivo | Primeiro envio em menos de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | `docs/PRD.md` | Objetivo | Zero mudanças de status sem evento registrado | TRANSCRICAO | [09:40] Bruno |
| PRD-OBJ-03 | `docs/PRD.md` | Objetivo | Os 3 clientes solicitantes com webhook ativo | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-04 | `docs/PRD.md` | Objetivo | Entrega até o fim de novembro | TRANSCRICAO | [09:45] Marcos |
| PRD-FE-01 | `docs/PRD.md` | Fora de escopo | E-mail ao cliente quando o webhook falha (adiado) | TRANSCRICAO | [09:37] Larissa |
| PRD-FE-02 | `docs/PRD.md` | Fora de escopo | Painel visual (projeto do frontend) | TRANSCRICAO | [09:40] Larissa |
| PRD-FE-03 | `docs/PRD.md` | Fora de escopo | Limite de envios por cliente (observar e decidir depois) | TRANSCRICAO | [09:39] Larissa |
| PRD-FE-04 | `docs/PRD.md` | Fora de escopo | Receber webhooks vindos dos clientes | TRANSCRICAO | [09:02] Marcos |
| PRD-FE-05 | `docs/PRD.md` | Fora de escopo | Ordem garantida entre pedidos diferentes | TRANSCRICAO | [09:14] Marcos |
| PRD-FE-06 | `docs/PRD.md` | Fora de escopo | Arquivamento dos eventos entregues | TRANSCRICAO | [09:08] Diego |
| PRD-FE-07 | `docs/PRD.md` | Fora de escopo | Regras de acesso mais restritas no cadastro (adiado) | TRANSCRICAO | [09:37] Sofia |
| PRD-FR-01 | `docs/PRD.md` | Requisito Funcional | Registrar o evento na mesma transação da mudança de status | TRANSCRICAO | [09:40] Bruno |
| PRD-FR-02 | `docs/PRD.md` | Requisito Funcional | Registrar só quando algum webhook quer o status | TRANSCRICAO | [09:34] Bruno |
| PRD-FR-03 | `docs/PRD.md` | Requisito Funcional | Enviar JSON com dados da mudança, sem itens | TRANSCRICAO | [09:43] Diego |
| PRD-FR-04 | `docs/PRD.md` | Requisito Funcional | Headers de evento, assinatura, horário e webhook | TRANSCRICAO | [09:44] Diego |
| PRD-FR-05 | `docs/PRD.md` | Requisito Funcional | Assinar o corpo com HMAC-SHA256 e secret do webhook | TRANSCRICAO | [09:22] Sofia |
| PRD-FR-06 | `docs/PRD.md` | Requisito Funcional | 5 tentativas com espera de 1m, 5m, 30m, 2h e 12h | TRANSCRICAO | [09:17] Larissa |
| PRD-FR-07 | `docs/PRD.md` | Requisito Funcional | Guardar em tabela separada o aviso que esgotou as tentativas | TRANSCRICAO | [09:18] Diego |
| PRD-FR-08 | `docs/PRD.md` | Requisito Funcional | Replay permitido só para ADMIN | TRANSCRICAO | [09:36] Larissa |
| PRD-FR-09 | `docs/PRD.md` | Requisito Funcional | Registrar quem fez o replay | TRANSCRICAO | [09:36] Sofia |
| PRD-FR-10 | `docs/PRD.md` | Requisito Funcional | Cadastrar webhook; secret gerada e devolvida na criação | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-11 | `docs/PRD.md` | Requisito Funcional | Listar os webhooks de um cliente | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-12 | `docs/PRD.md` | Requisito Funcional | Editar um webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-13 | `docs/PRD.md` | Requisito Funcional | Remover um webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-14 | `docs/PRD.md` | Requisito Funcional | Trocar a secret; a antiga vale por mais 24 horas | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-15 | `docs/PRD.md` | Requisito Funcional | Consultar os últimos 100 envios com resultado e resposta | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-16 | `docs/PRD.md` | Requisito Funcional | Recusar URL que não seja https | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-01 | `docs/PRD.md` | Requisito Não Funcional | Primeiro envio em menos de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-NFR-02 | `docs/PRD.md` | Requisito Não Funcional | At-least-once com identificador para deduplicar | TRANSCRICAO | [09:26] Larissa |
| PRD-NFR-03 | `docs/PRD.md` | Requisito Não Funcional | Limite de 10 segundos para a resposta | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-04 | `docs/PRD.md` | Requisito Não Funcional | Payload de até 64 KB; erro acima disso | TRANSCRICAO | [09:24] Larissa |
| PRD-NFR-05 | `docs/PRD.md` | Requisito Não Funcional | Ordem por pedido enquanto houver um worker | TRANSCRICAO | [09:13] Larissa |
| PRD-NFR-06 | `docs/PRD.md` | Requisito Não Funcional | Envio em processo separado da API | TRANSCRICAO | [09:11] Diego |
| PRD-NFR-07 | `docs/PRD.md` | Requisito Não Funcional | Reaproveitar os padrões do projeto, sem infraestrutura nova | TRANSCRICAO | [09:30] Larissa |
| PRD-DEC-01 | `docs/PRD.md` | Decisão | Registrar o evento no MySQL atual | TRANSCRICAO | [09:08] Larissa |
| PRD-DEC-02 | `docs/PRD.md` | Decisão | Polling de 2 segundos em processo separado | TRANSCRICAO | [09:10] Larissa |
| PRD-DEC-03 | `docs/PRD.md` | Decisão | Parar de tentar após quase 15 horas | TRANSCRICAO | [09:17] Diego |
| PRD-DEC-04 | `docs/PRD.md` | Decisão | Secret por webhook com 24 horas de convivência | TRANSCRICAO | [09:22] Sofia |
| PRD-DEC-05 | `docs/PRD.md` | Decisão | O aviso pode chegar repetido | TRANSCRICAO | [09:26] Larissa |
| PRD-DEC-06 | `docs/PRD.md` | Decisão | Seguir os padrões do projeto | TRANSCRICAO | [09:30] Larissa |
| PRD-DEC-07 | `docs/PRD.md` | Decisão | Aviso retrata o pedido no momento da mudança | TRANSCRICAO | [09:52] Larissa |
| PRD-DEP-01 | `docs/PRD.md` | Dependência | Revisão de segurança com pelo menos dois dias úteis | TRANSCRICAO | [09:46] Sofia |
| PRD-DEP-02 | `docs/PRD.md` | Dependência | Documentação no portal do desenvolvedor | TRANSCRICAO | [09:26] Marcos |
| PRD-DEP-03 | `docs/PRD.md` | Dependência | Confirmação do prazo com a Atlas | TRANSCRICAO | [09:47] Marcos |
| PRD-DEP-04 | `docs/PRD.md` | Dependência | Sessão de revisão do desenho antes de codar | TRANSCRICAO | [09:50] Larissa |
| PRD-DEP-05 | `docs/PRD.md` | Dependência | Cliente implementa o receptor e descarta repetições | TRANSCRICAO | [09:25] Diego |
| PRD-RISCO-01 | `docs/PRD.md` | Risco | Atraso leva a Atlas ao concorrente | TRANSCRICAO | [09:00] Marcos |
| PRD-RISCO-02 | `docs/PRD.md` | Risco | Cliente não descarta repetições | TRANSCRICAO | [09:25] Sofia |
| PRD-RISCO-03 | `docs/PRD.md` | Risco | Cliente fora do ar por mais de 15 horas perde avisos | TRANSCRICAO | [09:17] Marcos |
| PRD-RISCO-04 | `docs/PRD.md` | Risco | Usuário altera webhook de outro cliente; `User` sem vínculo com `Customer` | CODIGO | `prisma/schema.prisma` |
| PRD-RISCO-05 | `docs/PRD.md` | Risco | Muitas mudanças em pouco tempo sobrecarregam o cliente | TRANSCRICAO | [09:38] Diego |
| PRD-CA-01 | `docs/PRD.md` | Critério de aceite | Aviso só dos status escolhidos | TRANSCRICAO | [09:33] Marcos |
| PRD-CA-02 | `docs/PRD.md` | Critério de aceite | Primeiro envio em menos de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-CA-03 | `docs/PRD.md` | Critério de aceite | Mudança desfeita não gera aviso; confirmada sempre registra | TRANSCRICAO | [09:06] Diego |
| PRD-CA-04 | `docs/PRD.md` | Critério de aceite | Cliente confere a assinatura e detecta alteração | TRANSCRICAO | [09:20] Sofia |
| PRD-CA-05 | `docs/PRD.md` | Critério de aceite | Secret antiga valida por 24 horas após a troca | TRANSCRICAO | [09:21] Sofia |
| PRD-CA-06 | `docs/PRD.md` | Critério de aceite | Tentativas seguem as esperas e o aviso fica guardado | TRANSCRICAO | [09:15] Diego |
| PRD-CA-07 | `docs/PRD.md` | Critério de aceite | Só ADMIN reprocessa, com registro de quem foi | TRANSCRICAO | [09:36] Sofia |
| PRD-CA-08 | `docs/PRD.md` | Critério de aceite | Histórico com os últimos 100 envios | TRANSCRICAO | [09:34] Marcos |
| PRD-CA-09 | `docs/PRD.md` | Critério de aceite | URL http recusada | TRANSCRICAO | [09:23] Sofia |
| PRD-CA-10 | `docs/PRD.md` | Critério de aceite | Cliente lista e remove webhooks | TRANSCRICAO | [09:33] Bruno |
| PRD-TESTE-01 | `docs/PRD.md` | Estratégia de teste | Integração na API com Vitest e Supertest | CODIGO | `tests/orders.test.ts` |
| PRD-TESTE-02 | `docs/PRD.md` | Estratégia de teste | Ponta a ponta com receptor simulado | TRANSCRICAO | [09:46] Larissa |
| PRD-TESTE-03 | `docs/PRD.md` | Estratégia de teste | Testes atuais passam sem alteração | CODIGO | `tests/auth.test.ts` |
| PRD-TESTE-04 | `docs/PRD.md` | Estratégia de teste | Revisão de segurança antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-TESTE-05 | `docs/PRD.md` | Estratégia de teste | Validação com os três solicitantes | TRANSCRICAO | [09:00] Marcos |
| RFC-ALT-01 | `docs/RFC.md` | Alternativa descartada | Chamada síncrona no `changeStatus` | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | `docs/RFC.md` | Alternativa descartada | Redis Streams | TRANSCRICAO | [09:07] Larissa |
| RFC-ALT-03 | `docs/RFC.md` | Alternativa descartada | Trigger do banco em vez de polling | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | `docs/RFC.md` | Alternativa descartada | Garantia exactly-once | TRANSCRICAO | [09:25] Diego |
| RFC-QA-01 | `docs/RFC.md` | Questão em aberto | Limite de envios por cliente | TRANSCRICAO | [09:38] Diego |
| RFC-QA-02 | `docs/RFC.md` | Questão em aberto | Escalar além de um worker sem perder a ordem | TRANSCRICAO | [09:13] Diego |
| RFC-QA-03 | `docs/RFC.md` | Questão em aberto | Restringir quem gerencia webhooks | TRANSCRICAO | [09:37] Sofia |
| RFC-QA-04 | `docs/RFC.md` | Questão em aberto | Aviso por e-mail ao cliente | TRANSCRICAO | [09:37] Larissa |
| RFC-QA-05 | `docs/RFC.md` | Questão em aberto | Leitura de "5 tentativas" contra a janela de quase 15 horas | TRANSCRICAO | [09:17] Diego |
| RFC-QA-06 | `docs/RFC.md` | Questão em aberto | Qual secret assina durante as 24 horas | TRANSCRICAO | [09:21] Sofia |
| RFC-QA-07 | `docs/RFC.md` | Questão em aberto | Guarda da secret, vazamento e URL de rede interna, para a revisão de segurança | TRANSCRICAO | [09:46] Sofia |
| RFC-QA-08 | `docs/RFC.md` | Questão em aberto | Usuário sem vínculo com cliente no modelo | CODIGO | `prisma/schema.prisma` |
| RFC-QA-09 | `docs/RFC.md` | Questão em aberto | Registro público aceita `role: ADMIN` | CODIGO | `src/modules/auth/auth.schemas.ts` |
| RFC-QA-10 | `docs/RFC.md` | Questão em aberto | Como achar o id de um item da DLQ | TRANSCRICAO | [09:18] Diego |
| RFC-RISCO-01 | `docs/RFC.md` | Risco | Erro no código de webhooks impede a mudança de status | TRANSCRICAO | [09:40] Bruno |
| RFC-RISCO-02 | `docs/RFC.md` | Risco | Cliente lento atrasa os demais | TRANSCRICAO | [09:42] Diego |
| RFC-RISCO-03 | `docs/RFC.md` | Risco | Cliente não deduplica | TRANSCRICAO | [09:25] Sofia |
| RFC-RISCO-04 | `docs/RFC.md` | Risco | Prazo não fecha com a revisão de segurança | TRANSCRICAO | [09:45] Marcos |
| ADR-001 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Outbox no MySQL existente | TRANSCRICAO | [09:08] Larissa |
| ADR-001-ALT-01 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Alternativa descartada | Chamada HTTP síncrona | TRANSCRICAO | [09:04] Bruno |
| ADR-001-ALT-02 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Alternativa descartada | Redis Streams ou fila dedicada | TRANSCRICAO | [09:07] Diego |
| ADR-001-TO-01 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Trade-off | Falha no webhook impede a mudança de status | TRANSCRICAO | [09:40] Bruno |
| ADR-001-TO-02 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Trade-off | Tabela cresce; arquivamento fora da entrega | TRANSCRICAO | [09:08] Diego |
| ADR-002 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | Worker em processo separado com polling de 2 segundos | TRANSCRICAO | [09:10] Larissa |
| ADR-002-ALT-01 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Alternativa descartada | Trigger do MySQL | TRANSCRICAO | [09:09] Diego |
| ADR-002-ALT-02 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Alternativa descartada | Worker dentro da API | TRANSCRICAO | [09:11] Diego |
| ADR-002-ALT-03 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Alternativa adiada | Vários workers em paralelo | TRANSCRICAO | [09:13] Diego |
| ADR-002-TO-01 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Trade-off | Até 2 segundos de espera | TRANSCRICAO | [09:10] Larissa |
| ADR-002-TO-02 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Trade-off | Sem ordem global entre pedidos | TRANSCRICAO | [09:13] Larissa |
| ADR-002-TO-03 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Trade-off | Mais um processo, com uma única réplica | TRANSCRICAO | [09:12] Diego |
| ADR-003 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | 5 tentativas com backoff e DLQ em tabela separada | TRANSCRICAO | [09:17] Larissa |
| ADR-003-ALT-01 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Alternativa descartada | Três tentativas | TRANSCRICAO | [09:16] Diego |
| ADR-003-ALT-02 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Alternativa descartada | Retry sem limite | TRANSCRICAO | [09:15] Diego |
| ADR-003-ALT-03 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Alternativa descartada | Falha definitiva marcada na própria outbox | TRANSCRICAO | [09:18] Diego |
| ADR-003-TO-01 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Trade-off | Após 15 horas, só com replay manual | TRANSCRICAO | [09:17] Marcos |
| ADR-003-TO-02 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Trade-off | Cliente não é avisado da falha | TRANSCRICAO | [09:37] Larissa |
| ADR-004 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Decisão | HMAC-SHA256 com secret por endpoint e rotação | TRANSCRICAO | [09:22] Sofia |
| ADR-004-ALT-01 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Alternativa descartada | Secret global da plataforma | TRANSCRICAO | [09:21] Sofia |
| ADR-004-TO-01 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Trade-off | Secret vazada ainda vale por 24 horas | TRANSCRICAO | [09:21] Sofia |
| ADR-004-TO-02 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Trade-off | `X-Timestamp` fica fora da assinatura | TRANSCRICAO | [09:44] Diego |
| ADR-004-TO-03 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Trade-off | Secret legível pelo servidor, diferente do hash da senha | CODIGO | `src/modules/users/user.service.ts` |
| ADR-005 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Decisão | At-least-once com `X-Event-Id` | TRANSCRICAO | [09:26] Larissa |
| ADR-005-ALT-01 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Alternativa descartada | Exactly-once | TRANSCRICAO | [09:25] Diego |
| ADR-005-TO-01 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Trade-off | Deduplicação passa para o cliente | TRANSCRICAO | [09:25] Sofia |
| ADR-006 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Reuso dos padrões do projeto | TRANSCRICAO | [09:30] Larissa |
| ADR-006-ALT-01 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Alternativa descartada | Injetar repository no `OrderService` | TRANSCRICAO | [09:41] Diego |
| ADR-006-ALT-02 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Alternativa descartada | Bibliotecas novas para log ou erro | TRANSCRICAO | [09:29] Bruno |
| ADR-006-TO-01 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Trade-off | `NotFoundError` e `ValidationError` têm código fixo | CODIGO | `src/shared/errors/http-errors.ts` |
| ADR-006-TO-02 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Trade-off | Sem biblioteca de métricas ou tracing | CODIGO | `package.json` |
| ADR-007 | `docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md` | Decisão | Snapshot do payload na inserção | TRANSCRICAO | [09:52] Larissa |
| ADR-007-ALT-01 | `docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md` | Alternativa descartada | Guardar só o `order_id` e renderizar no envio | TRANSCRICAO | [09:52] Larissa |
| ADR-007-TO-01 | `docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md` | Trade-off | Outbox ocupa mais espaço; payload enxuto compensa | TRANSCRICAO | [09:44] Bruno |
| ADR-007-TO-02 | `docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md` | Trade-off | Dado pode já ter mudado; detalhe em `GET /orders/:id` | TRANSCRICAO | [09:43] Diego |
| FDD-OBJ-01 | `docs/FDD.md` | Objetivo técnico | Evento na mesma transação | TRANSCRICAO | [09:06] Diego |
| FDD-OBJ-02 | `docs/FDD.md` | Objetivo técnico | Primeiro envio em menos de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| FDD-OBJ-03 | `docs/FDD.md` | Objetivo técnico | Sem chamada de rede na transação | TRANSCRICAO | [09:04] Bruno |
| FDD-OBJ-04 | `docs/FDD.md` | Objetivo técnico | Ordem por pedido com um worker | TRANSCRICAO | [09:13] Larissa |
| FDD-OBJ-05 | `docs/FDD.md` | Objetivo técnico | Reuso dos padrões, sem infraestrutura nova | TRANSCRICAO | [09:30] Larissa |
| FDD-EXC-01 | `docs/FDD.md` | Restrição de escopo | Sem aviso por e-mail | TRANSCRICAO | [09:37] Larissa |
| FDD-EXC-02 | `docs/FDD.md` | Restrição de escopo | Sem limite de envios por cliente | TRANSCRICAO | [09:39] Larissa |
| FDD-EXC-03 | `docs/FDD.md` | Restrição de escopo | Sem painel visual | TRANSCRICAO | [09:40] Larissa |
| FDD-EXC-04 | `docs/FDD.md` | Restrição de escopo | Sem arquivamento das linhas entregues | TRANSCRICAO | [09:08] Diego |
| FDD-EXC-05 | `docs/FDD.md` | Restrição de escopo | Sem mais de um worker | TRANSCRICAO | [09:13] Diego |
| FDD-EXC-06 | `docs/FDD.md` | Restrição de escopo | Sem webhooks de entrada | TRANSCRICAO | [09:02] Marcos |
| FDD-FLUXO-01 | `docs/FDD.md` | Fluxo | Criação do evento na outbox por `publishWebhookEvent` | TRANSCRICAO | [09:41] Bruno |
| FDD-FLUXO-02 | `docs/FDD.md` | Fluxo | Worker lê, assina e envia a cada 2 segundos | TRANSCRICAO | [09:09] Diego |
| FDD-FLUXO-03 | `docs/FDD.md` | Fluxo | Retry com as cinco esperas | TRANSCRICAO | [09:17] Diego |
| FDD-FLUXO-04 | `docs/FDD.md` | Fluxo | DLQ e replay | TRANSCRICAO | [09:18] Diego |
| FDD-FLUXO-05 | `docs/FDD.md` | Fluxo | Rotação de secret | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-01 | `docs/FDD.md` | Contrato | POST /webhooks | TRANSCRICAO | [09:31] Marcos |
| FDD-CONTRATO-02 | `docs/FDD.md` | Contrato | GET /webhooks por cliente | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-03 | `docs/FDD.md` | Contrato | PATCH /webhooks/:id | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-04 | `docs/FDD.md` | Contrato | DELETE /webhooks/:id | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-05 | `docs/FDD.md` | Contrato | POST /webhooks/:id/rotate-secret (caminho proposto no FDD) | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-06 | `docs/FDD.md` | Contrato | GET /webhooks/:id/deliveries | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-07 | `docs/FDD.md` | Contrato | POST /admin/webhooks/dead-letter/:id/replay | TRANSCRICAO | [09:35] Diego |
| FDD-CONTRATO-08 | `docs/FDD.md` | Contrato | Chamada ao cliente: payload e headers | TRANSCRICAO | [09:43] Diego |
| FDD-ERRO-01 | `docs/FDD.md` | Código de erro | `WEBHOOK_NOT_FOUND` | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-02 | `docs/FDD.md` | Código de erro | `WEBHOOK_INVALID_URL` | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-03 | `docs/FDD.md` | Código de erro | `WEBHOOK_CUSTOMER_NOT_FOUND`, como pedidos já validam o cliente | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-ERRO-04 | `docs/FDD.md` | Código de erro | `WEBHOOK_SECRET_ROTATION_IN_PROGRESS` | TRANSCRICAO | [09:21] Sofia |
| FDD-ERRO-05 | `docs/FDD.md` | Código de erro | `WEBHOOK_DEAD_LETTER_NOT_FOUND` | TRANSCRICAO | [09:29] Larissa |
| FDD-ERRO-06 | `docs/FDD.md` | Código de erro | `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | TRANSCRICAO | [09:29] Larissa |
| FDD-ERRO-07 | `docs/FDD.md` | Código de erro | `WEBHOOK_DELIVERY_TIMEOUT` | TRANSCRICAO | [09:42] Diego |
| FDD-ERRO-08 | `docs/FDD.md` | Código de erro | `WEBHOOK_DELIVERY_HTTP_ERROR` | TRANSCRICAO | [09:29] Larissa |
| FDD-ERRO-09 | `docs/FDD.md` | Código de erro | `WEBHOOK_DELIVERY_NETWORK_ERROR`, cliente fora do ar | TRANSCRICAO | [09:14] Larissa |
| FDD-ERRO-10 | `docs/FDD.md` | Código de erro | `WEBHOOK_PAYLOAD_TOO_LARGE` | TRANSCRICAO | [09:24] Larissa |
| FDD-ERRO-11 | `docs/FDD.md` | Código de erro | `WEBHOOK_SECRET_REQUIRED` | TRANSCRICAO | [09:28] Bruno |
| FDD-RES-01 | `docs/FDD.md` | Resiliência | Limite de 10 segundos por chamada | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | `docs/FDD.md` | Resiliência | Novas tentativas com espera crescente | TRANSCRICAO | [09:17] Larissa |
| FDD-RES-03 | `docs/FDD.md` | Resiliência | DLQ e replay manual como fallback | TRANSCRICAO | [09:18] Diego |
| FDD-RES-04 | `docs/FDD.md` | Resiliência | Reenvio com o mesmo `event_id` | TRANSCRICAO | [09:25] Diego |
| FDD-RES-05 | `docs/FDD.md` | Resiliência | Rollback se a outbox falhar | TRANSCRICAO | [09:40] Bruno |
| FDD-RES-06 | `docs/FDD.md` | Resiliência | Linhas presas em `PROCESSING` voltam para `FAILED` | TRANSCRICAO | [09:08] Diego |
| FDD-RES-07 | `docs/FDD.md` | Resiliência | Worker continua se a API reinicia | TRANSCRICAO | [09:11] Diego |
| FDD-RES-08 | `docs/FDD.md` | Resiliência | Encerramento limpo em SIGINT e SIGTERM | CODIGO | `src/server.ts` |
| FDD-OBS-01 | `docs/FDD.md` | Observabilidade | Log de entrega com sucesso, no padrão do projeto | CODIGO | `src/shared/logger/index.ts` |
| FDD-OBS-02 | `docs/FDD.md` | Observabilidade | Log de entrega com falha | CODIGO | `src/shared/logger/index.ts` |
| FDD-OBS-03 | `docs/FDD.md` | Observabilidade | Log de entrada na DLQ, com o motivo | TRANSCRICAO | [09:18] Diego |
| FDD-OBS-04 | `docs/FDD.md` | Observabilidade | Log de quem fez o replay | TRANSCRICAO | [09:36] Sofia |
| FDD-OBS-05 | `docs/FDD.md` | Observabilidade | Log de partida e parada do worker | CODIGO | `src/server.ts` |
| FDD-OBS-06 | `docs/FDD.md` | Observabilidade | Métrica do tempo até o primeiro envio | TRANSCRICAO | [09:02] Marcos |
| FDD-OBS-07 | `docs/FDD.md` | Observabilidade | Métrica de sucesso por webhook | TRANSCRICAO | [09:34] Marcos |
| FDD-OBS-08 | `docs/FDD.md` | Observabilidade | Métrica de fila acumulada | TRANSCRICAO | [09:07] Bruno |
| FDD-OBS-09 | `docs/FDD.md` | Observabilidade | Métrica de itens na DLQ sem replay | TRANSCRICAO | [09:18] Diego |
| FDD-OBS-10 | `docs/FDD.md` | Observabilidade | Métrica de envios por minuto | TRANSCRICAO | [09:39] Diego |
| FDD-OBS-11 | `docs/FDD.md` | Observabilidade | Rastreio do request ao evento por `requestId` e pedido | CODIGO | `src/middlewares/request-logger.middleware.ts` |
| FDD-OBS-12 | `docs/FDD.md` | Observabilidade | Rastreio do evento ao cliente por `eventId` | TRANSCRICAO | [09:25] Diego |
| FDD-INT-01 | `docs/FDD.md` | Integração | `changeStatus` chama `publishWebhookEvent` | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-INT-02 | `docs/FDD.md` | Integração | Máquina de estados define os status possíveis | CODIGO | `src/modules/orders/order.status.ts` |
| FDD-INT-03 | `docs/FDD.md` | Integração | Novos modelos e migration | CODIGO | `prisma/schema.prisma` |
| FDD-INT-04 | `docs/FDD.md` | Integração | Novas classes de erro `WEBHOOK_*` | CODIGO | `src/shared/errors/http-errors.ts` |
| FDD-INT-05 | `docs/FDD.md` | Integração | Middleware de erro sem mudança | CODIGO | `src/middlewares/error.middleware.ts` |
| FDD-INT-06 | `docs/FDD.md` | Integração | Reuso de `authenticate` e `requireRole` | CODIGO | `src/middlewares/auth.middleware.ts` |
| FDD-INT-07 | `docs/FDD.md` | Integração | Reuso de `validate` com Zod | CODIGO | `src/middlewares/validate.middleware.ts` |
| FDD-INT-08 | `docs/FDD.md` | Integração | Montagem do módulo e registro das rotas | CODIGO | `src/routes/index.ts` |
| FDD-INT-09 | `docs/FDD.md` | Integração | Instância própria do `PrismaClient` no worker | TRANSCRICAO | [09:30] Bruno |
| FDD-INT-10 | `docs/FDD.md` | Integração | Ocultar a secret nos logs | CODIGO | `src/shared/logger/index.ts` |
| FDD-INT-11 | `docs/FDD.md` | Integração | Script `npm run worker` | TRANSCRICAO | [09:11] Larissa |
| FDD-DEP-01 | `docs/FDD.md` | Dependência | Mesmo MySQL e mesma `DATABASE_URL` | TRANSCRICAO | [09:30] Bruno |
| FDD-DEP-02 | `docs/FDD.md` | Restrição | Worker precisa de `JWT_SECRET` no ambiente | CODIGO | `src/config/env.ts` |
| FDD-DEP-03 | `docs/FDD.md` | Restrição | Exatamente uma instância do worker | TRANSCRICAO | [09:12] Diego |
| FDD-DEP-04 | `docs/FDD.md` | Dependência | Nenhuma biblioteca nova; Node 20 | CODIGO | `package.json` |
| FDD-DEP-05 | `docs/FDD.md` | Restrição | Nenhuma rota existente muda | CODIGO | `src/routes/index.ts` |
| FDD-DEP-06 | `docs/FDD.md` | Dependência | Revisão de segurança antes do deploy | TRANSCRICAO | [09:46] Sofia |
| FDD-DEP-07 | `docs/FDD.md` | Dependência | Documentação no portal do desenvolvedor | TRANSCRICAO | [09:40] Marcos |
| FDD-PI-01 | `docs/FDD.md` | Proposta a confirmar | `customerId` no corpo do POST e na query do GET | TRANSCRICAO | [09:32] Larissa |
| FDD-PI-02 | `docs/FDD.md` | Proposta a confirmar | Uma linha de outbox por webhook, cada uma com o seu `event_id` | TRANSCRICAO | [09:44] Sofia |
| FDD-PI-03 | `docs/FDD.md` | Proposta a confirmar | Envio inicial mais cinco novas tentativas | TRANSCRICAO | [09:17] Diego |
| FDD-PI-04 | `docs/FDD.md` | Proposta a confirmar | `FAILED` significa aguardando nova tentativa | TRANSCRICAO | [09:08] Diego |
| FDD-PI-05 | `docs/FDD.md` | Proposta a confirmar | Evento espera o anterior do mesmo pedido | TRANSCRICAO | [09:13] Larissa |
| FDD-PI-06 | `docs/FDD.md` | Proposta a confirmar | Envio simultâneo entre webhooks no mesmo processo | TRANSCRICAO | [09:42] Diego |
| FDD-PI-07 | `docs/FDD.md` | Proposta a confirmar | Envio interrompido em `PROCESSING` volta para `FAILED` | TRANSCRICAO | [09:08] Diego |
| FDD-PI-08 | `docs/FDD.md` | Proposta a confirmar | Sucesso é 2xx; redirecionamento é falha | TRANSCRICAO | [09:42] Diego |
| FDD-PI-09 | `docs/FDD.md` | Proposta a confirmar | Limite de 64 KB conferido no worker, direto para a DLQ | TRANSCRICAO | [09:24] Larissa |
| FDD-PI-10 | `docs/FDD.md` | Proposta a confirmar | Duas assinaturas no header durante a rotação | TRANSCRICAO | [09:21] Sofia |
| FDD-PI-11 | `docs/FDD.md` | Proposta a confirmar | Nova rotação em 24 horas é recusada | TRANSCRICAO | [09:21] Sofia |
| FDD-PI-12 | `docs/FDD.md` | Proposta a confirmar | Secret de 32 bytes aleatórios, mostrada só na criação e na rotação | TRANSCRICAO | [09:46] Sofia |
| FDD-PI-13 | `docs/FDD.md` | Proposta a confirmar | Remoção apaga pendentes e histórico; DLQ fica | TRANSCRICAO | [09:33] Bruno |
| FDD-PI-14 | `docs/FDD.md` | Proposta a confirmar | `statuses` não aceita `PENDING` | CODIGO | `src/modules/orders/order.status.ts` |
| FDD-PI-15 | `docs/FDD.md` | Proposta a confirmar | Pendentes de webhook inativo esperam a reativação | TRANSCRICAO | [09:21] Bruno |
| FDD-PI-16 | `docs/FDD.md` | Proposta a confirmar | Tabela `webhook_deliveries`, uma linha por chamada | TRANSCRICAO | [09:34] Marcos |
| FDD-PI-17 | `docs/FDD.md` | Proposta a confirmar | Item da DLQ reprocessado uma vez, com o mesmo `event_id` | TRANSCRICAO | [09:18] Diego |
| FDD-PI-18 | `docs/FDD.md` | Proposta a confirmar | `X-Timestamp` em ISO 8601 | TRANSCRICAO | [09:44] Diego |
| FDD-PI-19 | `docs/FDD.md` | Proposta a confirmar | Lote inicial de 20 eventos | TRANSCRICAO | [09:08] Diego |
| FDD-CA-01 | `docs/FDD.md` | Critério de aceite | Mudança de interesse cria linha na outbox | TRANSCRICAO | [09:06] Diego |
| FDD-CA-02 | `docs/FDD.md` | Critério de aceite | Falha na outbox desfaz tudo | TRANSCRICAO | [09:40] Bruno |
| FDD-CA-03 | `docs/FDD.md` | Critério de aceite | Transição recusada não cria evento | TRANSCRICAO | [09:06] Diego |
| FDD-CA-04 | `docs/FDD.md` | Critério de aceite | Sem interesse, nada é gravado | TRANSCRICAO | [09:34] Bruno |
| FDD-CA-05 | `docs/FDD.md` | Critério de aceite | Chamada com cinco headers e payload completo | TRANSCRICAO | [09:44] Diego |
| FDD-CA-06 | `docs/FDD.md` | Critério de aceite | Receptor recalcula a mesma assinatura | TRANSCRICAO | [09:20] Sofia |
| FDD-CA-07 | `docs/FDD.md` | Critério de aceite | Primeira chamada em menos de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| FDD-CA-08 | `docs/FDD.md` | Critério de aceite | Esperas corretas e DLQ ao final | TRANSCRICAO | [09:17] Larissa |
| FDD-CA-09 | `docs/FDD.md` | Critério de aceite | Mais de 10 segundos gera timeout e nova tentativa | TRANSCRICAO | [09:42] Diego |
| FDD-CA-10 | `docs/FDD.md` | Critério de aceite | Segundo evento do pedido espera o primeiro | TRANSCRICAO | [09:13] Larissa |
| FDD-CA-11 | `docs/FDD.md` | Critério de aceite | Webhook sem resposta não atrasa os demais | TRANSCRICAO | [09:02] Marcos |
| FDD-CA-12 | `docs/FDD.md` | Critério de aceite | Replay só por ADMIN, com registro | TRANSCRICAO | [09:36] Sofia |
| FDD-CA-13 | `docs/FDD.md` | Critério de aceite | Cadastro com http recusado | TRANSCRICAO | [09:23] Sofia |
| FDD-CA-14 | `docs/FDD.md` | Critério de aceite | Secret só na criação e na rotação | TRANSCRICAO | [09:31] Marcos |
| FDD-CA-15 | `docs/FDD.md` | Critério de aceite | Duas secrets válidas por 24 horas | TRANSCRICAO | [09:21] Sofia |
| FDD-CA-16 | `docs/FDD.md` | Critério de aceite | Histórico com resultado, payload, resposta e tempo | TRANSCRICAO | [09:34] Marcos |
| FDD-CA-17 | `docs/FDD.md` | Critério de aceite | Reinício do worker não perde evento | TRANSCRICAO | [09:24] Diego |
| FDD-CA-18 | `docs/FDD.md` | Critério de aceite | Payload acima de 64 KB vai para a DLQ | TRANSCRICAO | [09:24] Larissa |
| FDD-CA-19 | `docs/FDD.md` | Critério de aceite | Testes atuais passam sem alteração | CODIGO | `tests/orders.test.ts` |
| FDD-RISCO-01 | `docs/FDD.md` | Risco | `publishWebhookEvent` trava a mudança de status | TRANSCRICAO | [09:40] Bruno |
| FDD-RISCO-02 | `docs/FDD.md` | Risco | Duas instâncias do worker no ar | TRANSCRICAO | [09:12] Diego |
| FDD-RISCO-03 | `docs/FDD.md` | Risco | Evento em falha segura os próximos do pedido | TRANSCRICAO | [09:13] Larissa |
| FDD-RISCO-04 | `docs/FDD.md` | Risco | URL https apontando para a rede interna | TRANSCRICAO | [09:23] Sofia |
| FDD-RISCO-05 | `docs/FDD.md` | Risco | Sem vínculo entre `User` e `Customer` | CODIGO | `prisma/schema.prisma` |
| FDD-RISCO-06 | `docs/FDD.md` | Risco | Registro público aceita `role: ADMIN` | CODIGO | `src/modules/auth/auth.schemas.ts` |
| FDD-RISCO-07 | `docs/FDD.md` | Risco | Mudanças simultâneas leem o mesmo status inicial | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-RISCO-08 | `docs/FDD.md` | Risco | Outbox e histórico crescem sem limpeza | TRANSCRICAO | [09:08] Diego |
| FDD-PI-20 | `docs/FDD.md` | Proposta a confirmar | Secret legível no banco até a revisão de segurança | TRANSCRICAO | [09:46] Sofia |
| FDD-PI-21 | `docs/FDD.md` | Proposta a confirmar | Id da DLQ obtido no log ou no banco | TRANSCRICAO | [09:18] Diego |
| FDD-PI-22 | `docs/FDD.md` | Proposta a confirmar | Criar pedido não gera evento | TRANSCRICAO | [09:40] Bruno |
| FDD-PI-23 | `docs/FDD.md` | Proposta a confirmar | Caminho da rotação, 202 no replay e paginação do histórico | TRANSCRICAO | [09:21] Sofia |
| FDD-ERRO-12 | `docs/FDD.md` | Código de erro | `WEBHOOK_DELIVERY_INTERRUPTED` | TRANSCRICAO | [09:29] Larissa |
| FDD-OBS-13 | `docs/FDD.md` | Observabilidade | Log de resultado descartado por webhook removido | TRANSCRICAO | [09:33] Bruno |
| FDD-OBS-14 | `docs/FDD.md` | Observabilidade | Log de erro inesperado do worker, no padrão do projeto | CODIGO | `src/middlewares/error.middleware.ts` |
| FDD-CA-20 | `docs/FDD.md` | Critério de aceite | Listagem só do cliente informado, sem secret | TRANSCRICAO | [09:33] Bruno |
| FDD-CA-21 | `docs/FDD.md` | Critério de aceite | Edição recusa http e respeita o estado ativo | TRANSCRICAO | [09:33] Bruno |
| FDD-CA-22 | `docs/FDD.md` | Critério de aceite | Remoção durante o envio não para o worker | TRANSCRICAO | [09:33] Bruno |
| FDD-CA-23 | `docs/FDD.md` | Critério de aceite | Falha ao gravar o resultado não prende o evento | TRANSCRICAO | [09:24] Diego |
| FDD-CA-24 | `docs/FDD.md` | Critério de aceite | Rotações simultâneas: uma vale, a outra responde 409 | TRANSCRICAO | [09:21] Sofia |
| FDD-RISCO-09 | `docs/FDD.md` | Risco | Webhook removido durante a gravação desfaz a mudança de status | TRANSCRICAO | [09:40] Bruno |
