# Da Reunião ao Documento: Design Docs Gerados por IA

Pacote de design docs do Sistema de Webhooks de Notificação de Pedidos, produzido a partir da transcrição de uma reunião técnica e do código de um Order Management System.

## Sobre o desafio

Uma empresa decidiu em reunião como avisar clientes B2B quando o status de um pedido muda, e o único registro é a transcrição da call. A tarefa foi transformar essa conversa, junto com o código existente em Node.js, TypeScript, MySQL e Prisma, em documentação suficiente para o time começar a implementar.

A parte mais delicada é separar o que foi decidido do que foi adiado, descartado ou só mencionado, sem preencher os buracos como se alguém tivesse decidido. Por isso tudo aqui aponta para uma fala com horário ou para um arquivo do código. O que a reunião não definiu aparece como questão em aberto ou como proposta a confirmar. O enunciado original está no [repositório base](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia).

## Ferramentas de IA utilizadas

| Ferramenta | Papel |
| --- | --- |
| Claude Code (modelo Claude Opus 5.5) | Leu a transcrição e o código, redigiu os documentos, escreveu os scripts de conferência e aplicou as correções |
| Subagente do Claude Code, leitor da transcrição | Classificou as falas sem ver o código nem a leitura já feita, para servir de comparação |
| Subagente do Claude Code, revisor | Revisou os documentos prontos sem participar da escrita, com base na transcrição, no código e nos critérios de aceite |

Não houve IA na conferência mecânica: ela foi feita com scripts em Python, e o código de referência do FDD foi testado em containers Docker descartáveis.

## Workflow adotado

1. **Leitura.** Transcrição e código inteiros antes de escrever qualquer documento.
2. **Leitura cruzada.** Enquanto os ADRs eram escritos, um subagente classificou a transcrição às cegas. As duas leituras foram comparadas.
3. **ADRs.** As seis decisões principais e mais uma, o snapshot do payload.
4. **RFC.** Proposta, alternativas descartadas e questões em aberto. As lacunas que surgiram do cruzamento com o código ficaram separadas das que a reunião levantou.
5. **FDD.** Fluxos, contratos, erros e integração. O schema Prisma, os trechos TypeScript e a consulta SQL foram testados em uma cópia do projeto, fora do repositório.
6. **PRD.** Consolidação em linguagem de produto.
7. **Tracker.** Gerado por script a partir de uma lista em que cada item tem a fala e uma expressão que precisa existir nela.
8. **Conferência e revisão.** Scripts primeiro, revisor independente depois, e então correções e nova rodada de testes e scripts.
9. **README.** Por último, com o que de fato aconteceu.

O que os scripts conferem:

- todo `[hh:mm] Nome` citado existe na transcrição;
- a fala indicada no tracker contém a expressão esperada, e o arquivo indicado existe e contém o trecho esperado;
- todo item com ID nos documentos tem linha no tracker, e vice-versa;
- links, âncoras e caminhos de arquivo funcionam;
- arquivos que ainda não existem estão marcados como novos;
- os exemplos JSON são válidos e a assinatura HMAC de exemplo confere.

Resultado da última rodada: 260 itens com ID nos documentos, todos com linha no tracker; 87,7% das linhas com origem na transcrição e 32 com origem no código; nenhuma falha.

## Prompts customizados

Os caminhos absolutos foram trocados por relativos. O restante é o texto usado.

### Prompt 1: regras de produção

Trecho do prompt que iniciou o trabalho.

