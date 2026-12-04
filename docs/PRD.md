# PRD: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| **Produto** | Order Management System (OMS), API `order-management-api` |
| **Feature** | Webhooks de saída para notificar mudanças de status de pedido |
| **Responsável de produto** | Marcos (Product Manager) |
| **Responsável técnico** | Larissa (Tech Lead) |
| **Status** | Em revisão |
| **Data** | 03-12-2026 |
| **Origem** | Reunião técnica de quinta-feira, 09:00–09:53 (`TRANSCRICAO.md`). Redação assistida por IA |
| **Documentos relacionados** | [RFC](./RFC.md) · [FDD](./FDD.md) · [ADRs](./adrs/README.md) · [Tracker](./TRACKER.md) |

> `[hh:mm] Nome` indica a origem do item na transcrição. Todo requisito, meta, risco e item de escopo deste PRD tem origem na reunião ou no código; o que a reunião não definiu (como uma meta de redução do polling) aparece como lacuna, não como meta. Detalhes técnicos que dependem de hipóteses estão rotulados no [FDD](./FDD.md).

---

## 1. Resumo e contexto da feature

Clientes B2B do OMS precisam saber quando o status dos seus pedidos muda. Hoje, a única forma é consultar a API repetidamente. Esta feature permite que cada cliente **cadastre um ou mais endereços HTTPS (webhooks)** e escolha **quais mudanças de status quer receber**. A partir daí, o OMS **envia uma notificação assinada em menos de 10 segundos** a cada mudança, com reenvio automático se o cliente estiver fora do ar e com histórico de entregas consultável.

O pedido veio formalmente de três clientes B2B: **Atlas Comercial, MaxDistribuição e Nova Cargo** ([09:00] Marcos). A feature é só de saída: o OMS notifica, e os clientes não enviam nada ([09:02] Marcos). A entrega é por API, sem tela ([09:40] Larissa).

---

## 2. Problema e motivação

**Problema do cliente.** Sem notificação, os clientes fazem polling na consulta de pedidos "de tempos em tempos" para descobrir mudanças. Isso deixa a integração deles **lenta** (a mudança só é percebida na próxima consulta) e **cara** (muitas chamadas sem novidade) ([09:00] Marcos).

**Problema de negócio.** A Atlas Comercial sinalizou que **pode migrar para um concorrente** se a funcionalidade não for entregue até o fim do trimestre ([09:00] Marcos). Mais adiante, citou como prazo o **fim de novembro** ([09:45] Marcos).

**Por que agora.** Há um pedido formal de três clientes, risco concreto de churn de um deles e uma solução técnica que não exige infraestrutura nova ([09:07] Diego), estimada em **três sprints** ([09:47] Larissa).

**Lacuna no produto.** O OMS não tem hoje nenhum mecanismo de notificação externa: não há eventos, filas nem chamadas de saída (`docker-compose.yml`, `src/app.ts`).

---

## 3. Público-alvo e cenários de uso

### Personas

| Persona | Quem é | O que precisa |
| --- | --- | --- |
| **Desenvolvedor de integração do cliente B2B** | Equipe técnica da Atlas, da MaxDistribuição, da Nova Cargo e de futuros clientes | Receber mudanças de status em tempo quase real, de forma confiável e verificável, sem polling |
| **Usuário do OMS que opera para o cliente** | Usuário autenticado (papel `OPERATOR` ou `ADMIN`) que representa o cliente na API ([09:32] Marcos) | Cadastrar e manter os webhooks do cliente e consultar o histórico de entregas |
| **Administrador do OMS** | Usuário com papel `ADMIN` | Reprocessar notificações que falharam de vez, com trilha de auditoria ([09:36] Sofia) |
| **Equipe de segurança** | Sofia (Engenheira de Segurança) | Garantir autenticidade das notificações e controle sobre as secrets ([09:19] Sofia) |

### Cenários de uso

