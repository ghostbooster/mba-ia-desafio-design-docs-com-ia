# Da Reunião ao Documento: Design Docs Gerados por IA

Entrega do desafio do módulo **Design Docs com IA**: um pacote de design docs para o *Sistema de Webhooks de Notificação de Pedidos*, produzido com IA a partir de `TRANSCRICAO.md` e do código do OMS. Repositório base e enunciado original: [devfullcycle/mba-ia-desafio-design-docs-com-ia](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia).

## Sobre o desafio

Uma empresa que opera um Order Management System (Node.js, TypeScript, Express, Prisma e MySQL) decidiu, numa call de 55 minutos, construir webhooks de saída para avisar clientes B2B quando o status de um pedido muda. Nada foi registrado além da transcrição. A tarefa é transformar essa transcrição e o código existente num pacote de documentação (PRD, RFC, FDD, 5 a 8 ADRs e um Tracker de rastreabilidade) acionável o bastante para o time começar a implementar, sem alterar uma linha de código da aplicação.

O desafio não é gerar texto com IA, e sim conduzi-la. Cada documento responde a uma pergunta diferente (por que e o quê, como propomos, por que decidimos assim, como construir, de onde veio cada coisa), toda afirmação precisa de origem na transcrição ou no código, e o que a reunião descartou ou adiou não pode virar requisito. Por isso o trabalho combinou agentes e prompts dirigidos com verificações automáticas por script e revisão crítica a cada etapa.

## Ferramentas de IA utilizadas

| Ferramenta | Papel |
| --- | --- |
| **Claude Code** (CLI, modelo Claude Opus) | Orquestração: leitura do código e da transcrição, execução do agente de análise, escrita dos artefatos e checagem de evidências (`git log`, `grep`, contagem de arquivos). |
| **Agente customizado `adr-analyzer`** ([`.claude/agents/adr-analyzer.md`](.claude/agents/adr-analyzer.md)) | Prompt de sistema especializado em mapear o codebase (Fase 1) e identificar ADRs potenciais com régua de pontuação (Fase 2). |
| **Agente customizado `adr-generator`** ([`.claude/agents/adr-generator.md`](.claude/agents/adr-generator.md)) | Prompt de sistema que transforma ADRs potenciais em ADRs formais no formato MADR (Fase 3), com regras de concisão e marcação explícita de lacunas. |
| **Agente customizado `adr-linker`** ([`.claude/agents/adr-linker.md`](.claude/agents/adr-linker.md)) | Prompt de sistema que detecta relacionamentos entre ADRs (dependência, relacionado, substituição, alteração) e grava links clicáveis e bidirecionais nos cabeçalhos. |

## Workflow adotado

A ordem seguiu a sugerida no enunciado: decisões primeiro, PRD por último, Tracker em paralelo e revisão final contra a checklist.

| # | Etapa | Ferramenta | Saída |
| --- | --- | --- | --- |
| 1 | Contextualização: mapear o código e as decisões arquiteturais que já existem | Agente `adr-analyzer` | Mapa do codebase e 5 ADRs potenciais (intermediários, absorvidos pelos ADRs e removidos na limpeza) |
| 2 | ADRs das decisões da reunião + 2 ADRs de base do código | Agente `adr-generator`, uma invocação por ADR | `docs/adrs/ADR-001` a `ADR-008`, linhas do Tracker |
| 3 | Ligação entre os ADRs | Agente `adr-linker` | Links tipados nos cabeçalhos e grafo em `docs/adrs/README.md` |
| 4 | RFC | Claude Code, prompt do curso adaptado | `docs/RFC.md`, linhas do Tracker |
| 5 | FDD | Prompt de entrevista do curso, respondido contra as fontes | `docs/FDD.md`, linhas do Tracker |
| 6 | PRD | Claude Code, prompt do curso adaptado | `docs/PRD.md`, linhas do Tracker |
| 7 | Limpeza e verificação contra as Dicas Finais | Scripts + revisão semântica do Tracker | Correções, remoção dos artefatos intermediários |
| 8 | Revisão contra o enunciado completo | Checklist de critérios de aceite, item a item | Este README reestruturado e os ajustes da Etapa 8 |

Como a interação com a IA foi organizada:

- **Um documento por vez, sempre no mesmo ciclo**: prompt dirigido → geração → verificação automática → revisão crítica → ajuste. A verificação automática confere se as falas citadas existem na transcrição, se os arquivos citados existem e se a contagem do checklist bate.
- **Fontes primárias sempre no contexto** (transcrição e código). A partir do RFC, os documentos já fechados também entraram como insumo, para que cada novo documento **referencie** em vez de repetir.
- **Regra anti-invenção em todos os prompts**: o que não tem origem vira `[A DEFINIR]` (ADRs), `[Hipótese]` (FDD) ou lacuna no Tracker, nunca fato.
- **Decisões que não cabiam à IA foram levadas ao autor**, por exemplo como encaixar os 5 ADRs do código e as 6 decisões da reunião no limite de 8 ADRs.
- **Tracker preenchido junto com cada documento**, não no fim. O README foi atualizado ao final de cada etapa.

## Prompts customizados

