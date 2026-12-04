# RFC: Sistema de Webhooks de Notificação de Pedidos

## Metadados

| Campo | Valor |
| --- | --- |
| **Autor** | Larissa (Tech Lead), que se comprometeu a abrir o doc de design da feature ([09:50] Larissa). Redação assistida por IA a partir de `TRANSCRICAO.md` e do código |
| **Status** | Em revisão |
| **Data** | 03-12-2026 |
| **Revisores** | Marcos (Product Manager), Bruno (Engenheiro Pleno, Pedidos), Diego (Engenheiro Sênior, Plataforma), Sofia (Engenheira de Segurança) |
| **Origem** | Reunião técnica de ~55 min, quinta-feira, 09:00–09:53 (`TRANSCRICAO.md`) |
| **Documentos relacionados** | [ADRs](./adrs/README.md) · [FDD](./FDD.md) · [PRD](./PRD.md) |

---

## Resumo executivo (TL;DR)

Propomos notificar clientes B2B sobre mudanças de status de pedido por **webhooks de saída**, com entrega em menos de 10 segundos. A solução não adiciona nenhuma infraestrutura ao OMS e se apoia em cinco decisões:

1. **Padrão Outbox no MySQL existente.** O evento é gravado na mesma transação que muda o status do pedido, então nunca existe mudança de status sem evento, nem evento sem mudança de status.
2. **Worker em processo separado.** Ele lê a outbox por polling a cada 2 segundos e entrega por HTTPS.
3. **Retry com backoff exponencial em 5 tentativas.** Depois disso, o evento vai para uma dead letter queue, com replay manual por administrador.
4. **Assinatura HMAC-SHA256 com secret por endpoint**, rotacionável com 24 h de convivência entre a secret antiga e a nova.
5. **Garantia at-least-once.** O cliente deduplica pelo `X-Event-Id`.

O módulo segue integralmente os padrões do projeto. A estimativa é de **três sprints**, incluindo uma revisão de segurança dedicada.

---

## Contexto e problema

**Necessidade de negócio.** Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram formalmente para ser notificados quando o status dos seus pedidos muda. Hoje eles consultam a API de pedidos periodicamente, o que deixa a integração "lenta e cara". A Atlas sinalizou que pode migrar para um concorrente se a entrega não acontecer até o fim do trimestre ([09:00] Marcos). Para eles, "tempo real" é qualquer coisa abaixo de **10 segundos** ([09:02] Marcos), e o fluxo é **só de saída**: o OMS notifica e os clientes não enviam nada ([09:02] Marcos, [09:03] Sofia).

**Lacuna técnica.** O OMS (Node.js + TypeScript, Express, Prisma e MySQL 8) não tem nenhum mecanismo de notificação externa: não há fila, broker, evento nem chamada HTTP de saída (`docker-compose.yml` só declara o MySQL e `package.json` não tem biblioteca de fila ou mensageria). A mudança de status de pedido roda numa transação de banco que atualiza o pedido, grava o histórico de auditoria e movimenta estoque (`src/modules/orders/order.service.ts`). Essa transação já é considerada pesada ([09:04] Bruno).

**O problema** é publicar eventos para sistemas externos lentos ou fora do ar sem deixar a mudança de status mais lenta ou frágil, sem perder nem inventar eventos, com origem verificável pelo cliente e sem infraestrutura nova para um time pequeno ([09:07] Diego).

### Não-objetivos

Ficam fora desta proposta, por decisão da reunião:

- **Webhooks de entrada** (cliente enviando para o OMS) ([09:02] Marcos).
- **Aviso por e-mail ao cliente quando o webhook dele falha**, adiado para uma próxima fase, depois de medir o impacto ([09:37] Larissa).
- **Dashboard visual para o cliente.** É um projeto separado do time de frontend; nesta fase, só a API ([09:40] Larissa).
- **Garantia de ordem global** e **exactly-once** ([09:13] Larissa, [09:25] Diego).
- **Arquivamento de eventos já entregues** ([09:08] Diego).

---

## Proposta técnica

### Visão geral

