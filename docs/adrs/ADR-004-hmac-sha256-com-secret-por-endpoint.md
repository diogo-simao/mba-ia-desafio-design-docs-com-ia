# ADR-004: Assinatura HMAC-SHA256 com secret por endpoint

## Status

Aceito na reunião técnica ([09:22] Sofia). A implementação depende de revisão de segurança antes do deploy ([09:46] Sofia).

## Contexto

Os eventos levam dados de pedidos para fora da nossa infraestrutura. O cliente precisa confirmar que a chamada veio de nós e que o conteúdo não foi alterado no caminho ([09:19] Sofia). Já houve cliente que vazou secret em log de aplicação ([09:22] Diego).

## Decisão

- Assinar o corpo do request com HMAC-SHA256 e enviar o resultado no header `X-Signature` ([09:22] Sofia; header em [09:44] Diego).
- Cada endpoint cadastrado tem a sua própria secret ([09:21] Sofia), gerada por nós e devolvida na criação ([09:31] Marcos).
- A secret pode ser trocada pela API. A antiga continua válida por 24 horas em paralelo com a nova ([09:21] Sofia).
- A URL do webhook precisa ser `https`. Cadastro com `http` é recusado ([09:23] Sofia).

## Alternativas Consideradas

### ADR-004-ALT-01: uma secret global da plataforma

Descartada. Um único vazamento comprometeria todos os clientes ([09:21] Sofia).

## Consequências

**Positivas**

- Um vazamento afeta só um endpoint ([09:21] Sofia).
- HMAC-SHA256 tem biblioteca pronta em qualquer linguagem comum, o que reduz o esforço do cliente ([09:20] Sofia).
- O cliente troca a secret sem interromper o recebimento ([09:21] Sofia).

**Negativas e trade-offs**

- **ADR-004-TO-01:** a janela de 24 horas favorece a continuidade. Se a troca foi motivada por vazamento, a secret vazada ainda vale durante esse período ([09:21] Sofia). A reunião não tratou de revogação imediata.
- **ADR-004-TO-02:** a assinatura cobre só o corpo ([09:22] Sofia). O header `X-Timestamp`, pensado para detectar replay attack ([09:44] Diego), fica fora dela e pode ser alterado por quem interceptar a chamada. O campo `timestamp` do corpo é assinado.
- **ADR-004-TO-03:** para assinar, o servidor precisa ler a secret em texto claro, então ela não pode ser guardada como hash, como é feito com a senha em [user.service.ts](../../src/modules/users/user.service.ts). A forma de proteção no banco não foi discutida e vai para a revisão de segurança ([09:46] Sofia).