- **C1. Assinar só o que interessa.** Um cliente que só acompanha a expedição cadastra um webhook e escolhe receber apenas `SHIPPED` e `DELIVERED`, o exemplo dado na reunião. Mudanças para outros status não geram notificação ([09:33] Marcos).
- **C2. Notificação em tempo quase real.** Um operador marca um pedido como `SHIPPED`. Em menos de 10 s, o sistema do cliente recebe a notificação com o número do pedido, o status anterior, o novo status e o total ([09:02] Marcos, [09:43] Diego).
- **C3. Cliente em manutenção.** O endpoint de um cliente fica 2 h fora do ar por uma manutenção planejada, como já aconteceu com um cliente do OMS ([09:16] Diego). O OMS reenvia automaticamente com intervalos crescentes, e a notificação chega quando o endpoint volta, sem ação manual ([09:17] Larissa).
- **C4. Notificação duplicada.** O cliente recebe a mesma notificação duas vezes, por exemplo depois de uma resposta perdida. Ele identifica a duplicata pelo identificador do evento e a ignora ([09:25] Diego).
- **C5. Secret vazada.** Um cliente vaza a secret num log da própria aplicação, como já aconteceu ([09:22] Diego). Ele pede uma nova secret pela API, e a antiga continua válida por 24 h enquanto ele atualiza os sistemas ([09:21] Sofia).
- **C6. Falha definitiva e reprocessamento.** Um endpoint fica fora do ar por mais de cerca de 15 h. A notificação vai para a fila de falhas definitivas (dead letter). Quando o cliente avisa que voltou, um administrador a reprocessa, e o OMS registra quem fez isso ([09:18] Diego, [09:36] Sofia).
- **C7. Diagnóstico pelo cliente.** O cliente consulta as últimas 100 entregas do seu webhook, com sucesso ou falha, payload, resposta e tempo de resposta, para depurar a integração ([09:34] Marcos).

---

## 4. Objetivos e métricas de sucesso

| # | Objetivo | Métrica | Meta | Origem |
| --- | --- | --- | --- | --- |
| O1 | Notificar mudanças de status em "tempo real" na percepção do cliente | Latência entre a mudança de status e a primeira tentativa de entrega (p95) | **< 10 s** | [09:02] Marcos |
| O2 | Não perder notificações quando o cliente estiver indisponível | Janela coberta por reenvios automáticos antes de a falha ser considerada definitiva | **≈ 15 h** (backoff de 1 min, 5 min, 30 min, 2 h e 12 h) | [09:17] Diego, [09:17] Marcos |
| O3 | Não perder nenhuma notificação de mudança de status | Mudanças de status com webhook interessado que terminam sem evento | **0** | [09:06] Diego, [09:41] Diego |
| O4 | Atender os clientes que pediram a feature | Clientes solicitantes (Atlas, MaxDistribuição e Nova Cargo) recebendo notificações em produção | **3 de 3** | [09:00] Marcos |
| O5 | Entregar dentro do prazo comercial | Prazo de desenvolvimento, incluindo a revisão de segurança | **3 sprints** | [09:47] Larissa |

**Métricas de acompanhamento (operacionais):**

- taxa de entregas bem-sucedidas na primeira tentativa;
- volume de notificações em falha definitiva por semana;
- número de reprocessamentos manuais;
- volume de chamadas `GET /orders` dos clientes integrados, a dor que motivou a feature ([09:00] Marcos). A reunião não fixou meta de redução, então o PRD não inventa uma: a meta fica a cargo do PM (registrada como lacuna no Tracker).

Elas servem para decidir as questões adiadas, como a notificação por e-mail ("depois que a gente medir o impacto", [09:37] Larissa) e o rate limiting ([09:39] Diego).

---

## 5. Escopo

### Incluso

- Cadastro, edição, remoção e listagem de webhooks por cliente, via API autenticada ([09:31] Marcos, [09:33] Bruno).
- Escolha, por webhook, dos status de pedido que geram notificação ([09:33] Marcos).
- Envio automático de notificação a cada mudança de status de pedido assinada ([09:06] Diego).
- Assinatura de cada notificação com uma secret exclusiva do webhook, gerada pelo OMS ([09:22] Sofia, [09:31] Marcos).
- Rotação de secret pelo cliente, com 24 h de convivência entre a antiga e a nova ([09:21] Sofia).
- Reenvio automático com intervalos crescentes e fila de falhas definitivas ([09:17] Larissa, [09:18] Diego).
- Reprocessamento manual de falhas definitivas por administrador, com auditoria ([09:36] Sofia).
- Histórico das últimas entregas por webhook ([09:34] Marcos).
- Documentação para clientes no portal do desenvolvedor ([09:26] Marcos, [09:40] Marcos).

