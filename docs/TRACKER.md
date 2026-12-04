# Tracker de Rastreabilidade

Referência cruzada que liga cada item registrado na documentação à sua origem na transcrição da reunião (`TRANSCRICAO.md`) ou no código-fonte. Um item sem origem identificável não deveria estar nos documentos.

- **Fonte `TRANSCRICAO`**: a localização é `[hh:mm] Falante`, a fala que origina o item.
- **Fonte `CODIGO`**: a localização é o caminho de um arquivo que existe no repositório.
- **Convenção de ID**: `<DOC>-<TIPO>-<NN>`. Exemplos: `ADR-001-DEC-01` é uma decisão do ADR-001; `ADR-003-ALT-02` é uma alternativa do ADR-003.

> Estado atual: cobre todo o pacote: os 8 ADRs em `docs/adrs/`, `docs/RFC.md`, `docs/FDD.md` e `docs/PRD.md`.

## ADRs

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| ADR-001-CTX-01 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Contexto | Atlas, MaxDistribuição e Nova Cargo pedem notificação de mudança de status; hoje fazem polling; Atlas ameaça migrar | TRANSCRICAO | [09:00] Marcos |
| ADR-001-CTX-02 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Requisito Não Funcional | "Tempo real" para os clientes é qualquer coisa abaixo de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| ADR-001-CTX-03 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Restrição | Webhooks só de saída (OMS → cliente) | TRANSCRICAO | [09:02] Marcos |
| ADR-001-CTX-04 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Contexto | Transação de mudança de status já é pesada (pedido, histórico, estoque) | TRANSCRICAO | [09:04] Bruno |
| ADR-001-CTX-05 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Contexto | Mudança de status roda em transação interativa única | CODIGO | `src/modules/orders/order.service.ts` |
| ADR-001-CTX-06 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Restrição | MySQL 8 é o único serviço de infraestrutura; sem fila ou broker | CODIGO | `docker-compose.yml` |
| ADR-001-DEC-01 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Padrão Outbox no MySQL ("Tá decidido então: outbox em MySQL") | TRANSCRICAO | [09:08] Larissa |
| ADR-001-DEC-02 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Evento gravado na mesma transação de status; worker separado lê e dispara HTTP | TRANSCRICAO | [09:06] Diego |
| ADR-001-DEC-03 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Restrição | Se a inserção na outbox falhar, toda a transação faz rollback | TRANSCRICAO | [09:40] Bruno |
| ADR-001-DEC-04 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Filtro por status na inserção: sem webhook interessado, não grava evento | TRANSCRICAO | [09:34] Bruno |
| ADR-001-DEC-05 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Payload renderizado (snapshot) no momento da inserção | TRANSCRICAO | [09:52] Larissa |
| ADR-001-DEC-06 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Enfileiramento por função que recebe o cliente da transação, sem injetar repositório | TRANSCRICAO | [09:41] Bruno |
| ADR-001-DEC-07 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Identificador do evento em UUID, padrão do projeto | TRANSCRICAO | [09:51] Larissa |
| ADR-001-DEC-08 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Índices por estado do evento e data de criação | TRANSCRICAO | [09:08] Diego |
| ADR-001-ALT-01 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Alternativa Descartada | Disparo síncrono: cliente lento trava status; sem rollback possível | TRANSCRICAO | [09:04] Bruno |
| ADR-001-ALT-02 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Alternativa Descartada | Redis Streams exigiria subir mais infraestrutura | TRANSCRICAO | [09:07] Larissa |
| ADR-001-ALT-03 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Trade-off | Redis Cluster é overengineering para time pequeno | TRANSCRICAO | [09:07] Diego |
| ADR-001-FORA-01 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Fora de Escopo | Arquivamento de eventos entregues (~30 dias) | TRANSCRICAO | [09:08] Diego |
| ADR-001-CON-01 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Consequência | Payload sem itens; cliente consulta o pedido para detalhes | TRANSCRICAO | [09:43] Diego |
| ADR-001-CON-02 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Consequência | Outbox sustenta o histórico de entregas pedido pelo produto | TRANSCRICAO | [09:34] Marcos |
| ADR-001-SUP-01 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Contexto | Fluxo só de saída (outbound) | TRANSCRICAO | [09:03] Sofia |
| ADR-001-SUP-02 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Alternativa | Envio síncrono descartado | TRANSCRICAO | [09:04] Larissa |
| ADR-001-SUP-03 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Filtro de eventos por lista de status de interesse | TRANSCRICAO | [09:33] Marcos |
| ADR-001-SUP-04 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Filtro na inserção aprovado | TRANSCRICAO | [09:34] Diego |
| ADR-001-SUP-05 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Outbox fora da transação perde a garantia | TRANSCRICAO | [09:41] Diego |
| ADR-001-SUP-06 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Snapshot do payload na inserção | TRANSCRICAO | [09:52] Diego |
| ADR-001-SUP-07 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Snapshot decidido | TRANSCRICAO | [09:52] Bruno |
| ADR-001-SUP-08 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Contexto | Modelo de histórico de status gravado na mesma transação | CODIGO | `prisma/schema.prisma` |
| ADR-001-SUP-09 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Contexto | Criação do cliente Prisma | CODIGO | `src/config/database.ts` |
| ADR-001-SUP-10 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Contexto | Nenhuma biblioteca de fila ou mensageria nas dependências | CODIGO | `package.json` |
| ADR-002-CTX-01 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Restrição | MySQL sem LISTEN/NOTIFY; trigger não notifica processo externo | TRANSCRICAO | [09:09] Diego |
| ADR-002-CTX-02 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Contexto | Entry point HTTP único com encerramento gracioso | CODIGO | `src/server.ts` |
| ADR-002-CTX-03 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Contexto | Cliente Prisma instanciado por processo | CODIGO | `src/config/database.ts` |
| ADR-002-DEC-01 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | Worker em polling de 2 s; pior caso de 2 s de latência aceito | TRANSCRICAO | [09:10] Larissa |
| ADR-002-DEC-02 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | A cada ciclo busca os pendentes mais antigos, processa e marca | TRANSCRICAO | [09:09] Diego |
| ADR-002-DEC-03 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | Leitura de pendentes em lotes pequenos | TRANSCRICAO | [09:08] Diego |
| ADR-002-DEC-04 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | Worker em processo separado: reinício da API não derruba o worker | TRANSCRICAO | [09:11] Diego |
| ADR-002-DEC-05 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | Novo entry point (`src/worker.ts` *(a criar)*) e script dedicado (`npm run worker`) | TRANSCRICAO | [09:11] Larissa |
| ADR-002-DEC-06 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | Lógica de processamento dentro do módulo de webhooks | TRANSCRICAO | [09:28] Bruno |
| ADR-002-DEC-07 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | Cliente Prisma próprio do worker, mesma URL de banco | TRANSCRICAO | [09:30] Bruno |
| ADR-002-DEC-08 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Restrição | Mesmo banco e mesma stack; só não pode ser o mesmo processo | TRANSCRICAO | [09:11] Diego |
| ADR-002-REQ-01 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Requisito Não Funcional | Polling de 2 s atende ao requisito de menos de 10 s | TRANSCRICAO | [09:10] Marcos |
| ADR-002-LIM-01 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Limitação | Ordem garantida só por pedido e só com um único worker | TRANSCRICAO | [09:13] Larissa |
| ADR-002-LIM-02 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Limitação | Múltiplos workers em paralelo perdem a garantia de ordem | TRANSCRICAO | [09:12] Diego |
| ADR-002-LIM-03 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Fora de Escopo | Escalar por partição por pedido ou lock pessimista fica para o futuro | TRANSCRICAO | [09:13] Diego |
| ADR-002-LIM-04 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Contexto | Clientes nunca pediram ordem global | TRANSCRICAO | [09:14] Marcos |
| ADR-002-ALT-01 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Alternativa Descartada | Trigger reativa no banco, que exigiria artifícios ("esquisito") | TRANSCRICAO | [09:09] Diego |
| ADR-002-ALT-02 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Alternativa Descartada | Worker dentro do processo da API | TRANSCRICAO | [09:11] Diego |
| ADR-002-SUP-01 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Fator de Decisão | Entrega em menos de 10 s | TRANSCRICAO | [09:02] Marcos |
| ADR-002-SUP-02 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Restrição | Mesmo banco e mesma stack do Prisma | TRANSCRICAO | [09:11] Bruno |
| ADR-002-SUP-03 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Fator de Decisão | Ordem de entrega por pedido levantada como requisito | TRANSCRICAO | [09:12] Larissa |
| ADR-002-SUP-04 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Contexto | MySQL 8 como único serviço de infraestrutura | CODIGO | `docker-compose.yml` |
| ADR-002-SUP-05 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Contexto | Scripts de execução, modelo para `npm run worker` | CODIGO | `package.json` |
| ADR-003-DEC-01 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | Backoff exponencial com teto de tentativas e depois DLQ | TRANSCRICAO | [09:15] Diego |
| ADR-003-DEC-02 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | 5 tentativas com backoff 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Larissa |
| ADR-003-DEC-03 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | Progressão soma quase 15 h entre a primeira falha e a última tentativa | TRANSCRICAO | [09:17] Diego |
| ADR-003-DEC-04 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Trade-off | Cliente fora por 15 h "já tá com problema sério"; janela aceita | TRANSCRICAO | [09:17] Marcos |
| ADR-003-DEC-05 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | DLQ em tabela separada com payload, motivo da falha e timestamp | TRANSCRICAO | [09:18] Diego |
| ADR-003-DEC-06 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Requisito Funcional | Replay manual por endpoint admin, devolvendo o evento à outbox como pendente | TRANSCRICAO | [09:18] Diego |
| ADR-003-DEC-07 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Restrição | Replay exige papel ADMIN | TRANSCRICAO | [09:36] Sofia |
| ADR-003-DEC-08 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Requisito Funcional | Registrar quem executou o replay, para auditoria | TRANSCRICAO | [09:36] Sofia |
| ADR-003-DEC-09 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | Reaproveitar o controle de acesso por papel existente | TRANSCRICAO | [09:36] Larissa |
| ADR-003-DEC-10 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Requisito Não Funcional | Sem resposta em 10 s conta como falha e vai para retry | TRANSCRICAO | [09:42] Diego |
| ADR-003-DEC-11 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | Confirmação no resumo: 5 tentativas, backoff e DLQ em tabela separada | TRANSCRICAO | [09:48] Larissa |
| ADR-003-REF-01 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Referência de Código | Middleware de autorização por papel reaproveitado no replay | CODIGO | `src/middlewares/auth.middleware.ts` |
| ADR-003-ALT-01 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Alternativa Descartada | Retry indefinido deixa eventos pendurados para sempre | TRANSCRICAO | [09:15] Diego |
| ADR-003-ALT-02 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Alternativa Descartada | 3 tentativas, mais agressivo | TRANSCRICAO | [09:16] Bruno |
| ADR-003-ALT-03 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Trade-off | 3 é pouco: houve cliente com 2 h de manutenção planejada | TRANSCRICAO | [09:16] Diego |
| ADR-003-ALT-04 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Alternativa Descartada | Marcar "failed" na própria outbox em vez de tabela separada | TRANSCRICAO | [09:17] Larissa |
| ADR-003-ABERTO-01 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Questão em Aberto | 5 intervalos de backoff: as "5 tentativas" incluem o envio inicial? | TRANSCRICAO | [09:17] Diego |
| ADR-003-ABERTO-02 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Questão em Aberto | Rate limiting de envio por cliente: observar e decidir depois | TRANSCRICAO | [09:39] Larissa |
| ADR-003-FORA-01 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Fora de Escopo | Aviso por e-mail ao cliente quando o webhook falha (próxima fase) | TRANSCRICAO | [09:37] Larissa |
| ADR-003-SUP-01 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | DLQ em tabela separada aceita | TRANSCRICAO | [09:18] Bruno |
| ADR-003-SUP-02 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Consequência | Rate limiting fica como ponto a observar | TRANSCRICAO | [09:39] Diego |
| ADR-003-SUP-03 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Contexto | Trilha de auditoria de status existente | CODIGO | `prisma/schema.prisma` |
| ADR-003-SUP-04 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Contexto | Classes de erro HTTP existentes | CODIGO | `src/shared/errors/http-errors.ts` |
| ADR-003-SUP-05 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Contexto | Logger estruturado existente | CODIGO | `src/shared/logger/index.ts` |
| ADR-003-SUP-06 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Status | Dead letter com replay manual registrada como decisão | TRANSCRICAO | [09:19] Larissa |
| ADR-004-CTX-01 | `docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md` | Requisito Não Funcional | Cliente deve validar origem e integridade do payload | TRANSCRICAO | [09:19] Sofia |
| ADR-004-CTX-02 | `docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md` | Contexto | Cliente já vazou secret em log da aplicação dele | TRANSCRICAO | [09:22] Diego |
| ADR-004-CTX-03 | `docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md` | Contexto | Segredo atual da plataforma (JWT) é global, validado no boot | CODIGO | `src/config/env.ts` |
| ADR-004-DEC-01 | `docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md` | Decisão | HMAC-SHA256 sobre o corpo, secret por endpoint, rotação com convivência de 24 h | TRANSCRICAO | [09:22] Sofia |
| ADR-004-DEC-02 | `docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md` | Decisão | Assinatura enviada no header `X-Signature` | TRANSCRICAO | [09:20] Sofia |
| ADR-004-DEC-03 | `docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md` | Decisão | SHA-256 por ser padrão de mercado com bibliotecas disponíveis | TRANSCRICAO | [09:20] Sofia |
| ADR-004-DEC-04 | `docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md` | Decisão | Secret única por endpoint de webhook | TRANSCRICAO | [09:21] Sofia |
| ADR-004-DEC-05 | `docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md` | Decisão | Configuração guarda URL, secret, cliente e estado ativo | TRANSCRICAO | [09:21] Bruno |
| ADR-004-DEC-06 | `docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md` | Requisito Funcional | Cliente pede nova secret pela API; a antiga vale 24 h em paralelo | TRANSCRICAO | [09:21] Sofia |
| ADR-004-DEC-07 | `docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md` | Requisito Funcional | Secret gerada pelo OMS e devolvida na criação do webhook | TRANSCRICAO | [09:31] Marcos |
| ADR-004-DEC-08 | `docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md` | Restrição | URL obrigatoriamente `https`; `http` recusado por validação de schema | TRANSCRICAO | [09:23] Sofia |
| ADR-004-DEC-09 | `docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md` | Decisão | Header `X-Timestamp` para o cliente detectar replay attack | TRANSCRICAO | [09:44] Diego |
| ADR-004-DEC-10 | `docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md` | Restrição | Revisão de segurança (HMAC e geração de secret) de pelo menos 2 dias úteis antes do deploy | TRANSCRICAO | [09:46] Sofia |
| ADR-004-REF-01 | `docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md` | Referência de Código | Validação de entrada por schemas Zod, onde entra a exigência de `https` | CODIGO | `src/middlewares/validate.middleware.ts` |
| ADR-004-REF-02 | `docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md` | Referência de Código | Mascaramento de campos sensíveis nos logs | CODIGO | `src/shared/logger/index.ts` |
| ADR-004-ALT-01 | `docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md` | Alternativa Descartada | Secret global da plataforma ("se vaza uma, vaza tudo") | TRANSCRICAO | [09:21] Sofia |
| ADR-004-ALT-02 | `docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md` | Alternativa Descartada | Rotação imediata sem convivência; a janela de 24 h dá tempo de migrar | TRANSCRICAO | [09:21] Sofia |
| ADR-004-SUP-01 | `docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md` | Consequência | Revisão de segurança dentro da estimativa de 3 sprints | TRANSCRICAO | [09:46] Larissa |
| ADR-004-SUP-02 | `docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md` | Consequência | Revisão de segurança incluída no fim | TRANSCRICAO | [09:47] Larissa |
| ADR-004-SUP-03 | `docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md` | Contexto | Modelo Customer, ao qual o webhook se vincula | CODIGO | `prisma/schema.prisma` |
| ADR-005-DEC-01 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Decisão | Garantia at-least-once; o cliente pode receber o mesmo evento duas vezes | TRANSCRICAO | [09:24] Diego |
| ADR-005-DEC-02 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Decisão | `X-Event-Id` com UUID gerado na entrada da outbox; dedup pelo cliente | TRANSCRICAO | [09:25] Diego |
| ADR-005-DEC-03 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Decisão | Formalização: at-least-once com `X-Event-Id` | TRANSCRICAO | [09:26] Larissa |
| ADR-005-DEC-04 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Requisito Funcional | Header `X-Webhook-Id` com o identificador do cadastro | TRANSCRICAO | [09:44] Sofia |
| ADR-005-DEC-05 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Requisito Funcional | Documentar a garantia em destaque no portal do desenvolvedor | TRANSCRICAO | [09:26] Marcos |
| ADR-005-TRD-01 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Trade-off | Responsabilidade de deduplicar fica com o cliente | TRANSCRICAO | [09:25] Sofia |
| ADR-005-ALT-01 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Alternativa Descartada | Exactly-once exige coordenação dos dois lados; padrão Stripe/GitHub é at-least-once | TRANSCRICAO | [09:25] Diego |
| ADR-005-ALT-02 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Alternativa Descartada | At-most-once é incompatível com a política de retry decidida | TRANSCRICAO | [09:17] Larissa |
| ADR-005-CTX-01 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Contexto | Todas as entidades usam UUID como identificador | CODIGO | `prisma/schema.prisma` |
| ADR-005-CTX-02 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Contexto | UUID já usado como identificador de correlação de requisição | CODIGO | `src/middlewares/request-logger.middleware.ts` |
| ADR-005-SUP-01 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Fator de Decisão | Complexidade compatível com um time pequeno | TRANSCRICAO | [09:07] Diego |
| ADR-005-SUP-02 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Contexto | Clientes não pediram ordem global | TRANSCRICAO | [09:14] Marcos |
| ADR-005-SUP-03 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Contexto | Como o cliente diferencia duplicatas | TRANSCRICAO | [09:25] Bruno |
| ADR-005-SUP-04 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Decisão | Header X-Webhook-Id aceito | TRANSCRICAO | [09:45] Diego |
| ADR-005-SUP-05 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Contexto | Biblioteca uuid já presente | CODIGO | `package.json` |
| ADR-006-CTX-01 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes.md` | Contexto | Node 20 + TypeScript ESM + Express 4 | CODIGO | `package.json` |
| ADR-006-CTX-02 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes.md` | Contexto | Composição manual de dependências por módulo | CODIGO | `src/app.ts` |
| ADR-006-CTX-03 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes.md` | Contexto | Routers por módulo sob API versionada | CODIGO | `src/routes/index.ts` |
| ADR-006-CTX-04 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes.md` | Contexto | Hierarquia de erros de aplicação com código de erro | CODIGO | `src/shared/errors/app-error.ts` |
| ADR-006-CTX-05 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes.md` | Contexto | Middleware de erro centralizado com formato único (AppError, Zod, Prisma) | CODIGO | `src/middlewares/error.middleware.ts` |
| ADR-006-DEC-01 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes.md` | Decisão | Reuso máximo: AppError, Pino, error middleware, módulos, Zod, códigos de erro | TRANSCRICAO | [09:30] Larissa |
| ADR-006-DEC-02 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes.md` | Decisão | Módulo `src/modules/webhooks` *(a criar)* com controller, service, repository, routes e schemas | TRANSCRICAO | [09:27] Bruno |
| ADR-006-DEC-03 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes.md` | Decisão | Entry point separado para o worker, com processamento dentro do módulo | TRANSCRICAO | [09:28] Bruno |
| ADR-006-DEC-04 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes.md` | Decisão | Códigos de erro do módulo seguem o padrão existente (ex.: `WEBHOOK_NOT_FOUND`) | TRANSCRICAO | [09:28] Bruno |
| ADR-006-DEC-05 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes.md` | Decisão | Prefixo `WEBHOOK_` para todos os códigos do módulo | TRANSCRICAO | [09:29] Larissa |
| ADR-006-DEC-06 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes.md` | Decisão | Logger Pino; nenhuma dependência nova | TRANSCRICAO | [09:29] Bruno |
| ADR-006-DEC-07 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes.md` | Decisão | Error middleware trata os novos erros sem alteração | TRANSCRICAO | [09:29] Bruno |
| ADR-006-DEC-08 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes.md` | Restrição | Mesmo banco e mesma stack | TRANSCRICAO | [09:11] Diego |
| ADR-006-DEC-09 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes.md` | Restrição | Prazo estimado de três sprints, incluindo a revisão de segurança | TRANSCRICAO | [09:46] Larissa |
| ADR-006-CON-01 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes.md` | Consequência | Observabilidade atual só tem logs estruturados (sem métricas nem tracing) | CODIGO | `src/shared/logger/index.ts` |
| ADR-006-SUP-01 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes.md` | Decisão | Validação Zod, incluindo a exigência de https | TRANSCRICAO | [09:23] Sofia |
| ADR-006-SUP-02 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes.md` | Decisão | Reuso do requireRole existente | TRANSCRICAO | [09:36] Larissa |
| ADR-006-SUP-03 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes.md` | Decisão | UUID como identificador, padrão do projeto | TRANSCRICAO | [09:51] Larissa |
| ADR-007-CTX-01 | `docs/adrs/ADR-007-mysql-e-prisma-como-base-de-persistencia.md` | Contexto | MySQL 8.0 como único container de infraestrutura | CODIGO | `docker-compose.yml` |
| ADR-007-CTX-02 | `docs/adrs/ADR-007-mysql-e-prisma-como-base-de-persistencia.md` | Contexto | Schema Prisma com provider MySQL, UUID e nomes snake_case | CODIGO | `prisma/schema.prisma` |
| ADR-007-CTX-03 | `docs/adrs/ADR-007-mysql-e-prisma-como-base-de-persistencia.md` | Contexto | Migrations versionadas no repositório | CODIGO | `prisma/migrations/20260519182739_init/migration.sql` |
| ADR-007-CTX-04 | `docs/adrs/ADR-007-mysql-e-prisma-como-base-de-persistencia.md` | Contexto | Cliente Prisma por processo | CODIGO | `src/config/database.ts` |
| ADR-007-CTX-05 | `docs/adrs/ADR-007-mysql-e-prisma-como-base-de-persistencia.md` | Contexto | Transação interativa como fronteira de consistência (estoque, pedido, histórico) | CODIGO | `src/modules/orders/order.service.ts` |
| ADR-007-DRV-01 | `docs/adrs/ADR-007-mysql-e-prisma-como-base-de-persistencia.md` | Restrição | Time pequeno; evitar infraestrutura adicional | TRANSCRICAO | [09:07] Diego |
| ADR-007-DEC-01 | `docs/adrs/ADR-007-mysql-e-prisma-como-base-de-persistencia.md` | Decisão | Outbox gravada no mesmo banco e na mesma transação | TRANSCRICAO | [09:06] Diego |
| ADR-007-DEC-02 | `docs/adrs/ADR-007-mysql-e-prisma-como-base-de-persistencia.md` | Decisão | Worker com instância própria do cliente Prisma | TRANSCRICAO | [09:30] Bruno |
| ADR-007-DEC-03 | `docs/adrs/ADR-007-mysql-e-prisma-como-base-de-persistencia.md` | Consequência | Sem notificação nativa no MySQL, o worker usa polling | TRANSCRICAO | [09:09] Diego |
| ADR-007-CON-01 | `docs/adrs/ADR-007-mysql-e-prisma-como-base-de-persistencia.md` | Restrição | Nenhuma chamada HTTP externa dentro da transação | TRANSCRICAO | [09:04] Bruno |
| ADR-007-SUP-01 | `docs/adrs/ADR-007-mysql-e-prisma-como-base-de-persistencia.md` | Decisão | Outbox no mesmo banco e na mesma transação | TRANSCRICAO | [09:40] Bruno |
| ADR-007-SUP-02 | `docs/adrs/ADR-007-mysql-e-prisma-como-base-de-persistencia.md` | Decisão | Enfileiramento recebe o cliente da transação corrente | TRANSCRICAO | [09:41] Bruno |
| ADR-007-SUP-03 | `docs/adrs/ADR-007-mysql-e-prisma-como-base-de-persistencia.md` | Status | Prisma 5.22.0 fixado como dependência (decisão pré-existente) | CODIGO | `package.json` |
| ADR-008-CTX-01 | `docs/adrs/ADR-008-autenticacao-jwt-e-rbac-nos-endpoints-de-webhook.md` | Contexto | Login com bcrypt e emissão de JWT com id, e-mail e papel | CODIGO | `src/modules/auth/auth.service.ts` |
| ADR-008-CTX-02 | `docs/adrs/ADR-008-autenticacao-jwt-e-rbac-nos-endpoints-de-webhook.md` | Contexto | Middleware exige Bearer token e autoriza por papel (ADMIN/OPERATOR) | CODIGO | `src/middlewares/auth.middleware.ts` |
| ADR-008-CTX-03 | `docs/adrs/ADR-008-autenticacao-jwt-e-rbac-nos-endpoints-de-webhook.md` | Contexto | Segredo e expiração do token configuráveis (padrão 8 h) | CODIGO | `src/config/env.ts` |
| ADR-008-CTX-04 | `docs/adrs/ADR-008-autenticacao-jwt-e-rbac-nos-endpoints-de-webhook.md` | Restrição | Modelo de usuário sem vínculo com cliente | CODIGO | `prisma/schema.prisma` |
| ADR-008-CTX-05 | `docs/adrs/ADR-008-autenticacao-jwt-e-rbac-nos-endpoints-de-webhook.md` | Contexto | Proposta inicial: cliente implícito no JWT | TRANSCRICAO | [09:31] Marcos |
| ADR-008-CTX-06 | `docs/adrs/ADR-008-autenticacao-jwt-e-rbac-nos-endpoints-de-webhook.md` | Contexto | O JWT atual é de usuário operador, não de cliente | TRANSCRICAO | [09:32] Bruno |
| ADR-008-CTX-07 | `docs/adrs/ADR-008-autenticacao-jwt-e-rbac-nos-endpoints-de-webhook.md` | Contexto | Clientes usam a API com JWT por meio de usuários que os representam | TRANSCRICAO | [09:32] Marcos |
| ADR-008-DEC-01 | `docs/adrs/ADR-008-autenticacao-jwt-e-rbac-nos-endpoints-de-webhook.md` | Decisão | Endpoint autenticado normal; cliente informado no body ou no path, não no JWT | TRANSCRICAO | [09:32] Larissa |
| ADR-008-DEC-02 | `docs/adrs/ADR-008-autenticacao-jwt-e-rbac-nos-endpoints-de-webhook.md` | Decisão | CRUD de configuração aceita qualquer papel autenticado, por enquanto | TRANSCRICAO | [09:37] Sofia |
| ADR-008-DEC-03 | `docs/adrs/ADR-008-autenticacao-jwt-e-rbac-nos-endpoints-de-webhook.md` | Restrição | Replay da DLQ exige ADMIN | TRANSCRICAO | [09:36] Sofia |
| ADR-008-DEC-04 | `docs/adrs/ADR-008-autenticacao-jwt-e-rbac-nos-endpoints-de-webhook.md` | Decisão | Reaproveitar o middleware de papel existente | TRANSCRICAO | [09:36] Larissa |
| ADR-008-DEC-05 | `docs/adrs/ADR-008-autenticacao-jwt-e-rbac-nos-endpoints-de-webhook.md` | Requisito Funcional | Replay registra quem o executou | TRANSCRICAO | [09:36] Sofia |
| ADR-008-DEC-06 | `docs/adrs/ADR-008-autenticacao-jwt-e-rbac-nos-endpoints-de-webhook.md` | Contexto | Pergunta do produto sobre papel para o restante do CRUD | TRANSCRICAO | [09:36] Marcos |
| ADR-008-RSK-01 | `docs/adrs/ADR-008-autenticacao-jwt-e-rbac-nos-endpoints-de-webhook.md` | Risco | Autorização por cliente fraca no MVP; endurecimento depois | TRANSCRICAO | [09:37] Sofia |

