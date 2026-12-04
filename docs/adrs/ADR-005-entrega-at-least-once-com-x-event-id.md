# ADR-005: Garantia de entrega at-least-once, com deduplicação pelo cliente via `X-Event-Id`

**Data:** 03-12-2026
**Depende de:**
- [ADR-001: Padrão Outbox no MySQL para publicar eventos de mudança de status de pedido](./ADR-001-outbox-no-mysql.md)
- [ADR-003: Retry com backoff exponencial (5 tentativas) e dead letter queue em tabela separada](./ADR-003-retry-com-backoff-e-dlq.md)

**Relacionado a:**
- [ADR-002: Worker em processo separado, lendo a outbox por polling a cada 2 segundos](./ADR-002-worker-separado-em-polling.md)
- [ADR-004: Autenticação das entregas com HMAC-SHA256 e secret por endpoint, com rotação e período de convivência de 24h](./ADR-004-assinatura-hmac-sha256-por-endpoint.md)

---

## Status

Aceito. Decisão fechada na reunião: "At-least-once com X-Event-Id pra dedup do lado do cliente. Decisão." ([09:26] Larissa).

## Contexto e Problema

Com outbox (ADR-001), worker (ADR-002) e retry (ADR-003), existem cenários em que o mesmo evento pode ser entregue mais de uma vez. Por exemplo: o cliente processa a requisição, mas a resposta não chega ao worker dentro do timeout, e o evento é reenviado. O replay manual da DLQ também reenvia eventos. É preciso declarar qual garantia de entrega o OMS oferece e como o cliente lida com duplicatas ([09:24] Diego, [09:25] Bruno).

Os clientes querem saber quando cada pedido deles mudou. Eles não pediram ordem global nem garantias mais fortes ([09:14] Marcos). O projeto já usa UUID como identificador em todas as entidades e para correlacionar requisições (`prisma/schema.prisma`, `src/middlewares/request-logger.middleware.ts`).

## Fatores de Decisão

- Nenhum evento pode ser perdido silenciosamente.
- Manter a complexidade compatível com um time pequeno ([09:07] Diego).
- Seguir o padrão de mercado que os clientes já conhecem de outros provedores ([09:25] Diego).
- Dar ao cliente um meio simples e confiável de deduplicar ([09:25] Diego).
- Comunicar a garantia com clareza na documentação para clientes ([09:26] Marcos).

## Alternativas Consideradas

1. **At-least-once com identificador único de evento no header `X-Event-Id`** (escolhida)
2. **Exactly-once**
3. **At-most-once (envio único, sem reenvio)**

## Decisão

Alternativa escolhida: **at-least-once com `X-Event-Id`** ([09:26] Larissa: "At-least-once com X-Event-Id pra dedup do lado do cliente. Decisão."). Cada evento recebe um UUID no momento em que entra na outbox. Esse identificador é único por evento e é enviado no header `X-Event-Id` em toda tentativa, então reenvios do mesmo evento levam o mesmo identificador. O cliente deduplica por esse valor ([09:25] Diego).

Cada requisição também leva um header com o identificador do cadastro de webhook (`X-Webhook-Id`), para que clientes com vários cadastros saibam qual deles originou o envio ([09:44] Sofia, [09:45] Diego). O produto se comprometeu a documentar a garantia em destaque no portal do desenvolvedor ([09:26] Marcos).

## Prós e Contras das Alternativas

### At-least-once com `X-Event-Id` (escolhida)

- Pró: nenhum evento se perde, porque os reenvios cobrem falhas de rede e de timeout.
- Pró: é o padrão adotado por provedores conhecidos, como Stripe e GitHub ([09:25] Diego).
- Pró: a implementação é simples, com um identificador gerado uma única vez no momento do enfileiramento.
- Contra: transfere ao cliente a responsabilidade de deduplicar ([09:25] Sofia).

### Exactly-once

- Pró: o cliente não precisa tratar duplicatas.
- Contra: exige coordenação dos dois lados e é muito mais complexo ([09:25] Diego).
- Contra: não é viável quando o outro lado é um sistema externo que o OMS não controla.

### At-most-once

- Pró: sem duplicatas e sem estado de retry.
- Contra: é incompatível com a política de retry e DLQ decidida (ADR-003).
- Contra: perde eventos sempre que o cliente estiver indisponível, que é justamente o cenário que motivou a feature.

## Consequências

### Positivas

O contrato é simples e conhecido do mercado, e cobre, segundo a reunião, "99% dos casos" ([09:25] Diego). O identificador do evento também serve de chave de correlação em logs, no histórico de entregas e no reprocessamento da DLQ.

### Negativas

Todo cliente precisa implementar a deduplicação. Se não fizer, pode processar o mesmo evento duas vezes. A garantia de ordem é limitada: vale por pedido e só enquanto houver um único worker (ADR-002). Eventos reprocessados pela DLQ podem chegar depois de eventos mais novos do mesmo pedido, então o cliente precisa considerar o status e o timestamp do evento, não só a ordem de chegada.

### Trade-off

A decisão troca **conveniência para o cliente**, que não teria duplicatas, por **confiabilidade de entrega e simplicidade de implementação no OMS**, e compensa com um identificador estável de deduplicação e documentação explícita.

## Referências

- `prisma/schema.prisma:26`: padrão de identificadores UUID em todas as entidades.
- `src/middlewares/request-logger.middleware.ts:6`: uso existente de UUID como identificador de correlação.
- `package.json:32`: biblioteca de geração de UUID já presente no projeto.
- `TRANSCRICAO.md`: [09:12]–[09:14], [09:24]–[09:26], [09:44]–[09:45].
