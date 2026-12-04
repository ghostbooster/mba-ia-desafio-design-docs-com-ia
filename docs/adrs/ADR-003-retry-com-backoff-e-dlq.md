# ADR-003: Retry com backoff exponencial (5 tentativas) e dead letter queue em tabela separada

**Data:** 03-12-2026
**Depende de:**
- [ADR-001: Padrão Outbox no MySQL para publicar eventos de mudança de status de pedido](./ADR-001-outbox-no-mysql.md)
- [ADR-002: Worker em processo separado, lendo a outbox por polling a cada 2 segundos](./ADR-002-worker-separado-em-polling.md)
- [ADR-008: Autenticação JWT stateless e RBAC por papel aplicados aos endpoints de webhook](./ADR-008-autenticacao-jwt-e-rbac-nos-endpoints-de-webhook.md)

**Usado por:** [ADR-005: Garantia de entrega at-least-once, com deduplicação pelo cliente via `X-Event-Id`](./ADR-005-entrega-at-least-once-com-x-event-id.md)

---

## Status

Aceito. Retry e backoff fechados em [09:17] Larissa; dead letter com replay manual registrada em [09:19] Larissa. Pendente de confirmação: se as "5 tentativas" incluem o envio inicial (ver `[A DEFINIR]` abaixo e a questão Q6 do RFC).

## Contexto e Problema

O worker (ADR-002) entrega eventos para endpoints que o OMS não controla. Eles podem estar fora do ar, lentos ou em manutenção. A reunião registrou que já houve cliente com duas horas de indisponibilidade por manutenção planejada ([09:16] Diego). O sistema precisa decidir quantas vezes tentar de novo, com que intervalo, o que fazer quando desistir e como recuperar eventos que falharam de vez.

Também foi definido que uma chamada sem resposta em 10 segundos conta como falha e entra na política de retry ([09:42] Diego). Ficou em aberto se as falhas definitivas ficariam marcadas na própria outbox ou numa estrutura separada ([09:17] Larissa).

## Fatores de Decisão

- Cobrir indisponibilidades reais dos clientes, de horas, sem desistir cedo demais ([09:16] Diego).
- Não deixar eventos pendurados para sempre quando o cliente some ([09:15] Diego).
- Uma janela total de tentativas que o produto considere aceitável ([09:17] Marcos).
- Manter limpa a leitura da outbox principal e preservar evidência para depuração ([09:18] Diego).
- Permitir reprocessamento manual, com controle de acesso e trilha de auditoria ([09:18] Diego, [09:36] Sofia).

## Alternativas Consideradas

1. **5 tentativas com backoff exponencial de 1 min, 5 min, 30 min, 2 h e 12 h, e depois DLQ em tabela separada** (escolhida)
2. **Retry indefinido com backoff**
3. **3 tentativas, mais agressivo**

## Decisão

Alternativa escolhida: **5 tentativas com backoff exponencial e, esgotadas as tentativas, envio para uma dead letter queue persistida em tabela separada** ([09:17] Larissa: "Decidido: 5 tentativas, backoff 1m/5m/30m/2h/12h"; confirmado no resumo de [09:48] Larissa). A progressão soma quase 15 horas entre a primeira falha e a última tentativa ([09:17] Diego), e o produto considerou isso aceitável ([09:17] Marcos).

Quando as tentativas se esgotam, o evento vai para uma **tabela de dead letter própria**, com o payload, o motivo da falha e o momento. A alternativa de apenas marcar "falhou" na outbox foi rejeitada para manter a leitura da outbox limpa e guardar evidência para debug e reprocessamento ([09:18] Diego, [09:18] Bruno).

O reprocessamento é **manual, por um endpoint administrativo** que devolve o evento à outbox como pendente ([09:18] Diego). Ele exige o papel `ADMIN`, reaproveitando o controle de acesso por papel que já existe (ADR-008), e registra quem fez o replay para fins de auditoria ([09:36] Sofia, [09:36] Larissa).

[A DEFINIR: as "5 tentativas" incluem o envio inicial? A progressão tem 5 intervalos ([09:17] Diego), o que sugere 1 envio inicial mais 5 retentativas (6 chamadas no total), mas a reunião não deixou isso explícito.]

## Prós e Contras das Alternativas

### 5 tentativas com backoff e DLQ (escolhida)

- Pró: cobre indisponibilidades de várias horas, como a manutenção planejada de 2 h citada ([09:16] Diego).
- Pró: tem um fim definido, então eventos não ficam pendurados para sempre ([09:15] Diego).
- Pró: a DLQ separada preserva payload e motivo para diagnóstico e replay ([09:18] Diego).
- Contra: um cliente que voltar depois de cerca de 15 h perde os eventos automáticos e depende de replay manual, o que foi aceito ([09:17] Marcos).

### Retry indefinido

- Pró: nunca desiste de entregar.
- Contra: eventos de clientes que sumiram ficam pendurados para sempre ([09:15] Diego).
- Contra: a outbox acumula lixo, sem um ponto claro de intervenção humana.

### 3 tentativas

- Pró: falha mais rápido e gera menos tráfego para clientes fora do ar ([09:16] Bruno).
- Contra: com intervalos curtos, três tentativas caberiam em cerca de 30 minutos e matariam o evento durante uma indisponibilidade comum ([09:16] Diego).
- Contra: não cobre o caso real de duas horas de manutenção ([09:16] Diego).

## Consequências

### Positivas

A entrega tolera indisponibilidades longas sem intervenção humana, e falhas definitivas viram registros auditáveis com causa explícita. O replay manual dá ao time de operação uma saída controlada, restrita a administradores e rastreável.

### Negativas

São duas estruturas para manter (outbox e dead letter) e um endpoint administrativo a mais. O cliente pode receber um evento muito depois da mudança de status (até cerca de 15 h), e eventos reprocessados podem chegar duplicados ou fora de ordem em relação a eventos mais novos. Isso é coberto pela garantia at-least-once (ADR-005). A falta de aviso ativo ao cliente quando o webhook dele falha (por exemplo, e-mail) é uma lacuna aceita: essa notificação ficou para uma próxima fase ([09:37] Larissa). O controle de taxa de envio por cliente ficou como ponto a observar ([09:39] Diego, [09:39] Larissa).

### Trade-off

A decisão troca **rapidez em declarar falha** por **resiliência a indisponibilidades reais**, e troca **simplicidade de uma única tabela** por **clareza operacional e evidência para reprocessamento**.

## Referências

- `src/middlewares/auth.middleware.ts:49`: controle de acesso por papel, reaproveitado no replay.
- `prisma/schema.prisma:116`: trilha de auditoria existente (histórico de status), referência de padrão para registrar quem fez o replay.
- `src/shared/logger/index.ts:13`: logger estruturado usado para registrar tentativas e falhas.
- `src/shared/errors/http-errors.ts:21`: erro de acesso proibido, retornado a quem não é admin.
- `TRANSCRICAO.md`: [09:14]–[09:19], [09:35]–[09:39], [09:42], [09:48].
