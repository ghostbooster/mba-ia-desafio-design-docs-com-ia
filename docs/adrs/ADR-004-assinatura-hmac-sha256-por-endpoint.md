# ADR-004: Autenticação das entregas com HMAC-SHA256 e secret por endpoint, com rotação e período de convivência de 24h

**Data:** 03-12-2026
**Relacionado a:**
- [ADR-005: Garantia de entrega at-least-once, com deduplicação pelo cliente via `X-Event-Id`](./ADR-005-entrega-at-least-once-com-x-event-id.md)
- [ADR-006: Webhooks como módulo do monólito existente, reusando os padrões arquiteturais do projeto](./ADR-006-reuso-dos-padroes-existentes.md)
- [ADR-008: Autenticação JWT stateless e RBAC por papel aplicados aos endpoints de webhook](./ADR-008-autenticacao-jwt-e-rbac-nos-endpoints-de-webhook.md)

---

## Status

Aceito. Decisão fechada na reunião: "Decidido: HMAC-SHA256 sobre o corpo do request, secret por endpoint" ([09:22] Sofia). A implementação depende da revisão de segurança antes do deploy ([09:46] Sofia).

## Contexto e Problema

Os webhooks enviam dados de pedidos para endpoints fora da infraestrutura do OMS. O cliente precisa conseguir verificar que a requisição veio de fato do OMS e que o payload não foi adulterado no caminho ([09:19] Sofia).

A reunião também trouxe um histórico concreto de risco: um cliente já vazou uma secret em log da própria aplicação ([09:22] Diego). Por isso, o modelo de segredos precisa limitar o raio de dano de um vazamento e permitir troca sem interromper a integração.

Hoje o OMS só tem autenticação de entrada, por JWT com segredo simétrico da plataforma (ADR-008). Não existe nenhum mecanismo de autenticação de mensagens de saída.

## Fatores de Decisão

- Garantir autenticidade e integridade do payload do lado do cliente ([09:19] Sofia).
- Usar um padrão de mercado com bibliotecas disponíveis para qualquer cliente ([09:20] Sofia).
- O vazamento de um segredo não pode comprometer os demais clientes ([09:21] Sofia).
- Rotação de segredo sem quebrar a integração do cliente ([09:21] Sofia).
- Proteger o canal em trânsito ([09:23] Sofia).

## Alternativas Consideradas

1. **HMAC-SHA256 sobre o corpo, com secret única por endpoint e rotação com período de convivência de 24 h** (escolhida)
2. **HMAC com uma secret global da plataforma**
3. **Secret por endpoint com rotação imediata, sem período de convivência**

## Decisão

Alternativa escolhida: **HMAC-SHA256 sobre o corpo da requisição, com secret por endpoint e suporte a rotação com período de convivência de 24 h** ([09:22] Sofia: "Decidido: HMAC-SHA256 sobre o corpo do request, secret por endpoint, suporte a rotação com grace period de 24h").

- A assinatura vai num header de assinatura (`X-Signature`), que o cliente verifica do lado dele ([09:20] Sofia).
- A secret é **gerada pelo OMS** e devolvida ao cliente na criação do webhook ([09:31] Marcos).
- A configuração de cada webhook guarda URL, secret, cliente e estado ativo ([09:21] Bruno, [09:21] Sofia).
- O cliente pode pedir uma nova secret pela API. A antiga continua válida por 24 h em paralelo e depois deixa de valer ([09:21] Sofia).
- **TLS é obrigatório**: URLs que não sejam `https` são recusadas com erro de validação no schema de entrada, o que foi tratado como validação e não como decisão arquitetural separada ([09:23] Sofia).
- Um header com o timestamp do envio (`X-Timestamp`) acompanha a requisição, para que o cliente possa detectar replay attack se quiser ([09:44] Diego).
- O código de segurança (HMAC e geração de secret) passa por uma revisão dedicada, com pelo menos dois dias úteis reservados antes do deploy ([09:46] Sofia, [09:47] Larissa).

## Prós e Contras das Alternativas

### HMAC-SHA256 com secret por endpoint e rotação com convivência (escolhida)

- Pró: é o padrão de mercado e "todo cliente sério tem biblioteca pra isso" ([09:20] Sofia).
- Pró: o vazamento de uma secret afeta só um endpoint ([09:21] Sofia).
- Pró: a janela de 24 h dá tempo para o cliente migrar seus sistemas ([09:21] Sofia).
- Contra: durante a rotação o sistema precisa lidar com duas secrets válidas ao mesmo tempo, o que aumenta a complexidade.

### Secret global da plataforma

- Pró: configuração e operação mais simples.
- Contra: "se vaza uma, vaza tudo" ([09:21] Sofia).
- Contra: não permite revogar o acesso de um único cliente.

### Rotação imediata, sem convivência

- Pró: a secret antiga é invalidada na hora.
- Contra: o cliente fica sem receber entregas válidas até atualizar todos os seus sistemas, que é justamente o que a janela de 24 h evita ([09:21] Sofia).
- Contra: incentiva o cliente a adiar a rotação depois de um vazamento.

## Consequências

### Positivas

O cliente consegue validar origem e integridade de cada entrega com ferramentas comuns. O impacto de vazamentos, que já aconteceram ([09:22] Diego), fica limitado a um endpoint, e a rotação não exige uma janela de indisponibilidade combinada.

### Negativas

O OMS passa a guardar segredos de clientes que permitem assinar mensagens em nome da plataforma, o que exige cuidado com armazenamento e com logs. A rotação introduz um estado temporário com duas secrets válidas, e a responsabilidade de verificar a assinatura (e, opcionalmente, o timestamp) fica com o cliente. A revisão de segurança dedicada adiciona tempo ao cronograma de três sprints ([09:46] Larissa, [09:46] Sofia).

### Trade-off

A decisão troca **simplicidade de gestão de segredos** por **isolamento de falhas de segurança por endpoint** e por **continuidade operacional durante a rotação**.

## Referências

- `src/middlewares/validate.middleware.ts:11`: validação de entrada com schemas Zod, onde entra a exigência de URL `https`.
- `src/shared/logger/index.ts:4`: lista de campos sensíveis mascarados nos logs.
- `prisma/schema.prisma:40`: modelo de cliente, ao qual cada configuração de webhook pertence.
- `src/config/env.ts:8`: segredo atual da plataforma (JWT), de natureza global, em contraste com a secret por endpoint.
- `TRANSCRICAO.md`: [09:19]–[09:23], [09:31], [09:44], [09:46].
