# ADR-002: Worker em processo separado, com polling de 2 segundos

## Status

Aceito na reunião técnica ([09:10] Larissa).

## Contexto

A outbox ([ADR-001](ADR-001-outbox-no-mysql.md)) precisa de alguém que leia os eventos e chame os clientes. Para eles, qualquer atraso abaixo de 10 segundos já é tempo real ([09:02] Marcos).

Hoje a aplicação tem um único ponto de entrada, [server.ts](../../src/server.ts), que sobe a API e encerra a conexão com o banco ao receber `SIGINT` ou `SIGTERM`.

## Decisão

- Criar um processo próprio para o worker, com entrada em `src/worker.ts` (arquivo a criar) e script `npm run worker` ([09:11] Larissa).
- Ler a outbox em loop, a cada 2 segundos, do evento mais antigo para o mais novo ([09:09] Diego).
- Usar o mesmo banco e a mesma `DATABASE_URL`, com uma instância própria do `PrismaClient` ([09:30] Bruno). A função `createPrismaClient` já existe em [database.ts](../../src/config/database.ts).
- Rodar um único worker. A ordem é preservada por pedido enquanto houver só um ([09:13] Larissa).

## Alternativas Consideradas

### ADR-002-ALT-01: trigger do MySQL para avisar o worker

Descartada. O trigger só executa SQL e não notifica um processo externo. O MySQL também não tem um equivalente ao `NOTIFY/LISTEN` do Postgres, e contornar isso ficaria improvisado ([09:09] Diego).

### ADR-002-ALT-02: worker dentro do processo da API

Descartada. Reiniciar a API derrubaria o worker junto ([09:11] Diego).

### ADR-002-ALT-03: vários workers em paralelo

Adiada. Perde a ordem de entrega. Se for preciso escalar, há dois caminhos: particionar por `order_id` ou usar lock pessimista ([09:13] Diego).

## Consequências

**Positivas**

- O intervalo de 2 segundos atende à meta de 10 segundos com folga ([09:09] Diego).
- API e worker reiniciam de forma independente ([09:11] Diego).

**Negativas e trade-offs**

- **ADR-002-TO-01:** o polling acrescenta até 2 segundos de espera antes do primeiro envio, e isso foi aceito ([09:10] Larissa).
- **ADR-002-TO-02:** com um único worker não há paralelismo entre processos nem ordem global entre pedidos. É uma limitação conhecida ([09:13] Larissa).
- **ADR-002-TO-03:** passa a existir mais um processo para publicar e acompanhar. Subir duas réplicas do worker quebra a premissa de ordem ([09:12] Diego).