Cada etapa usou um prompt próprio, todos registrados no [registro detalhado](#registro-detalhado-por-etapa). Os três mais relevantes:

**P1. Geração de ADR com o agente `adr-generator`** (Etapa 2). Adaptado do agente do curso, com a transcrição como contexto e regra anti-invenção:

```text
Use o agente adr-generator.
Entrada: docs/adrs/potential-adrs/must-document/DATA/mysql-8-como-banco-relacional-principal.md
        + docs/adrs/potential-adrs/must-document/DATA/prisma-orm-com-migrations-e-transacoes-interativas.md
--context-dir=TRANSCRICAO.md --language=pt-BR --output-dir=docs/adrs

Gere UM ADR MADR com as 7 seções (Contexto e Problema, Fatores de Decisão, Alternativas
Consideradas, Decisão, Prós e Contras, Consequências, Referências), no máximo 3 alternativas,
no máximo 5 referências arquivo:linha e nenhum bloco de código.
Toda afirmação deve citar [hh:mm] Falante da transcrição ou um arquivo do repositório;
o que nenhum dos dois responder vira [A DEFINIR: ...], nunca um texto inventado.
Nas Consequências, separe Positivas, Negativas e o Trade-off explícito.
```

**P2. FDD a partir do prompt de entrevista do curso** (Etapa 5). A entrevista foi respondida contra as fontes em vez de contra uma pessoa:

```text
Use o "Prompt para geração de FDD" do curso, mas em vez de me entrevistar, responda cada uma
das 10 etapas da entrevista consultando TRANSCRICAO.md, docs/RFC.md, docs/adrs/ADR-*.md e o
código em src/ e prisma/. Saída: docs/FDD.md, exatamente no "Esqueleto de FDD", em português.

Regras:
- Detalhe que a reunião não fechou vira **[Hipótese]** explícita, nunca fato.
- Cite [hh:mm] Falante ou o caminho do arquivo em cada item com origem.
- Contratos: endpoints HTTP sob /api/v1 com exemplo de request e response em JSON, status codes
  e semântica de headers; inclua o contrato de saída para o cliente e a função publishWebhookEvent.
- Matriz de erros com prefixo WEBHOOK_, indicando a classe base real de src/shared/errors.
- Acrescente a seção "11. Integração com o sistema existente", com pelo menos 4 arquivos reais
  e o que muda em cada um. Arquivos a criar devem ser marcados como (novo).
- Não use travessão "—".
```

**P3. Verificação contra alucinação** (Etapa 7). Usa o Tracker para checar o conteúdo de cada linha, não só a existência do timestamp:

```text
Pense com cuidado sobre as Dicas Finais do enunciado e aplique cada uma ao pacote inteiro:
- Tracker contra alucinação: para cada linha do PRD e do FDD, confira se a fala citada diz de
  fato o que o documento afirma (não basta o timestamp existir). Sem origem: ajuste ou remova.
- O que NÃO entra: nenhuma ideia descartada ou adiada na reunião pode aparecer como requisito.
- Código intocado: confirme que src/, prisma/, tests/ e configs não mudaram.
Depois, verifique a estrutura do repositório contra a "Estrutura obrigatória do entregável",
remova os arquivos de docs/adrs/potential-adrs/ e docs/adrs/reports/ sem deixar link quebrado,
e documente esta etapa no README.
```

| Prompt | Etapa |
| --- | --- |
| Mapeamento do codebase e identificação de ADRs potenciais (`adr-analyzer`) | 1 |
| Geração dos ADRs (`adr-generator`), P1 | 2 |
| Ligação entre ADRs (`adr-linker`) | 3 |
| Geração do RFC | 4 |
| FDD por entrevista, P2 | 5 |
| Geração do PRD | 6 |
| Verificação contra as Dicas Finais, P3 | 7 |
| Revisão contra o enunciado completo | 8 |

## Iterações e ajustes

Foram **5 ciclos principais** de geração, revisão crítica e ajuste até o resultado final. Os detalhes de cada ciclo estão na seção "Iterações e ajustes" de cada etapa.

| Ciclo | Etapas | O que a IA entregou de errado ou superficial | Ajuste |
| --- | --- | --- | --- |
| 1 | 1–2 | Os 5 ADRs potenciais tratavam só do código existente e não cobriam as decisões da reunião; a soma (5 + 6) passava do limite de 8. Contagem de arquivos errada no `mapping.md` (51 em vez de 65) e referências `package.json:9`/`:37` apontando para linhas erradas | Combinação em 8 ADRs (6 da reunião + 2 de base), decidida com o autor; contagens e linhas corrigidas por script |
| 2 | 3 | A regra temporal do `adr-linker` impedia dependências entre ADRs de mesma data; o diagrama ASCII de dependências ficou ilegível | Ordem pelo timestamp de fechamento de cada decisão na reunião; grafo em Mermaid |
| 3 | 4–5 | O FDD usava `NotFoundError` e `ValidationError` para códigos `WEBHOOK_*`, mas essas classes fixam o código; havia conflito entre "validação no schema Zod" ([09:23]) e `WEBHOOK_INVALID_URL` ([09:28]); a remoção de webhook dizia "marca como FAILED" e o modelo fazia cascade; arquivos novos citados como se existissem | Matriz com a classe base real de cada código; schema Zod avaliado no serviço; cascade unificado; arquivos marcados *(novo)* |
| 4 | 6–7 | A revisão semântica do Tracker achou 12 problemas: meta de 50% e piloto inventados no PRD, clientes reais em cenários genéricos, prioridade Must/Should sem origem, "5 reenvios" afirmado como fato, rotas do FDD apresentadas como ditas na reunião, entre outros; o FDD ainda tinha "exatamente 1 evento" e um "painel" de observabilidade, que esbarravam em itens descartados | Itens sem origem removidos ou rotulados; texto devolvido às palavras da reunião; IDs do Tracker alinhados 1:1 com os RF |
| 5 | 8 | Revisão contra o enunciado completo: README sem as seções obrigatórias; "Status" como campo, não como seção, nos ADRs; 4 ADRs com cobertura de Tracker abaixo de 80%; RFC acima de 4 páginas e com detalhe de FDD | README reestruturado; seção Status em cada ADR; 48 linhas de Tracker; RFC condensado (detalhes na Etapa 8) |

## Como navegar a entrega

```
.
├── README.md                         # este arquivo: processo de produção
├── TRANSCRICAO.md                    # fonte primária (inalterada)
├── docs/
│   ├── PRD.md                        # por que e o quê (produto)
│   ├── RFC.md                        # proposta técnica para revisão (arquitetura)
│   ├── FDD.md                        # como construir (implementação)
│   ├── TRACKER.md                    # origem de cada item + lacunas e hipóteses
│   └── adrs/
│       ├── README.md                 # índice dos ADRs + grafo de relacionamentos
│       └── ADR-001 … ADR-008         # uma decisão por arquivo
├── .claude/agents/                   # adr-analyzer, adr-generator, adr-linker
└── src/ prisma/ tests/ …             # aplicação (inalterada)
```

**Ordem sugerida de leitura**:

1. [`docs/PRD.md`](docs/PRD.md): o problema, para quem, metas e o que fica fora.
2. [`docs/RFC.md`](docs/RFC.md): a proposta em uma visão de arquitetura, alternativas descartadas e questões em aberto.
3. [`docs/adrs/README.md`](docs/adrs/README.md) e os ADRs na ordem da cadeia de dependências: ADR-007 → ADR-001 → ADR-002 → ADR-003 → ADR-005, depois ADR-004, ADR-006 e ADR-008.
4. [`docs/FDD.md`](docs/FDD.md): fluxos, contratos, erros, observabilidade e, na seção 11, a integração arquivo por arquivo com o código.
5. [`docs/TRACKER.md`](docs/TRACKER.md): de onde veio cada item. A seção "Lacunas sem origem identificável" lista o que depende de decisão humana.

---

## Registro detalhado por etapa

### Etapa 1 — Análise arquitetural do codebase com o agente `adr-analyzer` (2026-12-03)

**Objetivo**: antes de escrever os ADRs da feature de webhooks, entender as decisões arquiteturais **já existentes** no OMS, para que os documentos da feature se apoiem em fatos do código (e não em suposições da IA).

**1. Instalação do agente.** A definição do agente foi salva em `.claude/agents/adr-analyzer.md`. Ela define duas fases e uma régua objetiva para filtrar o que é ou não decisão arquitetural:

- **Step 0 (identificação positiva)**: infraestrutura, framework principal, ORM e protocolo de API viram ADR automaticamente (base 75); infraestrutura crítica de domínio (ex.: autenticação) entra com base 70.
- **Red Flags** (só para o que não é Step 0): modelagem de domínio, workflow de negócio, valor de configuração, implementação trivial e granularidade excessiva desqualificam ou consolidam o candidato.
- **Regra dos 3 E's**: Estrutural, Evidente, Estável.
- **Score** (Escopo + Custo de mudança + Conhecimento do time, 0–25 cada): ≥ 100 → `must-document/`; 75–99 → `consider/`; < 75 → descartado.

**2. Fase 1 — Mapeamento.** Invocação equivalente:

```text
Use o agente adr-analyzer — Fase 1 (mapeamento do codebase).
--project-dir=. --context-dir=TRANSCRICAO.md --output-dir=docs/adrs

Mapeie src/, prisma/, tests/ e os arquivos de configuração da raiz em módulos lógicos com IDs.
Use TRANSCRICAO.md como contexto: cruze cada componente citado na reunião
(changeStatus, AppError, requireRole, Pino, error middleware, src/server.ts) com o código real
e registre discrepâncias entre o que foi dito e o que existe.
Não altere nada em src/, prisma/ ou tests/.
```

Resultado: `docs/adrs/mapping.md` (removido na limpeza final) com visão geral, stack, notas de contexto e 7 módulos — **CORE**, **AUTH**, **ORDERS**, **CATALOG**, **DATA**, **SHARED**, **TEST**. O cruzamento com a transcrição encontrou três discrepâncias que valem para todo o restante do pacote:

1. **[09:32] Marcos** diz que "a gente tem usuários que representam o cliente", mas o modelo `User` em `prisma/schema.prisma` **não tem relação com `Customer`**. Isso confirma a decisão de [09:32] Larissa de receber o `customer_id` no body ou no path, e não do JWT.
2. **[09:04] Bruno** diz que a transação de status "decrementa stock_quantity". No código o débito só acontece em `PENDING → PAID`, e há reposição em cancelamentos (`src/modules/orders/order.status.ts`).
3. **[09:51] Larissa**: "Tudo é uuid". Vale para todas as entidades, menos `OrderNumberSequence` (id inteiro de linha única).

**3. Fase 2 — Identificação de ADRs potenciais.** Invocação equivalente:

```text
Use o agente adr-analyzer — Fase 2.
Módulos: CORE AUTH ORDERS CATALOG DATA SHARED TEST
--output-dir=docs/adrs

Para cada candidato aplique, nesta ordem: Step 0 → Red Flags → 3 E's → score.
Use git log em cada arquivo-chave para datar a decisão.
Cada ADR potencial deve citar arquivo + linhas + trecho de código como evidência e,
quando houver, o timestamp e o falante da TRANSCRICAO.md que dependem da decisão.
Registre também os candidatos descartados ou consolidados, com o motivo.
```

Resultado: `docs/adrs/potential-adrs-index.md` (removido na limpeza final) com **5 ADRs potenciais de alta prioridade** e nenhum de média. Os arquivos individuais foram removidos na Etapa 7 (limpeza); o índice preserva título, score e em qual ADR formal cada um virou:

| ADR potencial | Módulo | Score |
| --- | --- | --- |
| MySQL 8 como banco relacional principal | DATA | 150 |
| Prisma ORM com migrations e transações interativas | DATA | 145 |
| Express 4 com arquitetura modular em camadas | CORE | 145 |
| API REST/JSON versionada com contrato de erro padronizado | CORE | 140 |
| Autenticação JWT stateless com RBAC por papel | AUTH | 130 |

**4. Ajustes feitos durante a etapa** (revisão crítica da saída):

- **Consolidação em vez de descarte.** Pela régua do agente, decisões fora do Step 0 chegam no máximo a 75 pontos. Por isso, padrões que importam muito para a feature de webhooks seriam descartados se avaliados sozinhos: hierarquia `AppError` com códigos de erro, error middleware, validação Zod, layout de módulos com DI manual e transação interativa do `changeStatus`. Em vez de inflar a pontuação, apliquei a Red Flag 5 (granularidade) e consolidei cada um no ADR estrutural do qual ele faz parte (API REST, Express e Prisma). Assim eles continuam documentados e com evidência.
- **Contagem de arquivos corrigida.** A primeira versão do `mapping.md` dizia "51 arquivos versionados, ~2.050 linhas". A conferência com `git ls-files | wc -l` mostrou 65 arquivos e ~2.700 linhas em `src/`, `prisma/` e `tests/`, e o texto foi corrigido.
- **Git com pouco contexto.** Todo o código chegou no commit inicial (`7ef4317`, 2026-06-24) e não teve alterações depois, então o histórico não explica o "porquê" das decisões. Por isso o contexto de motivação de cada ADR potencial vem de falas da transcrição com timestamp, e não de mensagens de commit.
- **Escopo do agente separado do escopo da feature.** O `adr-analyzer` documenta decisões do código **existente**. As 6 decisões da reunião (Outbox, retry/DLQ, HMAC, at-least-once, worker em polling, reuso de padrões) **não** foram geradas como ADRs potenciais aqui, porque ainda não existem no código. Elas serão os ADRs formais `docs/adrs/ADR-NNN-*.md`, que vão referenciar os ADRs potenciais acima como contexto.

**Artefatos desta etapa**:

```
.claude/agents/adr-analyzer.md           # definição do agente (prompt customizado)
docs/adrs/mapping.md                     # Fase 1 — mapa do codebase + notas de contexto (removido na limpeza final)
docs/adrs/potential-adrs-index.md        # Fase 2 — índice, scores e descartes (removido na limpeza final)
docs/adrs/potential-adrs/done/*.md       # 5 ADRs potenciais (removidos na Etapa 7, conteúdo absorvido pelos ADRs formais)
```

### Etapa 2 — Geração dos ADRs formais com o agente `adr-generator` e Tracker (2026-12-03)

**Objetivo**: produzir os 8 ADRs do pacote em `docs/adrs/`, cobrindo as 6 decisões principais da reunião, e registrar no `docs/TRACKER.md` a origem de cada item.

**1. Decisão de escopo (com o usuário).** Os 5 ADRs potenciais da Etapa 1 tratam do código existente, mas o desafio exige que os ADRs cubram as decisões da reunião, num total de 5 a 8. Gerar os 5 ADRs do código e mais 6 da reunião daria 11, acima do limite. A opção aprovada foi **combinar em 8**:

- **6 ADRs para as decisões da reunião** (ADR-001 a ADR-006). Os ADRs potenciais do módulo CORE entram como contexto do ADR-006.
- **2 ADRs de base do código** (ADR-007 e ADR-008), fundindo os ADRs potenciais de DATA e de AUTH, dos quais as decisões da feature dependem.

**2. Invocação** (uma por ADR, como o agente prevê, todas com a transcrição como contexto estratégico):

```text
Use o agente adr-generator.
Entrada: docs/adrs/potential-adrs/must-document/DATA/mysql-8-como-banco-relacional-principal.md
        + docs/adrs/potential-adrs/must-document/DATA/prisma-orm-com-migrations-e-transacoes-interativas.md
--context-dir=TRANSCRICAO.md --language=pt-BR --output-dir=docs/adrs

Gere UM ADR MADR com as 7 seções (Contexto e Problema, Fatores de Decisão, Alternativas
Consideradas, Decisão, Prós e Contras, Consequências, Referências), no máximo 3 alternativas,
no máximo 5 referências arquivo:linha e nenhum bloco de código.
Toda afirmação deve citar [hh:mm] Falante da transcrição ou um arquivo do repositório;
o que nenhum dos dois responder vira [A DEFINIR: ...], nunca um texto inventado.
Nas Consequências, separe Positivas, Negativas e o Trade-off explícito.
```

Para os ADRs da reunião (001 a 006), o insumo principal foi o trecho da transcrição de cada decisão, e os ADRs potenciais entraram como evidência de código. O prompt foi o mesmo, trocando a entrada por, por exemplo: `Decisão: Padrão Outbox no MySQL — trechos [09:03]–[09:08], [09:33]–[09:34], [09:40]–[09:41], [09:51]–[09:52]`.

**3. ADRs gerados**:

| ADR | Decisão | Origem | Lacunas `[A DEFINIR]` |
| --- | --- | --- | --- |
| [ADR-001](docs/adrs/ADR-001-outbox-no-mysql.md) | Padrão Outbox no MySQL | Reunião + DATA | 0 |
| [ADR-002](docs/adrs/ADR-002-worker-separado-em-polling.md) | Worker em processo separado, polling de 2 s | Reunião | 0 |
| [ADR-003](docs/adrs/ADR-003-retry-com-backoff-e-dlq.md) | Retry 1m/5m/30m/2h/12h + DLQ em tabela separada | Reunião | 1 |
| [ADR-004](docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md) | HMAC-SHA256, secret por endpoint, rotação com 24 h de convivência | Reunião | 0 |
| [ADR-005](docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) | At-least-once com `X-Event-Id` | Reunião | 0 |
| [ADR-006](docs/adrs/ADR-006-reuso-dos-padroes-existentes.md) | Reuso dos padrões existentes do projeto | Reunião + CORE (2 potenciais) | 0 |
| [ADR-007](docs/adrs/ADR-007-mysql-e-prisma-como-base-de-persistencia.md) | MySQL 8 + Prisma com transações interativas | DATA (2 potenciais) | 3 |
| [ADR-008](docs/adrs/ADR-008-autenticacao-jwt-e-rbac-nos-endpoints-de-webhook.md) | JWT stateless + RBAC aplicados aos endpoints de webhook | AUTH + reunião | 1 |

Depois da geração, os 5 ADRs potenciais foram arquivados em `docs/adrs/potential-adrs/done/`, como o agente determina (e depois removidos na Etapa 7), e o `potential-adrs-index.md` registrava em qual ADR formal cada um virou.

**4. Tracker.** O [`docs/TRACKER.md`](docs/TRACKER.md) tem **123 linhas** para os 8 ADRs: **98 (79%) com fonte `TRANSCRICAO`** no formato `[hh:mm] Falante` e **25 com fonte `CODIGO`**. As 5 lacunas `[A DEFINIR]` ficaram fora da tabela, numa seção própria, justamente por não terem origem. A conferência foi automática, com script:

```bash
# todo [hh:mm] Falante citado nos ADRs e no Tracker existe na transcrição?
grep -oh '\[[0-9][0-9]:[0-9][0-9]\] [A-Z][a-z]*' docs/adrs/ADR-*.md | sort -u |
  while read ts name; do grep -qF "$ts $name:" TRANSCRICAO.md || echo "NÃO ENCONTRADO: $ts $name"; done
# todo arquivo:linha referenciado existe e aponta para o trecho certo?
grep -oh '`[a-z][^`]*:[0-9]\+`' docs/adrs/ADR-*.md | tr -d '`' | sort -u |
  while IFS=: read p l; do echo "$p:$l -> $(sed -n "${l}p" "$p")"; done
```

**5. Iterações e ajustes desta etapa**:

- **Referências de linha erradas.** A primeira versão apontava `package.json:9` para os scripts e `package.json:37` para a biblioteca `uuid`. O script de conferência mostrou que essas linhas continham `},` e `@types/express`, e as referências foram corrigidas para as linhas 10 e 32.
- **Ambiguidade encontrada na transcrição.** Ao detalhar o ADR-003, a revisão notou que "5 tentativas" convive com **5 intervalos** de backoff (1m/5m/30m/2h/12h, [09:17] Diego). Isso sugere 1 envio inicial mais 5 retentativas, mas a reunião não fecha esse ponto. Em vez de escolher uma interpretação, o ponto virou `[A DEFINIR]` e uma linha de "Questão em Aberto" no Tracker.
- **Desvios conscientes das regras do `adr-generator`**, porque o enunciado do desafio prevalece sobre elas:
  - **Pasta de saída:** os ADRs foram salvos direto em `docs/adrs/ADR-NNN-*.md`, e não em `generated/{MODULE}/`.
  - **Títulos de seção:** a seção 3 se chama "Alternativas Consideradas" e a 4 "Decisão", que são os nomes exigidos pelo desafio.
  - **Termos do contrato:** headers como `X-Event-Id`, `X-Signature` e o prefixo `WEBHOOK_` aparecem no texto porque são a própria decisão.
  - **Tamanho:** os ADRs têm de 75 a 90 linhas, abaixo da faixa de 100 a 250 do agente, porque as regras de concisão (contexto de até 300 palavras, até 4 bullets por opção) já limitam o tamanho e não fazia sentido encher o texto.
- **Datas.** A transcrição só diz "quinta-feira", sem data. Os ADRs da reunião (001 a 006) usam a data de registro (03-12-2026), e os ADRs de base (007 e 008) usam a data de introdução no git (24-06-2026).
- **Discrepância levada para os ADRs.** A fala "a gente tem usuários que representam o cliente" ([09:32] Marcos) não tem suporte no schema, e isso ficou registrado como risco no ADR-008.

### Etapa 3 — Ligação entre os ADRs com o agente `adr-linker` (2026-12-03)

**Objetivo**: trocar a linha "ADRs Relacionados" (texto solto, sem tipo e sem link) por um grafo de relacionamentos **tipado, clicável e bidirecional**, para que quem lê um ADR navegue até as decisões das quais ele depende e até as que dependem dele.

**1. Invocação**:

```text
Use o agente adr-linker.
--adrs-path=docs/adrs --output-dir=docs/adrs/reports

Analise os 8 ADRs e altere SOMENTE os cabeçalhos (nenhuma seção de conteúdo).
Trate a linha "ADRs Relacionados" de cada ADR como relação manual: preserve todas,
converta em links clicáveis e classifique cada par em Depende de / Usado por ou Relacionado a.
Só crie "Depende de" quando o ADR citar a outra decisão explicitamente em Contexto ou Decisão
e falharia sem ela. ADR-007 (persistência) é fundacional: só vira dependência com confiança > 0,85.
Use rótulos em pt-BR, valide destino, reciprocidade e ciclos, e gere os relatórios.
```

**2. Resultado**: 15 relacionamentos e 30 links, com 0 quebrados, 0 não recíprocos e 0 ciclos.

| Tipo | Relacionamentos |
| --- | --- |
| Depende de ↔ Usado por | 8: 001→007, 002→001, 002→007, 003→001, 003→002, 003→008, 005→001, 005→003 |
| Relacionado a | 7: 002↔005, 002↔006, 004↔005, 004↔006, 004↔008, 006↔007, 006↔008 |
| Substitui / Altera | 0, porque não há evolução de tecnologia e o git não tem nenhum commit de deprecação |

A cadeia principal fica explícita na navegação: **ADR-007 → ADR-001 → ADR-002 → ADR-003 → ADR-005** (persistência → outbox → worker → retry/DLQ → garantia de entrega). Há um diagrama Mermaid em [`docs/adrs/README.md`](docs/adrs/README.md).

Artefatos gerados: `docs/adrs/reports/adr-link-report-2026-12-03-21-22.md` (relacionamentos, evidências e confiança) e `docs/adrs/reports/adr-link-validation-2026-12-03-21-22.md` (validação). Ambos foram removidos na Etapa 7; o resultado deles permanece nos cabeçalhos dos ADRs e no grafo de [`docs/adrs/README.md`](docs/adrs/README.md).

**3. Iterações e ajustes desta etapa**:

- **Ordem temporal dentro da reunião.** A regra do agente exige que o ADR dependente seja *posterior* ao ADR de que depende, mas os ADRs 001 a 006 têm a mesma data. Aplicada ao pé da letra, a regra não permitiria nenhuma dependência entre eles. A solução foi ordenar pelo **timestamp de fechamento de cada decisão** na transcrição (Outbox [09:08] → Worker [09:10] → Retry [09:17] → HMAC [09:22] → At-least-once [09:26] → Reuso [09:30]). Essa ordem bate com a cadeia de dependências encontrada.
- **ADR fundacional.** O ADR-007 tem "base" no título e cai na regra de exclusão. Ele só virou dependência do ADR-001 e do ADR-002 porque os dois o citam explicitamente na justificativa: a outbox exige a mesma transação e o polling existe porque o MySQL não notifica processos. Para o ADR-006 ele ficou só como "Relacionado a".
- **Uma relação detectada além das manuais.** ADR-004 ↔ ADR-008: o ADR-004 contrasta, no Contexto, o segredo por endpoint com o segredo global do JWT. Os candidatos fracos foram rejeitados e estão listados no relatório (ex.: ADR-006 ↔ ADR-001, citado só em Prós e Contras).
- **Aviso aceito.** O ADR-006 ficou com 4 links "Relacionado a", acima do limite de 3, porque todos vêm de relações manuais e a reciprocidade é obrigatória. Isso é coerente com o papel transversal da decisão de reuso e ficou registrado no relatório para revisão.
- **Desvios do prompt original**:
  - **Caminho:** os ADRs foram lidos de `docs/adrs/`, e não de `generated/`.
  - **Rótulos em pt-BR:** *Depends on* virou "Depende de", *Used by* virou "Usado por" e *Related to* virou "Relacionado a", acompanhando a língua dos ADRs.
- **O Tracker não mudou**, porque os links são navegação entre documentos e não introduzem requisito, decisão ou restrição nova.

### Etapa 4 — RFC da feature (2026-12-03)

**Objetivo**: consolidar a proposta técnica em [`docs/RFC.md`](docs/RFC.md), um documento de **arquitetura** submetido à equipe para revisão. Os ADRs já fechados formam o esqueleto, e o detalhamento de implementação fica para o FDD.

**1. Prompt utilizado**:

```text
Gere docs/RFC.md para a feature de Webhooks de Notificação de Pedidos, como documento
submetido à equipe para revisão. Fontes: TRANSCRICAO.md, os 8 ADRs de docs/adrs/ e o código.

Seções obrigatórias, com estes títulos: Metadados (autor, status, data, revisores = participantes
da reunião), Resumo executivo (TL;DR), Contexto e problema, Proposta técnica, Alternativas
consideradas, Questões em aberto, Impacto e riscos, Decisões relacionadas (links para os ADRs).

Regras:
- Nível de ARQUITETURA, de 2 a 4 páginas. Sem contratos HTTP, payload de exemplo, matriz de
  erros ou schema de tabela: isso vai para o FDD. Cada componente da proposta remete ao seu ADR.
- Alternativas: só as que foram colocadas na mesa e DESCARTADAS na reunião, cada uma com o
  trade-off que motivou o descarte e o [hh:mm] Falante.
- Questões em aberto: só pontos NÃO decididos ou ADIADOS na reunião. Não transforme item
  descartado (ex.: dashboard) em questão aberta, porque ele é não-objetivo.
- Toda afirmação cita [hh:mm] Falante ou um arquivo do repositório. Nada inventado.
```

**2. Resultado**: um RFC de cerca de 2.500 palavras (no limite das 4 páginas):

- **Proposta técnica** em 8 componentes, com um diagrama de fluxo em Mermaid; cada componente remete ao seu ADR.
- **8 alternativas descartadas**, cada uma com o trade-off e a fala de origem: síncrono, Redis Streams, trigger, worker no processo da API, retry indefinido ou 3 tentativas, secret global, exactly-once e cliente no JWT.
- **6 questões em aberto**: rate limiting, aviso por e-mail, escala do worker, autorização por cliente, arquivamento e a semântica das 5 tentativas.
- **Impacto e riscos**: impacto em código, operação, clientes e cronograma, e 7 riscos com mitigação.
- **Decisões relacionadas**: links para os 8 ADRs.

**3. Checklist de aceite do RFC** (conferido item por item):

| Critério | Situação |
| --- | --- |
| Arquivo existe e está em Markdown | ✅ `docs/RFC.md` |
| Contém todas as seções obrigatórias do requisito 2 | ✅ as 8 seções, com os títulos do enunciado |
| "Alternativas consideradas" com ≥ 2 alternativas descartadas na reunião, cada uma com trade-off | ✅ 8 (ALT-1 a ALT-8) |
| "Questões em aberto" com ≥ 2 pontos adiados ou não decididos | ✅ 6 (Q1 a Q6) |
| Referencia, com link, ≥ 2 ADRs do pacote | ✅ os 8 ADRs, na proposta e em "Decisões relacionadas" |

**4. Tracker.** Entraram **77 linhas do RFC** (`RFC-META`, `CTX`, `NG`, `PROP`, `ALT`, `OPEN`, `IMP`, `RSK`, `NEXT`), sendo 71 (92%) com fonte `TRANSCRICAO` e 6 com fonte `CODIGO`. No total, o Tracker tem **200 linhas, 84% vindas da transcrição**. O mesmo script de conferência confirmou que todo `[hh:mm] Falante` existe na transcrição, que todo caminho de código existe e que não há IDs duplicados.

**5. Iterações e ajustes desta etapa**:

- **Fronteira RFC × FDD.** Payload, headers e endpoints aparecem só como visão geral: o RFC diz *que* existem headers de evento, assinatura, timestamp e webhook, mas não define o formato. Os detalhes de rota ("POST", "PATCH"...) ficaram de fora, para não duplicar o FDD.
- **Separação entre não-objetivo e questão aberta.** Dashboard, webhooks de entrada e exactly-once foram **descartados** na reunião, então entram em "Não-objetivos" e não em "Questões em aberto". Rate limiting ("observar e decidir depois") e aviso por e-mail ("próxima fase") foram **adiados**, então são questões abertas.
- **Lacunas dos ADRs levadas ao RFC.** A ambiguidade das "5 tentativas" (do ADR-003) e a falta de vínculo entre usuário e cliente no schema (do ADR-008 e do `mapping.md`) entraram como questões Q6 e Q4, para serem resolvidas na sessão de revisão que a Larissa marcou com Bruno e Diego ([09:50] Larissa).
- **Autoria rastreável.** O autor é a Larissa porque é ela quem diz que vai "abrir o doc de design da feature" ([09:50] Larissa), e os metadados registram que a redação foi assistida por IA.
- **Prazo citado como está na transcrição.** A Atlas pediu "fim de novembro" ([09:45] Marcos) e, no início da reunião, "fim do trimestre" ([09:00] Marcos). O RFC registra as duas falas sem tentar conciliá-las nem converter em data.
- **Validação do script.** A primeira execução falhou porque o filtro de linhas também capturava a tabela "Lacunas" (`| ADR-003 | ...`). O filtro foi restrito ao padrão de ID completo (`DOC-TIPO-NN`) e a validação foi refeita.

### Etapa 5 — FDD da feature (2026-12-03)

**Objetivo**: produzir [`docs/FDD.md`](docs/FDD.md), o documento mais técnico do pacote, acionável o bastante para um desenvolvedor começar a codar: fluxos, contratos, erros, resiliência, observabilidade e integração com o código existente.

**1. Prompt base e adaptação.** O prompt do curso para FDD é uma **entrevista estruturada**: uma pergunta por vez, resumo e confirmação a cada etapa, hipóteses rotuladas, nenhum travessão "—" e saída no "Esqueleto de FDD". Como todas as respostas da entrevista já existiam no pacote, a entrevista foi conduzida **contra as fontes** em vez de contra o usuário. Cada uma das 10 etapas foi respondida assim:

| Etapa da entrevista | Respondida por |
| --- | --- |
| 1. Contexto e motivação | Transcrição [09:00]–[09:04], `mapping.md`, `order.service.ts` |
| 2. Objetivos técnicos | Transcrição [09:02], [09:06], [09:25], [09:17]; ADR-001, ADR-003, ADR-005 |
| 3. Escopo e exclusões | Não-objetivos e questões em aberto do RFC |
| 4. Fluxos | ADR-001 a ADR-003; [09:08]–[09:18], [09:40]–[09:41], [09:52] |
| 5. Contratos públicos | Requisitos funcionais [09:31]–[09:35], payload [09:43], headers [09:44] |
| 6. Erros e fallback | Códigos [09:28]; classes reais de `src/shared/errors/http-errors.ts` |
| 7. Observabilidade | Pino e `X-Request-Id` existentes; restrição "nada novo" [09:29] |
| 8. Dependências | `package.json`, `docker-compose.yml` |
| 9. Critérios de aceite | Objetivos da etapa 2, convertidos em testes verificáveis |
| 10. Riscos | Riscos do RFC, com probabilidade, impacto, mitigação e contingência |

Prompt efetivo enviado, em complemento ao prompt do curso:

```text
Use o "Prompt para geração de FDD" do curso, mas em vez de me entrevistar, responda cada uma
das 10 etapas da entrevista consultando TRANSCRICAO.md, docs/RFC.md, docs/adrs/ADR-*.md e o
código em src/ e prisma/. Saída: docs/FDD.md, exatamente no "Esqueleto de FDD", em português.

Regras:
- Detalhe que a reunião não fechou vira **[Hipótese]** explícita, nunca fato.
- Cite [hh:mm] Falante ou o caminho do arquivo em cada item com origem.
- Contratos: endpoints HTTP sob /api/v1 com exemplo de request e response em JSON, status codes
  e semântica de headers; inclua o contrato de saída para o cliente e a função publishWebhookEvent.
- Matriz de erros com prefixo WEBHOOK_, indicando a classe base real de src/shared/errors.
- Acrescente a seção "11. Integração com o sistema existente", com pelo menos 4 arquivos reais
  e o que muda em cada um. Arquivos a criar devem ser marcados como (novo).
- Não use travessão "—".
```

**2. Resultado**:

- **11 seções**: as 10 do esqueleto mais "Integração com o sistema existente".
- **5 fluxos** (F1 outbox, F2 worker, F3 retry, F4 dead letter, F5 replay), com diagrama de sequência e de estados em Mermaid.
- **9 contratos**: 7 endpoints HTTP com request, response e status codes, mais a requisição de saída ao cliente e a função `publishWebhookEvent`. Inclui um exemplo de verificação de assinatura para o portal do desenvolvedor.
- **Matriz com 14 condições de erro**, 11 delas com códigos `WEBHOOK_*`, indicando a classe base de cada uma.
- **Observabilidade com 8 métricas, 6 eventos de log e 5 spans lógicos**.
- **Integração**: 16 linhas que nomeiam 17 arquivos reais, mais os arquivos novos do módulo e o modelo de dados Prisma.
- **8 riscos**, cada um com probabilidade, impacto, mitigação e plano de contingência.

**3. Verificação final** (script contra o requisito 3 e o checklist do enunciado):

| Critério do checklist | Resultado |
| --- | --- |
| Arquivo existe e está em Markdown | ✅ `docs/FDD.md` |
| Contém todas as seções obrigatórias do requisito 3 | ✅ as 11, incluindo fluxos de outbox, worker, retry e DLQ, e "Estratégias de resiliência" dentro da seção 6 |
| "Contratos públicos" com ≥ 4 endpoints HTTP com payload de request e response e status codes | ✅ 7 (C1 a C7) |
| Matriz de erros com prefixo `WEBHOOK_` | ✅ 11 códigos `WEBHOOK_*` |
| "Integração com o sistema existente" com ≥ 4 caminhos reais | ✅ 17 caminhos, todos conferidos com `pathlib.exists()` |
| "Observabilidade" cita métricas, logs e tracing | ✅ três subseções |
| Todas as citações `[hh:mm] Falante` existem na transcrição | ✅ |
| Nenhum travessão "—" (regra do prompt) | ✅ 0 ocorrências |

**4. Tracker.** Entraram **92 linhas do FDD**: 68 (74%) com fonte `TRANSCRICAO` e 24 com fonte `CODIGO`, com IDs `FDD-CTX`, `OBJ`, `ESC`, `FLX`, `CONTRATO`, `ERR`, `RES`, `OBS`, `DEP`, `AC`, `RSK` e `INT`. As **hipóteses** do FDD não entram na tabela, porque não têm origem por definição, e estão listadas numa seção própria do Tracker. No total, o Tracker tem **292 linhas, 81% vindas da transcrição e 55 do código**.

**5. Iterações e ajustes desta etapa**:

- **Achado no código que mudou o desenho dos erros.** `NotFoundError` e `ValidationError` fixam os códigos `NOT_FOUND` e `VALIDATION_ERROR`, então não servem para `WEBHOOK_NOT_FOUND` nem para `WEBHOOK_INVALID_URL`. A matriz passou a indicar a classe base de cada código: `BadRequestError` e `ConflictError` aceitam código, e os 404 próprios viram subclasses de `AppError`.
- **Conflito entre duas falas resolvido no desenho.** Sofia diz que o `https` "é só uma validação no schema Zod" ([09:23]), mas o `validate` existente sempre devolve `VALIDATION_ERROR`, e Bruno quer `WEBHOOK_INVALID_URL` ([09:28]). A solução foi manter a regra num schema Zod próprio, avaliado no serviço, que lança `WEBHOOK_INVALID_URL`. Ficou registrado na seção 11.
- **Contradição interna corrigida.** A primeira versão dizia que remover um webhook marcaria os eventos pendentes como `FAILED`, mas o modelo de dados usava `onDelete: Cascade`, que os apagaria. A revisão unificou o comportamento: DELETE apaga em cascata, e para pausar preservando o histórico usa-se `active: false`.
- **Lacuna de segurança exposta pela implementação.** Para a secret antiga continuar "válida" por 24 h ([09:21] Sofia) numa assinatura de **saída**, o OMS precisa enviar duas assinaturas durante a convivência. A reunião não tratou disso, então ficou como hipótese para a revisão da Sofia. Também ficou exposto que o HMAC exige guardar a secret original, não um hash (risco R3).
- **Ambiguidade "5 tentativas" resolvida com evidência.** A fala "quase 15 horas entre primeira falha e última tentativa" ([09:17] Diego) só fecha a conta com 1 envio mais 5 retentativas (1 min + 5 min + 30 min + 2 h + 12 h ≈ 14,6 h). O FDD adota essa leitura, ainda marcada como hipótese ligada à Q6 do RFC.
- **Arquivos que ainda não existem.** O enunciado exige que nenhum arquivo citado seja inexistente. A verificação listou `src/worker.ts` e `src/modules/webhooks/*` como inexistentes, o que era esperado porque são criados pela feature. Esses arquivos passaram a ser marcados como *(novo)*, com uma nota nas convenções do documento.
- **Observabilidade sem dependência nova.** O projeto não tem métricas nem tracing, e a reunião vetou dependências novas ([09:29] Bruno). Por isso as métricas e os spans são derivados dos logs Pino, com `requestId → eventId → attempt` como cadeia de correlação. Prometheus e OpenTelemetry ficaram explicitamente fora desta fase.

### Etapa 6 — PRD da feature (2026-12-03)

**Objetivo**: produzir [`docs/PRD.md`](docs/PRD.md), a visão de **produto** da feature (por quê, o quê e para quem), fechando o pacote.

**1. Abordagem.** O PRD foi o último documento gerado, de propósito. Como RFC, FDD e ADRs já existiam, o PRD pôde ficar no nível de produto (problema, personas, metas, escopo e requisitos) e remeter o "como" para os documentos técnicos, sem repetir detalhes. Antes de escrever, a transcrição foi relida nos trechos de produto ainda pouco usados: papéis no CRUD [09:36]–[09:37], e-mail, rate limiting e dashboard [09:37]–[09:40], portal do desenvolvedor [09:40] e o resumo final [09:48].

Prompt utilizado:

```text
Gere docs/PRD.md para a feature "Sistema de Webhooks de Notificação de Pedidos", no formato do
curso, com as seções: Resumo e contexto, Problema e motivação, Público-alvo e cenários de uso,
Objetivos e métricas de sucesso, Escopo (incluso e fora de escopo), Requisitos funcionais,
Requisitos não funcionais, Decisões e trade-offs principais, Dependências, Riscos e mitigação,
Critérios de aceitação, Estratégia de testes e validação.

Fontes: TRANSCRICAO.md (principal), docs/RFC.md, docs/FDD.md, docs/adrs/ e o código.
Regras:
- Linguagem de produto: o "como" fica no RFC/FDD; o PRD referencia, não repete.
- Cada requisito, meta, risco e item de escopo cita [hh:mm] Falante ou um caminho de arquivo.
- Objetivos em tabela com métrica e meta quantitativa.
- "Fora de escopo" lista os itens descartados ou adiados na reunião, com a situação de cada um.
- Riscos com probabilidade, impacto e mitigação.
- Meta ou detalhe que a reunião não definiu vira **[Hipótese]**, nunca fato.
- Não use travessão "—".
```

**2. Resultado**:

- **12 seções**, todas as do requisito 1, com tabela de metadados e links para RFC, FDD, ADRs e Tracker.
- **4 personas e 7 cenários de uso**, cada cenário ancorado numa fala (ex.: manutenção de 2 h [09:16], secret vazada [09:22]).
- **6 objetivos com métrica e meta**: p95 < 10 s, janela de ~15 h de reenvios, 0 notificações perdidas, 3 de 3 clientes integrados, 3 sprints e queda de 50% no polling, esta marcada como hipótese.
- **8 itens fora de escopo**, cada um classificado como *Descartado* ou *Adiado* e com a fala de origem.
- **18 requisitos funcionais** (RF-01 a RF-18) e **13 não funcionais**, todos com origem na reunião.
- **7 decisões com trade-off**, cada uma ligada ao seu ADR.
- **8 dependências** (sistema, pessoas, clientes), **7 riscos** e **12 critérios de aceitação** ligados aos RFs e RNFs.
- **Estratégia de testes em 7 níveis**: integração, ponta a ponta, regressão, revisão de segurança, revisão de design, piloto com clientes e validação das metas em produção.

**3. Verificação final** (script contra o requisito 1 e o checklist do enunciado):

| Critério do checklist | Resultado |
| --- | --- |
| Arquivo existe e está em Markdown | ✅ `docs/PRD.md` |
| Contém todas as seções obrigatórias do requisito 1 | ✅ as 12 |
| No mínimo 8 requisitos funcionais discutidos na reunião | ✅ 18, todos com `[hh:mm]` |
| Pelo menos 1 objetivo com métrica e meta quantitativa | ✅ 6 (5 vindos da reunião) |
| "Fora de escopo" com pelo menos 2 itens descartados ou adiados na reunião | ✅ 8, entre eles e-mail [09:37], dashboard [09:40] e rate limiting [09:39] |
| "Riscos" com pelo menos 2 riscos com probabilidade, impacto e mitigação | ✅ 7 |
| Todas as citações `[hh:mm] Falante` existem na transcrição | ✅ |
| Todos os caminhos de arquivo e links existem | ✅ |

**4. Tracker.** Entraram **94 linhas do PRD**, 86 (91%) com fonte `TRANSCRICAO` e 8 com fonte `CODIGO`. Os IDs seguem o exemplo do enunciado (`PRD-FR-01`…), mais `CTX`, `PRB`, `PUB`, `CEN`, `OBJ`, `FORA`, `NFR`, `DEC`, `DEP`, `RSK`, `AC` e `TST`. As 2 hipóteses do PRD foram para a seção de lacunas. O Tracker fecha com **386 linhas: 323 (84%) da transcrição e 63 do código**, sem IDs duplicados e com todas as origens verificadas.

**5. Iterações e ajustes desta etapa**:

- **Dois prazos diferentes na transcrição.** Marcos fala em "fim do trimestre" ([09:00]) e depois em "fim de novembro" ([09:45]). O PRD registra os dois na seção de problema e mantém a dependência "confirmação de prazo com a Atlas" ([09:47] Marcos), sem escolher um.
- **Meta de negócio sem número na reunião.** A dor do polling é explícita ([09:00] Marcos), mas ninguém definiu uma meta de redução. Para não inventar fato, a meta O6 (queda de 50%) ficou marcada como hipótese e foi registrada no Tracker como lacuna para o PM.
- **"Fora de escopo" além do mínimo.** O checklist pede 2 itens. O PRD lista os 8 que a reunião descartou ou adiou, separando *Descartado* (webhooks de entrada, envio síncrono, exactly-once, dashboard) de *Adiado* (e-mail, rate limiting, arquivamento, múltiplos workers), porque a diferença importa para o roadmap.
- **Cross-links do pacote.** O metadado do RFC ainda dizia que FDD e PRD estavam "em elaboração". Passou a linkar os dois documentos.

> Os números desta etapa foram revisados na Etapa 7: a meta O6 e o piloto foram removidos por não terem origem, e o Tracker do PRD passou a 96 linhas.

### Etapa 7 — Limpeza e verificação final (2026-12-03)

**Objetivo**: conferir o pacote contra a estrutura obrigatória do entregável e contra as "Dicas Finais" do enunciado, remover os artefatos intermediários e corrigir o que a revisão encontrasse.

Prompt utilizado:

```text
Pense com cuidado sobre as Dicas Finais do enunciado e aplique cada uma ao pacote inteiro:
- Tracker contra alucinação: para cada linha do PRD e do FDD, confira se a fala citada diz de
  fato o que o documento afirma (não basta o timestamp existir). Sem origem: ajuste ou remova.
- O que NÃO entra: nenhuma ideia descartada ou adiada na reunião pode aparecer como requisito.
- Código intocado: confirme que src/, prisma/, tests/ e configs não mudaram.
Depois, verifique a estrutura do repositório contra a "Estrutura obrigatória do entregável",
remova os arquivos de docs/adrs/potential-adrs/ e docs/adrs/reports/ sem deixar link quebrado,
e documente esta etapa no README.
```

**1. Estrutura do repositório**

| Item obrigatório | Situação |
| --- | --- |
| `README.md` substituído | ✅ Registro do processo (reestruturado na Etapa 8 com as seções obrigatórias; o enunciado virou link) |
| `TRANSCRICAO.md` não alterado | ✅ `git diff HEAD -- TRANSCRICAO.md` vazio |
| `docs/PRD.md`, `docs/RFC.md`, `docs/FDD.md`, `docs/TRACKER.md` | ✅ Preenchidos |
| `docs/adrs/ADR-NNN-titulo-curto.md` (5 a 8) | ✅ 8 ADRs |
| `src/`, `prisma/`, `tests/` e configs não alterados | ✅ `git status` e `git diff HEAD` vazios para `src`, `prisma`, `tests`, `package.json`, `tsconfig*.json`, `vitest.config.ts`, `docker-compose.yml` e `.env.example` |

**Removidos** (artefatos intermediários dos agentes, já absorvidos pelos documentos finais):

- `docs/adrs/potential-adrs/`: 5 ADRs potenciais da Fase 2. O conteúdo está nos ADR-006, ADR-007 e ADR-008, e o `potential-adrs-index.md` agora aponta cada um para o ADR formal que o absorveu (coluna "Virou").
- `docs/adrs/reports/`: 2 relatórios do `adr-linker`. O resultado deles está nos cabeçalhos dos ADRs e no grafo Mermaid de `docs/adrs/README.md`.

Os links para esses arquivos em `README.md`, `docs/adrs/README.md` e `potential-adrs-index.md` viraram texto ou passaram a apontar para os ADRs formais. A verificação final não encontrou nenhum link relativo quebrado em 16 arquivos `.md`.

**Mantidos fora da lista obrigatória**, por fazerem parte de "demais arquivos" e serem referenciados no processo:

- `docs/adrs/README.md`: já existia no boilerplate; é o índice dos ADRs.
- `docs/adrs/mapping.md` e `docs/adrs/potential-adrs-index.md`: registro das Fases 1 e 2 (Etapa 1). *Removidos depois, por decisão do autor, junto com os demais intermediários (ver Etapa 8).*
- `.claude/agents/`: definição dos 3 agentes usados (tabela de ferramentas no topo).

**2. Dicas Finais aplicadas**

| Dica | Como foi verificada | Resultado |
| --- | --- | --- |
| Qualidade do prompt | Cada etapa registra no README o prompt efetivo, adaptado do prompt do curso, com fontes, formato e regras anti-invenção | Sem mudança |
| Tracker contra alucinação | **Verificação nova.** Até aqui, o script só confirmava que o `[hh:mm] Falante` existia. Nesta etapa, cada uma das linhas `TRANSCRICAO` do PRD e do FDD foi impressa ao lado do texto da fala citada e revisada | 12 correções (lista abaixo) |
| O que NÃO entra | `grep` em PRD, RFC e FDD por e-mail, dashboard/painel, rate limiting, Redis, trigger, exactly-once, ordem global, arquivamento, múltiplos workers e envio síncrono | Só aparecem em fora de escopo, alternativas, questões em aberto ou planos de contingência. 2 ajustes de redação (abaixo) |
| Código intocado | `git status` e `git diff HEAD` nos diretórios e configs do boilerplate | ✅ Nenhuma alteração |
| Itere bastante | Esta etapa é a última iteração: cada documento já tinha passado por uma rodada de "Iterações e ajustes" (Etapas 1 a 6) | Ver correções abaixo |

**Correções vindas do Tracker** (informação sem origem ou com origem distorcida):

1. **PRD, meta O6** ("queda de pelo menos 50% no polling"). A dor do polling está na reunião ([09:00] Marcos), mas o número foi inventado. A meta foi **removida**; a métrica continua em "acompanhamento", sem meta, e a definição ficou como lacuna para o PM no Tracker.
2. **PRD, piloto com os 3 clientes** antes de abrir para os demais: ninguém falou disso. **Removido** da estratégia de testes.
3. **PRD, cenários com clientes reais.** "A Nova Cargo assina SHIPPED e DELIVERED" e "a MaxDistribuição fica 2 h fora do ar" atribuíam a clientes reais fatos que a reunião cita de forma genérica ([09:33] Marcos, [09:16] Diego: "cliente nosso"). Os cenários ficaram **genéricos**.
4. **PRD, prioridade Must/Should.** A reunião não priorizou requisitos, e o histórico de entregas, marcado como "Should", foi pedido com "precisa" ([09:34] Marcos). A coluna foi **removida**, com uma nota explicando o porquê.
5. **PRD, "Sofia (Engenharia de Segurança)"** corrigido para o cargo da transcrição: Engenheira de Segurança.
6. **"5 reenvios" afirmado como fato** (PRD O2 e RF, FDD seção 6, `FDD-RES-01`). A reunião diz "5 tentativas" ([09:17] Larissa, [09:48] Larissa). O texto voltou para a palavra da reunião, e a leitura "1 envio + 5 retentativas" ficou rotulada como hipótese, ligada à Q6 do RFC.
7. **FDD, rotas C2, C3 e C4** apareciam com citação como se tivessem sido ditas. Só `GET /webhooks/:id/deliveries` e `POST /admin/webhooks/dead-letter/:id/replay` foram ditas. As demais rotas agora estão **rotuladas como [Hipótese]**.
8. **FDD, `WEBHOOK_SECRET_REQUIRED`.** O código foi citado ([09:28] Bruno), mas a condição de uso não. Como a secret é gerada pelo OMS ([09:31] Marcos), a condição ficou **rotulada como hipótese**.
9. **FDD, contrato C9.** A assinatura dizia `Promise<void>`, mas o exemplo retornava `{ enqueued: 1 }`, o que é inconsistente. O tipo de retorno foi **alinhado ao exemplo e rotulado**.
10. **FDD, exemplos de payload** usavam o domínio `atlascomercial.com.br` e o prefixo de secret `whsec_`, nenhum dos dois com origem. Foram trocados por `cliente.example.com` e um hex simples.
11. **FDD, modelo de dados.** O cabeçalho dizia que tudo era hipótese, mas parte veio da reunião. Agora ele separa as colunas citadas (`url`, `secret`, `customer_id` e ativo em [09:21] Bruno; status e índices em [09:08] Diego; dead letter em [09:18] Diego) das hipotéticas.
12. **Lacunas de rastreio no Tracker:**
    - Os riscos R3 e R8 do FDD e o RNF-13 do PRD não tinham linha: **adicionadas**.
    - Os IDs `PRD-FR-NN` não batiam com os `RF-NN` do PRD, porque um requisito juntava duas falas. O RF-11 foi **dividido** (Diego e Sofia), e os IDs agora batem um a um (18 RF e 13 RNF).

**Ajustes de "o que não entra"**:

- No FDD, "gera **exatamente** 1 evento por webhook" podia ser lido como exactly-once, que foi descartado ([09:25] Diego). Foi reescrito como "grava um evento por webhook interessado, na mesma transação".
- O FDD propunha um "painel mínimo" de observabilidade, que esbarrava no dashboard descartado ([09:40] Larissa) e na regra de não adicionar dependências ([09:29] Bruno). Foi trocado por "Nenhum dashboard nesta fase", e o acompanhamento passa a ser feito por consultas aos logs e à outbox.

**3. Verificação final do pacote** (scripts reexecutados depois das correções)

| Documento | Checklist do enunciado | Resultado |
| --- | --- | --- |
| ADRs | 5 a 8 ADRs cobrindo as decisões da reunião | ✅ 8, com links tipados entre si |
| RFC | Seções, ≥ 2 alternativas, ≥ 2 questões em aberto, ≥ 2 ADRs linkados | ✅ 8 alternativas, 6 questões e 8 ADRs (Etapa 4) |
| FDD | Seções, ≥ 4 endpoints com exemplos, matriz `WEBHOOK_`, ≥ 4 caminhos reais, métricas/logs/tracing | ✅ 11 seções, 7 endpoints e 17 caminhos reais |
| PRD | Seções, ≥ 8 RF, ≥ 1 meta quantitativa, ≥ 2 fora de escopo, ≥ 2 riscos completos | ✅ 18 RF, 5 metas, 8 itens fora de escopo e 7 riscos |
| Tracker | Origem para cada item | ✅ 392 linhas, 328 (84%) da transcrição e 64 do código; 0 IDs duplicados; 0 falas ou arquivos inexistentes |
| Todos | Citações `[hh:mm] Falante` e links relativos | ✅ 0 inválidos em 16 arquivos `.md`; 0 travessões no PRD e no FDD |

Estrutura final: ver [Como navegar a entrega](#como-navegar-a-entrega).

As lacunas que dependem de decisão humana (5 `[A DEFINIR]` dos ADRs, as hipóteses do FDD e a meta de polling do PRD) estão consolidadas na seção "Lacunas sem origem identificável" do [`docs/TRACKER.md`](docs/TRACKER.md).

### Etapa 8 — Revisão contra o enunciado completo (2026-12-03)

**Objetivo**: passar o pacote inteiro pela checklist de critérios de aceite, item por item, incluindo os requisitos de formato que as etapas anteriores não tinham checado (estrutura do README, seções dos ADRs, tamanho do RFC, cobertura do Tracker por documento).

Prompt utilizado:

```text
Revise novamente o pacote contra o enunciado completo do exercício e verifique se algum
critério está faltando ou não está satisfatório. Para cada critério de aceite, verifique por
script quando possível (seções, contagens, arquivos citados, citações, git diff) e corrija o que
faltar sem inventar conteúdo. Meça também o que a checklist não conta sozinha: o tamanho do RFC
(2 a 4 páginas), a fronteira entre os documentos e a cobertura do Tracker documento a documento.
```

**Lacunas encontradas e corrigidas**:

| # | Critério do enunciado | Problema | Correção |
| --- | --- | --- | --- |
| 1 | README com as 6 seções obrigatórias | O README era um log por etapa, sem "Sobre o desafio", "Workflow adotado", "Prompts customizados", "Iterações e ajustes" (com o número de ciclos) e "Como navegar a entrega", e ainda carregava o enunciado inteiro | README reestruturado nessas seções; o log virou "Registro detalhado por etapa" e o enunciado virou link para o repositório base |
| 2 | Cada ADR contém a seção Status | O status era um campo do cabeçalho (`**Status:** Aceito`), não uma seção | Seção `## Status` em cada ADR, com o momento em que a decisão foi fechada na reunião (ex.: [09:08] Larissa no ADR-001); ADR-007 e ADR-008 registram que a base é pré-existente no código |
| 3 | Tracker cobre ≥ 80% dos itens identificáveis | O total passava (86%), mas por documento quatro ADRs ficavam abaixo: ADR-005 61%, ADR-001 65%, ADR-002 e ADR-003 73%. Faltavam falas de apoio e arquivos das referências | 48 linhas `SUP` (origem complementar). Agora 341 de 341 origens citadas têm linha, em todos os documentos; o método de medição está na seção "Cobertura" do Tracker |
| 4 | RFC conciso (2 a 4 páginas), sem detalhe de FDD | ~2.500 palavras; a seção Entrega listava timeout, tamanho e headers, e o cronograma era quebrado por item; dizia "repetida até 5 vezes" | Condensado para ~1.960 palavras de texto (~3,9 páginas), mantendo todas as citações; detalhes de entrega remetidos ao FDD; texto de retry devolvido a "5 tentativas" com referência à Q6 |
| 5 | Nenhum arquivo de código citado é inexistente | `src/modules/webhooks` (ADR-006 e Tracker), `src/worker.ts` (Tracker) e `webhook.schemas.ts` (FDD) apareciam sem indicar que são arquivos a criar | Marcados como *(a criar)* / *(novo)*; o script confirma que todo caminho inexistente citado está marcado |
| 6 | Estrutura do entregável | O autor removeu também `docs/adrs/mapping.md` e `docs/adrs/potential-adrs-index.md`, deixando `docs/adrs/` só com os ADRs e o índice. RFC, FDD e quatro ADRs citavam o `mapping.md` como evidência | Cada citação trocada pela evidência direta no código (`docker-compose.yml`, `package.json`, `src/shared/logger/index.ts`, `prisma/schema.prisma`); links do README viraram texto |

**Checklist final** (reexecutada por script depois das correções):

| Grupo | Critério | Resultado |
| --- | --- | --- |
| PRD | Markdown, 12 seções, ≥ 8 RF da reunião, ≥ 1 meta quantitativa, ≥ 2 fora de escopo, ≥ 2 riscos com probabilidade/impacto/mitigação | ✅ 18 RF, 5 metas, 8 fora de escopo, 7 riscos |
| RFC | Markdown, seções e metadados (autor, status, data, revisores da reunião), ≥ 2 alternativas com trade-off, ≥ 2 questões em aberto, ≥ 2 ADRs linkados | ✅ 8 alternativas, 6 questões, 8 ADRs linkados, ~3,9 páginas |
| FDD | Markdown, seções do requisito 3, ≥ 4 endpoints com request/response/status, matriz `WEBHOOK_*`, ≥ 4 caminhos reais na integração, métricas/logs/tracing | ✅ 11 seções, 7 endpoints, 17 caminhos reais |
| ADRs | 5 a 8 arquivos `ADR-NNN-kebab-case.md`, seções Status/Contexto/Decisão/Alternativas/Consequências com trade-off, ≥ 5 das 6 decisões, ≥ 1 ADR citando código | ✅ 8 ADRs, 6 de 6 decisões (ADR-001 a ADR-006), os 8 citam arquivos do código |
| Tracker | Formato da tabela, ≥ 80% dos itens, ≥ 70% `TRANSCRICAO` válida, ≥ 5 `CODIGO` reais | ✅ 440 linhas; 341/341 origens (100%); 363 (82,5%) `TRANSCRICAO`; 77 `CODIGO`; 0 IDs duplicados |
| README | 6 seções obrigatórias, ≥ 1 ferramenta, ≥ 2 prompts em blocos de código, ≥ 2 iterações concretas | ✅ 4 ferramentas, 3 prompts na seção e 9 no registro, 5 ciclos descritos |
| Consistência | Nada contradiz a transcrição ou o código; nenhum arquivo citado inexistente | ✅ 0 citações inválidas e 0 links quebrados nos 14 arquivos `.md` do pacote; todo caminho de código inexistente é um arquivo *(a criar)* da feature; leituras ambíguas ("5 tentativas") rotuladas, não afirmadas |
| Restrição | Código da aplicação intocado | ✅ `git status` vazio para `src/`, `prisma/`, `tests/`, `TRANSCRICAO.md` e configs |

**Pendente fora do pacote**: fazer commit e push no fork público do GitHub, que é a forma de entrega exigida.