## RFC

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| RFC-META-01 | `docs/RFC.md` | Metadado | Autoria do doc de design atribuída à Tech Lead | TRANSCRICAO | [09:50] Larissa |
| RFC-META-02 | `docs/RFC.md` | Metadado | Revisores: participantes da reunião (Marcos, Bruno, Diego, Sofia), listados no cabeçalho da transcrição e na abertura da call | TRANSCRICAO | [09:00] Larissa |
| RFC-CTX-01 | `docs/RFC.md` | Contexto | Três clientes B2B pedem notificação de mudança de status; hoje fazem polling | TRANSCRICAO | [09:00] Marcos |
| RFC-CTX-02 | `docs/RFC.md` | Risco | Atlas pode migrar para concorrente se não houver entrega até o fim do trimestre | TRANSCRICAO | [09:00] Marcos |
| RFC-CTX-03 | `docs/RFC.md` | Requisito Não Funcional | Latência de notificação abaixo de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| RFC-CTX-04 | `docs/RFC.md` | Restrição | Somente webhooks de saída | TRANSCRICAO | [09:03] Sofia |
| RFC-CTX-05 | `docs/RFC.md` | Contexto | OMS sem fila, broker, evento ou HTTP de saída | CODIGO | `docker-compose.yml` |
| RFC-CTX-06 | `docs/RFC.md` | Contexto | Transação de mudança de status: pedido, histórico e estoque | CODIGO | `src/modules/orders/order.service.ts` |
| RFC-CTX-07 | `docs/RFC.md` | Contexto | Transação de status já é pesada | TRANSCRICAO | [09:04] Bruno |
| RFC-CTX-08 | `docs/RFC.md` | Restrição | Time pequeno, sem infraestrutura nova | TRANSCRICAO | [09:07] Diego |
| RFC-NG-01 | `docs/RFC.md` | Fora de Escopo | Webhooks de entrada (cliente → OMS) | TRANSCRICAO | [09:02] Marcos |
| RFC-NG-02 | `docs/RFC.md` | Fora de Escopo | Aviso por e-mail ao cliente em falhas, adiado para a próxima fase | TRANSCRICAO | [09:37] Larissa |
| RFC-NG-03 | `docs/RFC.md` | Fora de Escopo | Dashboard visual: projeto separado do time de frontend | TRANSCRICAO | [09:40] Larissa |
| RFC-NG-04 | `docs/RFC.md` | Fora de Escopo | Ordem global de eventos | TRANSCRICAO | [09:13] Larissa |
| RFC-NG-05 | `docs/RFC.md` | Fora de Escopo | Garantia exactly-once | TRANSCRICAO | [09:25] Diego |
| RFC-NG-06 | `docs/RFC.md` | Fora de Escopo | Arquivamento de eventos entregues | TRANSCRICAO | [09:08] Diego |
| RFC-PROP-01 | `docs/RFC.md` | Decisão | Evento gravado na outbox na mesma transação da mudança de status | TRANSCRICAO | [09:06] Diego |
| RFC-PROP-02 | `docs/RFC.md` | Restrição | Falha na gravação da outbox desfaz a mudança de status | TRANSCRICAO | [09:40] Bruno |
| RFC-PROP-03 | `docs/RFC.md` | Decisão | Grava o evento só se algum webhook assina o status | TRANSCRICAO | [09:34] Bruno |
| RFC-PROP-04 | `docs/RFC.md` | Decisão | Payload como snapshot no momento da mudança | TRANSCRICAO | [09:52] Larissa |
| RFC-PROP-05 | `docs/RFC.md` | Decisão | Função de enfileiramento recebe a transação corrente | TRANSCRICAO | [09:41] Bruno |
| RFC-PROP-06 | `docs/RFC.md` | Decisão | Worker como novo entry point em processo separado | TRANSCRICAO | [09:11] Larissa |
| RFC-PROP-07 | `docs/RFC.md` | Decisão | Worker sobrevive a reinícios da API | TRANSCRICAO | [09:11] Diego |
| RFC-PROP-08 | `docs/RFC.md` | Decisão | Polling a cada 2 s, em lotes pequenos, dos pendentes mais antigos | TRANSCRICAO | [09:09] Diego |
| RFC-PROP-09 | `docs/RFC.md` | Decisão | Mesmo banco e mesma stack, com instância de conexão própria | TRANSCRICAO | [09:30] Bruno |
| RFC-PROP-10 | `docs/RFC.md` | Limitação | Ordem por pedido garantida com um único worker | TRANSCRICAO | [09:12] Diego |
| RFC-PROP-11 | `docs/RFC.md` | Decisão | Payload JSON enxuto, sem itens; cliente consulta o pedido para detalhes | TRANSCRICAO | [09:43] Diego |
| RFC-PROP-12 | `docs/RFC.md` | Requisito Não Funcional | Timeout de 10 s por tentativa | TRANSCRICAO | [09:42] Diego |
| RFC-PROP-13 | `docs/RFC.md` | Requisito Não Funcional | Limite de 64 KB de payload, com erro se ultrapassar | TRANSCRICAO | [09:24] Larissa |
| RFC-PROP-14 | `docs/RFC.md` | Decisão | Headers de evento, assinatura e timestamp | TRANSCRICAO | [09:44] Diego |
| RFC-PROP-15 | `docs/RFC.md` | Decisão | Header de identificação do webhook | TRANSCRICAO | [09:44] Sofia |
| RFC-PROP-16 | `docs/RFC.md` | Decisão | 5 tentativas com backoff 1m/5m/30m/2h/12h (~15 h) | TRANSCRICAO | [09:17] Larissa |
| RFC-PROP-17 | `docs/RFC.md` | Decisão | Dead letter em tabela separada com payload e motivo | TRANSCRICAO | [09:18] Diego |
| RFC-PROP-18 | `docs/RFC.md` | Requisito Funcional | Replay da dead letter por ADMIN, auditado | TRANSCRICAO | [09:36] Sofia |
| RFC-PROP-19 | `docs/RFC.md` | Decisão | HMAC-SHA256 com secret por endpoint | TRANSCRICAO | [09:22] Sofia |
| RFC-PROP-20 | `docs/RFC.md` | Requisito Funcional | Secret gerada pelo OMS e devolvida na criação | TRANSCRICAO | [09:31] Marcos |
| RFC-PROP-21 | `docs/RFC.md` | Requisito Funcional | Rotação de secret pela API, com 24 h de convivência | TRANSCRICAO | [09:21] Sofia |
| RFC-PROP-22 | `docs/RFC.md` | Restrição | Somente URLs `https` | TRANSCRICAO | [09:23] Sofia |
| RFC-PROP-23 | `docs/RFC.md` | Decisão | At-least-once com deduplicação por `X-Event-Id` | TRANSCRICAO | [09:25] Diego |
| RFC-PROP-24 | `docs/RFC.md` | Requisito Funcional | Garantia documentada no portal do desenvolvedor | TRANSCRICAO | [09:26] Marcos |
| RFC-PROP-25 | `docs/RFC.md` | Requisito Funcional | Cadastro de webhook com URL e status de interesse | TRANSCRICAO | [09:31] Marcos |
| RFC-PROP-26 | `docs/RFC.md` | Requisito Funcional | Editar, remover e listar webhooks de um cliente | TRANSCRICAO | [09:33] Bruno |
| RFC-PROP-27 | `docs/RFC.md` | Requisito Funcional | Histórico das últimas entregas com resultado, payload, resposta e tempo | TRANSCRICAO | [09:34] Marcos |
| RFC-PROP-28 | `docs/RFC.md` | Decisão | Cliente no corpo ou caminho da requisição, não no JWT | TRANSCRICAO | [09:32] Larissa |
| RFC-PROP-29 | `docs/RFC.md` | Decisão | CRUD aberto a qualquer papel autenticado, por enquanto | TRANSCRICAO | [09:37] Sofia |
| RFC-PROP-30 | `docs/RFC.md` | Decisão | Módulo igual aos demais, com erros `WEBHOOK_`, Pino, Zod e error middleware; sem dependência nova | TRANSCRICAO | [09:30] Larissa |
| RFC-PROP-31 | `docs/RFC.md` | Referência de Código | Hierarquia de erros reaproveitada | CODIGO | `src/shared/errors/http-errors.ts` |
| RFC-PROP-32 | `docs/RFC.md` | Referência de Código | Controle de acesso por papel reaproveitado | CODIGO | `src/middlewares/auth.middleware.ts` |
| RFC-ALT-01 | `docs/RFC.md` | Alternativa Descartada | Disparo síncrono: cliente lento trava status; sem rollback possível | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | `docs/RFC.md` | Alternativa Descartada | Redis Streams/Cluster: infraestrutura nova, overengineering | TRANSCRICAO | [09:07] Diego |
| RFC-ALT-03 | `docs/RFC.md` | Alternativa Descartada | Trigger no banco: MySQL não notifica processo externo | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | `docs/RFC.md` | Alternativa Descartada | Worker no processo da API: reinício da API derruba o worker | TRANSCRICAO | [09:11] Diego |
| RFC-ALT-05 | `docs/RFC.md` | Alternativa Descartada | Retry indefinido: eventos pendurados para sempre | TRANSCRICAO | [09:15] Diego |
| RFC-ALT-06 | `docs/RFC.md` | Alternativa Descartada | Apenas 3 tentativas: não cobre manutenção de 2 h | TRANSCRICAO | [09:16] Diego |
| RFC-ALT-07 | `docs/RFC.md` | Alternativa Descartada | Secret global: "se vaza uma, vaza tudo" | TRANSCRICAO | [09:21] Sofia |
| RFC-ALT-08 | `docs/RFC.md` | Alternativa Descartada | Exactly-once: coordenação dos dois lados, muito mais complexo | TRANSCRICAO | [09:25] Diego |
| RFC-ALT-09 | `docs/RFC.md` | Alternativa Descartada | Cliente implícito no JWT: o token é de operador | TRANSCRICAO | [09:32] Bruno |
| RFC-OPEN-01 | `docs/RFC.md` | Questão em Aberto | Rate limiting de envio por cliente: observar e decidir depois | TRANSCRICAO | [09:39] Larissa |
| RFC-OPEN-02 | `docs/RFC.md` | Questão em Aberto | Aviso ao cliente sobre webhook falhando: próxima fase | TRANSCRICAO | [09:37] Marcos |
| RFC-OPEN-03 | `docs/RFC.md` | Questão em Aberto | Escala horizontal do worker (partição por pedido ou lock pessimista) | TRANSCRICAO | [09:13] Diego |
| RFC-OPEN-04 | `docs/RFC.md` | Questão em Aberto | Endurecer a autorização do CRUD por cliente | TRANSCRICAO | [09:37] Sofia |
| RFC-OPEN-05 | `docs/RFC.md` | Restrição | Modelo de usuário sem vínculo com cliente | CODIGO | `prisma/schema.prisma` |
| RFC-OPEN-06 | `docs/RFC.md` | Questão em Aberto | Arquivamento de eventos entregues (~30 dias) | TRANSCRICAO | [09:08] Diego |
| RFC-OPEN-07 | `docs/RFC.md` | Questão em Aberto | "5 tentativas": envio inicial incluído ou não? | TRANSCRICAO | [09:17] Diego |
| RFC-IMP-01 | `docs/RFC.md` | Impacto | A mudança de status ganha uma escrita a mais e depende do módulo de webhooks | TRANSCRICAO | [09:40] Bruno |
| RFC-IMP-02 | `docs/RFC.md` | Impacto | Novo processo implantado: novo script ao lado dos scripts existentes | CODIGO | `package.json` |
| RFC-IMP-03 | `docs/RFC.md` | Estimativa | Três sprints, com a quebra por entrega | TRANSCRICAO | [09:46] Larissa |
| RFC-IMP-04 | `docs/RFC.md` | Restrição | Revisão de segurança de pelo menos 2 dias úteis antes do deploy | TRANSCRICAO | [09:46] Sofia |
| RFC-IMP-05 | `docs/RFC.md` | Restrição | Prazo pedido pela Atlas: fim de novembro | TRANSCRICAO | [09:45] Marcos |
| RFC-RSK-01 | `docs/RFC.md` | Risco | Cliente não deduplica e processa eventos em duplicidade | TRANSCRICAO | [09:25] Sofia |
| RFC-RSK-02 | `docs/RFC.md` | Risco | Vazamento de secret pelo cliente | TRANSCRICAO | [09:22] Diego |
| RFC-RSK-03 | `docs/RFC.md` | Risco | Autorização sem escopo por cliente | TRANSCRICAO | [09:37] Sofia |
| RFC-RSK-04 | `docs/RFC.md` | Risco | Rajadas de eventos sobrecarregam o cliente | TRANSCRICAO | [09:38] Diego |
| RFC-RSK-05 | `docs/RFC.md` | Risco | Perda de ordem ao escalar workers | TRANSCRICAO | [09:12] Diego |
| RFC-RSK-06 | `docs/RFC.md` | Risco | Falha na outbox rejeita a mudança de status (comportamento desejado) | TRANSCRICAO | [09:41] Diego |
| RFC-NEXT-01 | `docs/RFC.md` | Próximo Passo | Revisão do design com Bruno e Diego antes de codar | TRANSCRICAO | [09:50] Larissa |
| RFC-NEXT-02 | `docs/RFC.md` | Próximo Passo | Agendar a revisão de segurança antes do deploy | TRANSCRICAO | [09:49] Sofia |
| RFC-SUP-01 | `docs/RFC.md` | Alternativa | ALT-2: Redis Streams exigiria subir infraestrutura nova | TRANSCRICAO | [09:07] Larissa |
| RFC-SUP-02 | `docs/RFC.md` | Alternativa | ALT-3: trigger no banco proposta para ser mais reativo | TRANSCRICAO | [09:09] Bruno |
| RFC-SUP-03 | `docs/RFC.md` | Alternativa | ALT-5: proposta de apenas 3 tentativas | TRANSCRICAO | [09:16] Bruno |
| RFC-SUP-04 | `docs/RFC.md` | Restrição | Revisão de segurança incluída no fim das 3 sprints | TRANSCRICAO | [09:47] Larissa |

