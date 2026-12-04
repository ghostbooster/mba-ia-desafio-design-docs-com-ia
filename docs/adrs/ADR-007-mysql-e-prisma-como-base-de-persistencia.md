# ADR-007: MySQL 8 com Prisma ORM e transações interativas como base de persistência

**Data:** 24-06-2026
**Usado por:**
- [ADR-001: Padrão Outbox no MySQL para publicar eventos de mudança de status de pedido](./ADR-001-outbox-no-mysql.md)
- [ADR-002: Worker em processo separado, lendo a outbox por polling a cada 2 segundos](./ADR-002-worker-separado-em-polling.md)

**Relacionado a:** [ADR-006: Webhooks como módulo do monólito existente, reusando os padrões arquiteturais do projeto](./ADR-006-reuso-dos-padroes-existentes.md)

---

## Status

Aceito (decisão pré-existente). Registrada retroativamente a partir do código (`prisma/schema.prisma`, `package.json`); a reunião a reafirma ao escolher a outbox "no MySQL existente" ([09:07] Diego).

## Contexto e Problema

Este ADR registra retroativamente uma decisão que já existe no código e da qual as decisões da feature de webhooks dependem. A análise do codebase feita com o agente `adr-analyzer` identificou dois ADRs potenciais de alta prioridade no módulo de dados: o uso de MySQL 8 como único serviço de infraestrutura (score 150) e o uso de Prisma com migrations versionadas e transações interativas (score 145). Ambos vieram no commit inicial do repositório (24-06-2026) e não tiveram alterações desde então.

O MySQL 8 roda como único container de infraestrutura no ambiente local, e não há cache, fila nem broker. O Prisma é o único caminho de acesso a dados:

- **Fonte da verdade do modelo**: o schema define os modelos, com identificadores UUID e nomes de tabela em snake_case.
- **Migrations versionadas**: a evolução do schema fica registrada no repositório.
- **Um cliente por processo**: cada processo Node cria sua própria instância do cliente Prisma.
- **Transação como fronteira de consistência**: no domínio de pedidos, validar a transição, movimentar estoque, atualizar o pedido e gravar o histórico acontecem numa única transação interativa.

[A DEFINIR: por que MySQL e Prisma foram escolhidos originalmente, e não, por exemplo, PostgreSQL ou um query builder? O histórico do git tem um único commit ("init repository") e a transcrição não trata dessa escolha.]

## Fatores de Decisão

- Atomicidade em escritas que envolvem várias tabelas (pedido, itens, estoque, histórico).
- Tipagem forte do acesso a dados num projeto TypeScript strict.
- Evolução de schema versionada e reproduzível.
- Operação simples para um time pequeno, com um único serviço de infraestrutura ([09:07] Diego).
- [A DEFINIR: houve requisito de hospedagem, custo ou familiaridade do time que favoreceu MySQL?]

## Alternativas Consideradas

1. **MySQL 8 + Prisma com transações interativas** (escolhida, já em produção)
2. **PostgreSQL + Prisma**
3. **MySQL com SQL puro ou query builder, sem ORM**

## Decisão

Alternativa escolhida: **MySQL 8 + Prisma**, com a transação interativa como fronteira de consistência do domínio. Para a feature de webhooks, esta decisão é estrutural:

- A outbox é gravada **no mesmo banco e na mesma transação** da mudança de status (ADR-001) ([09:06] Diego, [09:40] Bruno).
- O enfileiramento recebe o cliente da transação corrente ([09:41] Bruno).
- O worker usa o mesmo banco e a mesma configuração de conexão, com uma instância própria do cliente por ser outro processo ([09:30] Bruno).
- A ausência de um mecanismo nativo de notificação no MySQL é o motivo de o worker usar polling (ADR-002) ([09:09] Diego).

## Prós e Contras das Alternativas

### MySQL 8 + Prisma (escolhida)

- Pró: transações interativas tipadas permitem compor várias escritas atômicas, base do padrão Outbox.
- Pró: schema e migrations versionados, com cliente gerado e tipado.
- Pró: um único serviço de infraestrutura para operar.
- Contra: sem notificação nativa a processos externos ([09:09] Diego), o que obriga ao polling.

### PostgreSQL + Prisma

- Pró: notificação nativa entre processos, que permitiria um worker reativo ([09:09] Diego).
- Contra: exigiria migrar um banco que já está em produção.
- Contra: [A DEFINIR: essa alternativa chegou a ser avaliada na escolha original?]

### MySQL com SQL puro ou query builder

- Pró: controle total sobre as consultas e menos abstração.
- Contra: perde a tipagem gerada a partir do schema e as migrations integradas.
- Contra: mais código repetitivo nos repositórios de todos os módulos.

## Consequências

### Positivas

Qualquer escrita em várias tabelas, incluindo a nova escrita na outbox, ganha atomicidade de forma direta. O schema versionado facilita adicionar as tabelas de webhooks, outbox e dead letter por migration, e os erros conhecidos do Prisma (violação de unicidade, registro não encontrado) já são traduzidos pelo middleware de erro.

### Negativas

Uma transação interativa mantém a conexão ocupada durante toda a sua execução, então nenhuma operação de rede externa pode acontecer dentro dela. Esse é o motivo explícito para não disparar webhooks de forma síncrona ([09:04] Bruno). O polling é uma consequência direta da escolha de MySQL. Cada novo processo, como o worker, abre seu próprio pool de conexões no mesmo banco.

### Trade-off

A decisão troca **recursos avançados de mensageria e notificação no banco** por **simplicidade operacional e consistência transacional forte** com uma stack que o time já domina.

## Referências

- `prisma/schema.prisma:5`: fonte de dados MySQL e shadow database para migrations.
- `src/config/database.ts:4`: criação do cliente Prisma por processo.
- `src/modules/orders/order.service.ts:131`: transação interativa da mudança de status.
- `docker-compose.yml:2`: MySQL 8.0 como único serviço de infraestrutura.
- `prisma/migrations/20260519182739_init/migration.sql`: migration inicial versionada.
