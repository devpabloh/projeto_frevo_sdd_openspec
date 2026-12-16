# Proposal

## Why

Os sistemas de outros times vão integrar pela API de Envio, e o contrato dela ainda é só um rascunho dentro do Documento de Arquitetura (SAD). O PB-04 pede o contrato fechado no marco M1, antes do código do PB-22 e do PB-23. O rascunho não serve como está: não diz quais campos de resposta são obrigatórios, deixa 409, 429 e 503 sem corpo de erro e discorda da Especificação em alguns pontos.

## What Changes

- Novo arquivo `ingest-api.yaml` (OpenAPI 3.1) no repositório `frevo-ingest-api`, que passa a ser a referência (ADR-07), com `POST /messages` e `GET /messages/{messageId}` na versão 1.
- O contrato completa o rascunho do SAD:
  - todo erro tem corpo no formato Problem Details, inclusive 409, 429 e 503;
  - `X-Request-Id` em toda resposta, e `Retry-After` em 409, 429 e 503;
  - `GET` também responde 503, porque a RNF-21 recusa os pedidos sem o Redis;
  - 422 quando uma `Idempotency-Key` já usada chega com outro conteúdo, para o cliente saber que o novo e-mail não foi enviado;
  - campos obrigatórios nas respostas e limites em todos os campos do pedido;
  - campo desconhecido no pedido é recusado com 400, para que `cc`, `from` ou `attachments` não sejam ignorados em silêncio;
  - tokens `frv_test_` e servidores de homologação e desenvolvimento;
  - exemplos de pedido e de cada resposta.
- Testes que validam o arquivo como OpenAPI 3.1 e conferem os exemplos contra os esquemas.
- **Regra de idempotência:** a mesma chave com o mesmo conteúdo continua devolvendo o 202 original; com outro conteúdo, passa a ser recusada com 422. Muda a RN-23, o UC-01, o CA-19 e a ADR-06, e o CA-35 e o PB-29 passam a citar o 422.
- `docs/02`: a tabela de endpoints também ganha o 413 no `POST` (já exigido pelo UC-01 e pelo CA-18) e o 503 no `GET` (RNF-21).
- `docs/03`: o YAML copiado dá lugar a um resumo e à indicação do arquivo, para não haver duas versões do contrato. A seção de segurança passa a dar à API de Envio leitura do status das mensagens, só nas colunas que a consulta usa.

**IDs atendidos:** PB-04; RF-26 a RF-30; RNF-18, RNF-20 e RNF-21; RN-15, RN-17, RN-23, RN-24 e RN-25; UC-01; CA-17 a CA-20, só no que define o contrato. O CA-19 muda com a regra de idempotência. Esses critérios só são verificados na API em execução (PB-22 e PB-23, marco M5).

**Fora da mudança:**

- O código da API de Envio: validação do token, cota, idempotência e publicação no Kafka (PB-22 e PB-23).
- Os testes que comparam as respostas reais com o contrato (ADR-07), que dependem desse código.
- Os esquemas Zod e o formato da mensagem no Kafka, no `frevo-common`.
- TypeScript, ESLint, CI e publicação do repositório (PB-03), e os tipos gerados no front.
- O contrato da API do Portal e o guia de integração (PB-29).
- Anexos, vários destinatários e webhooks, fora do MVP.

## Capabilities

### New Capabilities
- `contrato-api-envio`: o que o contrato público da API de Envio garante aos sistemas clientes: rotas, autenticação, campos, limites, respostas, erros, repetição segura e compatibilidade entre versões.

### Modified Capabilities

Nenhuma.

## Impact

- **`frevo-ingest-api`:** `ingest-api.yaml`, um teste e o `package.json` (script `test` e dependências de desenvolvimento). Nenhum código em produção.
- **Workspace:** `docs/01` a `docs/04` e o `package-lock.json`, porque os repositórios do back-end são npm workspaces.
- **Dependências de desenvolvimento:** `vitest`, `ajv` e `ajv-formats`, já previstas no SAD ou complemento direto do Ajv; `yaml` e `@seriousme/openapi-schema-validator`, novas.
- **PB-23:** além do `messageId`, passa a guardar no Redis um resumo do conteúdo de cada chave.
- **Itens que passam a depender do contrato:** PB-22, PB-23, PB-29 e PB-30.
- **Aprovação:** a ADR-07 ainda está como "Proposta". O contrato só é considerado fechado depois da revisão do tech lead, no M1.