```mermaid
flowchart LR
  subgraph API["Processo da API (existente)"]
    S[Mudança de status do pedido] -->|mesma transação| O[(Outbox no MySQL)]
  end
  subgraph W["Processo do worker (novo)"]
    P[Polling a cada 2 s] --> E[Entrega HTTPS assinada]
  end
  O --> P
  E -->|2xx| OK[Entregue]
  E -->|falha ou timeout| R[Retry com backoff]
  R -->|5 tentativas esgotadas| D[(Dead letter)]
  D -->|replay manual por ADMIN| O
  E --> C[Endpoint do cliente]
```

### Componentes

**1. Captura do evento (Outbox).** A mesma transação SQL que muda o status grava o evento numa tabela de outbox ([09:06] Diego); se a gravação falhar, a mudança é desfeita ([09:40] Bruno). Só se grava evento quando algum webhook do cliente assina aquele status ([09:34] Bruno), o payload é um **snapshot** ([09:52] Larissa) e o serviço de pedidos chama uma função de enfileiramento que recebe a transação corrente ([09:41] Bruno). Decisão registrada em [ADR-001](./adrs/ADR-001-outbox-no-mysql.md), apoiada em [ADR-007](./adrs/ADR-007-mysql-e-prisma-como-base-de-persistencia.md).

**2. Despacho (Worker).** Um novo entry point, em processo separado para que um reinício da API não interrompa as entregas ([09:11] Diego, [09:11] Larissa), busca a cada 2 s os pendentes mais antigos em pequenos lotes ([09:09] Diego), com conexão própria ao mesmo banco ([09:30] Bruno). Com um único worker, a ordem por pedido se mantém ([09:12] Diego). Ver [ADR-002](./adrs/ADR-002-worker-separado-em-polling.md).

**3. Entrega.** Uma chamada HTTPS com JSON enxuto (identificação do evento e do pedido, status de origem e destino, cliente e totais, **sem itens**) ([09:43] Diego), limitada por timeout de 10 s ([09:42] Diego) e teto de 64 KB ([09:24] Larissa), com headers de identificação e assinatura ([09:44] Diego, [09:44] Sofia). Formato exato no FDD.

**4. Resiliência.** Uma entrega que falha é retentada com backoff de 1 min, 5 min, 30 min, 2 h e 12 h ("5 tentativas", cerca de 15 h no total; a contagem exata é a Q6) ([09:17] Larissa). Esgotadas as tentativas, o evento vai para uma **dead letter em tabela separada**, com payload e motivo da falha ([09:18] Diego). Um administrador pode reprocessá-lo, e o replay fica auditado ([09:36] Sofia). Ver [ADR-003](./adrs/ADR-003-retry-com-backoff-e-dlq.md).

**5. Segurança.** HMAC-SHA256 com **secret exclusiva do endpoint**, gerada pelo OMS ([09:22] Sofia, [09:31] Marcos), rotacionável com 24 h de convivência ([09:21] Sofia); só URLs `https` ([09:23] Sofia). Ver [ADR-004](./adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md).

**6. Garantia de entrega.** At-least-once: duplicatas chegam com o mesmo `X-Event-Id` e o cliente deduplica por ele ([09:25] Diego), o que será destacado no portal do desenvolvedor ([09:26] Marcos). Ver [ADR-005](./adrs/ADR-005-entrega-at-least-once-com-x-event-id.md).

**7. API de gestão.** Cadastro com URL e status de interesse ([09:31] Marcos), edição, remoção e listagem por cliente ([09:33] Bruno), histórico das últimas entregas ([09:34] Marcos) e rotação de secret. Todos exigem autenticação JWT, mas qualquer papel pode usá-los. O cliente dono do webhook vem no corpo ou no caminho da requisição, não do token ([09:32] Larissa). O replay da dead letter exige o papel `ADMIN` ([09:36] Sofia). Ver [ADR-008](./adrs/ADR-008-autenticacao-jwt-e-rbac-nos-endpoints-de-webhook.md).

**8. Encaixe no código existente.** Os webhooks entram como um módulo igual aos demais. Reaproveitam a hierarquia de erros (com códigos de prefixo `WEBHOOK_`), o error middleware centralizado, a validação Zod, o logger Pino e o controle de acesso por papel. Nenhuma dependência nova é adicionada ([09:30] Larissa). Ver [ADR-006](./adrs/ADR-006-reuso-dos-padroes-existentes.md).

