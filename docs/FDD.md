### FDD: Sistema de Webhooks de Notificação de Pedidos

Versão: 1.0
Data: 03-12-2026
Responsável: Larissa (Tech Lead), dona do doc de design ([09:50] Larissa). Implementação: Bruno (time de Pedidos) e Diego (time de Plataforma). Revisão de segurança: Sofia ([09:46] Sofia).

> **Convenções deste documento**
> - `[hh:mm] Nome` indica a origem do item em `TRANSCRICAO.md`. Caminhos de arquivo indicam a origem no código.
> - **[Hipótese]** marca um detalhe de implementação que a reunião não fechou. Ele foi escolhido para tornar o documento acionável e deve ser confirmado na revisão.
> - O "porquê" de cada decisão está nos ADRs e no [RFC](./RFC.md). Este documento trata só do "como".
> - Caminhos marcados *(novo)* ainda não existem no repositório: são criados por esta feature. Todos os demais caminhos citados existem hoje.

---

### 1. Contexto e motivação técnica

**Problema técnico.** O OMS não tem nenhum mecanismo de notificação externa: não há fila, evento, broker nem chamada HTTP de saída (`docker-compose.yml` só declara o MySQL e `package.json` não tem biblioteca de fila ou mensageria). Clientes B2B fazem polling na API de pedidos para descobrir mudanças de status ([09:00] Marcos) e querem ser notificados em menos de 10 s ([09:02] Marcos).

A mudança de status acontece em uma transação interativa do Prisma que valida a transição, movimenta estoque, atualiza o pedido e grava o histórico de auditoria (`src/modules/orders/order.service.ts`). Essa transação é o único ponto do sistema onde o evento pode nascer com garantia de consistência ([09:40] Bruno).

**Encaixe na arquitetura.** A feature entra como um novo módulo do monólito (`src/modules/webhooks` *(novo)*) e um segundo processo Node (o worker) que compartilha banco e stack com a API ([09:11] Diego, [09:27] Bruno). As decisões de arquitetura estão em:

- [ADR-001: Outbox no MySQL](./adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002: Worker em polling](./adrs/ADR-002-worker-separado-em-polling.md)
- [ADR-003: Retry e DLQ](./adrs/ADR-003-retry-com-backoff-e-dlq.md)
- [ADR-004: HMAC](./adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md)
- [ADR-005: At-least-once](./adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)
- [ADR-006: Reuso de padrões](./adrs/ADR-006-reuso-dos-padroes-existentes.md)
- [ADR-007: MySQL e Prisma](./adrs/ADR-007-mysql-e-prisma-como-base-de-persistencia.md)
- [ADR-008: JWT e RBAC](./adrs/ADR-008-autenticacao-jwt-e-rbac-nos-endpoints-de-webhook.md)

**Atores**

| Ator | Papel |
| --- | --- |
| Usuário autenticado (`ADMIN` ou `OPERATOR`) | Cadastra, edita, remove e lista webhooks, consulta entregas e rotaciona secret ([09:32] Marcos, [09:37] Sofia) |
| Usuário `ADMIN` | Faz o replay de eventos da dead letter ([09:36] Sofia) |
| Processo da API | Grava o evento na outbox durante a mudança de status |
| Processo do worker | Lê a outbox, entrega, faz retry e move para a dead letter |
| Endpoint do cliente (externo) | Recebe POST HTTPS, valida a assinatura e deduplica pelo `X-Event-Id` |

**Suposições**

- Um único worker em execução nesta fase ([09:12] Diego, [09:13] Larissa).
- Clientes têm poucos webhooks cada, o que permite filtrar em memória na inserção. **[Hipótese]**
- O cliente responde 2xx quando aceita o evento. **[Hipótese]**

**Restrições**

- Nenhuma infraestrutura nova ([09:07] Diego) e nenhuma dependência nova ([09:29] Bruno).
- Somente URLs `https` ([09:23] Sofia).
- Payload de no máximo 64 KB ([09:24] Larissa).
- Timeout de 10 s por chamada ([09:42] Diego).
- Não alterar o comportamento atual da mudança de status, exceto pela escrita adicional na outbox.

---

### 2. Objetivos técnicos

- **Atomicidade.** Toda mudança de status com pelo menos um webhook interessado grava um evento por webhook interessado, na mesma transação. Rollback do status implica ausência do evento, e falha ao gravar o evento implica rollback do status ([09:06] Diego, [09:40] Bruno).
- **Latência.** p95 abaixo de 10 s entre o commit da mudança de status e a primeira tentativa de entrega, com intervalo de polling de 2 s ([09:02] Marcos, [09:10] Larissa).
- **Isolamento.** O tempo de resposta da mudança de status não depende da disponibilidade nem da latência dos clientes. Nenhuma chamada HTTP acontece dentro da transação ([09:04] Bruno).
- **Entrega at-least-once.** Todo evento termina em `DELIVERED` ou na dead letter. O `X-Event-Id` é idêntico em todas as tentativas do mesmo evento ([09:25] Diego).
- **Resiliência.** 1 envio inicial mais até 5 retentativas, com backoff de 1 min, 5 min, 30 min, 2 h e 12 h, e depois dead letter ([09:17] Larissa, [09:17] Diego). O número exato de tentativas é **[Hipótese]** (ver RFC Q6).
- **Autenticidade.** Toda entrega é assinada com HMAC-SHA256 do corpo, usando a secret do endpoint ([09:22] Sofia).
- **Ordem.** Com um único worker, os eventos de um mesmo pedido são enviados pela primeira vez na ordem de criação ([09:12] Diego).

---

### 3. Escopo e exclusões

**Incluído**

- Gravação de eventos `order.status_changed` na outbox, dentro da transação de mudança de status ([09:06] Diego).
- Filtro por status de interesse na inserção ([09:34] Bruno).
- Worker em processo separado, com polling de 2 s (`src/worker.ts` *(novo)* e `npm run worker`) ([09:11] Larissa).
- Entrega HTTPS com headers `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type` ([09:44] Diego, [09:44] Sofia).
- Retry com backoff e dead letter em tabela separada ([09:18] Diego).
- API de gestão: criar, listar, editar e remover webhooks, rotacionar secret, consultar histórico de entregas e fazer replay administrativo da dead letter ([09:31] Marcos, [09:33] Bruno, [09:34] Marcos, [09:35] Diego).
- Logs estruturados, métricas derivadas e correlação ponta a ponta (seção 7).

**Excluído**