### Fora de escopo

Itens **explicitamente descartados ou adiados** na reunião:

| Item | Situação | Origem |
| --- | --- | --- |
| **Aviso por e-mail ao cliente** quando o webhook dele falha repetidamente | **Adiado**: "fora de escopo dessa fase. Talvez próxima fase, depois que a gente medir o impacto" | [09:37] Larissa |
| **Dashboard visual** para o cliente ver seus webhooks | **Descartado** nesta fase: "Só endpoints. Painel é projeto separado do time de frontend" | [09:40] Larissa |
| **Rate limiting de envio** por cliente | **Adiado**: "observar e decidir depois" | [09:39] Diego, [09:39] Larissa |
| **Webhooks de entrada** (cliente enviando para o OMS) | **Descartado**: "Só saindo da gente pra eles" | [09:02] Marcos |
| **Envio síncrono** no momento da mudança de status | **Descartado**: travaria a operação de pedidos | [09:04] Bruno, [09:06] Diego |
| **Garantia de entrega exatamente uma vez** e **ordem global** dos eventos | **Descartado**: complexidade desproporcional; clientes nunca pediram ordem global | [09:25] Diego, [09:14] Marcos |
| **Arquivamento** de notificações antigas | **Adiado**: fora do escopo desta feature | [09:08] Diego |
| **Escala para múltiplos processos de envio** | **Adiado**: "problema do futuro" | [09:13] Diego |

---

## 6. Requisitos funcionais

Todos os requisitos abaixo foram fechados na reunião para esta fase. A reunião não priorizou uns sobre os outros, por isso não há coluna de prioridade.

| ID | Requisito | Origem |
| --- | --- | --- |
| RF-01 | O usuário autenticado pode **cadastrar um webhook** para um cliente, informando a URL e a lista de status de interesse | [09:31] Marcos |
| RF-02 | No cadastro, o OMS **gera a secret** do webhook e a devolve ao usuário | [09:31] Marcos |
| RF-03 | O usuário pode **editar** um webhook (URL, status de interesse, ativo/inativo) | [09:33] Bruno |
| RF-04 | O usuário pode **remover** um webhook | [09:33] Bruno |
| RF-05 | O usuário pode **listar** os webhooks de um cliente | [09:33] Bruno |
| RF-06 | O cliente do webhook é informado na requisição, e não deduzido do login do usuário | [09:32] Larissa |
| RF-07 | Cada mudança de status de pedido gera uma notificação para **cada webhook ativo do cliente que assina o novo status**, e nenhuma para os demais | [09:33] Marcos, [09:34] Bruno |
| RF-08 | A notificação contém: identificador do evento, tipo (`order.status_changed`), data e hora, identificador e número do pedido, status anterior e novo, cliente e total, **sem os itens** | [09:43] Diego |
| RF-09 | A notificação reflete o pedido **no momento da mudança**, mesmo que ele mude depois | [09:52] Larissa |
| RF-10 | Cada notificação é **assinada** (HMAC-SHA256) com a secret do webhook, para o cliente validar origem e integridade | [09:20] Sofia, [09:22] Sofia |
| RF-11 | Cada notificação traz o **identificador do evento** (`X-Event-Id`), a **data e hora do envio** (`X-Timestamp`) e `Content-Type: application/json` | [09:44] Diego |
| RF-12 | Cada notificação traz o **identificador do webhook** (`X-Webhook-Id`), para o cliente com vários cadastros saber qual originou o envio | [09:44] Sofia |
| RF-13 | O usuário pode **solicitar uma nova secret**; a anterior continua válida por 24 h | [09:21] Sofia |
| RF-14 | Se a entrega falhar, o OMS **tenta novamente de forma automática**, com backoff de 1 min, 5 min, 30 min, 2 h e 12 h ("5 tentativas", quase 15 h entre a primeira falha e a última tentativa). Se as 5 tentativas incluem o envio inicial é a questão Q6 do RFC | [09:17] Larissa |
| RF-15 | Esgotadas as tentativas, a notificação vai para uma **fila de falhas definitivas** com o conteúdo e o motivo | [09:18] Diego |
| RF-16 | Um **administrador** pode **reprocessar** uma notificação da fila de falhas; usuários sem esse papel não podem | [09:18] Diego, [09:36] Sofia |
| RF-17 | Todo reprocessamento registra **quem** o executou | [09:36] Sofia |
| RF-18 | O usuário pode consultar o **histórico das últimas 100 entregas** de um webhook, com sucesso ou falha, payload, resposta e tempo de resposta | [09:34] Marcos |