---

## Alternativas consideradas

Todas as alternativas abaixo foram colocadas na mesa durante a reunião e descartadas. A coluna "Trade-off" registra o motivo do descarte.

| # | Alternativa | Trade-off que levou ao descarte | Origem |
| --- | --- | --- | --- |
| ALT-1 | **Disparo síncrono** do HTTP dentro do serviço de pedidos | Entregaria imediatamente, mas um cliente lento travaria a mudança de status de outros pedidos. E, com o cliente fora do ar, não há resposta correta, porque não dá para desfazer a mudança de status | [09:04] Bruno, [09:06] Diego |
| ALT-2 | **Redis Streams / Redis Cluster** como fila de eventos | Seria um transporte reativo feito para eventos, mas exige subir e operar infraestrutura nova, o que é "overengineering" para um time pequeno. Além disso, não garante sozinho a atomicidade com a transação no MySQL | [09:07] Larissa, [09:07] Diego |
| ALT-3 | **Trigger no banco** para acordar o worker em vez de polling | Seria mais reativo, mas o MySQL não tem LISTEN/NOTIFY e uma trigger não notifica processo externo. Seria preciso improvisar (escrever em arquivo ou chamar um endpoint). O polling de 2 s já atende ao requisito de 10 s | [09:09] Bruno, [09:09] Diego |
| ALT-4 | **Worker dentro do processo da API** | Teria um processo a menos para operar, mas um reinício da API derrubaria o worker junto | [09:11] Diego |
| ALT-5 | **Retry indefinido** ou **apenas 3 tentativas** | O retry indefinido deixa eventos "pendurados pra sempre" quando o cliente some. Três tentativas caberiam em cerca de 30 minutos e matariam o evento numa manutenção comum, e já houve cliente com 2 h de indisponibilidade | [09:15] Diego, [09:16] Bruno, [09:16] Diego |
| ALT-6 | **Secret global da plataforma** para assinar | Seria mais simples de operar, mas "se vaza uma, vaza tudo" | [09:21] Sofia |
| ALT-7 | **Exactly-once** | Pouparia o cliente de deduplicar, mas exige coordenação dos dois lados e é muito mais complexo. O padrão de mercado (Stripe, GitHub) é at-least-once | [09:25] Diego |
| ALT-8 | **Cliente implícito no JWT** para o cadastro de webhooks | Isolaria cada cliente por construção, mas o JWT atual é de usuário operador e não carrega o cliente | [09:31] Marcos, [09:32] Bruno |

---

## Questões em aberto

Pontos levantados na reunião que **não foram decididos** ou foram **explicitamente adiados**:

| # | Questão | Situação | Origem |
| --- | --- | --- | --- |
| Q1 | **Rate limiting de envio por cliente.** Se um cliente tiver 50 pedidos mudando de status em um minuto, ele recebe 50 chamadas? | Fora do escopo. "Observar e decidir depois", implementando só se virar problema | [09:38] Diego, [09:39] Larissa |
| Q2 | **Aviso ao cliente quando o webhook dele está falhando** (ex.: e-mail após falhas seguidas) | Adiado para uma próxima fase, depois de medir o impacto | [09:37] Marcos, [09:37] Larissa |
| Q3 | **Escala horizontal do worker.** Com mais de um worker, a ordem por pedido se perde. As saídas citadas foram particionar por pedido ou usar lock pessimista | "Problema do futuro"; registrado como limitação conhecida | [09:13] Diego, [09:13] Larissa |
| Q4 | **Endurecimento da autorização do CRUD de webhooks.** Hoje qualquer papel autenticado pode gerenciar webhooks de qualquer cliente, e o modelo de usuário não tem vínculo com cliente (`prisma/schema.prisma`) | "Por enquanto sim. Mais pra frente a gente pode endurecer" | [09:37] Sofia |
| Q5 | **Arquivamento de eventos já entregues** (cerca de 30 dias) | Fora do escopo desta feature | [09:08] Diego |
| Q6 | **Semântica de "5 tentativas".** São 5 intervalos de backoff: o envio inicial está incluído (5 chamadas) ou é 1 envio mais 5 retentativas (6 chamadas)? | Não ficou explícito; precisa de confirmação na revisão | [09:17] Diego |