## FDD

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| FDD-META-01 | `docs/FDD.md` | Metadado | Responsável pelo doc de design: Tech Lead | TRANSCRICAO | [09:50] Larissa |
| FDD-CTX-01 | `docs/FDD.md` | Contexto | Sem notificação externa; único serviço de infraestrutura é o MySQL | CODIGO | `docker-compose.yml` |
| FDD-CTX-02 | `docs/FDD.md` | Contexto | Clientes fazem polling na API de pedidos | TRANSCRICAO | [09:00] Marcos |
| FDD-CTX-03 | `docs/FDD.md` | Contexto | Transação interativa de mudança de status é o ponto de origem do evento | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-CTX-04 | `docs/FDD.md` | Restrição | Evento nasce dentro da transação de `changeStatus` | TRANSCRICAO | [09:40] Bruno |
| FDD-CTX-05 | `docs/FDD.md` | Restrição | Nenhuma dependência nova | TRANSCRICAO | [09:29] Bruno |
| FDD-CTX-06 | `docs/FDD.md` | Restrição | Somente URLs `https` | TRANSCRICAO | [09:23] Sofia |
| FDD-CTX-07 | `docs/FDD.md` | Restrição | Payload de no máximo 64 KB | TRANSCRICAO | [09:24] Larissa |
| FDD-CTX-08 | `docs/FDD.md` | Suposição | Um único worker nesta fase | TRANSCRICAO | [09:13] Larissa |
| FDD-OBJ-01 | `docs/FDD.md` | Objetivo Técnico | Atomicidade: commit do status ⇔ evento gravado | TRANSCRICAO | [09:06] Diego |
| FDD-OBJ-02 | `docs/FDD.md` | Objetivo Técnico | p95 < 10 s até a primeira tentativa, com polling de 2 s | TRANSCRICAO | [09:02] Marcos |
| FDD-OBJ-03 | `docs/FDD.md` | Objetivo Técnico | Nenhum HTTP dentro da transação | TRANSCRICAO | [09:04] Bruno |
| FDD-OBJ-04 | `docs/FDD.md` | Objetivo Técnico | `X-Event-Id` idêntico em todas as tentativas | TRANSCRICAO | [09:25] Diego |
| FDD-OBJ-05 | `docs/FDD.md` | Objetivo Técnico | Ordem por pedido na primeira tentativa, com um único worker | TRANSCRICAO | [09:12] Diego |
| FDD-ESC-01 | `docs/FDD.md` | Escopo | Worker com `src/worker.ts` *(a criar)* e script `npm run worker` | TRANSCRICAO | [09:11] Larissa |
| FDD-ESC-02 | `docs/FDD.md` | Fora de Escopo | Rate limiting de saída em observação | TRANSCRICAO | [09:39] Larissa |
| FDD-ESC-03 | `docs/FDD.md` | Fora de Escopo | Notificação por e-mail em falhas | TRANSCRICAO | [09:37] Larissa |
| FDD-ESC-04 | `docs/FDD.md` | Fora de Escopo | Dashboard visual | TRANSCRICAO | [09:40] Larissa |
| FDD-ESC-05 | `docs/FDD.md` | Fora de Escopo | Múltiplos workers, partição ou lock pessimista | TRANSCRICAO | [09:13] Diego |
| FDD-ESC-06 | `docs/FDD.md` | Fora de Escopo | Arquivamento de eventos entregues | TRANSCRICAO | [09:08] Diego |
| FDD-FLX-01 | `docs/FDD.md` | Fluxo | F1: `publishWebhookEvent(tx, ...)` chamado após o histórico, com o mesmo `tx` | TRANSCRICAO | [09:41] Bruno |
| FDD-FLX-02 | `docs/FDD.md` | Fluxo | F1: filtro pelos webhooks que assinam `to_status`; sem interessado, não grava | TRANSCRICAO | [09:34] Bruno |
| FDD-FLX-03 | `docs/FDD.md` | Fluxo | F1: payload renderizado como snapshot | TRANSCRICAO | [09:52] Larissa |
| FDD-FLX-04 | `docs/FDD.md` | Fluxo | F1: falha na outbox ⇒ rollback | TRANSCRICAO | [09:40] Bruno |
| FDD-FLX-05 | `docs/FDD.md` | Fluxo | F2: ciclo a cada 2 s com os pendentes mais antigos | TRANSCRICAO | [09:09] Diego |
| FDD-FLX-06 | `docs/FDD.md` | Fluxo | F2: lote pequeno ordenado por `created_at`; estados pendente, processando, falhou, entregue | TRANSCRICAO | [09:08] Diego |
| FDD-FLX-07 | `docs/FDD.md` | Fluxo | F2: shutdown gracioso no modelo do servidor HTTP | CODIGO | `src/server.ts` |
| FDD-FLX-08 | `docs/FDD.md` | Fluxo | F3: timeout de 10 s conta como falha e vai para retry | TRANSCRICAO | [09:42] Diego |
| FDD-FLX-09 | `docs/FDD.md` | Fluxo | F3: agendamento 1m/5m/30m/2h/12h; ~15 h entre a primeira falha e a última tentativa | TRANSCRICAO | [09:17] Diego |
| FDD-FLX-10 | `docs/FDD.md` | Fluxo | F4: dead letter com payload, motivo e momento | TRANSCRICAO | [09:18] Diego |
| FDD-FLX-11 | `docs/FDD.md` | Fluxo | F5: replay recoloca na outbox como pendente | TRANSCRICAO | [09:18] Diego |
| FDD-FLX-12 | `docs/FDD.md` | Fluxo | F5: replay só por ADMIN, com log de quem fez | TRANSCRICAO | [09:36] Sofia |
| FDD-FLX-13 | `docs/FDD.md` | Fluxo | Rotação: secret anterior válida por 24 h | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-01 | `docs/FDD.md` | Contrato Público | C1: POST criar webhook (url, events); secret gerada e devolvida na criação | TRANSCRICAO | [09:31] Marcos |
| FDD-CONTRATO-02 | `docs/FDD.md` | Contrato Público | Cliente no path, não no JWT | TRANSCRICAO | [09:32] Larissa |
| FDD-CONTRATO-03 | `docs/FDD.md` | Contrato Público | C2/C3/C4: GET listar, PATCH editar, DELETE remover | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-04 | `docs/FDD.md` | Contrato Público | Filtro de eventos é uma lista de status | TRANSCRICAO | [09:33] Marcos |
| FDD-CONTRATO-05 | `docs/FDD.md` | Contrato Público | C5: rotação de secret pela API | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-06 | `docs/FDD.md` | Contrato Público | C6: GET `/webhooks/:id/deliveries` com os últimos 100, resultado, payload, resposta e tempo | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-07 | `docs/FDD.md` | Contrato Público | C7: POST `/admin/webhooks/dead-letter/:id/replay` | TRANSCRICAO | [09:35] Diego |
| FDD-CONTRATO-08 | `docs/FDD.md` | Contrato Público | C8: payload com event_id, event_type, timestamp, order_id, order_number, from/to_status, customer_id, total_cents; sem itens | TRANSCRICAO | [09:43] Diego |
| FDD-CONTRATO-09 | `docs/FDD.md` | Contrato Público | C8: headers `X-Event-Id`, `X-Signature`, `X-Timestamp` e `Content-Type` | TRANSCRICAO | [09:44] Diego |
| FDD-CONTRATO-10 | `docs/FDD.md` | Contrato Público | C8: header `X-Webhook-Id` | TRANSCRICAO | [09:44] Sofia |
| FDD-CONTRATO-11 | `docs/FDD.md` | Contrato Público | C8: HMAC-SHA256 sobre o corpo com a secret do endpoint | TRANSCRICAO | [09:22] Sofia |
| FDD-CONTRATO-12 | `docs/FDD.md` | Contrato Público | C9: assinatura `publishWebhookEvent(tx, order, fromStatus, toStatus)` | TRANSCRICAO | [09:41] Bruno |
| FDD-CONTRATO-13 | `docs/FDD.md` | Contrato Público | Rotas sob `/api/v1` | CODIGO | `src/app.ts` |
| FDD-CONTRATO-14 | `docs/FDD.md` | Contrato Público | Envelope de erro `{ error: { code, message, details } }` | CODIGO | `src/middlewares/error.middleware.ts` |
| FDD-CONTRATO-15 | `docs/FDD.md` | Contrato Público | Envelope paginado `{ data, pagination }` em C2 e C6 | CODIGO | `src/shared/http/response.ts` |
| FDD-CONTRATO-16 | `docs/FDD.md` | Requisito Funcional | Documentar a verificação de assinatura no portal do desenvolvedor | TRANSCRICAO | [09:26] Marcos |
| FDD-ERR-01 | `docs/FDD.md` | Erro | Códigos `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL` e `WEBHOOK_SECRET_REQUIRED` | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-02 | `docs/FDD.md` | Erro | Prefixo `WEBHOOK_` em todos os códigos do módulo | TRANSCRICAO | [09:29] Larissa |
| FDD-ERR-03 | `docs/FDD.md` | Erro | `NotFoundError`/`ValidationError` têm código fixo; `BadRequestError`/`ConflictError` aceitam código | CODIGO | `src/shared/errors/http-errors.ts` |
| FDD-ERR-04 | `docs/FDD.md` | Erro | Payload > 64 KB: erro em vez de truncar | TRANSCRICAO | [09:23] Sofia |
| FDD-ERR-05 | `docs/FDD.md` | Erro | Replay por não ADMIN ⇒ `403 FORBIDDEN` via `requireRole` | TRANSCRICAO | [09:36] Larissa |
| FDD-ERR-06 | `docs/FDD.md` | Erro | Error middleware trata os novos erros sem mudança | TRANSCRICAO | [09:29] Bruno |
| FDD-RES-01 | `docs/FDD.md` | Resiliência | \"5 tentativas\" com backoff, depois DLQ | TRANSCRICAO | [09:17] Larissa |
| FDD-RES-02 | `docs/FDD.md` | Resiliência | Fallback: dead letter com replay manual | TRANSCRICAO | [09:18] Diego |
| FDD-OBS-01 | `docs/FDD.md` | Observabilidade | Logs estruturados Pino com `redactPaths`, a ampliar com `secret` | CODIGO | `src/shared/logger/index.ts` |
| FDD-OBS-02 | `docs/FDD.md` | Observabilidade | Correlação por `X-Request-Id` propagado até o evento | CODIGO | `src/middlewares/request-logger.middleware.ts` |
| FDD-OBS-03 | `docs/FDD.md` | Observabilidade | Log de auditoria do replay com o admin | TRANSCRICAO | [09:36] Sofia |
| FDD-OBS-04 | `docs/FDD.md` | Observabilidade | Métrica de latência ponta a ponta valida o objetivo de 10 s | TRANSCRICAO | [09:02] Marcos |
| FDD-DEP-01 | `docs/FDD.md` | Dependência | Node ≥ 20 e versões fixadas de Express, Prisma, Zod, Pino e uuid | CODIGO | `package.json` |
| FDD-DEP-02 | `docs/FDD.md` | Dependência | MySQL 8.0 compartilhado por API e worker | TRANSCRICAO | [09:11] Diego |
| FDD-DEP-03 | `docs/FDD.md` | Dependência | Variáveis `WEBHOOK_*` validadas no schema de ambiente | CODIGO | `src/config/env.ts` |
| FDD-AC-01 | `docs/FDD.md` | Critério de Aceite | Status sem webhook interessado não cria evento | TRANSCRICAO | [09:34] Bruno |
| FDD-AC-02 | `docs/FDD.md` | Critério de Aceite | Falha simulada na outbox mantém status, histórico e estoque | TRANSCRICAO | [09:40] Bruno |
| FDD-AC-03 | `docs/FDD.md` | Critério de Aceite | URL `http` ⇒ 400 `WEBHOOK_INVALID_URL` | TRANSCRICAO | [09:23] Sofia |
| FDD-AC-04 | `docs/FDD.md` | Critério de Aceite | Reiniciar a API não interrompe as entregas | TRANSCRICAO | [09:11] Diego |
| FDD-AC-05 | `docs/FDD.md` | Critério de Aceite | Testes existentes continuam passando | CODIGO | `tests/orders.test.ts` |
| FDD-RSK-01 | `docs/FDD.md` | Risco | R1: cliente não deduplica | TRANSCRICAO | [09:25] Sofia |
| FDD-RSK-02 | `docs/FDD.md` | Risco | R2: vazamento de secret (já ocorreu) | TRANSCRICAO | [09:22] Diego |
| FDD-RSK-03 | `docs/FDD.md` | Risco | R2: revisão de segurança de HMAC e geração de secret | TRANSCRICAO | [09:46] Sofia |
| FDD-RSK-04 | `docs/FDD.md` | Risco | R4: ordem garantida só na primeira tentativa, com um único worker | TRANSCRICAO | [09:13] Larissa |
| FDD-RSK-05 | `docs/FDD.md` | Risco | R5: crescimento da outbox; índices por status e data | TRANSCRICAO | [09:08] Diego |
| FDD-RSK-06 | `docs/FDD.md` | Risco | R6: rajadas para um mesmo cliente | TRANSCRICAO | [09:38] Diego |
| FDD-RSK-07 | `docs/FDD.md` | Risco | R7: usuário sem vínculo com cliente | CODIGO | `prisma/schema.prisma` |
| FDD-RSK-08 | `docs/FDD.md` | Risco | R7: endurecimento da autorização depois | TRANSCRICAO | [09:37] Sofia |
| FDD-RSK-09 | `docs/FDD.md` | Risco | R3: secret guardada na tabela de configuração (HMAC exige a original) | TRANSCRICAO | [09:21] Bruno |
| FDD-RSK-10 | `docs/FDD.md` | Risco | R8: worker é outro processo e pode parar sem afetar a API | TRANSCRICAO | [09:11] Diego |
| FDD-INT-01 | `docs/FDD.md` | Integração | `changeStatus` chama `publishWebhookEvent` após gravar o histórico | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-INT-02 | `docs/FDD.md` | Integração | Valores de `events` vêm do enum de status | CODIGO | `src/modules/orders/order.status.ts` |
| FDD-INT-03 | `docs/FDD.md` | Integração | Composition root registra os controllers de webhook | CODIGO | `src/app.ts` |
| FDD-INT-04 | `docs/FDD.md` | Integração | Routers de webhook montados antes de `/customers` | CODIGO | `src/routes/index.ts` |
| FDD-INT-05 | `docs/FDD.md` | Integração | `authenticate` em todas as rotas; `requireRole('ADMIN')` no admin | CODIGO | `src/middlewares/auth.middleware.ts` |
| FDD-INT-06 | `docs/FDD.md` | Integração | Validação Zod das rotas novas | CODIGO | `src/middlewares/validate.middleware.ts` |
| FDD-INT-07 | `docs/FDD.md` | Integração | Novas classes de erro estendem `AppError` | CODIGO | `src/shared/errors/app-error.ts` |
| FDD-INT-08 | `docs/FDD.md` | Integração | Worker usa a criação de Prisma client por processo | CODIGO | `src/config/database.ts` |
| FDD-INT-09 | `docs/FDD.md` | Integração | Worker com client Prisma próprio, mesma `DATABASE_URL` | TRANSCRICAO | [09:30] Bruno |
| FDD-INT-10 | `docs/FDD.md` | Integração | Lógica de processamento em arquivo dentro do módulo | TRANSCRICAO | [09:28] Bruno |
| FDD-INT-11 | `docs/FDD.md` | Integração | Módulo `src/modules/webhooks` *(a criar)* com controller, service, repository, routes e schemas | TRANSCRICAO | [09:27] Bruno |
| FDD-INT-12 | `docs/FDD.md` | Integração | Novos modelos e relação em `Customer`; migration aditiva | CODIGO | `prisma/schema.prisma` |
| FDD-INT-13 | `docs/FDD.md` | Integração | IDs UUID no padrão do projeto | TRANSCRICAO | [09:51] Larissa |
| FDD-INT-14 | `docs/FDD.md` | Integração | Setup de testes limpa as tabelas novas | CODIGO | `tests/setup.ts` |
| FDD-INT-15 | `docs/FDD.md` | Integração | Scripts `worker` e `worker:dev` | CODIGO | `package.json` |
| FDD-INT-16 | `docs/FDD.md` | Integração | Colunas do webhook: url, secret, customer_id, ativo | TRANSCRICAO | [09:21] Bruno |
| FDD-INT-17 | `docs/FDD.md` | Integração | Exemplo de order_number no formato real `ORD-000123` | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-SUP-01 | `docs/FDD.md` | Restrição | Nenhuma infraestrutura nova | TRANSCRICAO | [09:07] Diego |
| FDD-SUP-02 | `docs/FDD.md` | Objetivo Técnico | Latência mínima de 2 s aceita | TRANSCRICAO | [09:10] Larissa |
| FDD-SUP-03 | `docs/FDD.md` | Contrato Público | C8: assinatura no header X-Signature | TRANSCRICAO | [09:20] Sofia |
| FDD-SUP-04 | `docs/FDD.md` | Contexto | Ator: usuários do OMS que representam o cliente | TRANSCRICAO | [09:32] Marcos |
| FDD-SUP-05 | `docs/FDD.md` | Fluxo | F1 começa na rota PATCH /orders/:id/status | CODIGO | `src/modules/orders/order.routes.ts` |
| FDD-SUP-06 | `docs/FDD.md` | Critério de Aceite | Regressão da suíte de autenticação | CODIGO | `tests/auth.test.ts` |

