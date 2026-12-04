# Architectural Decision Records

Este diretório armazena os ADRs (Architectural Decision Records) da feature de Webhooks de Notificação de Pedidos e das decisões de base do código das quais ela depende.

Cada decisão fica num arquivo próprio, nomeado como `ADR-NNN-titulo-em-kebab-case.md`, no formato MADR.

| ADR | Título |
| --- | --- |
| [ADR-001](./ADR-001-outbox-no-mysql.md) | Padrão Outbox no MySQL |
| [ADR-002](./ADR-002-worker-separado-em-polling.md) | Worker em processo separado com polling de 2 s |
| [ADR-003](./ADR-003-retry-com-backoff-e-dlq.md) | Retry com backoff exponencial e DLQ |
| [ADR-004](./ADR-004-assinatura-hmac-sha256-por-endpoint.md) | HMAC-SHA256 com secret por endpoint |
| [ADR-005](./ADR-005-entrega-at-least-once-com-x-event-id.md) | Entrega at-least-once com `X-Event-Id` |
| [ADR-006](./ADR-006-reuso-dos-padroes-existentes.md) | Reuso dos padrões existentes do projeto |
| [ADR-007](./ADR-007-mysql-e-prisma-como-base-de-persistencia.md) | MySQL 8 + Prisma como base de persistência |
| [ADR-008](./ADR-008-autenticacao-jwt-e-rbac-nos-endpoints-de-webhook.md) | JWT + RBAC nos endpoints de webhook |

Os artefatos intermediários da geração (mapa do codebase, ADRs potenciais e relatórios do `adr-linker`) foram removidos na limpeza do pacote: o conteúdo deles está absorvido nos ADRs formais, nos links dos cabeçalhos e no mapa abaixo. O processo está descrito no [README da raiz](../../README.md).

## Mapa de relacionamentos

Cada ADR traz no cabeçalho links clicáveis do tipo **Depende de / Usado por** e **Relacionado a**. A cadeia principal de dependência é:

```mermaid
graph LR
  A7[ADR-007 MySQL + Prisma] --> A1[ADR-001 Outbox]
  A7 --> A2[ADR-002 Worker polling]
  A1 --> A2
  A1 --> A3[ADR-003 Retry + DLQ]
  A2 --> A3
  A8[ADR-008 JWT + RBAC] --> A3
  A1 --> A5[ADR-005 At-least-once]
  A3 --> A5
  A2 -.- A5
  A2 -.- A6[ADR-006 Reuso de padrões]
  A4[ADR-004 HMAC] -.- A5
  A4 -.- A6
  A4 -.- A8
  A6 -.- A7
  A6 -.- A8
```

Seta cheia (`A --> B`): B **depende de** A. Linha pontilhada: **relacionado a**.