---

## Impacto e riscos

### Impacto

- **Código existente.** A transação de mudança de status ganha uma escrita a mais e passa a depender do módulo de webhooks, que é o ponto de integração mais sensível ([09:40] Bruno). O restante da API não muda.
- **Operação.** Um segundo processo (o worker) passa a ser implantado e monitorado. Entram tabelas novas para configuração, outbox e dead letter, todas no mesmo MySQL.
- **Clientes.** Passam a precisar validar a assinatura e deduplicar pelo `X-Event-Id`, e podem trocar o polling por notificações.
- **Cronograma.** Três sprints ([09:46] Larissa), com a revisão de segurança de pelo menos 2 dias úteis incluída no fim ([09:46] Sofia, [09:47] Larissa). A Atlas pediu a entrega até o fim de novembro ([09:45] Marcos).

### Riscos

| Risco | Efeito | Mitigação | Origem |
| --- | --- | --- | --- |
| Cliente não deduplica eventos | Processamento duplicado do lado do cliente | `X-Event-Id` estável e documentação em destaque no portal do desenvolvedor | [09:25] Sofia, [09:26] Marcos |
| Vazamento de secret pelo cliente | Terceiros forjando notificações | Secret por endpoint e rotação com 24 h de convivência | [09:22] Diego, [09:21] Sofia |
| Autorização fraca no CRUD (sem escopo por cliente) | Um usuário pode alterar webhooks de outro cliente | Replay restrito a `ADMIN`; endurecimento planejado (Q4) | [09:37] Sofia |
| Rajadas de eventos para o mesmo cliente | Sobrecarga do endpoint do cliente | Monitorar e decidir depois (Q1) | [09:38] Diego, [09:39] Larissa |
| Perda de ordem ao escalar workers | Eventos do mesmo pedido fora de ordem | Rodar um único worker nesta fase (Q3) | [09:12] Diego |
| Falha de inserção na outbox | Mudança de status rejeitada | É o comportamento desejado (rollback), que garante a consistência | [09:40] Bruno, [09:41] Diego |
| Prazo apertado para a Atlas | Risco comercial de churn | Escopo enxuto (sem e-mail, sem dashboard, sem rate limiting) e estimativa de 3 sprints | [09:00] Marcos, [09:46] Larissa |

---

## Decisões relacionadas

| ADR | Decisão |
| --- | --- |
| [ADR-001](./adrs/ADR-001-outbox-no-mysql.md) | Padrão Outbox no MySQL, na mesma transação da mudança de status |
| [ADR-002](./adrs/ADR-002-worker-separado-em-polling.md) | Worker em processo separado, com polling de 2 s |
| [ADR-003](./adrs/ADR-003-retry-com-backoff-e-dlq.md) | Retry com backoff exponencial (5 tentativas) e DLQ em tabela separada |
| [ADR-004](./adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md) | HMAC-SHA256 com secret por endpoint e rotação com convivência de 24 h |
| [ADR-005](./adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) | Entrega at-least-once com deduplicação via `X-Event-Id` |
| [ADR-006](./adrs/ADR-006-reuso-dos-padroes-existentes.md) | Webhooks como módulo do monólito, reusando os padrões do projeto |
| [ADR-007](./adrs/ADR-007-mysql-e-prisma-como-base-de-persistencia.md) | MySQL 8 + Prisma com transações interativas como base de persistência |
| [ADR-008](./adrs/ADR-008-autenticacao-jwt-e-rbac-nos-endpoints-de-webhook.md) | JWT stateless + RBAC aplicados aos endpoints de webhook |

---

## Próximos passos

1. Sessão de revisão deste RFC com Bruno e Diego antes do início da implementação ([09:50] Larissa).
2. Resolver as questões Q4 (escopo da autorização) e Q6 (semântica das tentativas) na revisão.
3. Validar na revisão as hipóteses de implementação do [FDD](./FDD.md) (rotas não ditadas na reunião, assinatura dupla durante a rotação, armazenamento da secret).
4. Agendar a revisão de segurança da Sofia antes do deploy ([09:49] Sofia).