```text
Como trabalhar:
- Leia `TRANSCRICAO.md` inteiro e o código antes de escrever. Separe o que foi decidido, adiado, descartado e deixado em aberto, com horário e nome de quem falou.
- Comece pelos ADRs e siga a ordem sugerida no enunciado. Cada documento tem a sua altura: não repita no RFC o detalhe do FDD.
- Nada pode ser inventado. Todo requisito, decisão e restrição precisa ter origem na transcrição ou no código. Quando o enunciado exige algo que a reunião não definiu, diga isso no documento em vez de criar um valor como se tivesse sido decidido.
- O FDD precisa permitir que alguém comece a codar: contratos com exemplos, erros `WEBHOOK_*`, fluxos e integração com arquivos reais.
- Confira por script o que for mecânico: se os horários e nomes do tracker existem na transcrição e combinam com a fala citada, se os caminhos de arquivo existem, se os links funcionam e se as porcentagens mínimas do tracker são cumpridas.
- No fim, faça uma revisão sem viés, com um subagente que receba só os documentos, a transcrição, o código e os critérios de aceite, procurando contradições e itens sem origem. Corrija o que for real.
```

### Prompt 2: leitura da transcrição às cegas

```text
Leia inteiro o arquivo TRANSCRICAO.md e só ele. Não abra nenhum outro arquivo e não altere nada.

É a transcrição de uma reunião técnica sobre webhooks de notificação de pedidos. Classifique tudo o que foi dito em cinco listas:
1. DECIDIDO: alguém propôs e o grupo aceitou.
2. ADIADO: fica para outra fase ou para quando virar problema.
3. DESCARTADO: alternativa recusada, com o motivo dado na fala.
4. EM ABERTO: levantado e não resolvido.
5. CORRIGIDO NA PRÓPRIA REUNIÃO: alguém afirmou uma coisa e outra fala mudou depois. Diga qual versão vale.

Para cada item: uma linha com o conteúdo, o horário e o nome de quem falou, no formato [hh:mm] Nome. Use o horário da fala que contém a informação, não o do resumo final.

Depois, uma sexta lista: LACUNAS E CONTAS QUE NÃO FECHAM. Números que não batem entre si, termos usados com dois sentidos e casos que um desenvolvedor precisaria resolver e que ninguém respondeu. Não proponha solução; só aponte e cite a fala.

Não complete nada com conhecimento de mercado. Se não está na transcrição, não entra. Responda em português do Brasil.
```

### Prompt 3: revisão independente

```text
Você é o revisor de um pacote de design docs que não escreveu. Só leia; não altere, crie nem apague nada.

Leia inteiros:
- README.md: o enunciado, com os critérios de aceite. Ele ainda não foi substituído pelo README do processo, então ignore os critérios do README.
- TRANSCRICAO.md: única fonte das decisões.
- docs/PRD.md, docs/RFC.md, docs/FDD.md, docs/TRACKER.md e docs/adrs/*.md: o que você vai revisar.
- O código em src/, prisma/schema.prisma, tests/ e package.json, para conferir o que os documentos afirmam sobre ele.

Procure defeitos reais, nesta ordem:
1. Contradição entre um documento e a transcrição ou o código.
2. Requisito, decisão, número ou restrição sem origem. O pacote marca suposições como FDD-PI-nn ("Proposta a confirmar"). Aponte qualquer suposição fora dessa tabela que esteja escrita como se fosse decisão.
3. Citação [hh:mm] Nome que não sustenta a frase em que aparece. Confira todas as citações dos ADRs, do RFC, do PRD e do FDD, não só uma amostra.
4. Contradição entre dois documentos, ou código PRD-FR/NFR citado no FDD que não corresponde ao requisito.
5. Algo decidido na reunião que não aparece em documento nenhum.
6. Ponto do FDD em que um desenvolvedor travaria ou escreveria um bug seguindo o texto ao pé da letra. Simule mentalmente: queda do worker, replay, rotação, remoção do webhook com evento pendente, dois webhooks do mesmo cliente, evento em espera.
7. RFC repetindo detalhe que é do FDD.
8. Critério de aceite do enunciado não cumprido.

Para cada achado: arquivo e seção, o trecho, a evidência (fala com horário ou arquivo:linha), por que é um problema e a correção sugerida. Classifique em grave, médio ou leve. Não elogie, não resuma os documentos e não relate preferência de estilo. Se uma categoria não tem achado, diga em uma linha o que você conferiu. No fim, dê a lista dos critérios de aceite, um a um, com cumprido ou não cumprido e a evidência. Responda em português do Brasil.
```

