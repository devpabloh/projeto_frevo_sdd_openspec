# contrato-api-envio Specification

## Purpose

Definir o que o contrato público da API de Envio garante aos sistemas clientes, para que outros times integrem, e o time do F.R.E.V.O. implemente, a partir da mesma referência. Atende ao PB-04 e, no que cabe ao contrato, ao UC-01 e aos critérios CA-17 a CA-20.

## Requirements

### Requirement: Contrato versionado e válido
O contrato da API de Envio SHALL ser um único documento OpenAPI 3.1, versionado no repositório da API, válido e com exemplos que obedecem aos próprios esquemas (ADR-07).

#### Scenario: Contrato válido
- **WHEN** o contrato é verificado
- **THEN** ele é aceito como OpenAPI 3.1, sem referência quebrada

#### Scenario: Exemplo fora do esquema
- **WHEN** um exemplo do contrato não obedece ao esquema que ilustra
- **THEN** a verificação falha e indica o exemplo

### Requirement: Endereços e rotas
O contrato SHALL declarar `POST /messages` e `GET /messages/{messageId}` sob o caminho `/api/ingest/v1`, com os servidores de produção, homologação e desenvolvimento.

#### Scenario: Endereço de envio em produção
- **WHEN** a pessoa que integra combina o servidor de produção com a rota de envio
- **THEN** obtém `https://frevo.gsa.ati.pe.gov.br/api/ingest/v1/messages`

### Requirement: Autenticação por token do projeto
O contrato SHALL exigir o token do projeto no cabeçalho `Authorization: Bearer` nas duas rotas, e descrever os formatos `frv_live_<tokenId>_<segredo>` e, em homologação, `frv_test_<tokenId>_<segredo>` (RF-27, RNF-22).

#### Scenario: Token recusado
- **WHEN** o token está ausente, inválido, expirado ou revogado
- **THEN** o contrato prevê 401, com a mesma mensagem nos quatro casos e o cabeçalho `WWW-Authenticate`

#### Scenario: Projeto identificado pelo token
- **WHEN** um cliente consulta os campos aceitos no pedido
- **THEN** não há campo que escolha o projeto ou o tópico

### Requirement: Corpo do pedido de envio
O contrato SHALL exigir `to`, `subject` e ao menos um entre `text` e `html`, e aceitar `replyTo` e `metadata` como opcionais (RF-26). `to` MUST ser um único endereço (RN-25).

#### Scenario: Pedido mínimo
- **WHEN** o pedido tem `to`, `subject` e `text`
- **THEN** ele é válido pelo contrato

#### Scenario: Texto e HTML juntos
- **WHEN** o pedido tem `text` e `html`
- **THEN** ele é válido pelo contrato

#### Scenario: Pedido sem corpo de e-mail
- **WHEN** o pedido não tem `text` nem `html`
- **THEN** ele é inválido e o contrato prevê 400

#### Scenario: Mais de um destinatário
- **WHEN** `to` traz uma lista ou dois endereços separados por vírgula
- **THEN** o pedido é inválido e o contrato prevê 400

### Requirement: Campos desconhecidos recusados
O contrato MUST recusar no corpo do pedido qualquer campo que não declara, para que um recurso inexistente não seja ignorado em silêncio.

#### Scenario: Remetente informado pelo cliente
- **WHEN** o pedido traz `from`
- **THEN** ele é inválido e o contrato prevê 400, porque o remetente é o configurado para o projeto

#### Scenario: Anexo ou cópia
- **WHEN** o pedido traz `attachments`, `cc` ou `bcc`
- **THEN** ele é inválido e o contrato prevê 400

### Requirement: Limites dos campos
O contrato SHALL limitar `to` e `replyTo` a 254 caracteres, `subject` de 1 a 255 caracteres e sem quebra de linha, e `metadata` a 10 pares de texto, com chave de 1 a 64 e valor de até 256 caracteres. `text` e `html`, quando presentes, MUST NOT ser vazios.

#### Scenario: Assunto com quebra de linha
- **WHEN** `subject` contém uma quebra de linha
- **THEN** o pedido é inválido e o contrato prevê 400

#### Scenario: Metadata acima do limite
- **WHEN** `metadata` tem 11 pares ou um valor com 257 caracteres
- **THEN** o pedido é inválido e o contrato prevê 400

### Requirement: Tamanho máximo do pedido
O contrato SHALL prever 413 quando o corpo do pedido passar do tamanho configurado para o projeto, e informar que o limite é de 256, 512 ou 900 KB (RN-15).

#### Scenario: Corpo acima do limite do projeto
- **WHEN** o corpo passa do tamanho do projeto
- **THEN** o contrato prevê 413, e nada é publicado

### Requirement: Mensagem aceita
O contrato SHALL prever 202 no envio, com `messageId` (UUID), `status` igual a `recebida` e `acceptedAt` (data e hora em UTC), todos obrigatórios (RF-28, CA-17).

#### Scenario: Significado do 202
- **WHEN** a API responde 202
- **THEN** a mensagem está publicada na fila, e o contrato informa que isso não confirma a entrega ao destinatário

### Requirement: Repetição segura com Idempotency-Key
O contrato SHALL exigir no envio o cabeçalho `Idempotency-Key`, de 1 a 128 caracteres ASCII visíveis, e informar que a mesma chave, no mesmo projeto, em até 24 horas e com o mesmo conteúdo, devolve 202 com o `messageId` original, sem novo envio (RN-23, CA-19).

#### Scenario: Chave ausente
- **WHEN** o pedido não traz `Idempotency-Key`
- **THEN** o contrato prevê 400, com o erro em `Idempotency-Key`