- Webhooks de entrada ([09:02] Marcos).
- Notificação por e-mail quando o webhook do cliente falha ([09:37] Larissa).
- Dashboard visual ([09:40] Larissa).
- Rate limiting de saída, que fica em observação ([09:39] Larissa).
- Múltiplos workers, particionamento ou lock pessimista ([09:13] Diego).
- Arquivamento de eventos entregues ([09:08] Diego).
- Exactly-once e ordem global ([09:25] Diego, [09:13] Larissa).
- Evento na **criação** do pedido. A reunião tratou só de *mudança* de status. **[Hipótese]**

---

### 4. Fluxos detalhados e diagramas

**Fluxo principal**

*F1. Criação do evento na outbox (processo da API, dentro da transação)*

1. A requisição `PATCH /api/v1/orders/:id/status` chega ao serviço de pedidos (`src/modules/orders/order.routes.ts`).
2. Dentro da transação existente, o serviço valida a transição, movimenta estoque, atualiza o pedido e grava o histórico. Nada disso muda.
3. Logo após gravar o histórico, o serviço chama `publishWebhookEvent(tx, order, fromStatus, toStatus)` passando o mesmo `tx` ([09:41] Bruno).
4. `publishWebhookEvent` busca, pelo `tx`, os webhooks **ativos** do cliente do pedido e mantém os que contêm `toStatus` na lista de eventos ([09:34] Bruno).
5. Se nenhum webhook se interessa pelo status, a função retorna sem gravar nada ([09:34] Bruno).
6. Para cada webhook interessado, a função gera um UUID (`event_id`) e renderiza o payload como snapshot ([09:52] Larissa). Em seguida grava uma linha na outbox com `status = PENDING`, `attempts = 0` e `next_attempt_at = now()`. **[Hipótese]**: uma linha por webhook.
7. A transação faz commit. Se qualquer gravação na outbox falhar, a exceção sobe e a transação inteira faz rollback ([09:40] Bruno).

*F2. Processamento pelo worker (processo separado)*

1. A cada `WEBHOOK_POLL_INTERVAL_MS` (padrão 2000), o worker executa um ciclo ([09:09] Diego).
2. **Reivindicação.** Seleciona até `WEBHOOK_BATCH_SIZE` linhas **[Hipótese: 10]** com `status = PENDING` e `next_attempt_at <= now()`, ordenadas por `created_at` ([09:08] Diego). Marca essas linhas como `PROCESSING`, com `locked_until = now() + WEBHOOK_PROCESSING_LEASE_MS` **[Hipótese: 60 s]**.
3. Para cada evento, em ordem:
   1. Carrega o webhook. Se ele estiver desativado (`active = false`), encerra o evento como `FAILED` com motivo `WEBHOOK_INACTIVE` e **não** o envia para a dead letter. **[Hipótese]**
   2. Serializa o payload. Se passar de 64 KB, move direto para a dead letter com motivo `WEBHOOK_PAYLOAD_TOO_LARGE`, sem retry ([09:23] Sofia, [09:24] Larissa). Checar no worker, e não na transação de status, é **[Hipótese]**: assim o limite nunca bloqueia uma mudança de status.
   3. Assina o corpo e monta os headers (seção 5, contrato C8).
   4. Envia o `POST` com timeout de 10 s ([09:42] Diego).
   5. Grava uma linha em `webhook_delivery_attempts` com status HTTP, trecho da resposta **[Hipótese: até 2 KB]**, duração e erro.
   6. **Se a resposta for 2xx:** `status = DELIVERED`, `delivered_at = now()`.
   7. **Se não:** segue para o fluxo F3.
4. Ao receber `SIGTERM` ou `SIGINT`, o worker termina o lote corrente, desconecta o Prisma e sai, no mesmo modelo de `src/server.ts`.

*F3. Retry*

1. Falha é: status diferente de 2xx, erro de rede, erro de TLS ou timeout de 10 s ([09:42] Diego). **[Hipótese]**: todo não-2xx é tratado como falha passível de retry. Redirects não são seguidos.
2. O worker incrementa `attempts`.
3. Se `attempts <= 5`, aplica `next_attempt_at = now() + RETRY_SCHEDULE[attempts - 1]`, com `RETRY_SCHEDULE = [1 min, 5 min, 30 min, 2 h, 12 h]` ([09:17] Diego), e volta o evento para `PENDING` com `last_error` preenchido.
4. Se `attempts > 5`, segue para o fluxo F4. A soma dos intervalos dá cerca de 14,6 h entre a primeira falha e a última tentativa, o que bate com "quase 15 horas" ([09:17] Diego).

*F4. Dead letter (DLQ)*

1. Na mesma transação, o worker:
   - grava em `webhook_dead_letters` o payload, `failure_reason` (último erro), `attempts` e `failed_at` ([09:18] Diego);
   - marca a linha da outbox como `FAILED`.
2. O worker loga `webhook_moved_to_dead_letter` em nível `warn`.

*F5. Replay manual (processo da API)*

1. Um `ADMIN` chama `POST /api/v1/admin/webhooks/dead-letter/:id/replay` ([09:35] Diego, [09:36] Sofia).
2. Em uma transação, o serviço:
   - valida que o registro existe e ainda não foi reprocessado;
   - devolve o evento à outbox como `PENDING`, com `attempts = 0`, `next_attempt_at = now()` e o **mesmo** `event_id` (ADR-005);
   - grava `replayed_at` e `replayed_by_id` na dead letter ([09:18] Diego).
3. O serviço loga `webhook_dead_letter_replayed` com `adminUserId`, para auditoria ([09:36] Sofia).

**Fluxos alternativos e exceções**

- **Rotação de secret** ([09:21] Sofia). O serviço gera uma nova secret, move a atual para `previous_secret` com `previous_secret_expires_at = now() + 24 h` e devolve a nova uma única vez. Enquanto a anterior estiver válida, o worker envia duas assinaturas no header (seção 5, C8). **[Hipótese]**
- **Crash do worker durante a entrega.** Linhas `PROCESSING` com `locked_until` vencido voltam a `PENDING` no início do ciclo seguinte. Isso pode gerar reenvio, o que é aceito por ser at-least-once (ADR-005). **[Hipótese]**
- **Eventos fora de ordem após retry.** Se o evento A de um pedido entra em retry, o evento B do mesmo pedido pode ser entregue antes. Não há bloqueio por pedido nesta fase, então o cliente deve usar `timestamp`, `from_status` e `to_status` para ordenar. **[Hipótese]**, registrada como risco R4.
- **Pedido removido.** A outbox guarda `order_id` sem chave estrangeira, porque o payload é um snapshot e a remoção do pedido não afeta eventos já gravados. **[Hipótese]**

**Diagramas**

Sequência do fluxo principal:

