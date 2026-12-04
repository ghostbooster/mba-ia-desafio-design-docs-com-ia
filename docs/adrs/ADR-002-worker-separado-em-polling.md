# ADR-002: Worker em processo separado, lendo a outbox por polling a cada 2 segundos

**Data:** 03-12-2026
**Depende de:**
- [ADR-001: Padrão Outbox no MySQL para publicar eventos de mudança de status de pedido](./ADR-001-outbox-no-mysql.md)
- [ADR-007: MySQL 8 com Prisma ORM e transações interativas como base de persistência](./ADR-007-mysql-e-prisma-como-base-de-persistencia.md)

**Usado por:** [ADR-003: Retry com backoff exponencial (5 tentativas) e dead letter queue em tabela separada](./ADR-003-retry-com-backoff-e-dlq.md)
**Relacionado a:**
- [ADR-005: Garantia de entrega at-least-once, com deduplicação pelo cliente via `X-Event-Id`](./ADR-005-entrega-at-least-once-com-x-event-id.md)
- [ADR-006: Webhooks como módulo do monólito existente, reusando os padrões arquiteturais do projeto](./ADR-006-reuso-dos-padroes-existentes.md)

---

## Status

Aceito. Decisão fechada na reunião: "Worker em polling, 2s. [...] Aceitamos" ([09:10] Larissa).

## Contexto e Problema

Com a outbox definida (ADR-001), alguém precisa ler os eventos pendentes e entregá-los aos clientes. Duas perguntas ficaram em aberto: **como** o worker descobre que há eventos novos e **onde** ele roda.

O requisito de produto é entregar em menos de 10 segundos ([09:02] Marcos). O banco é MySQL (ADR-007), que não tem um mecanismo nativo de notificação a processos externos como o LISTEN/NOTIFY do PostgreSQL. Triggers existem, mas só executam SQL e não avisam um processo fora do banco ([09:09] Diego).

Hoje a aplicação tem um único entry point HTTP, com encerramento gracioso que desconecta o cliente Prisma do processo (`src/server.ts`). Cada processo Node usa sua própria instância do cliente Prisma (`src/config/database.ts`).

## Fatores de Decisão

- Atender a latência de menos de 10 segundos com folga ([09:09] Diego, [09:10] Marcos).
- Evitar mecanismos improvisados de notificação a partir do banco ([09:09] Diego).
- Um reinício da API não pode interromper a entrega de eventos ([09:11] Diego).
- Usar o mesmo banco e a mesma stack, sem infraestrutura nova ([09:11] Bruno, [09:11] Diego).
- Manter a ordem de entrega por pedido, que é o que os clientes esperam ([09:12] Larissa, [09:14] Marcos).

## Alternativas Consideradas

1. **Polling a cada 2 s, em processo Node separado da API** (escolhida)
2. **Polling dentro do mesmo processo da API**
3. **Trigger no banco para avisar o worker de forma reativa**

## Decisão

Alternativa escolhida: **worker em processo separado, com polling de 2 segundos** ([09:10] Larissa: "Worker em polling, 2s. A latência mínima vai ser 2 segundos no pior caso. Aceitamos."). A cada ciclo, o worker busca os eventos pendentes mais antigos em lotes pequenos, processa e marca o resultado ([09:08] Diego, [09:09] Diego).

O worker é um **novo entry point** do projeto, no mesmo modelo do entry point HTTP atual, com um script próprio de execução ([09:11] Larissa). A lógica de processamento fica dentro do módulo de webhooks ([09:28] Bruno). Ele se conecta ao mesmo banco, com a mesma configuração de conexão, mas com uma instância própria do cliente Prisma, porque é outro processo ([09:30] Bruno).

**Ordem de entrega**: com um único worker processando em ordem de criação dos eventos, o cliente recebe os eventos de cada pedido na ordem certa. Não há garantia de ordem global, e a garantia por pedido só vale enquanto houver um único worker. Essa limitação conhecida foi registrada ([09:12] Diego, [09:13] Larissa). Os clientes nunca pediram ordem global ([09:14] Marcos).

## Prós e Contras das Alternativas

### Polling de 2 s em processo separado (escolhida)

- Pró: simples e previsível, sem dependência de recursos que o MySQL não tem ([09:09] Diego).
- Pró: o ciclo de vida é independente da API, então um reinício ou deploy da API não para as entregas ([09:11] Diego).
- Contra: até 2 s de latência extra no pior caso, aceita explicitamente ([09:10] Larissa).
- Contra: consultas constantes ao banco, mesmo quando não há eventos.

### Polling no processo da API

- Pró: nenhum processo novo para operar.
- Contra: se a API reinicia, o worker para junto ([09:11] Diego).
- Contra: a carga de entrega compete com o atendimento HTTP no mesmo processo.

### Trigger reativa no banco

- Pró: em tese, reação imediata a novos eventos.
- Contra: no MySQL, uma trigger só executa SQL e não notifica um processo externo ([09:09] Diego).
- Contra: exigiria artifícios como escrever em arquivo ou chamar um endpoint, que foram considerados "esquisitos" ([09:09] Diego).

## Consequências

### Positivas

A entrega de eventos fica isolada da API: falhas, reinícios e picos de uma não afetam a outra. A solução reaproveita a stack inteira (Node, TypeScript, Prisma e MySQL) e o padrão de entry point que já existe. O pior caso de latência, cerca de 2 s mais o tempo da chamada HTTP, fica dentro do requisito de menos de 10 s.

### Negativas

O deploy passa a ter dois processos para operar e monitorar. A ordem por pedido depende de rodar **um único worker**. Escalar horizontalmente quebra essa garantia, e as saídas citadas (particionar por pedido ou usar lock pessimista) ficaram explicitamente fora desta fase ([09:13] Diego). O polling gera leituras periódicas no banco, que dependem dos índices da outbox (ADR-001).

### Trade-off

A decisão troca **reatividade imediata e escalabilidade horizontal** por **simplicidade operacional, isolamento da API e ordem por pedido**, dentro de uma latência que o produto aceitou.

## Referências

- `src/server.ts:6`: entry point atual com encerramento gracioso, modelo para o novo entry point do worker.
- `src/config/database.ts:4`: criação do cliente Prisma por processo.
- `package.json:10`: scripts de execução, onde entra o script do worker.
- `docker-compose.yml:2`: MySQL 8, banco compartilhado pela API e pelo worker.
- `TRANSCRICAO.md`: [09:08]–[09:14], [09:28], [09:30].
