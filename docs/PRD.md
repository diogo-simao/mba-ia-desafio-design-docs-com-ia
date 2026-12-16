# PRD: Sistema de Webhooks de Notificação de Pedidos

Este documento diz por que a feature existe e o que ela entrega. A proposta técnica está no [RFC](RFC.md), a especificação de implementação no [FDD](FDD.md) e as decisões nos [ADRs](adrs/README.md). As marcas `[hh:mm] Nome` apontam para a [transcrição](../TRANSCRICAO.md) da reunião.

## Resumo e contexto

A plataforma vai avisar os clientes B2B, por webhook, sempre que o status de um pedido deles mudar. O cliente cadastra uma URL, escolhe os status que quer acompanhar e recebe uma chamada HTTP assinada a cada mudança.

A comunicação é só de saída: nós enviamos e o cliente recebe ([09:02] Marcos). A estimativa é de três sprints, com a revisão de segurança incluída ([09:47] Larissa).

## Problema e motivação

Três clientes, Atlas Comercial, MaxDistribuição e Nova Cargo, pediram formalmente para ser notificados em tempo real. Hoje eles consultam `GET /orders` de tempos em tempos para descobrir se algo mudou. Isso deixa a integração lenta e cara para eles ([09:00] Marcos).

Há risco de perda de receita: a Atlas sugeriu que pode migrar para um concorrente se a entrega não sair até o fim do trimestre ([09:00] Marcos).

| ID | Necessidade de negócio | Origem |
| --- | --- | --- |
| PRD-BR-01 | O cliente fica sabendo da mudança de status sem precisar consultar a API | [09:00] Marcos |
| PRD-BR-02 | Nenhuma mudança de status confirmada fica sem aviso registrado | [09:40] Bruno |
| PRD-BR-03 | O cliente consegue confirmar que o aviso veio de nós e não foi alterado | [09:19] Sofia |
| PRD-BR-04 | O cliente configura e acompanha os webhooks dele pela API | [09:31] Marcos |

## Público-alvo e cenários de uso

**Públicos:**

- **Cliente B2B integrador.** Recebe os avisos e mantém o cadastro pela nossa API, com um usuário que o representa ([09:32] Marcos).
- **Administrador da plataforma.** Reprocessa avisos que falharam em definitivo ([09:36] Sofia).

| ID | Cenário | Origem |
| --- | --- | --- |
| PRD-CEN-01 | O cliente só quer saber quando o pedido vira `SHIPPED` ou `DELIVERED` e cadastra um webhook com esses dois status | [09:33] Marcos |
| PRD-CEN-02 | O sistema do cliente fica duas horas em manutenção planejada e, ao voltar, recebe os avisos que perdeu | [09:16] Diego |
| PRD-CEN-03 | O cliente descobre que a secret vazou em um log e pede uma nova, sem parar de receber avisos | [09:22] Diego |
| PRD-CEN-04 | O cliente consulta o histórico para ver o que foi enviado e o que o sistema dele respondeu | [09:34] Marcos |
| PRD-CEN-05 | Um administrador reprocessa um aviso que esgotou as tentativas | [09:18] Diego |

## Objetivos e métricas de sucesso

| ID | Objetivo | Métrica | Meta | Origem |
| --- | --- | --- | --- | --- |
| PRD-OBJ-01 | Avisar em tempo real | Tempo entre a mudança de status e o primeiro envio | Menos de 10 segundos | [09:02] Marcos |
| PRD-OBJ-02 | Não perder avisos | Mudanças de status com webhook interessado e sem evento registrado | Zero | [09:40] Bruno |
| PRD-OBJ-03 | Atender quem pediu | Clientes solicitantes com webhook ativo | Os 3 clientes | [09:00] Marcos |
| PRD-OBJ-04 | Cumprir o prazo | Data de entrega | Até o fim de novembro | [09:45] Marcos |

O prazo aparece de duas formas na reunião: "fim do trimestre" ([09:00] Marcos) e "fim de novembro" ([09:45] Marcos). Usamos a segunda, mais específica e dita na hora de combinar o prazo.