```mermaid
sequenceDiagram
  autonumber
  participant Op as Operador
  participant API as API (order.service)
  participant DB as MySQL
  participant W as Worker
  participant C as Endpoint do cliente
  Op->>API: PATCH /api/v1/orders/:id/status
  API->>DB: BEGIN
  API->>DB: UPDATE orders, INSERT order_status_history
  API->>DB: SELECT webhooks ativos do cliente (filtro por to_status)
  API->>DB: INSERT webhook_outbox (PENDING)
  API->>DB: COMMIT
  API-->>Op: 200 OK
  loop a cada 2 s
    W->>DB: reivindica PENDING vencidos (PROCESSING)
    W->>C: POST payload + X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id
    alt 2xx
      W->>DB: DELIVERED + attempt
    else falha ou timeout de 10 s
      W->>DB: attempts++, next_attempt_at, PENDING
    end
  end
```

Estados do evento na outbox:

```mermaid
stateDiagram-v2
  [*] --> PENDING: INSERT na transação de status
  PENDING --> PROCESSING: worker reivindica
  PROCESSING --> DELIVERED: 2xx
  PROCESSING --> PENDING: falha e attempts <= 5 (agenda backoff)
  PROCESSING --> FAILED: attempts > 5, payload > 64 KB ou webhook inativo
  PROCESSING --> PENDING: lease vencido (crash do worker)
  FAILED --> PENDING: replay ADMIN (apenas se houver dead letter)
  DELIVERED --> [*]
```

---

### 5. Contratos públicos (assinaturas, endpoints, headers, exemplos)

**Convenções gerais**

- Todos os endpoints HTTP ficam sob `/api/v1` (`src/app.ts`) e exigem `Authorization: Bearer <JWT>` (`src/middlewares/auth.middleware.ts`).
- Erros seguem o envelope existente `{ "error": { "code", "message", "details?" } }` (`src/middlewares/error.middleware.ts`).
- O cliente dono do webhook vem **no path**, e não do JWT ([09:32] Larissa).
- A `secret` só aparece na resposta de criação e na de rotação. **[Hipótese]**

**C1. Criar webhook**

- Tipo: endpoint
- Assinatura/Rota: `/api/v1/customers/:customerId/webhooks` ([09:31] Marcos; caminho **[Hipótese]**)
- Método: POST
- Corpo: `url` (string `https`, obrigatório) e `events` (lista não vazia de `OrderStatus`)
- Semântica de status/headers:
  - `201 Created`: webhook criado; devolve a `secret` gerada pelo OMS ([09:31] Marcos).
  - `400 WEBHOOK_INVALID_URL`: URL inválida ou não `https` ([09:23] Sofia).
  - `400 VALIDATION_ERROR`: corpo malformado (Zod).
  - `401 UNAUTHORIZED`: sem token ou token inválido.
  - `404 WEBHOOK_CUSTOMER_NOT_FOUND`: o cliente não existe.

**Exemplo de requisição**

```json
{
  "url": "https://cliente.example.com/webhooks/oms",
  "events": ["SHIPPED", "DELIVERED"]
}
```

**Exemplo de resposta**

```json
{
  "id": "3f1c2a9e-8b7d-4c1e-9a52-6d0f4e7b1a23",
  "customerId": "b7e0d5c4-1a2b-4c3d-8e9f-0a1b2c3d4e5f",
  "url": "https://cliente.example.com/webhooks/oms",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "9f8e7d6c5b4a39281706f5e4d3c2b1a09f8e7d6c5b4a39281706f5e4d3c2b1a0",
  "createdAt": "2026-12-03T12:00:00.000Z",
  "updatedAt": "2026-12-03T12:00:00.000Z"
}
```

**C2. Listar webhooks de um cliente**

- Tipo: endpoint
- Assinatura/Rota: `/api/v1/customers/:customerId/webhooks` ([09:33] Bruno; caminho **[Hipótese]**)
- Método: GET
- Semântica de status/headers:
  - `200 OK`: lista no envelope paginado existente `{ data, pagination }` (`src/shared/http/response.ts`), **sem** `secret`.
  - `404 WEBHOOK_CUSTOMER_NOT_FOUND`: o cliente não existe.

**Exemplo de requisição**

```json
{ "query": { "page": 1, "pageSize": 20 } }
```

**Exemplo de resposta**