#### Scenario: Chave em processamento
- **WHEN** outro pedido com a mesma chave e o mesmo conteúdo ainda está sendo publicado
- **THEN** o contrato prevê 409 com `Retry-After` e orienta a repetir com a mesma chave

#### Scenario: Repetição do mesmo pedido
- **WHEN** uma chave já aceita é repetida em até 24 horas com o mesmo conteúdo
- **THEN** o contrato prevê 202 com o `messageId` original

### Requirement: Chave reutilizada com outro conteúdo
O contrato SHALL prever 422 quando uma `Idempotency-Key` aceita nas últimas 24 horas, ou ainda em processamento, chega no mesmo projeto com outro conteúdo, e informar que o novo e-mail não foi enviado. A resposta MUST NOT trazer `Retry-After`, porque repetir o mesmo pedido não resolve.

#### Scenario: Novo e-mail com chave já usada
- **WHEN** uma chave já aceita chega com outro `subject`
- **THEN** o contrato prevê 422, diz em `detail` que a chave já foi usada com outro conteúdo e que o e-mail não foi enviado, e orienta a usar uma chave nova se for outro e-mail

#### Scenario: Chave em processamento com outro conteúdo
- **WHEN** a chave ainda está em processamento e o conteúdo é diferente
- **THEN** o contrato prevê 422, e não 409

#### Scenario: Mesmo conteúdo com outra formatação
- **WHEN** a repetição muda só a ordem dos campos ou os espaços do JSON
- **THEN** o contrato informa que o conteúdo é considerado o mesmo, e a resposta é o 202 original

#### Scenario: Chave depois de um 503
- **WHEN** o primeiro pedido terminou em 503 e a chave volta com outro conteúdo
- **THEN** o contrato informa que a chave está livre e que o pedido é tratado como novo

### Requirement: Cota do projeto
O contrato SHALL prever 429 com `Retry-After` quando o envio passar da cota do projeto, por segundo ou por dia (RF-29, RN-17, CA-20).

#### Scenario: Cota excedida
- **WHEN** o envio passa da cota
- **THEN** o contrato prevê 429, com `Retry-After` em segundos até a próxima tentativa

### Requirement: Serviço indisponível
O contrato SHALL prever 503 com `Retry-After` nas duas rotas. No envio, MUST informar que a resposta pede nova tentativa com a mesma `Idempotency-Key` (RNF-21).

#### Scenario: Envio com a fila fora do ar
- **WHEN** o envio responde 503
- **THEN** o contrato informa que a chave foi liberada e que o cliente deve repetir com a mesma chave, e avisa que trocá-la pode gerar e-mail duplicado

#### Scenario: Consulta com o serviço fora do ar
- **WHEN** a consulta não pode validar o token ou ler o status
- **THEN** o contrato prevê 503 com `Retry-After`

### Requirement: Consulta de status
O contrato SHALL prever 200 na consulta, com `messageId`, `status` (`recebida`, `enviada` ou `falhou`), `attempts` e `history` obrigatórios, e `lastError` quando houver falha (RF-30, RN-24). A resposta MUST NOT trazer destinatário, assunto, corpo ou `metadata`.

#### Scenario: Mensagem com falha
- **WHEN** a mensagem falhou
- **THEN** a resposta traz `status` igual a `falhou`, o motivo em `lastError` e o histórico com data e hora

#### Scenario: Mensagem reprocessada
- **WHEN** uma mensagem que falhou volta para a fila
- **THEN** o contrato informa que o `status` pode voltar de `falhou` para `recebida`, e o histórico mantém as duas passagens

### Requirement: Mensagem não encontrada
O contrato SHALL prever 404 igual para mensagem inexistente, de outro projeto ou com identificador que não é UUID, sem revelar qual é o caso.

#### Scenario: Consulta logo depois do envio
- **WHEN** o cliente consulta a mensagem nos primeiros segundos após o 202
- **THEN** o contrato avisa que pode receber 404 e orienta a consultar de novo

### Requirement: Formato único de erro
Toda resposta de erro declarada SHALL ter corpo `application/problem+json` com `type`, `title`, `status` e `detail` obrigatórios (RFC 9457), inclusive para falhas não previstas. Um 400 por campo inválido SHALL trazer `errors`, com uma mensagem por campo (CA-18).

#### Scenario: Dois campos inválidos
- **WHEN** `to` e `subject` são inválidos
- **THEN** o contrato prevê 400 com os dois campos em `errors`

#### Scenario: Corpo que não é JSON
- **WHEN** o corpo do pedido não pode ser lido como JSON
- **THEN** o contrato prevê 400 com a explicação em `detail`, sem `errors`

### Requirement: Identificação da requisição
O contrato SHALL declarar o cabeçalho `X-Request-Id` em toda resposta, de sucesso ou de erro.

#### Scenario: Erro com identificação
- **WHEN** a API responde com qualquer erro
- **THEN** a resposta traz `X-Request-Id`, que o cliente informa ao pedir suporte

### Requirement: Garantias de entrega
O contrato SHALL informar que a entrega acontece pelo menos uma vez, que o destinatário pode receber um e-mail duplicado e que não há ordem garantida entre mensagens (RN-23, RNF-20).

#### Scenario: Ler as garantias
- **WHEN** a pessoa que integra lê a descrição do contrato
- **THEN** encontra a possibilidade de duplicata e a ausência de ordem

### Requirement: Compatibilidade entre versões
Mudança incompatível MUST gerar uma nova versão no caminho (`/v2`). O contrato SHALL informar que a versão 1 pode ganhar campos de resposta e campos opcionais no pedido, e que o cliente deve ignorar campos de resposta que não conhece.

#### Scenario: Novo campo na resposta
- **WHEN** a versão 1 ganha um campo em uma resposta
- **THEN** a versão continua `/v1`, e o cliente que ignora campos desconhecidos segue funcionando