---

## 7. Requisitos não funcionais

| ID | Categoria | Requisito | Origem |
| --- | --- | --- | --- |
| RNF-01 | Desempenho | Notificação em menos de 10 s após a mudança de status (p95), com verificação de novos eventos a cada 2 s | [09:02] Marcos, [09:10] Larissa |
| RNF-02 | Disponibilidade e isolamento | A mudança de status de pedidos não pode ficar mais lenta nem falhar por causa de um cliente lento ou fora do ar | [09:04] Bruno |
| RNF-03 | Consistência | Se o status mudou, a notificação existe; se a mudança foi desfeita, a notificação não existe | [09:06] Diego, [09:41] Diego |
| RNF-04 | Confiabilidade | Entrega "pelo menos uma vez": duplicatas são possíveis e identificáveis pelo identificador do evento | [09:24] Diego, [09:26] Larissa |
| RNF-05 | Ordem | Notificações do mesmo pedido saem na ordem das mudanças enquanto houver um único processo de envio; não há ordem global | [09:12] Diego, [09:13] Larissa |
| RNF-06 | Segurança | Somente URLs `https`; cadastro com `http` é recusado | [09:23] Sofia |
| RNF-07 | Segurança | Secret exclusiva por webhook, nunca global | [09:21] Sofia |
| RNF-08 | Segurança | O código de assinatura e geração de secret passa por revisão de segurança de pelo menos 2 dias úteis antes do deploy | [09:46] Sofia |
| RNF-09 | Limites | Tempo máximo de espera pela resposta do cliente: 10 s | [09:42] Diego |
| RNF-10 | Limites | Tamanho máximo da notificação: 64 KB; acima disso, erro em vez de truncar | [09:24] Larissa |
| RNF-11 | Resiliência | O envio roda em processo separado da API; reiniciar a API não interrompe as entregas | [09:11] Diego |
| RNF-12 | Manutenibilidade | Seguir os padrões existentes do projeto (estrutura de módulos, erros com prefixo `WEBHOOK_`, logger, validação), sem infraestrutura ou dependência nova | [09:30] Larissa, [09:07] Diego |
| RNF-13 | Auditoria | Reprocessamentos administrativos ficam registrados com o autor | [09:36] Sofia |

---

## 8. Decisões e trade-offs principais