## PRD

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-META-01 | `docs/PRD.md` | Metadado | Responsável de produto: Marcos (PM) | TRANSCRICAO | [09:00] Marcos |
| PRD-META-02 | `docs/PRD.md` | Metadado | Responsável técnico: Larissa (Tech Lead) | TRANSCRICAO | [09:50] Larissa |
| PRD-CTX-01 | `docs/PRD.md` | Contexto | Pedido formal de Atlas Comercial, MaxDistribuição e Nova Cargo | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-02 | `docs/PRD.md` | Restrição | Feature só de saída (OMS → cliente) | TRANSCRICAO | [09:02] Marcos |
| PRD-CTX-03 | `docs/PRD.md` | Contexto | Entrega por API, sem tela | TRANSCRICAO | [09:40] Larissa |
| PRD-PRB-01 | `docs/PRD.md` | Problema | Polling deixa a integração dos clientes lenta e cara | TRANSCRICAO | [09:00] Marcos |
| PRD-PRB-02 | `docs/PRD.md` | Risco de Negócio | Atlas pode migrar para concorrente se não houver entrega até o fim do trimestre | TRANSCRICAO | [09:00] Marcos |
| PRD-PRB-03 | `docs/PRD.md` | Restrição | Prazo pedido pela Atlas: fim de novembro | TRANSCRICAO | [09:45] Marcos |
| PRD-PRB-04 | `docs/PRD.md` | Contexto | Solução sem infraestrutura nova | TRANSCRICAO | [09:07] Diego |
| PRD-PRB-05 | `docs/PRD.md` | Contexto | OMS sem eventos, filas ou chamadas de saída | CODIGO | `docker-compose.yml` |
| PRD-PRB-06 | `docs/PRD.md` | Contexto | Aplicação monta só rotas HTTP de entrada | CODIGO | `src/app.ts` |
| PRD-PUB-01 | `docs/PRD.md` | Público-alvo | Usuários do OMS que representam o cliente operam pela API | TRANSCRICAO | [09:32] Marcos |
| PRD-PUB-02 | `docs/PRD.md` | Público-alvo | Administrador reprocessa falhas | TRANSCRICAO | [09:36] Sofia |
| PRD-PUB-03 | `docs/PRD.md` | Público-alvo | Segurança exige autenticidade e integridade das notificações | TRANSCRICAO | [09:19] Sofia |
| PRD-PUB-04 | `docs/PRD.md` | Contexto | Papéis existentes: ADMIN e OPERATOR | CODIGO | `src/middlewares/auth.middleware.ts` |
| PRD-CEN-01 | `docs/PRD.md` | Cenário | C1: assinar só SHIPPED e DELIVERED | TRANSCRICAO | [09:33] Marcos |
| PRD-CEN-02 | `docs/PRD.md` | Cenário | C2: notificação em menos de 10 s com os campos do pedido | TRANSCRICAO | [09:43] Diego |
| PRD-CEN-03 | `docs/PRD.md` | Cenário | C3: cliente com 2 h de manutenção planejada | TRANSCRICAO | [09:16] Diego |
| PRD-CEN-04 | `docs/PRD.md` | Cenário | C4: duplicata identificada pelo identificador do evento | TRANSCRICAO | [09:25] Diego |
| PRD-CEN-05 | `docs/PRD.md` | Cenário | C5: secret vazada em log do cliente | TRANSCRICAO | [09:22] Diego |
| PRD-CEN-06 | `docs/PRD.md` | Cenário | C6: falha definitiva e reprocessamento | TRANSCRICAO | [09:18] Diego |
| PRD-CEN-07 | `docs/PRD.md` | Cenário | C7: diagnóstico pelo histórico de entregas | TRANSCRICAO | [09:34] Marcos |
| PRD-OBJ-01 | `docs/PRD.md` | Objetivo/Métrica | O1: p95 < 10 s entre a mudança de status e a primeira tentativa | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | `docs/PRD.md` | Objetivo/Métrica | O2: janela de ~15 h de reenvios | TRANSCRICAO | [09:17] Diego |
| PRD-OBJ-03 | `docs/PRD.md` | Objetivo/Métrica | O2: janela aceita pelo produto | TRANSCRICAO | [09:17] Marcos |
| PRD-OBJ-04 | `docs/PRD.md` | Objetivo/Métrica | O3: zero mudanças de status sem notificação | TRANSCRICAO | [09:41] Diego |
| PRD-OBJ-05 | `docs/PRD.md` | Objetivo/Métrica | O4: 3 de 3 clientes solicitantes integrados | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-06 | `docs/PRD.md` | Objetivo/Métrica | O5: entrega em 3 sprints | TRANSCRICAO | [09:47] Larissa |
| PRD-OBJ-07 | `docs/PRD.md` | Objetivo/Métrica | Métricas operacionais decidem e-mail e rate limiting depois | TRANSCRICAO | [09:37] Larissa |
| PRD-OBJ-08 | `docs/PRD.md` | Métrica | Volume de GET /orders dos clientes integrados (sem meta numérica) | TRANSCRICAO | [09:00] Marcos |
| PRD-ESC-01 | `docs/PRD.md` | Escopo | Documentação para clientes no portal | TRANSCRICAO | [09:40] Marcos |
| PRD-ESC-02 | `docs/PRD.md` | Escopo | Validação de assinatura e deduplicação destacadas no portal | TRANSCRICAO | [09:26] Marcos |
| PRD-FORA-01 | `docs/PRD.md` | Fora de Escopo | Aviso por e-mail ao cliente: adiado para a próxima fase | TRANSCRICAO | [09:37] Larissa |
| PRD-FORA-02 | `docs/PRD.md` | Fora de Escopo | Dashboard visual: projeto separado do frontend | TRANSCRICAO | [09:40] Larissa |
| PRD-FORA-03 | `docs/PRD.md` | Fora de Escopo | Rate limiting de envio: observar e decidir depois | TRANSCRICAO | [09:39] Larissa |
| PRD-FORA-04 | `docs/PRD.md` | Fora de Escopo | Webhooks de entrada | TRANSCRICAO | [09:02] Marcos |
| PRD-FORA-05 | `docs/PRD.md` | Fora de Escopo | Envio síncrono | TRANSCRICAO | [09:06] Diego |
| PRD-FORA-06 | `docs/PRD.md` | Fora de Escopo | Exactly-once e ordem global | TRANSCRICAO | [09:14] Marcos |
| PRD-FORA-07 | `docs/PRD.md` | Fora de Escopo | Arquivamento de notificações antigas | TRANSCRICAO | [09:08] Diego |
| PRD-FORA-08 | `docs/PRD.md` | Fora de Escopo | Múltiplos processos de envio | TRANSCRICAO | [09:13] Diego |
| PRD-FR-01 | `docs/PRD.md` | Requisito Funcional | Cadastrar webhook com URL e status de interesse | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-02 | `docs/PRD.md` | Requisito Funcional | Secret gerada pelo OMS e devolvida no cadastro | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-03 | `docs/PRD.md` | Requisito Funcional | Editar webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | `docs/PRD.md` | Requisito Funcional | Remover webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | `docs/PRD.md` | Requisito Funcional | Listar webhooks de um cliente | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-06 | `docs/PRD.md` | Requisito Funcional | Cliente informado na requisição, não no login | TRANSCRICAO | [09:32] Larissa |
| PRD-FR-07 | `docs/PRD.md` | Requisito Funcional | Notificar só os webhooks que assinam o novo status | TRANSCRICAO | [09:34] Bruno |
| PRD-FR-08 | `docs/PRD.md` | Requisito Funcional | Conteúdo da notificação, sem itens | TRANSCRICAO | [09:43] Diego |
| PRD-FR-09 | `docs/PRD.md` | Requisito Funcional | Notificação reflete o pedido no momento da mudança | TRANSCRICAO | [09:52] Larissa |
| PRD-FR-10 | `docs/PRD.md` | Requisito Funcional | Assinatura HMAC-SHA256 com a secret do webhook | TRANSCRICAO | [09:20] Sofia |
| PRD-FR-11 | `docs/PRD.md` | Requisito Funcional | Headers X-Event-Id, X-Timestamp (envio) e Content-Type JSON | TRANSCRICAO | [09:44] Diego |
| PRD-FR-12 | `docs/PRD.md` | Requisito Funcional | Header X-Webhook-Id | TRANSCRICAO | [09:44] Sofia |
| PRD-FR-13 | `docs/PRD.md` | Requisito Funcional | Nova secret com a anterior válida por 24 h | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-14 | `docs/PRD.md` | Requisito Funcional | Novas tentativas com backoff 1m/5m/30m/2h/12h ("5 tentativas", ~15 h) | TRANSCRICAO | [09:17] Larissa |
| PRD-FR-15 | `docs/PRD.md` | Requisito Funcional | Fila de falhas definitivas com conteúdo e motivo | TRANSCRICAO | [09:18] Diego |
| PRD-FR-16 | `docs/PRD.md` | Requisito Funcional | Reprocessamento só por administrador | TRANSCRICAO | [09:36] Sofia |
| PRD-FR-17 | `docs/PRD.md` | Requisito Funcional | Reprocessamento registra o autor | TRANSCRICAO | [09:36] Sofia |
| PRD-FR-18 | `docs/PRD.md` | Requisito Funcional | Histórico das últimas 100 entregas | TRANSCRICAO | [09:34] Marcos |
| PRD-NFR-01 | `docs/PRD.md` | Requisito Não Funcional | Latência < 10 s, com verificação a cada 2 s | TRANSCRICAO | [09:10] Larissa |
| PRD-NFR-02 | `docs/PRD.md` | Requisito Não Funcional | Mudança de status isolada da disponibilidade do cliente | TRANSCRICAO | [09:04] Bruno |
| PRD-NFR-03 | `docs/PRD.md` | Requisito Não Funcional | Consistência entre status e notificação | TRANSCRICAO | [09:06] Diego |
| PRD-NFR-04 | `docs/PRD.md` | Requisito Não Funcional | Entrega pelo menos uma vez | TRANSCRICAO | [09:26] Larissa |
| PRD-NFR-05 | `docs/PRD.md` | Requisito Não Funcional | Ordem por pedido com um único processo de envio | TRANSCRICAO | [09:12] Diego |
| PRD-NFR-06 | `docs/PRD.md` | Requisito Não Funcional | Somente https | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-07 | `docs/PRD.md` | Requisito Não Funcional | Secret exclusiva por webhook | TRANSCRICAO | [09:21] Sofia |
| PRD-NFR-08 | `docs/PRD.md` | Requisito Não Funcional | Revisão de segurança de pelo menos 2 dias úteis | TRANSCRICAO | [09:46] Sofia |
| PRD-NFR-09 | `docs/PRD.md` | Requisito Não Funcional | Timeout de 10 s | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-10 | `docs/PRD.md` | Requisito Não Funcional | Limite de 64 KB, com erro em vez de truncar | TRANSCRICAO | [09:24] Larissa |
| PRD-NFR-11 | `docs/PRD.md` | Requisito Não Funcional | Envio em processo separado da API | TRANSCRICAO | [09:11] Diego |
| PRD-NFR-12 | `docs/PRD.md` | Requisito Não Funcional | Reuso dos padrões do projeto | TRANSCRICAO | [09:30] Larissa |
| PRD-NFR-13 | `docs/PRD.md` | Requisito Não Funcional | Auditoria: reprocessamento registra o autor | TRANSCRICAO | [09:36] Sofia |
| PRD-DEC-01 | `docs/PRD.md` | Trade-off | Outbox: até ~2 s a mais em troca de consistência e de não subir infraestrutura | TRANSCRICAO | [09:08] Larissa |
| PRD-DEC-02 | `docs/PRD.md` | Trade-off | Atraso mínimo de 2 s aceito | TRANSCRICAO | [09:10] Larissa |
| PRD-DEC-03 | `docs/PRD.md` | Trade-off | Cliente precisa deduplicar | TRANSCRICAO | [09:25] Sofia |
| PRD-DEC-04 | `docs/PRD.md` | Trade-off | CRUD aberto a qualquer papel; endurecimento depois | TRANSCRICAO | [09:37] Sofia |
| PRD-DEP-01 | `docs/PRD.md` | Dependência | Fluxo de mudança de status de pedidos | CODIGO | `src/modules/orders/order.service.ts` |
| PRD-DEP-02 | `docs/PRD.md` | Dependência | Alteração crítica no service de pedidos | TRANSCRICAO | [09:40] Bruno |
| PRD-DEP-03 | `docs/PRD.md` | Dependência | Reaproveitar o requireRole existente | TRANSCRICAO | [09:36] Larissa |
| PRD-DEP-04 | `docs/PRD.md` | Dependência | Agendar a revisão de segurança antes de subir | TRANSCRICAO | [09:49] Sofia |
| PRD-DEP-05 | `docs/PRD.md` | Dependência | Confirmação do prazo com a Atlas | TRANSCRICAO | [09:47] Marcos |
| PRD-DEP-06 | `docs/PRD.md` | Dependência | Banco MySQL existente | CODIGO | `docker-compose.yml` |
| PRD-RSK-01 | `docs/PRD.md` | Risco | R1: churn da Atlas | TRANSCRICAO | [09:00] Marcos |
| PRD-RSK-02 | `docs/PRD.md` | Risco | R2: cliente não deduplica | TRANSCRICAO | [09:25] Sofia |
| PRD-RSK-03 | `docs/PRD.md` | Risco | R3: vazamento de secret | TRANSCRICAO | [09:22] Diego |
| PRD-RSK-04 | `docs/PRD.md` | Risco | R4: rajadas de notificações | TRANSCRICAO | [09:38] Diego |
| PRD-RSK-05 | `docs/PRD.md` | Risco | R5: isolamento fraco entre clientes | TRANSCRICAO | [09:37] Sofia |
| PRD-RSK-06 | `docs/PRD.md` | Risco | R6: falhas definitivas sem aviso ao cliente | TRANSCRICAO | [09:37] Marcos |
| PRD-RSK-07 | `docs/PRD.md` | Risco | R7: fora de ordem ao escalar o envio | TRANSCRICAO | [09:13] Larissa |
| PRD-AC-01 | `docs/PRD.md` | Critério de Aceitação | URL http recusada no cadastro | TRANSCRICAO | [09:23] Sofia |
| PRD-AC-02 | `docs/PRD.md` | Critério de Aceitação | Pedidos funcionam com o endpoint do cliente fora do ar | TRANSCRICAO | [09:04] Bruno |
| PRD-AC-03 | `docs/PRD.md` | Critério de Aceitação | Revisão de segurança aprovada | TRANSCRICAO | [09:46] Sofia |
| PRD-TST-01 | `docs/PRD.md` | Estratégia de Teste | Testes de integração com Vitest + Supertest contra MySQL real | CODIGO | `vitest.config.ts` |
| PRD-TST-02 | `docs/PRD.md` | Estratégia de Teste | Padrão de teste de pedidos reaproveitado | CODIGO | `tests/orders.test.ts` |
| PRD-TST-03 | `docs/PRD.md` | Estratégia de Teste | Testes ponta a ponta previstos na estimativa | TRANSCRICAO | [09:46] Larissa |
| PRD-TST-04 | `docs/PRD.md` | Estratégia de Teste | Revisão de design com Bruno e Diego antes de codar | TRANSCRICAO | [09:50] Larissa |
| PRD-TST-05 | `docs/PRD.md` | Estratégia de Teste | Regressão da suíte de autenticação | CODIGO | `tests/auth.test.ts` |
| PRD-SUP-01 | `docs/PRD.md` | Requisito Funcional | RF-10: secret exclusiva por webhook (origem complementar) | TRANSCRICAO | [09:22] Sofia |
| PRD-SUP-02 | `docs/PRD.md` | Requisito Não Funcional | RNF-04: at-least-once, o cliente pode receber o mesmo evento duas vezes | TRANSCRICAO | [09:24] Diego |
| PRD-SUP-03 | `docs/PRD.md` | Métrica | Rate limiting decidido a partir de observação | TRANSCRICAO | [09:39] Diego |

