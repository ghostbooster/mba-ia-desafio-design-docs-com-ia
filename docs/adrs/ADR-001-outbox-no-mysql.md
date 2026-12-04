# ADR-001: Padrão Outbox no MySQL para publicar eventos de mudança de status de pedido

**Data:** 03-12-2026
**Depende de:** [ADR-007: MySQL 8 com Prisma ORM e transações interativas como base de persistência](./ADR-007-mysql-e-prisma-como-base-de-persistencia.md)
**Usado por:**
- [ADR-002: Worker em processo separado, lendo a outbox por polling a cada 2 segundos](./ADR-002-worker-separado-em-polling.md)
- [ADR-003: Retry com backoff exponencial (5 tentativas) e dead letter queue em tabela separada](./ADR-003-retry-com-backoff-e-dlq.md)
- [ADR-005: Garantia de entrega at-least-once, com deduplicação pelo cliente via `X-Event-Id`](./ADR-005-entrega-at-least-once-com-x-event-id.md)

---

## Status

Aceito. Decisão fechada na reunião: "Tá decidido então: outbox em MySQL" ([09:08] Larissa).

## Contexto e Problema

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram para ser notificados quando o status dos seus pedidos muda. Hoje eles consultam a listagem de pedidos periodicamente, o que deixa a integração lenta e cara, e a Atlas sinalizou que pode migrar para um concorrente se a entrega não acontecer até o fim do trimestre ([09:00] Marcos). Para esses clientes, "tempo real" é qualquer coisa abaixo de 10 segundos ([09:02] Marcos). O fluxo é só de saída: o OMS notifica e os clientes recebem ([09:02] Marcos, [09:03] Sofia).

A mudança de status de pedido já roda numa transação de banco pesada: atualiza o pedido, grava o histórico de auditoria e movimenta estoque ([09:04] Bruno). O código confirma isso: a transação interativa do serviço de pedidos é a fronteira de consistência do domínio (ADR-007). O problema é publicar o evento de notificação **sem** colocar uma chamada HTTP a um sistema externo dentro dessa transação e **sem** correr o risco de o status mudar e o evento não sair ([09:40] Bruno).

Nada no OMS publica eventos hoje: não há fila, broker nem chamada HTTP de saída, e o único serviço de infraestrutura é o MySQL 8 (`docker-compose.yml`, `package.json`, ADR-007).

## Fatores de Decisão

- Um cliente lento não pode travar a mudança de status de outros pedidos ([09:04] Bruno).
- Indisponibilidade do cliente não pode forçar rollback da mudança de status ([09:04] Bruno).
- Consistência total: se a transação de status commitou, o evento existe; se deu rollback, o evento some junto ([09:06] Diego).
- Time pequeno, sem disposição para subir infraestrutura nova ([09:07] Diego).
- Latência de entrega abaixo de 10 segundos ([09:02] Marcos).

## Alternativas Consideradas

1. **Disparo síncrono do HTTP dentro do serviço de pedidos**
2. **Tabela outbox no MySQL existente, gravada na mesma transação da mudança de status** (escolhida)
3. **Redis Streams (ou fila equivalente) como transporte de eventos**

## Decisão

Alternativa escolhida: **padrão Outbox no MySQL** ([09:08] Larissa: "Tá decidido então: outbox em MySQL"). É a única alternativa que garante atomicidade entre mudança de status e registro do evento sem adicionar infraestrutura. Ao mudar o status, a mesma transação SQL que atualiza o pedido e o histórico insere uma linha de evento numa tabela de outbox. Um worker separado lê essa tabela e faz as chamadas HTTP (ADR-002) ([09:06] Diego). Se a gravação na outbox falhar, a transação inteira sofre rollback ([09:40] Bruno, [09:41] Diego).

Detalhes fechados na reunião que fazem parte desta decisão:

- **Filtro na inserção**: o evento só é gravado se algum webhook do cliente assina aquele status. Se ninguém assina, nenhuma linha é inserida ([09:33] Marcos, [09:34] Bruno, [09:34] Diego).
- **Snapshot do payload**: o payload é renderizado no momento da inserção e reflete o estado do pedido quando o status mudou ([09:52] Larissa, [09:52] Diego, [09:52] Bruno).
- **Acoplamento mínimo**: o serviço de pedidos chama uma função de enfileiramento que recebe o cliente da transação corrente, em vez de receber um repositório inteiro injetado ([09:41] Bruno, [09:41] Diego).
- **Identificador UUID**, seguindo o padrão do restante do projeto ([09:51] Larissa).
- **Índices por estado do evento e data de criação**, para o worker ler só os pendentes ([09:08] Diego).

## Prós e Contras das Alternativas

### Disparo síncrono

- Pró: sem tabela nem processo novo; entrega imediata.
- Contra: um cliente lento segura a transação e trava a mudança de status de outros pedidos ([09:04] Bruno).
- Contra: com o cliente fora do ar, não existe resposta correta, porque não dá para fazer rollback da mudança de status ([09:04] Bruno).
- Contra: foi descartado de forma unânime ([09:04] Larissa, [09:06] Diego).

### Outbox no MySQL (escolhida)

- Pró: atomicidade garantida pela própria transação do banco ([09:06] Diego).
- Pró: reaproveita o MySQL e o Prisma já existentes (ADR-007), sem infraestrutura nova ([09:07] Diego).
- Contra: a tabela cresce. O arquivamento de linhas entregues (cerca de 30 dias) ficou fora do escopo desta feature ([09:08] Diego).
- Contra: a latência passa a depender do intervalo de polling do worker (ADR-002).

### Redis Streams

- Pró: transporte feito para eventos, com leitura reativa.
- Contra: exige subir e operar infraestrutura nova ([09:07] Larissa).
- Contra: considerado overengineering para um time pequeno ([09:07] Diego).
- Contra: não resolve sozinho a atomicidade com a transação no MySQL.

## Consequências

### Positivas

Não existe estado inconsistente entre pedido e evento: um não existe sem o outro ([09:06] Diego). A mudança de status deixa de depender da disponibilidade ou da latência dos clientes. A tabela de outbox também vira o histórico de entregas, que é a base para a consulta de entregas pedida pelo produto ([09:34] Marcos).

### Negativas

A transação de mudança de status fica um pouco maior, com uma escrita a mais, e o serviço de pedidos passa a depender do módulo de webhooks. A outbox exige índices e, mais adiante, uma política de arquivamento, que foi explicitamente adiada ([09:08] Diego). Como o payload é um snapshot, o cliente que quiser detalhes completos (itens) precisa consultar o pedido depois ([09:43] Diego).

### Trade-off

A decisão troca **latência mínima e simplicidade de "mandar na hora"** por **consistência transacional e isolamento de falhas**. Aceita-se um atraso de alguns segundos, dentro do limite de 10 s, e uma tabela a mais no banco, em troca de nunca perder nem inventar eventos.

## Referências

- `src/modules/orders/order.service.ts:126`: transação de mudança de status, onde o evento passa a ser gravado.
- `prisma/schema.prisma:116`: modelo de histórico de status, gravado na mesma transação.
- `src/config/database.ts:4`: cliente Prisma por processo, compartilhado pela transação.
- `docker-compose.yml:2`: MySQL 8 como único serviço de infraestrutura.
- `TRANSCRICAO.md`: [09:03]–[09:08], [09:33]–[09:34], [09:40]–[09:41], [09:51]–[09:52].