```json
{
  "data": [
    {
      "id": "3f1c2a9e-8b7d-4c1e-9a52-6d0f4e7b1a23",
      "customerId": "b7e0d5c4-1a2b-4c3d-8e9f-0a1b2c3d4e5f",
      "url": "https://cliente.example.com/webhooks/oms",
      "events": ["SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2026-12-03T12:00:00.000Z",
      "updatedAt": "2026-12-03T12:00:00.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

**C3. Editar webhook**

- Tipo: endpoint
- Assinatura/Rota: `/api/v1/webhooks/:id` ([09:33] Bruno; caminho **[Hipótese]**, coerente com `GET /webhooks/:id/deliveries` de [09:34] Marcos)
- Método: PATCH
- Corpo: qualquer subconjunto de `url`, `events` e `active`
- Semântica de status/headers:
  - `200 OK`: webhook atualizado, sem `secret`. A mudança vale para eventos **gravados depois**; eventos já na outbox não mudam (snapshot).
  - `400 WEBHOOK_INVALID_URL` ou `400 VALIDATION_ERROR`.
  - `404 WEBHOOK_NOT_FOUND` ([09:28] Bruno).

**Exemplo de requisição**

```json
{ "events": ["PROCESSING", "SHIPPED", "DELIVERED"], "active": true }
```

**Exemplo de resposta**

```json
{
  "id": "3f1c2a9e-8b7d-4c1e-9a52-6d0f4e7b1a23",
  "customerId": "b7e0d5c4-1a2b-4c3d-8e9f-0a1b2c3d4e5f",
  "url": "https://cliente.example.com/webhooks/oms",
  "events": ["PROCESSING", "SHIPPED", "DELIVERED"],
  "active": true,
  "createdAt": "2026-12-03T12:00:00.000Z",
  "updatedAt": "2026-12-03T12:30:00.000Z"
}
```

**C4. Remover webhook**

- Tipo: endpoint
- Assinatura/Rota: `/api/v1/webhooks/:id` ([09:33] Bruno; caminho **[Hipótese]**, coerente com `GET /webhooks/:id/deliveries` de [09:34] Marcos)
- Método: DELETE
- Semântica de status/headers:
  - `204 No Content`: o webhook foi removido junto com sua outbox, tentativas e dead letters (cascade). Eventos pendentes são descartados. Para pausar sem perder o histórico, use C3 com `active: false`. **[Hipótese]**
  - `404 WEBHOOK_NOT_FOUND`.

**Exemplo de requisição**

```json
{ "params": { "id": "3f1c2a9e-8b7d-4c1e-9a52-6d0f4e7b1a23" } }
```

**Exemplo de resposta**

```json
{}
```

**C5. Rotacionar secret**

- Tipo: endpoint
- Assinatura/Rota: `/api/v1/webhooks/:id/rotate-secret` ([09:21] Sofia; rota **[Hipótese]**)
- Método: POST
- Semântica de status/headers:
  - `200 OK`: devolve a nova `secret` e o momento em que a anterior deixa de valer (24 h).
  - `404 WEBHOOK_NOT_FOUND`.
  - `409 WEBHOOK_SECRET_ROTATION_IN_PROGRESS`: já existe uma secret anterior dentro do período de convivência. **[Hipótese]**

**Exemplo de requisição**

```json
{}
```

**Exemplo de resposta**

```json
{
  "id": "3f1c2a9e-8b7d-4c1e-9a52-6d0f4e7b1a23",
  "secret": "0a1b2c3d4e5f60718293a4b5c6d7e8f90a1b2c3d4e5f60718293a4b5c6d7e8f9",
  "previousSecretExpiresAt": "2026-12-04T12:00:00.000Z"
}
```

**C6. Histórico de entregas**

- Tipo: endpoint
- Assinatura/Rota: `/api/v1/webhooks/:id/deliveries` ([09:34] Marcos)
- Método: GET
- Semântica de status/headers:
  - `200 OK`: tentativas mais recentes primeiro, no envelope paginado, com `pageSize` máximo de 100 ("últimos 100", [09:34] Marcos). Cada item traz resultado, payload, resposta e tempo de resposta.
  - `404 WEBHOOK_NOT_FOUND`.

**Exemplo de requisição**

```json
{ "query": { "page": 1, "pageSize": 100 } }
```

**Exemplo de resposta**

```json
{
  "data": [
    {
      "attemptId": "c0ffee00-1111-4222-8333-944455556666",
      "eventId": "9a8b7c6d-5e4f-4a3b-9c2d-1e0f9a8b7c6d",
      "attemptNumber": 1,
      "success": false,
      "httpStatus": 503,
      "durationMs": 412,
      "error": "HTTP 503",
      "responseBody": "Service Unavailable",
      "payload": { "event_id": "9a8b7c6d-5e4f-4a3b-9c2d-1e0f9a8b7c6d", "event_type": "order.status_changed" },
      "attemptedAt": "2026-12-03T12:40:02.120Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 100, "total": 1, "totalPages": 1 }
}
```

**C7. Replay de evento da dead letter**

- Tipo: endpoint
- Assinatura/Rota: `/api/v1/admin/webhooks/dead-letter/:id/replay` ([09:35] Diego)
- Método: POST
- Semântica de status/headers:
  - `200 OK`: o evento voltou à outbox como `PENDING`, com o mesmo `eventId`.
  - `403 FORBIDDEN`: o usuário não é `ADMIN` (`requireRole('ADMIN')`, [09:36] Sofia).
  - `404 WEBHOOK_DEAD_LETTER_NOT_FOUND`.
  - `409 WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`. **[Hipótese]**

**Exemplo de requisição**

```json
{ "reason": "Cliente confirmou que o endpoint voltou após manutenção" }
```

**Exemplo de resposta**

```json
{
  "deadLetterId": "5d4c3b2a-1f0e-4d9c-8b7a-6f5e4d3c2b1a",
  "eventId": "9a8b7c6d-5e4f-4a3b-9c2d-1e0f9a8b7c6d",
  "outboxStatus": "PENDING",
  "replayedAt": "2026-12-03T15:00:00.000Z",
  "replayedBy": "1d2c3b4a-5f6e-4a7b-8c9d-0e1f2a3b4c5d"
}
```

**C8. Entrega ao cliente (requisição de saída do worker)**

- Tipo: endpoint (do cliente)
- Assinatura/Rota: a `url` cadastrada (`https`)
- Método: POST
- Semântica de status/headers:
  - `Content-Type: application/json` ([09:44] Diego).
  - `X-Event-Id`: UUID do evento, igual em todas as tentativas e no replay; serve para deduplicação ([09:25] Diego).
  - `X-Signature`: `sha256=<hex>` com o HMAC-SHA256 do corpo bruto usando a secret do endpoint ([09:20] Sofia). Durante a rotação, leva duas assinaturas separadas por vírgula (`sha256=<nova>,sha256=<anterior>`) e o cliente aceita se **uma** delas bater. Formato **[Hipótese]**.
  - `X-Timestamp`: momento do envio daquela tentativa, em ISO 8601, para que o cliente detecte replay attack ([09:44] Diego).
  - `X-Webhook-Id`: id do cadastro que originou o envio ([09:44] Sofia).
  - Resposta `2xx`: entregue. Qualquer outro status, erro de rede ou ausência de resposta em 10 s: falha e retry ([09:42] Diego).
  - Limite: corpo de até 64 KB ([09:24] Larissa).

**Exemplo de requisição**

```json
{
  "event_id": "9a8b7c6d-5e4f-4a3b-9c2d-1e0f9a8b7c6d",
  "event_type": "order.status_changed",
  "timestamp": "2026-12-03T12:40:00.000Z",
  "order_id": "e1d2c3b4-a5f6-4789-8abc-def012345678",
  "order_number": "ORD-000123",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "b7e0d5c4-1a2b-4c3d-8e9f-0a1b2c3d4e5f",
  "total_cents": 125000
}
```

Os campos seguem a lista de [09:43] Diego, sem itens do pedido. O `timestamp` do corpo é o momento da mudança de status; o `X-Timestamp` é o momento do envio. O payload usa snake_case, como na reunião, enquanto a API do OMS usa camelCase. **[Hipótese]** a confirmar na revisão.

**Exemplo de resposta**

```json
{ "received": true }
```

**C9. Função de enfileiramento (contrato interno)**

- Tipo: function
- Assinatura/Rota: `publishWebhookEvent(tx: Prisma.TransactionClient, order: Order, fromStatus: OrderStatus, toStatus: OrderStatus): Promise<{ enqueued: number }>` (parâmetros de [09:41] Bruno; tipo de retorno **[Hipótese]**)
- Método: n/a
- Semântica de status/headers:
  - Deve ser chamada **dentro** da transação de mudança de status, com o `tx` dela.
  - Não faz I/O de rede.
  - Se ela lançar exceção, a transação inteira faz rollback ([09:40] Bruno).

**Exemplo de requisição**

```json
{ "orderId": "e1d2c3b4-a5f6-4789-8abc-def012345678", "fromStatus": "PROCESSING", "toStatus": "SHIPPED" }
```

**Exemplo de resposta**

```json
{ "enqueued": 1 }
```

**Verificação de assinatura pelo cliente (para o portal do desenvolvedor, [09:26] Marcos)**

```ts
import { createHmac, timingSafeEqual } from 'node:crypto';

export function isValidSignature(rawBody: string, header: string, secret: string): boolean {
  const expected = Buffer.from(createHmac('sha256', secret).update(rawBody).digest('hex'));
  return header
    .split(',')
    .map((s) => Buffer.from(s.trim().replace(/^sha256=/, '')))
    .some((sig) => sig.length === expected.length && timingSafeEqual(sig, expected));
}
```

---

### 6. Erros, exceções e fallback

**Matriz de erros previstos e tratamentos**

Os códigos marcados **[T]** foram citados na reunião ([09:28] Bruno). Os demais seguem o mesmo padrão de prefixo `WEBHOOK_` ([09:29] Larissa) e são **[Hipótese]**.

| Condição | Código | HTTP | Onde | Tratamento | Classe base (`src/shared/errors/http-errors.ts`) |
| --- | --- | --- | --- | --- | --- |
| Webhook inexistente | `WEBHOOK_NOT_FOUND` **[T]** | 404 | API | Resposta de erro | Nova `WebhookNotFoundError extends AppError`, porque `NotFoundError` fixa `NOT_FOUND` |
| URL inválida ou não `https` | `WEBHOOK_INVALID_URL` **[T]** | 400 | API | Recusa o cadastro ou a edição ([09:23] Sofia) | `BadRequestError(msg, 'WEBHOOK_INVALID_URL')` |
| Webhook sem secret ao assinar (estado inconsistente). O código foi citado; a condição de uso é **[Hipótese]**, porque a secret é gerada pelo OMS ([09:31] Marcos) | `WEBHOOK_SECRET_REQUIRED` **[T]** | n/a | Worker | Não envia; move para a dead letter e loga `error` | `AppError` (uso interno) |
| Cliente do path inexistente | `WEBHOOK_CUSTOMER_NOT_FOUND` | 404 | API | Resposta de erro | Nova subclasse de `AppError` |
| Lista de eventos vazia ou com status inválido | `VALIDATION_ERROR` | 400 | API | Schema Zod via `validate` | `ValidationError` existente |
| Rotação com período de convivência ativo | `WEBHOOK_SECRET_ROTATION_IN_PROGRESS` | 409 | API | Recusa a nova rotação | `ConflictError(msg, code)` |
| Registro da dead letter inexistente | `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | API | Resposta de erro | Nova subclasse de `AppError` |
| Replay repetido | `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | 409 | API | Recusa | `ConflictError(msg, code)` |
| Replay por não `ADMIN` | `FORBIDDEN` | 403 | API | `requireRole('ADMIN')` existente ([09:36] Larissa) | `ForbiddenError` existente |
| Payload acima de 64 KB | `WEBHOOK_PAYLOAD_TOO_LARGE` | n/a | Worker | Dead letter imediata, sem retry ([09:23] Sofia) | `AppError` (uso interno) |
| Cliente responde não-2xx | `WEBHOOK_DELIVERY_FAILED` | n/a | Worker | Retry com backoff; depois dead letter | Registrado em `last_error` |
| Sem resposta em 10 s | `WEBHOOK_DELIVERY_TIMEOUT` | n/a | Worker | Retry com backoff ([09:42] Diego) | Registrado em `last_error` |
| Webhook desativado com evento pendente | `WEBHOOK_INACTIVE` | n/a | Worker | Encerra como `FAILED`, sem dead letter | Registrado em `last_error` |
| Falha ao gravar na outbox | (erro do Prisma) | 500 | API | Rollback da mudança de status ([09:40] Bruno); error middleware responde 500 | Sem nova classe |

**Estratégias de resiliência**

- **Timeouts.** 10 s por chamada HTTP, via `AbortSignal.timeout` no `fetch` nativo do Node 20 ([09:42] Diego). O lease de processamento é de 60 s. **[Hipótese]**
- **Retries.** "5 tentativas" ([09:17] Larissa), lidas como 5 retentativas depois do envio inicial porque só assim os 5 intervalos somam as "quase 15 horas" de [09:17] Diego. Essa leitura é **[Hipótese]** (RFC Q6).
- **Backoff.** Exponencial e fixo: 1 min, 5 min, 30 min, 2 h e 12 h ([09:17] Diego). Sem jitter nesta fase. **[Hipótese]**
- **Circuit breaker.** Não adotado. A proteção por cliente (rate limiting) é uma questão aberta ([09:39] Larissa).

**Política de fallback**

- **Entrega impossível.** Dead letter persistida, com replay manual por `ADMIN` ([09:18] Diego). Não há aviso automático ao cliente nesta fase ([09:37] Larissa).
- **Worker parado.** Os eventos se acumulam como `PENDING` e são entregues quando ele volta. A mudança de status nunca é afetada (ADR-002).

**Invariantes**

- Não existe mudança de status comprometida sem o evento correspondente, para cada webhook interessado e ativo no momento.
- Não existe evento na outbox sem mudança de status comprometida.
- O payload de um evento é imutável depois da gravação (snapshot).
- O `event_id` é estável entre tentativas e replays.
- Nenhuma chamada HTTP acontece dentro de uma transação de banco.
- Há no máximo um worker ativo nesta fase.
- A secret nunca aparece em logs, nem em respostas que não sejam de criação ou rotação.

---

### 7. Observabilidade

O projeto hoje só tem logs estruturados com Pino (`src/shared/logger/index.ts`) e correlação por `X-Request-Id` (`src/middlewares/request-logger.middleware.ts`). Não há métricas nem tracing. Como a reunião fixou "nada novo" ([09:29] Bruno), métricas e tracing são **derivados dos logs estruturados** e de consultas à outbox. Adotar Prometheus ou OpenTelemetry fica fora desta fase. **[Hipótese]**

**Métricas**

| Métrica | Tipo | Fonte | Uso |
| --- | --- | --- | --- |
| `webhook_events_enqueued_total{to_status}` | contador | log `webhook_event_enqueued` | Volume de eventos |
| `webhook_deliveries_total{result=success\|failure\|timeout}` | contador | log `webhook_delivery_attempt` | Taxa de sucesso |
| `webhook_delivery_duration_ms` (p50/p95/p99) | histograma | `durationMs` do mesmo log | Latência dos clientes |
| `webhook_end_to_end_latency_ms` (p95 < 10 000) | histograma | `deliveredAt - createdAt` na primeira tentativa | Valida o objetivo de 10 s |
| `webhook_outbox_pending` | gauge | `COUNT(*)` de `PENDING`, logado a cada ciclo | Backlog |
| `webhook_outbox_oldest_pending_age_s` | gauge | `now() - MIN(created_at)` de `PENDING` vencidos | Worker parado ou lento |
| `webhook_dead_letters_total` | contador | log `webhook_moved_to_dead_letter` | Falhas definitivas |
| `webhook_replays_total` | contador | log `webhook_dead_letter_replayed` | Uso do replay |

Por cardinalidade, `webhookId` e `customerId` **não** são rótulos de métrica e ficam só nos logs.

**Logs**

- Formato JSON do Pino, com `base: { service, env }` existente. O worker usa `service: 'order-management-worker'`. **[Hipótese]**
- Campos essenciais: `eventId`, `webhookId`, `orderId`, `customerId`, `attempt`, `httpStatus`, `durationMs`, `result`, `errorCode` e `requestId` (gravado na outbox a partir do `X-Request-Id` da mudança de status, para correlação **[Hipótese]**).
- Eventos de log:

| Evento | Nível | Quando |
| --- | --- | --- |
| `webhook_event_enqueued` | `info` | Evento gravado na outbox |
| `webhook_worker_cycle` | `debug` | Ciclo do worker, com o tamanho do lote e o backlog |
| `webhook_delivery_attempt` | `info` ou `warn` | Cada tentativa de entrega |
| `webhook_moved_to_dead_letter` | `warn` | Evento movido para a dead letter |
| `webhook_dead_letter_replayed` | `info` | Replay, com `adminUserId` para auditoria ([09:36] Sofia) |
| `webhook_secret_rotated` | `info` | Rotação de secret |

- **Proteção de dados.** Incluir `'*.secret'` e `'*.previousSecret'` em `redactPaths`. Nunca logar o corpo da resposta do cliente além do trecho salvo em banco. O payload não traz dados pessoais além dos identificadores ([09:43] Diego).

**Tracing**

- Não há tracing distribuído nesta fase. Os spans são lógicos e registrados como logs com `durationMs`, ligados pela cadeia `requestId → eventId → attempt`.
- Spans:
  - `webhook.enqueue`, dentro da transação de status;
  - `webhook.worker.cycle`;
  - `webhook.deliver`, um por tentativa;
  - `webhook.dead_letter.move`;
  - `webhook.dead_letter.replay`.
- Amostragem: 100%, porque o volume é baixo (3 clientes iniciais, [09:00] Marcos). **[Hipótese]**

**Dashboards e alertas**

- **Nenhum dashboard nesta fase.** O painel visual para clientes foi descartado ([09:40] Larissa), o projeto não tem ferramenta de painel e a reunião vetou dependências novas ([09:29] Bruno). O acompanhamento interno usa consultas aos logs e à outbox com os indicadores da tabela de métricas.
- Alertas **[Hipótese]**, que dependem de a operação ter uma ferramenta de consulta de logs (o repositório não define nenhuma):
  - `webhook_outbox_oldest_pending_age_s > 30` por 5 min, que indica worker parado ou atrasado;
  - qualquer novo evento na dead letter;
  - taxa de falha acima de 20% em 15 min para um mesmo `webhookId`, consultando os logs;
  - ausência de `webhook_worker_cycle` por mais de 1 min.

---

### 8. Dependências e compatibilidade

| Componente | Versão mínima | Observações |
| --- | --- | --- |
| Node.js | 20 | `engines` em `package.json`; `fetch` e `AbortSignal.timeout` nativos; `node:crypto` para HMAC e geração de secret |
| MySQL | 8.0 | `docker-compose.yml`; mesmo banco para API e worker ([09:11] Diego) |
| Prisma (`@prisma/client` e CLI) | 5.22.0 | Novas tabelas por migration; transação interativa existente |
| Express | 4.21.1 | Novos routers no padrão de módulo |
| Zod | 3.23.8 | Schemas de entrada e variáveis de ambiente novas |
| Pino | 9.5.0 | Logger compartilhado ([09:29] Bruno) |
| uuid | 11.0.3 | Já presente; `crypto.randomUUID()` também é aceitável |
| jsonwebtoken | 9.0.2 | Autenticação existente, sem mudança |

**Nenhuma dependência nova** ([09:29] Bruno).

**Variáveis de ambiente novas** (validadas em `src/config/env.ts`, com os valores padrão abaixo):

| Variável | Padrão | Origem |
| --- | --- | --- |
| `WEBHOOK_POLL_INTERVAL_MS` | 2000 | [09:09] Diego |
| `WEBHOOK_HTTP_TIMEOUT_MS` | 10000 | [09:42] Diego |
| `WEBHOOK_MAX_PAYLOAD_BYTES` | 65536 | [09:24] Larissa |
| `WEBHOOK_RETRY_SCHEDULE_S` | `60,300,1800,7200,43200` | [09:17] Diego |
| `WEBHOOK_SECRET_GRACE_HOURS` | 24 | [09:21] Sofia |
| `WEBHOOK_BATCH_SIZE` | 10 | **[Hipótese]** |
| `WEBHOOK_PROCESSING_LEASE_MS` | 60000 | **[Hipótese]** |

**Garantias de compatibilidade**

- Os contratos da API existente não mudam, e a resposta de `PATCH /orders/:id/status` continua idêntica.
- Os códigos de erro existentes continuam iguais; só entram códigos novos com prefixo `WEBHOOK_`.
- A migration é **aditiva**: tabelas novas e uma relação nova em `Customer`, sem alterar colunas existentes.
- O contrato C8 é versionado pelo campo `event_type` (`order.status_changed`). Campos novos só entram de forma aditiva, e remover ou renomear campos exige um novo `event_type`. **[Hipótese]**

---

### 9. Critérios de aceite técnicos

**Funcional**

- [ ] Mudar o status de um pedido cujo cliente tem 1 webhook ativo assinando o `to_status` cria 1 linha `PENDING` na outbox, com payload igual ao exemplo C8.
- [ ] Mudar o status sem nenhum webhook interessado não cria linha na outbox ([09:34] Bruno).
- [ ] Se a gravação na outbox falhar (simulada em teste), o status do pedido, o histórico e o estoque permanecem inalterados ([09:40] Bruno).
- [ ] `POST` com URL `http://...` retorna `400` com `error.code = WEBHOOK_INVALID_URL` ([09:23] Sofia).
- [ ] A `secret` aparece só nas respostas de C1 e C5. Os contratos C2 e C3 não a retornam.
- [ ] O replay por `OPERATOR` retorna `403 FORBIDDEN`; por `ADMIN` retorna `200`, recoloca o evento como `PENDING` com o mesmo `event_id` e loga `adminUserId`.
- [ ] O contrato C6 retorna no máximo 100 tentativas por página, mais recentes primeiro.

**Entrega e resiliência**

- [ ] Toda requisição de saída tem os 5 headers do C8. `X-Signature` é válido para o corpo bruto com a secret do endpoint, e o `X-Event-Id` é igual em todas as tentativas.
- [ ] Um endpoint que responde 500 recebe 1 envio mais 5 retentativas nos intervalos configurados (testado com o relógio injetado ou com o agendamento reduzido), e depois o evento aparece na dead letter com `failure_reason`.
- [ ] Um endpoint que não responde em 10 s gera uma tentativa `WEBHOOK_DELIVERY_TIMEOUT`.
- [ ] Um payload acima de 64 KB vai para a dead letter sem nenhuma chamada HTTP.
- [ ] Durante as 24 h após a rotação, a requisição leva duas assinaturas, e depois disso só a nova.

**Desempenho**

- [ ] Em ambiente de teste com o endpoint do cliente respondendo em até 500 ms, o p95 entre a mudança de status e a primeira entrega fica abaixo de 10 s ([09:02] Marcos).
- [ ] O tempo da mudança de status não aumenta mais que um pequeno acréscimo, de uma consulta e N inserções. **[Hipótese]**: p95 até 20 ms acima do atual.

**Operação e observabilidade**

- [ ] O worker roda com `npm run worker`, encerra sem perder o lote com `SIGTERM`, e reiniciar a API não interrompe as entregas ([09:11] Diego).
- [ ] Todos os eventos de log da seção 7 são emitidos, nenhum log contém `secret`, e `webhook_outbox_oldest_pending_age_s` é logado a cada ciclo.

**Regressão**

- [ ] `npm test` passa com os testes existentes (`tests/auth.test.ts` e `tests/orders.test.ts`) mais os novos testes de integração do módulo.

---

### 10. Riscos e mitigação

### R1. Cliente não deduplica eventos

- **Probabilidade:** média
- **Impacto:** o mesmo evento é processado mais de uma vez no sistema do cliente ([09:25] Sofia).
- **Mitigação:**
    - `X-Event-Id` estável entre tentativas e replays.
    - Documentação em destaque no portal do desenvolvedor ([09:26] Marcos).
    - Exemplo de deduplicação na documentação.
- **Plano de contingência:** ajudar o cliente a deduplicar consultando o histórico de entregas (C6) pelo `eventId`.

### R2. Vazamento de secret

- **Probabilidade:** média; já aconteceu com um cliente ([09:22] Diego).
- **Impacto:** terceiros conseguem forjar notificações para aquele endpoint.
- **Mitigação:**
    - Secret por endpoint ([09:21] Sofia) e rotação com 24 h de convivência.
    - Redaction de `secret` nos logs e ausência dela nas respostas de leitura.
    - Revisão de segurança dedicada de pelo menos 2 dias úteis ([09:46] Sofia).
- **Plano de contingência:** rotação imediata pelo C5. Se necessário, desativar o webhook pelo C3 (`active: false`).

### R3. Secret armazenada em texto no banco

- **Probabilidade:** média
- **Impacto:** um acesso indevido ao banco expõe todas as secrets, e o HMAC exige a secret original, então ela não pode ser armazenada só como hash.
- **Mitigação:**
    - Acesso restrito ao banco.
    - Criptografia em repouso com chave de aplicação. **[Hipótese]**: decisão da revisão de segurança.
- **Plano de contingência:** rotação em massa das secrets.

### R4. Entrega fora de ordem após retry

- **Probabilidade:** média
- **Impacto:** o cliente recebe `DELIVERED` antes de um `SHIPPED` que estava em retry.
- **Mitigação:**
    - Payload com `from_status`, `to_status` e `timestamp`, para o cliente reconciliar.
    - A garantia de ordem documentada é só a da primeira tentativa, com um único worker ([09:13] Larissa).
- **Plano de contingência:** se virar problema, avaliar bloqueio por pedido. Esse ponto está ligado à questão aberta de escalabilidade (RFC Q3).

### R5. Crescimento da outbox e do histórico de tentativas

- **Probabilidade:** média
- **Impacto:** polling mais lento e consumo de disco.
- **Mitigação:**
    - Índices em status e `created_at`/`next_attempt_at` ([09:08] Diego).
    - Lote pequeno.
    - Monitoramento de `webhook_outbox_pending`.
- **Plano de contingência:** antecipar o arquivamento de eventos entregues, que foi adiado ([09:08] Diego).

### R6. Rajadas para um mesmo cliente

- **Probabilidade:** média
- **Impacto:** o endpoint do cliente fica sobrecarregado e a taxa de falha sobe.
- **Mitigação:**
    - Lote pequeno e envio sequencial.
    - Métrica de falha por `webhookId` nos logs.
- **Plano de contingência:** implementar rate limiting de saída, que é a questão aberta Q1 do RFC ([09:39] Larissa).

### R7. Autorização sem escopo por cliente

- **Probabilidade:** média
- **Impacto:** um usuário autenticado pode alterar webhooks de outro cliente, porque o modelo `User` não tem vínculo com `Customer` (`prisma/schema.prisma`).
- **Mitigação:**
    - Replay restrito a `ADMIN`.
    - Logs com `userId` em toda alteração.
- **Plano de contingência:** endurecer a autorização na próxima fase ([09:37] Sofia).

### R8. Worker parado sem ninguém perceber

- **Probabilidade:** baixa
- **Impacto:** as notificações atrasam sem afetar os pedidos.
- **Mitigação:**
    - Alerta de idade do evento pendente mais antigo e de ausência de ciclos (seção 7).
- **Plano de contingência:** reiniciar o processo do worker. Os eventos pendentes são entregues em seguida, sem perda.

---

### 11. Integração com o sistema existente

Cada arquivo abaixo existe no repositório. A coluna "Mudança" descreve o que o módulo de webhooks faz com ele.

| Arquivo | Papel atual | Mudança |
| --- | --- | --- |
| `src/modules/orders/order.service.ts` | `changeStatus` abre uma transação interativa que valida a transição, debita ou repõe estoque, atualiza o pedido e grava o histórico | Logo após `tx.orderStatusHistory.create`, chamar `await publishWebhookEvent(tx, order, from, to)` com o mesmo `tx`. Nenhuma outra alteração ([09:40] Bruno, [09:41] Bruno). `create` não publica evento. **[Hipótese]** |
| `src/modules/orders/order.status.ts` | Enum de status e tabela de transições | Fonte dos valores aceitos em `events` (validados com `z.nativeEnum(OrderStatus)`). Sem mudança |
| `src/app.ts` | Composition root (`buildControllers`) e `buildApp` | Instanciar `WebhookRepository`, `WebhookService`, `WebhookController` e `WebhookAdminController`, e incluí-los em `Controllers` |
| `src/routes/index.ts` | Monta os routers sob `/api/v1` | `router.use('/customers/:customerId/webhooks', ...)` (registrado **antes** de `/customers`, com `mergeParams`), `router.use('/webhooks', ...)` e `router.use('/admin/webhooks', ...)` |
| `src/middlewares/auth.middleware.ts` | `authenticate` e `requireRole` | Todos os routers de webhook usam `authenticate`; o router admin usa também `requireRole('ADMIN')` ([09:36] Larissa). Sem mudança no arquivo |
| `src/middlewares/validate.middleware.ts` | Validação Zod de body, query e params | Usada nas rotas novas com `webhook.schemas.ts` *(novo)*. A regra de `https` fica num schema Zod próprio (`webhookUrlSchema`), avaliado no serviço para lançar `WEBHOOK_INVALID_URL` em vez do genérico `VALIDATION_ERROR` ([09:23] Sofia, [09:28] Bruno) |
| `src/shared/errors/app-error.ts` e `src/shared/errors/http-errors.ts` | Hierarquia `AppError`; `NotFoundError` e `ValidationError` têm código fixo | Novas classes em `src/modules/webhooks/webhook.errors.ts` *(novo)* estendendo `AppError` (404 com código próprio) ou usando `BadRequestError` e `ConflictError`, que aceitam código (seção 6) |
| `src/middlewares/error.middleware.ts` | Converte `AppError`, `ZodError` e erros Prisma no envelope de erro | **Sem mudança**: trata os novos erros automaticamente ([09:29] Bruno) |
| `src/shared/logger/index.ts` | Pino com `redactPaths` | Acrescentar `'*.secret'` e `'*.previousSecret'` em `redactPaths` |
| `src/config/env.ts` | Schema Zod das variáveis de ambiente | Acrescentar as variáveis `WEBHOOK_*` da seção 8, com padrões |
| `src/config/database.ts` | `createPrismaClient()` e o singleton `prisma` | O worker importa o mesmo módulo e ganha seu próprio client por ser outro processo ([09:30] Bruno) |
| `src/server.ts` | Bootstrap HTTP com graceful shutdown | Modelo para `src/worker.ts` *(novo)*, com loop de polling, `SIGTERM`/`SIGINT` e `prisma.$disconnect()` ([09:11] Larissa) |
| `src/shared/http/response.ts` | Envelope paginado `paginated()` | Reusado em C2 e C6 |
| `prisma/schema.prisma` | Modelos atuais (`Customer`, `Order`...) | Novos modelos e uma relação `webhooks` em `Customer` (ver abaixo), com migration aditiva |
| `package.json` | Scripts `dev`, `start`, `test`... | `"worker": "node --env-file=.env dist/worker.js"` e `"worker:dev": "tsx watch --env-file=.env src/worker.ts"` ([09:11] Larissa) |
| `tests/setup.ts` | Limpa as tabelas antes de cada teste | Limpar as tabelas de webhook antes de `customer.deleteMany()` |

**Novos arquivos do módulo, todos *(novo)*** (mesmo padrão dos módulos em `src/modules/`, [09:27] Bruno):

```
src/modules/webhooks/
  webhook.routes.ts        webhook.controller.ts    webhook.service.ts
  webhook.repository.ts    webhook.schemas.ts       webhook.errors.ts
  webhook.publisher.ts     (publishWebhookEvent, chamado pelo order.service)
  webhook.processor.ts     (lógica do worker: claim, deliver, retry, DLQ) ([09:28] Bruno)
  webhook.signature.ts     (HMAC-SHA256 e geração de secret com node:crypto)
src/worker.ts              (entry point do processo separado)
```

**Modelo de dados** (`prisma/schema.prisma`, UUID `Char(36)` como no restante, [09:51] Larissa). Colunas citadas na reunião: `url`, `secret`, `customerId` e `active` do webhook ([09:21] Bruno); status e índice por status e data da outbox ([09:08] Diego); payload, motivo e timestamp da dead letter ([09:18] Diego); payload como snapshot ([09:52] Larissa). Nomes de tabela e colunas auxiliares (`events`, `previousSecret*`, `attempts`, `nextAttemptAt`, `lockedUntil`, `requestId`, tabela de tentativas) são **[Hipótese]**:

```prisma
enum WebhookOutboxStatus {
  PENDING
  PROCESSING
  DELIVERED
  FAILED
}

model Webhook {
  id                      String    @id @default(uuid()) @db.Char(36)
  customerId              String    @db.Char(36)
  url                     String    @db.VarChar(2048)
  secret                  String    @db.VarChar(128)
  previousSecret          String?   @db.VarChar(128)
  previousSecretExpiresAt DateTime?
  events                  Json      // lista de OrderStatus assinados
  active                  Boolean   @default(true)
  createdAt               DateTime  @default(now())
  updatedAt               DateTime  @updatedAt

  customer Customer @relation(fields: [customerId], references: [id])
  outbox   WebhookOutbox[]

  @@index([customerId, active])
  @@map("webhooks")
}

model WebhookOutbox {
  id            String              @id @db.Char(36) // = event_id (X-Event-Id)
  webhookId     String              @db.Char(36)
  orderId       String              @db.Char(36)     // sem FK: payload é snapshot
  eventType     String              @db.VarChar(64)  // "order.status_changed"
  payload       Json
  status        WebhookOutboxStatus @default(PENDING)
  attempts      Int                 @default(0)
  nextAttemptAt DateTime            @default(now())
  lockedUntil   DateTime?
  lastError     String?             @db.VarChar(500)
  requestId     String?             @db.VarChar(64)
  createdAt     DateTime            @default(now())
  deliveredAt   DateTime?

  webhook    Webhook                  @relation(fields: [webhookId], references: [id], onDelete: Cascade)
  attemptsLog WebhookDeliveryAttempt[]
  deadLetter WebhookDeadLetter?

  @@index([status, nextAttemptAt])
  @@index([createdAt])
  @@map("webhook_outbox")
}

model WebhookDeliveryAttempt {
  id            String   @id @default(uuid()) @db.Char(36)
  outboxId      String   @db.Char(36)
  attemptNumber Int
  success       Boolean
  httpStatus    Int?
  durationMs    Int
  error         String?  @db.VarChar(500)
  responseBody  String?  @db.VarChar(2048)
  attemptedAt   DateTime @default(now())

  outbox WebhookOutbox @relation(fields: [outboxId], references: [id], onDelete: Cascade)

  @@index([outboxId, attemptedAt])
  @@map("webhook_delivery_attempts")
}

model WebhookDeadLetter {
  id            String    @id @default(uuid()) @db.Char(36)
  outboxId      String    @unique @db.Char(36)
  payload       Json
  failureReason String    @db.VarChar(500)
  attempts      Int
  failedAt      DateTime  @default(now())
  replayedAt    DateTime?
  replayedById  String?   @db.Char(36)

  outbox WebhookOutbox @relation(fields: [outboxId], references: [id], onDelete: Cascade)

  @@map("webhook_dead_letter")
}
```