## Lacunas sem origem identificável

**Lacunas dos ADRs.** Itens marcados como `[A DEFINIR]` nos ADRs. Ficaram de fora da tabela porque nem a transcrição nem o código os respondem, e precisam de input humano:

| ADR | Lacuna |
| --- | --- |
| ADR-003 | As "5 tentativas" incluem o envio inicial? (5 intervalos de backoff citados em [09:17] Diego) |
| ADR-007 | Por que MySQL e Prisma foram escolhidos originalmente (o git tem um único commit, "init repository") |
| ADR-007 | Requisito de hospedagem, custo ou familiaridade que tenha favorecido o MySQL |
| ADR-007 | Se PostgreSQL chegou a ser avaliado na escolha original |
| ADR-008 | Justificativa para JWT simétrico sem revogação e com expiração de 8 h |

**Hipóteses do FDD.** Detalhes de implementação marcados **[Hipótese]** no `docs/FDD.md`. A reunião não os fechou; foram escolhidos para tornar o FDD acionável e devem ser confirmados na revisão:

| Tema | Hipótese adotada |
| --- | --- |
| Tentativas | 1 envio inicial + 5 retentativas (coerente com os 5 intervalos e as ~15 h de [09:17] Diego) |
| Granularidade do evento | Uma linha na outbox (e um `event_id`) por webhook interessado |
| Rotas | `/customers/:customerId/webhooks` (criar e listar), `/webhooks/:id` (editar e remover) e `/webhooks/:id/rotate-secret`. Ditos na reunião: só `GET /webhooks/:id/deliveries` e `POST /admin/webhooks/dead-letter/:id/replay` |
| Assinatura | Formato `sha256=<hex>`; duas assinaturas no header durante a convivência de 24 h |
| Secret | Retornada só na criação e na rotação; armazenamento em repouso a definir na revisão de segurança |
| Worker | Lote de 10, lease de 60 s para `PROCESSING`, todo não-2xx entra em retry, sem jitter |
| Remoção | DELETE apaga o webhook e seus eventos (cascade); desativar (`active: false`) preserva o histórico |
| Payload | snake_case como na reunião (a API usa camelCase); `X-Timestamp` = envio, `timestamp` = mudança de status |
| Observabilidade | Métricas e spans derivados de logs Pino (sem Prometheus/OpenTelemetry nesta fase) |
| Escopo | Sem evento na criação do pedido; payload > 64 KB verificado no worker (não bloqueia o status) |
| Erros novos | `WEBHOOK_CUSTOMER_NOT_FOUND`, `WEBHOOK_SECRET_ROTATION_IN_PROGRESS`, `WEBHOOK_DEAD_LETTER_NOT_FOUND`, `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`, `WEBHOOK_PAYLOAD_TOO_LARGE`, `WEBHOOK_DELIVERY_FAILED`, `WEBHOOK_DELIVERY_TIMEOUT`, `WEBHOOK_INACTIVE` |
| Contrato interno | Retorno `{ enqueued }` de `publishWebhookEvent`; condição de uso de `WEBHOOK_SECRET_REQUIRED` (o código foi citado em [09:28] Bruno, o uso não) |