As metas dos objetivos 02 e 03 são a tradução em número do que foi dito, e não foram ditadas como meta na reunião. Redução de consultas a `GET /orders` também seria uma boa medida, mas ninguém informou o volume atual nem uma meta.

## Escopo

### Incluso

- Cadastro, listagem, edição e remoção de webhooks, com escolha dos status.
- Aviso assinado a cada mudança de status, com novas tentativas em caso de falha.
- Troca da secret pelo cliente, com período de convivência entre a antiga e a nova.
- Histórico de entregas por webhook.
- Reprocessamento manual de avisos que falharam em definitivo.

### Fora de escopo

| ID | Item | Situação | Origem |
| --- | --- | --- | --- |
| PRD-FE-01 | E-mail ao cliente quando o webhook dele falha | Adiado. Talvez na próxima fase, depois de medir o impacto | [09:37] Larissa |
| PRD-FE-02 | Painel visual para o cliente | Fora. É projeto separado do time de frontend | [09:40] Larissa |
| PRD-FE-03 | Limite de envios por cliente | Adiado. Observar e decidir depois | [09:39] Larissa |
| PRD-FE-04 | Receber webhooks enviados pelos clientes | Fora. Eles querem receber, não mandar | [09:02] Marcos |
| PRD-FE-05 | Ordem garantida entre pedidos diferentes | Fora. Os clientes nunca pediram | [09:14] Marcos |
| PRD-FE-06 | Arquivamento dos eventos já entregues | Adiado | [09:08] Diego |
| PRD-FE-07 | Regras de acesso mais restritas no cadastro | Adiado | [09:37] Sofia |

## Requisitos funcionais

| ID | Requisito | Atende | Origem |
| --- | --- | --- | --- |
| PRD-FR-01 | Registrar o evento junto com a mudança de status. Se um falhar, o outro é desfeito | PRD-BR-02 | [09:40] Bruno |
| PRD-FR-02 | Registrar o evento só quando algum webhook do cliente quer aquele status | PRD-BR-01 | [09:34] Bruno |
| PRD-FR-03 | Enviar o aviso em JSON com os dados da mudança e os básicos do pedido, sem os itens | PRD-BR-01 | [09:43] Diego |
| PRD-FR-04 | Identificar cada envio nos headers: evento, assinatura, horário do envio e webhook de origem | PRD-BR-03 | [09:44] Diego, [09:44] Sofia |
| PRD-FR-05 | Assinar o corpo com HMAC-SHA256, usando a secret daquele webhook | PRD-BR-03 | [09:22] Sofia |
| PRD-FR-06 | Tentar de novo quando o envio falha: 5 tentativas, com espera de 1m, 5m, 30m, 2h e 12h | PRD-BR-02 | [09:17] Larissa |
| PRD-FR-07 | Guardar em separado o aviso que esgotou as tentativas, com conteúdo, motivo e horário | PRD-BR-02 | [09:18] Diego |
| PRD-FR-08 | Permitir que um administrador, e só ele, reprocesse um aviso guardado | PRD-BR-02 | [09:36] Larissa |
| PRD-FR-09 | Registrar quem fez o reprocessamento, para auditoria | PRD-BR-02 | [09:36] Sofia |
| PRD-FR-10 | Cadastrar webhook com URL, cliente e lista de status. A secret é gerada por nós e devolvida na criação | PRD-BR-04 | [09:31] Marcos |
| PRD-FR-11 | Listar os webhooks de um cliente | PRD-BR-04 | [09:33] Bruno |
| PRD-FR-12 | Editar um webhook | PRD-BR-04 | [09:33] Bruno |
| PRD-FR-13 | Remover um webhook | PRD-BR-04 | [09:33] Bruno |
| PRD-FR-14 | Trocar a secret pela API. A antiga vale por mais 24 horas | PRD-BR-03 | [09:21] Sofia |
| PRD-FR-15 | Consultar os últimos 100 envios de um webhook, com sucesso ou falha, conteúdo, resposta e tempo de resposta | PRD-BR-04 | [09:34] Marcos |
| PRD-FR-16 | Recusar URL que não seja `https` | PRD-BR-03 | [09:23] Sofia |