| Decisão | Trade-off aceito | ADR |
| --- | --- | --- |
| Registrar a notificação na mesma transação da mudança de status (outbox no MySQL), em vez de enviar na hora ou usar uma fila externa | Até ~2 s a mais de latência e uma tabela nova, em troca de nunca perder nem inventar notificação e de não subir infraestrutura ([09:07] Diego) | [ADR-001](./adrs/ADR-001-outbox-no-mysql.md) |
| Processo de envio separado, verificando novos eventos a cada 2 s | Atraso mínimo de até 2 s, aceito explicitamente ([09:10] Larissa); ordem só por pedido e só com um processo | [ADR-002](./adrs/ADR-002-worker-separado-em-polling.md) |
| 5 reenvios em ~15 h e depois fila de falhas com reprocessamento manual | Cliente fora por mais de ~15 h depende de ação do administrador; isso foi aceito pelo produto ([09:17] Marcos) | [ADR-003](./adrs/ADR-003-retry-com-backoff-e-dlq.md) |
| Assinatura HMAC com secret por webhook e rotação com 24 h de convivência | Mais complexidade de gestão de secrets, em troca de limitar o impacto de vazamentos ([09:21] Sofia) | [ADR-004](./adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md) |
| Entrega "pelo menos uma vez" com identificador de evento | O cliente precisa deduplicar ([09:25] Sofia); é o padrão de mercado (Stripe, GitHub) | [ADR-005](./adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| Reuso integral dos padrões do projeto | Menos liberdade de desenho, em troca de prazo e consistência | [ADR-006](./adrs/ADR-006-reuso-dos-padroes-existentes.md) |
| CRUD aberto a qualquer usuário autenticado; reprocessamento só para administrador | Isolamento entre clientes fraco no MVP, com endurecimento depois ([09:37] Sofia) | [ADR-008](./adrs/ADR-008-autenticacao-jwt-e-rbac-nos-endpoints-de-webhook.md) |

Os detalhes da proposta técnica e das alternativas descartadas estão no [RFC](./RFC.md).

---

## 9. Dependências

| Dependência | Tipo | Por que importa | Origem |
| --- | --- | --- | --- |
| Fluxo de mudança de status de pedidos (`src/modules/orders/order.service.ts`) | Interna, sistema | É onde a notificação nasce; a alteração é crítica | [09:40] Bruno |
| Autenticação e papéis existentes (`src/middlewares/auth.middleware.ts`) | Interna, sistema | Protege o CRUD e restringe o reprocessamento a administradores | [09:36] Larissa |
| Banco MySQL existente (`docker-compose.yml`) | Interna, infraestrutura | Guarda configurações, notificações pendentes e falhas; nenhuma infraestrutura nova | [09:07] Diego |
| Revisão de segurança (Sofia) | Interna, pessoas | Pelo menos 2 dias úteis antes do deploy; obrigatória | [09:46] Sofia, [09:49] Sofia |
| Portal do desenvolvedor (Marcos) | Interna, conteúdo | Clientes precisam saber validar a assinatura e deduplicar | [09:26] Marcos |
| Confirmação de prazo com a Atlas (Marcos) | Externa, comercial | Alinhar a entrega de 3 sprints com a expectativa do cliente | [09:47] Marcos |
| Equipes de integração dos clientes | Externa | Precisam expor endpoint `https`, validar a assinatura e deduplicar | [09:23] Sofia, [09:25] Diego |
| Time de frontend | Externa à feature | Um eventual painel visual é um projeto separado, que não bloqueia esta entrega | [09:40] Larissa |

---

## 10. Riscos e mitigação

| # | Risco | Probabilidade | Impacto | Mitigação | Origem |
| --- | --- | --- | --- | --- | --- |
| R1 | **Churn da Atlas** por atraso na entrega | Média | Alto: perda de cliente para concorrente | Escopo enxuto (sem e-mail, dashboard ou rate limiting); estimativa de 3 sprints; confirmação de prazo com o cliente | [09:00] Marcos, [09:47] Marcos |
| R2 | **Cliente não deduplica** notificações repetidas | Média | Médio: processamento duplicado no sistema do cliente | Identificador de evento estável; documentação em destaque no portal | [09:25] Sofia, [09:26] Marcos |
| R3 | **Vazamento de secret** por um cliente | Média (já aconteceu) | Alto: terceiros podem forjar notificações | Secret por webhook; rotação com 24 h de convivência; revisão de segurança | [09:22] Diego, [09:21] Sofia |
| R4 | **Rajadas de notificações** sobrecarregando um cliente (ex.: 50 mudanças em 1 min) | Média | Médio: falhas e reenvios em cadeia | Monitorar e implementar rate limiting se virar problema | [09:38] Diego, [09:39] Larissa |
| R5 | **Isolamento fraco entre clientes** no CRUD | Média | Alto: um usuário pode alterar webhooks de outro cliente | Reprocessamento restrito a administradores; endurecimento planejado | [09:37] Sofia |
| R6 | **Falhas definitivas sem aviso** ao cliente | Média | Médio: o cliente só percebe pela falta de notificações | Histórico de entregas consultável; e-mail avaliado na próxima fase com base em métricas | [09:34] Marcos, [09:37] Larissa |
| R7 | **Notificações fora de ordem** se o envio for escalado | Baixa nesta fase | Médio: o cliente vê status em ordem trocada | Manter um único processo de envio; tratar a escala como questão em aberto | [09:12] Diego, [09:13] Larissa |

---

## 11. Critérios de aceitação

A feature é considerada pronta para produção quando:

- [ ] Um usuário autenticado consegue cadastrar, editar, listar e remover webhooks de um cliente, e recebe a secret no cadastro (RF-01 a RF-05).
- [ ] Uma mudança de status assinada por um webhook gera uma notificação recebida pelo endpoint do cliente em menos de 10 s (p95), com todos os campos do RF-08 e sem os itens do pedido.
- [ ] Uma mudança de status **não** assinada não gera notificação (RF-07).
- [ ] Toda notificação traz `X-Event-Id`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type`, e o `X-Event-Id` se repete nas novas tentativas do mesmo evento (RF-11, RF-12, RNF-04).
- [ ] A assinatura de toda notificação é validada pelo cliente com a secret do webhook (RF-10), inclusive durante as 24 h após uma rotação (RF-13).
- [ ] Um endpoint indisponível recebe os reenvios nos intervalos definidos, e a notificação vai para a fila de falhas depois da última tentativa (RF-14, RF-15).
- [ ] Apenas administradores conseguem reprocessar; o reprocessamento registra o autor (RF-16, RF-17).
- [ ] O histórico mostra as últimas 100 entregas de um webhook com resultado, payload, resposta e tempo (RF-18).
- [ ] O cadastro com URL `http` é recusado com erro de validação (RNF-06).
- [ ] A mudança de status de pedidos continua funcionando normalmente com um endpoint de cliente fora do ar (RNF-02).
- [ ] A revisão de segurança foi concluída e aprovada (RNF-08).
- [ ] A documentação para clientes está publicada no portal (seção 5, Incluso).
- [ ] As três empresas solicitantes estão recebendo notificações em produção (O4).

Os critérios técnicos detalhados estão na seção 9 do [FDD](./FDD.md).

---

## 12. Estratégia de testes e validação

| Nível | O que valida | Como | Origem |
| --- | --- | --- | --- |
| **Testes de integração automatizados** | CRUD, filtro por status, geração da notificação na mudança de status, desfazer a mudança quando a notificação não pode ser registrada, permissões | Mesmo padrão dos testes atuais: Vitest + Supertest contra MySQL real (`tests/orders.test.ts`, `vitest.config.ts`) | Código |
| **Testes ponta a ponta** | Mudança de status até a entrega no endpoint do cliente; assinatura; reenvios e fila de falhas com intervalos reduzidos para teste | Endpoint de teste local recebendo as notificações; previstos na estimativa da Larissa como "integração no order.service e testes ponta a ponta" | [09:46] Larissa |
| **Regressão** | Fluxos atuais de pedidos, estoque e auditoria sem mudança de comportamento | Suíte existente (`tests/auth.test.ts`, `tests/orders.test.ts`) passando sem alterações | Código |
| **Revisão de segurança** | HMAC, geração e armazenamento de secret, rotação | Revisão manual pela Sofia, de pelo menos 2 dias úteis, antes do deploy | [09:46] Sofia |
| **Revisão de design** | Coerência entre RFC, FDD e implementação | Sessão com Bruno e Diego antes de começar a codar | [09:50] Larissa |
| **Validação das metas em produção** | O1 (latência < 10 s), O2 e O3 (falhas definitivas e eventos perdidos), O4 (clientes integrados) e o volume de polling | Acompanhamento das métricas de latência, entregas e falhas definidas no FDD (seção 7) | [09:02] Marcos |