**Lacunas do PRD.** Pontos de produto que a reunião deixou sem definição:

| Tema | Hipótese adotada |
| --- | --- |
| Meta de polling | A dor do polling é explícita ([09:00] Marcos), mas a reunião não fixou meta de redução. O PRD acompanha a métrica sem meta; definir com o PM |

## Cobertura

**Linhas por fonte** (critério: pelo menos 70% com `TRANSCRICAO` e pelo menos 5 com `CODIGO`):

| Documento | Linhas | Fonte TRANSCRICAO | Fonte CODIGO |
| --- | --- | --- | --- |
| ADRs (001–008) | 158 | 122 (77%) | 36 |
| RFC | 81 | 75 (93%) | 6 |
| FDD | 102 | 75 (74%) | 27 |
| PRD | 99 | 91 (92%) | 8 |
| **Total** | **440** | **363 (82,5%)** | **77** |

**Cobertura dos itens identificáveis** (critério: pelo menos 80%). Um item é identificável quando o documento indica uma origem para ele: uma fala `[hh:mm] Falante` ou um arquivo do código. Para cada documento, todas as origens distintas citadas no texto foram extraídas por script e comparadas com as linhas deste Tracker para o mesmo documento. Os itens sem origem não entram na conta: são as lacunas e hipóteses listadas acima, rotuladas como tais nos documentos.

| Documento | Origens citadas | Com linha no Tracker |
| --- | --- | --- |
| `docs/PRD.md` | 67 | 67 (100%) |
| `docs/RFC.md` | 62 | 62 (100%) |
| `docs/FDD.md` | 76 | 76 (100%) |
| ADR-001 a ADR-008 | 136 | 136 (100%) |
| **Total** | **341** | **341 (100%)** |

Os itens enumerados também estão cobertos um a um: no PRD, os 18 RF, os 13 RNF, os 8 itens fora de escopo, os 7 riscos e os 7 cenários; no RFC, as 8 alternativas e as 6 questões em aberto; no FDD, os 8 riscos e os 3 códigos `WEBHOOK_*` citados na reunião. Linhas com tipo `SUP` registram uma segunda fala ou um arquivo que sustenta um item já rastreado.