## Iterações e ajustes

Foram três ciclos principais: a primeira versão dos documentos, o ajuste depois da leitura cruzada e a correção depois da revisão independente. A revisão trouxe 28 achados (2 graves, 12 médios e 14 leves), quase todos no FDD.

**A decisão que chegou depois do resumo.** A leitura cruzada mostrou que o snapshot do payload foi decidido quando Marcos e Sofia já tinham saído da call, e por isso não está no resumo da Larissa. A primeira versão do ADR-007 não dizia isso. Agora diz, e avisa que os dois precisam ser informados.

**Evento preso para sempre (grave).** O primeiro FDD só recuperava um envio interrompido quando o worker reiniciava. Se o banco falhasse ao gravar o resultado, com o worker no ar, o evento ficaria em `PROCESSING` e travaria os próximos do mesmo pedido. O fluxo passou a recuperar essas linhas com o worker rodando e a contar a chamada antes do envio, para nunca passar do teto.

**Webhook removido durante o envio (grave).** Nada dizia o que fazer com o resultado de um envio cujo cadastro foi apagado no meio. Seguindo o texto, o worker daria erro de chave estrangeira. Agora o resultado é descartado com log, e há um critério de aceite para o caso.

**Dois webhooks do mesmo cliente.** A primeira versão repetia o `event_id` entre os webhooks de um cliente. Quem deduplicasse só por `X-Event-Id`, como a reunião definiu, perderia o segundo aviso. O revisor sugeriu mudar a orientação ao cliente. A solução adotada foi outra: um `event_id` por envio cadastrado, que mantém a regra da reunião sem ressalva.

**Afirmação errada sobre o código.** O FDD dizia que o worker encerraria "como em `server.ts`", esperando o envio em andamento. O `server.ts` não espera nada antes de sair. O texto agora explica a diferença.

**Número subestimado.** O FDD falava em até 15 horas de espera para os eventos seguintes de um pedido. As esperas se somam, e o quarto evento pode levar cerca de 44 horas. O risco foi corrigido.

**Citações e suposições.** Cinco citações sustentavam só parte da frase e foram ajustadas. Quatro suposições que estavam soltas no texto, como a guarda da secret no banco e o caminho da rota de rotação, entraram na tabela de propostas a confirmar.

Depois das correções, os testes da cópia e os scripts rodaram de novo. Na cópia, passaram os 15 testes originais do projeto, sem alteração, e 7 escritos para conferir o FDD: gravação do evento, rollback, ordem por pedido, remoções, headers, assinatura e rotação simultânea. O loop completo do worker não foi implementado nem testado, porque a entrega é documental.

## Como navegar a entrega

| Ordem | Arquivo | Para quê |
| --- | --- | --- |
| 1 | [docs/PRD.md](docs/PRD.md) | Entender o problema, o escopo e os requisitos |
| 2 | [docs/RFC.md](docs/RFC.md) | Ver a proposta em quatro páginas e o que ainda está em aberto |
| 3 | [docs/adrs/](docs/adrs/README.md) | Entender o porquê de cada uma das sete decisões |
| 4 | [docs/FDD.md](docs/FDD.md) | Implementar: fluxos, contratos, erros e integração com o código |
| 5 | [docs/TRACKER.md](docs/TRACKER.md) | Conferir a origem de qualquer item |
| | [TRANSCRICAO.md](TRANSCRICAO.md) | Fonte original das decisões |

Quem for revisar com pouco tempo pode ir direto às [questões em aberto do RFC](docs/RFC.md#questões-em-aberto) e às [propostas de implementação do FDD](docs/FDD.md#propostas-de-implementação). São os pontos que dependem de resposta do time.