A contagem do PRD-FR-06 (cinco novas tentativas depois do primeiro envio) é a leitura que fecha com as quase 15 horas citadas na reunião e ainda precisa do ok do time. Veja o [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md).

O cliente dono do webhook é informado na chamada e não vem do token. A primeira versão desse requisito dizia o contrário e foi corrigida na própria reunião ([09:32] Larissa).

## Requisitos não funcionais

| ID | Requisito | Atende | Origem |
| --- | --- | --- | --- |
| PRD-NFR-01 | Primeiro envio em menos de 10 segundos após a mudança de status, com o sistema do cliente disponível | PRD-BR-01 | [09:02] Marcos |
| PRD-NFR-02 | Entrega at-least-once, com identificador único para o cliente descartar repetições | PRD-BR-02 | [09:26] Larissa |
| PRD-NFR-03 | Limite de 10 segundos para o cliente responder | PRD-BR-01 | [09:42] Diego |
| PRD-NFR-04 | Aviso com no máximo 64 KB. Acima disso, erro em vez de corte | PRD-BR-03 | [09:24] Larissa |
| PRD-NFR-05 | Ordem preservada entre os avisos de um mesmo pedido, enquanto houver um único worker. Um aviso reprocessado manualmente chega depois dos seguintes | PRD-BR-01 | [09:13] Larissa |
| PRD-NFR-06 | Envio em processo separado da API | PRD-BR-02 | [09:11] Diego |
| PRD-NFR-07 | Reaproveitar os padrões do projeto, sem infraestrutura nova | PRD-BR-01 | [09:30] Larissa, [09:07] Diego |

O cadastro aceita qualquer usuário autenticado por enquanto ([09:37] Sofia).

## Decisões e trade-offs principais

