# Tasks

O `frevo-common` não muda: os esquemas Zod e o formato da mensagem no Kafka entram com o PB-22.

## 1. frevo-ingest-api · Base da verificação

- [x] 1.1 Adicionar `vitest`, `ajv`, `ajv-formats`, `yaml` e `@seriousme/openapi-schema-validator` como dependências de desenvolvimento do workspace `frevo-ingest-api` e trocar o script `test` por `vitest run`; verificar que a instalação termina sem vulnerabilidade alta e que `src/teste.ts` não mudou

## 2. frevo-ingest-api · Contrato

- [x] 2.1 Criar `ingest-api.yaml` a partir do rascunho do SAD, com `info`, os três servidores, o esquema de segurança com os dois formatos de token e as garantias de entrega e de compatibilidade na descrição; criar o teste que valida o arquivo como OpenAPI 3.1 e verificar que ele passa e que falha com uma referência quebrada
- [x] 2.2 Escrever os esquemas `EmailMessage`, `Accepted`, `MessageStatus` e `Problem`, com campos obrigatórios e limites; verificar com testes de casos válidos e inválidos: pedido mínimo, texto e HTML juntos, sem corpo de e-mail, dois destinatários, `from`, `cc`, `bcc`, `attachments`, assunto com quebra de linha, `metadata` com 11 pares e valor com 257 caracteres
- [x] 2.3 Escrever `POST /messages` com `Idempotency-Key` e as respostas 202, 400, 401, 409, 413, 422, 429, 503 e `default`; verificar com teste que a lista de respostas é essa, que o cabeçalho é obrigatório e que a chave vazia, com 129 caracteres ou com espaço é inválida, e que o 422 não tem `Retry-After`
- [x] 2.4 Escrever `GET /messages/{messageId}` com as respostas 200, 401, 404, 503 e `default`; verificar com teste a lista de respostas e a ausência de destinatário, assunto, corpo e `metadata` em `MessageStatus`
- [x] 2.5 Verificar com teste, percorrendo todas as respostas: `X-Request-Id` em todas, `Retry-After` em 409, 429 e 503, `WWW-Authenticate` no 401 e corpo `application/problem+json` em todo erro
- [x] 2.6 Incluir exemplos do pedido e de cada resposta, com dados fictícios, com os casos de mensagem enviada, com falha e reprocessada; verificar com teste que toda resposta com corpo tem exemplo e que cada um obedece ao seu esquema, e que um exemplo alterado de propósito faz o teste falhar
- [x] 2.7 Criar o `README.md` do repositório, com o que é o contrato, como verificá-lo e a regra de versão; verificar rodando o comando documentado

## 3. Workspace · Documentos

- [x] 3.1 Registrar a regra do 422: em `docs/02`, na RN-23, no UC-01 (5a e 5b com o mesmo conteúdo, e um 5d para conteúdo diferente), no CA-19 e no CA-35; em `docs/03`, na ADR-06 (resumo do conteúdo em `PENDING` e `DONE`) e no texto do guia de integração; em `docs/01`, na entrega da documentação de integração; em `docs/04`, no PB-29. Verificar, buscando por 409 e idempotência em `docs/`, que nenhum trecho contradiz a regra
- [x] 3.2 Em `docs/02`, incluir 413 e 422 no `POST` e 503 no `GET` da tabela de endpoints e apontar o contrato para `ingest-api.yaml` nas Referências e em Interfaces externas; verificar que a tabela tem os mesmos códigos do contrato
- [x] 3.3 Em `docs/03`, trocar o YAML da seção Contratos da API por uma tabela de rotas e respostas e pela indicação do arquivo, mantendo as convenções e os textos sobre 409, 422, 503 e 404, e acrescentar o validador, o `ajv-formats` e o `yaml` à linha Testes da stack; verificar que não sobra cópia do contrato em `docs/`
- [x] 3.4 Em `docs/03`, registrar que a API de Envio lê o status das mensagens só nas colunas que a consulta usa, na seção de segurança, na tabela de containers e na ADR-06, e incluir a consulta de status no PB-22, em `docs/04`; verificar que nenhum trecho ainda diz que ela só lê tokens e projetos

## 4. Verificação final

- [x] 4.1 Rodar `npm test -w frevo-ingest-api` e conferir cada cenário da spec contra o contrato; verificar que todos os testes passam e que todo cenário tem teste ou texto correspondente no arquivo
- [x] 4.2 Rodar `openspec validate contrato-api-envio --strict` e verificar que passa
