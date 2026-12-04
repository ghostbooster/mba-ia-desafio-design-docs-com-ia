# ADR-006: Webhooks como módulo do monólito existente, reusando os padrões arquiteturais do projeto

**Data:** 03-12-2026
**Relacionado a:**
- [ADR-002: Worker em processo separado, lendo a outbox por polling a cada 2 segundos](./ADR-002-worker-separado-em-polling.md)
- [ADR-004: Autenticação das entregas com HMAC-SHA256 e secret por endpoint, com rotação e período de convivência de 24h](./ADR-004-assinatura-hmac-sha256-por-endpoint.md)
- [ADR-007: MySQL 8 com Prisma ORM e transações interativas como base de persistência](./ADR-007-mysql-e-prisma-como-base-de-persistencia.md)
- [ADR-008: Autenticação JWT stateless e RBAC por papel aplicados aos endpoints de webhook](./ADR-008-autenticacao-jwt-e-rbac-nos-endpoints-de-webhook.md)

---

## Status

Aceito. Decisão fechada na reunião: "Decisão: reuso máximo do que já existe" ([09:30] Larissa).

## Contexto e Problema

O OMS é um monólito Node.js 20 + TypeScript (ESM) sobre Express 4, introduzido no commit inicial do repositório (24-06-2026) e sem alterações estruturais desde então. Como o Express não impõe estrutura, o projeto tem uma convenção própria:

- **Módulos por domínio**: cada domínio é um módulo com camadas de controller, service, repository, routes e schemas.
- **Composição manual**: as dependências são montadas por construtor num único ponto de composição, sem container de injeção.
- **Contrato de API uniforme**: API REST/JSON versionada por prefixo de URL, com um único formato de erro (código, mensagem e detalhes opcionais) gerado por um middleware de erro centralizado a partir de uma hierarquia de erros de aplicação, de erros de validação Zod e de erros conhecidos do Prisma.
- **Logging estruturado**: Pino com correlação por identificador de requisição.

Essas características foram mapeadas pelo `adr-analyzer` como ADRs potenciais de alta prioridade, com score 145 e 140.

A feature de webhooks adiciona endpoints de configuração, consulta de entregas e replay administrativo, além de um worker e novos erros de domínio. A pergunta é se ela segue as convenções existentes ou introduz estrutura, bibliotecas ou serviço próprios.

## Fatores de Decisão

- Consistência com a base de código para quem já trabalha nela ([09:27] Bruno).
- Nenhuma dependência nova sem necessidade ("Não vamos botar nada novo", [09:29] Bruno).
- Os erros novos devem ser tratados pelo middleware existente sem mudanças nele ([09:29] Bruno).
- Mesmo banco e mesma stack para API e worker ([09:11] Diego).
- Caber no prazo de três sprints ([09:46] Larissa).

## Alternativas Consideradas

1. **Módulo de webhooks no monólito, reusando todos os padrões existentes** (escolhida)
2. **Serviço separado com stack ou convenções próprias**
3. **Módulo no monólito, mas com tratamento de erros, logging e validação próprios**

## Decisão

Alternativa escolhida: **reuso máximo do que já existe** ([09:30] Larissa: "Decisão: reuso máximo do que já existe. AppError, Pino, error middleware, padrão de módulos, padrão de schemas Zod, padrão de códigos de erro. Webhook fica como módulo igual aos outros.").

Na prática, isso significa:

- **Estrutura**: um novo módulo `src/modules/webhooks` *(a criar)* com as mesmas camadas dos demais ([09:27] Bruno). A lógica de processamento do worker fica dentro desse módulo, e um novo entry point dedicado o executa (ADR-002) ([09:28] Bruno).
- **Erros**: novos erros estendem a hierarquia existente, com códigos no padrão já usado (maiúsculas, separados por underscore) e prefixo `WEBHOOK_` para tudo o que for do módulo, como os exemplos citados de webhook não encontrado, URL inválida e secret obrigatória ([09:28] Bruno, [09:29] Larissa).
- **Validação**: entradas validadas com schemas Zod na borda, incluindo a exigência de URL `https` ([09:23] Sofia).
- **Logging**: Pino, o mesmo logger do restante do projeto ([09:29] Bruno).
- **Autorização**: o controle de acesso por papel que já existe (ADR-008) ([09:36] Larissa).
- **Identificadores**: UUID, como em todo o projeto ([09:51] Larissa).

## Prós e Contras das Alternativas

### Módulo no monólito com reuso de padrões (escolhida)

- Pró: curva de aprendizado zero para o time e revisão de código mais simples.
- Pró: erros novos saem no mesmo formato de resposta, sem mudar o middleware ([09:29] Bruno).
- Pró: nenhum custo de infraestrutura ou dependência nova, o que ajuda o prazo de três sprints ([09:46] Larissa).
- Contra: herda as limitações das convenções atuais, como o ponto de composição manual que cresce a cada módulo e a falta de especificação formal da API.

### Serviço separado com stack própria

- Pró: deploy e escala independentes do OMS.
- Contra: duplica infraestrutura e convenções; a reunião fixou "mesmo banco, mesma stack" ([09:11] Diego).
- Contra: quebraria a atomicidade com a transação de mudança de status, que depende de compartilhar o banco e o cliente de transação (ADR-001, ADR-007).

### Módulo no monólito com infraestrutura transversal própria

- Pró: liberdade para modelar erros e logs específicos de entrega.
- Contra: duas formas de erro na mesma API, o que confunde clientes e testes.
- Contra: contraria explicitamente a decisão de não adicionar nada novo ([09:29] Bruno, [09:30] Larissa).

## Consequências

### Positivas

O módulo de webhooks fica igual aos demais, o que facilita manutenção, revisão e onboarding. Os clientes recebem erros no mesmo formato que já tratam para o resto da API, e os códigos com prefixo `WEBHOOK_` deixam claro de onde vem cada erro. O worker reaproveita configuração, logger e acesso a dados.

### Negativas

O composition root e a configuração precisam ser replicados ou extraídos para o segundo entry point (worker). Como os códigos de erro fazem parte do contrato público, criar códigos `WEBHOOK_*` é um compromisso de compatibilidade com os clientes. Observabilidade continua limitada a logs, porque o projeto não tem métricas nem tracing hoje: o único recurso de observabilidade é o logger Pino (`src/shared/logger/index.ts`, `package.json`).

### Trade-off

A decisão troca **liberdade de desenho e independência de deploy** por **consistência, velocidade de entrega e menor risco**.

## Referências

- `src/app.ts:26`: ponto de composição manual das dependências por módulo.
- `src/routes/index.ts:21`: registro dos routers por módulo sob a API versionada.
- `src/shared/errors/app-error.ts:3`: base da hierarquia de erros de aplicação com código de erro.
- `src/middlewares/error.middleware.ts:14`: middleware de erro centralizado e formato único de resposta.
- `src/shared/logger/index.ts:13`: logger Pino compartilhado.