| ID | Decisão | O que aceitamos em troca | ADR |
| --- | --- | --- | --- |
| PRD-DEC-01 | Registrar o evento no banco atual ([09:08] Larissa) | Uma falha nesse registro impede a mudança de status | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| PRD-DEC-02 | Verificar eventos a cada 2 segundos, em processo separado ([09:10] Larissa) | Até 2 segundos de espera e um processo a mais para operar | [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) |
| PRD-DEC-03 | Parar de tentar após quase 15 horas ([09:17] Diego) | Depois disso, o envio depende de ação manual | [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) |
| PRD-DEC-04 | Secret por webhook, com 24 horas de convivência na troca ([09:22] Sofia) | Uma secret vazada ainda vale nesse período | [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md) |
| PRD-DEC-05 | O aviso pode chegar repetido ([09:26] Larissa) | O cliente precisa descartar repetições | [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| PRD-DEC-06 | Seguir os padrões do projeto ([09:30] Larissa) | Herdamos os limites atuais, como a falta de ferramenta de métricas | [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md) |
| PRD-DEC-07 | O aviso retrata o pedido no momento da mudança ([09:52] Larissa) | O dado pode já ter mudado quando o cliente recebe | [ADR-007](adrs/ADR-007-snapshot-do-payload-na-insercao.md) |

## Dependências

| ID | Dependência | Responsável | Origem |
| --- | --- | --- | --- |
| PRD-DEP-01 | Revisão de segurança antes do deploy, com pelo menos dois dias úteis reservados | Sofia | [09:46] Sofia |
| PRD-DEP-02 | Documentação no portal do desenvolvedor, com a deduplicação em destaque | Marcos | [09:26] Marcos |
| PRD-DEP-03 | Confirmação do prazo com a Atlas | Marcos | [09:47] Marcos |
| PRD-DEP-04 | Sessão de revisão do desenho antes do início do código | Larissa, Bruno, Diego | [09:50] Larissa |
| PRD-DEP-05 | O cliente implementa o receptor: `https`, conferência da assinatura e descarte de repetições | Cliente | [09:23] Sofia, [09:20] Sofia, [09:25] Diego |

## Riscos e mitigação

Probabilidade e impacto são avaliação deste documento. A reunião não classificou riscos.

| ID | Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- | --- |
| PRD-RISCO-01 | A entrega atrasa e a Atlas migra para o concorrente ([09:00] Marcos). As parcelas de uma, uma, meia e meia sprint já somam três, antes de HMAC, validações e revisão ([09:46] Larissa) | Média | Alto | Agendar a revisão de segurança no início e acompanhar o plano por sprint |
| PRD-RISCO-02 | O cliente não descarta repetições e processa a mesma mudança duas vezes ([09:25] Sofia) | Média | Médio | Destaque no portal e exemplo de uso do identificador ([09:26] Marcos) |
| PRD-RISCO-03 | O cliente fica fora do ar por mais de 15 horas e perde avisos sem saber ([09:17] Marcos) | Baixa | Médio | Histórico de entregas e reprocessamento manual |
| PRD-RISCO-04 | Um usuário altera o webhook de outro cliente. O cadastro é aberto a qualquer autenticado ([09:37] Sofia), e o sistema não liga usuário a cliente ([schema.prisma](../prisma/schema.prisma)) | Média | Alto | Decidir a regra antes de liberar o acesso aos clientes (RFC-QA-08) |
| PRD-RISCO-05 | Muitas mudanças em pouco tempo sobrecarregam o sistema do cliente ([09:38] Diego) | Média | Médio | Medir os envios por minuto e decidir sobre o limite ([09:39] Diego) |

## Critérios de aceitação

| ID | Critério | Requisitos |
| --- | --- | --- |
| PRD-CA-01 | O cliente cadastra um webhook para `SHIPPED` e `DELIVERED` e recebe aviso só desses dois status | PRD-FR-02, PRD-FR-03, PRD-FR-10 |
| PRD-CA-02 | Com o sistema do cliente disponível, o primeiro envio acontece em menos de 10 segundos | PRD-NFR-01 |
| PRD-CA-03 | Uma mudança de status desfeita não gera aviso, e uma confirmada sempre registra o evento quando há interesse | PRD-FR-01 |
| PRD-CA-04 | O cliente confere a assinatura com a secret dele e detecta um conteúdo alterado | PRD-FR-04, PRD-FR-05 |
| PRD-CA-05 | O cliente troca a secret e continua validando os avisos com a antiga por 24 horas | PRD-FR-14 |
| PRD-CA-06 | Com o cliente fora do ar, as tentativas seguem as esperas definidas e o aviso fica guardado ao final | PRD-FR-06, PRD-FR-07 |
| PRD-CA-07 | Só administrador reprocessa, e fica registrado quem foi | PRD-FR-08, PRD-FR-09 |
| PRD-CA-08 | O histórico mostra os últimos 100 envios com todos os dados pedidos | PRD-FR-15 |
| PRD-CA-09 | Uma URL `http` é recusada no cadastro e na edição | PRD-FR-12, PRD-FR-16 |
| PRD-CA-10 | O cliente lista os webhooks dele e remove o que não usa mais | PRD-FR-11, PRD-FR-13 |

Os critérios técnicos, mais detalhados, estão no [FDD](FDD.md#critérios-de-aceite-técnicos).

## Estratégia de testes e validação

A reunião previu testes de ponta a ponta junto com a integração no módulo de pedidos ([09:46] Larissa) e a revisão de segurança ([09:46] Sofia). O restante desta seção é proposta deste documento, apoiada no que o projeto já usa: Vitest e Supertest com banco real, como em [orders.test.ts](../tests/orders.test.ts).

| ID | Etapa | O que valida |
| --- | --- | --- |
| PRD-TESTE-01 | Integração na API | Cadastro, validações, permissões e registro do evento na mudança de status |
| PRD-TESTE-02 | Ponta a ponta com receptor simulado | Envio, assinatura, novas tentativas, DLQ, reprocessamento e o tempo de 10 segundos |
| PRD-TESTE-03 | Regressão | Os testes atuais de pedidos e autenticação passam sem alteração |
| PRD-TESTE-04 | Revisão de segurança | Assinatura e geração da secret, antes do deploy ([09:46] Sofia) |
| PRD-TESTE-05 | Validação com os clientes | Os três solicitantes recebem avisos dos próprios pedidos ([09:00] Marcos) |
