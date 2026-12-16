# Design

## Context

A motivação está no `proposal.md`. O que condiciona a abordagem:

- O `frevo-ingest-api` ainda não tem commits, TypeScript, lint nem CI (PB-03 "A fazer"). Tem um `package.json` e um arquivo de teste do autor, `src/teste.ts`, que fica como está.
- Os repositórios do back-end são npm workspaces: as dependências ficam no `package-lock.json` do workspace.
- O rascunho do SAD já é um OpenAPI 3.1 válido, conferido com o validador escolhido abaixo. O que falta é conteúdo.
- O contrato é público. Afrouxar um limite depois é compatível; apertar exige `/v2`. Na dúvida, o mais restrito.

## Goals / Non-Goals

**Goals:**
- Um arquivo que o PB-22 implemente sem inventar regra.
- Verificação automática que rode já, sem depender da API.

**Non-Goals:**
- Gerar código, tipos ou página de documentação a partir do contrato.
- Montar a base do repositório, que é do PB-03.

## Decisions

### 1. `ingest-api.yaml` na raiz do repositório, escrito à mão
Nome definido na ADR-07. Um arquivo só, com `components` para o que se repete. **Alternativa:** gerar do Zod; a ADR-07 já descartou para esta API, porque o contrato vem antes do código.

### 2. O SAD aponta para o arquivo em vez de copiá-lo
Duas cópias divergem, e a ADR-07 diz que a referência é o arquivo. O SAD mantém as convenções, uma tabela curta de rotas e respostas e os textos sobre 409, 422, 503 e 404. **Alternativa:** manter o YAML no SAD atualizado à mão; descartada.

### 3. Onde os documentos divergem, vale a regra mais específica

| Divergência | Decisão |
| --- | --- |
| A tabela de endpoints não tem 413; o UC-01, o CA-18 e o SAD têm | 413 no contrato; corrigir a tabela |
| `GET` sem 503 na tabela e no SAD; a RNF-21 recusa os pedidos sem o Redis | 503 no contrato; corrigir a tabela |
| 409, 429 e 503 sem corpo no SAD; a convenção pede Problem Details | Corpo em todos |
| `frv_test_` ausente na descrição do token; presente na ADR-05 e na RNF-22 | Descrever os dois formatos |

### 4. Mesma chave com outro conteúdo devolve 422
Decisão do autor do projeto. Com o 202 original, que era a regra da RN-23, o cliente acharia que o novo e-mail saiu. O 422 separa três situações: 202 (já aceito), 409 (espere e repita) e 422 (a chave é de outro e-mail; não repita).

- **O que é comparado:** todos os campos do pedido (`to`, `replyTo`, `subject`, `text`, `html` e `metadata`), depois da validação. A ordem dos campos e os espaços do JSON não contam.
- **Como, no PB-23:** a chave no Redis passa a guardar um resumo SHA-256 do conteúdo, em forma normalizada: `PENDING:<messageId>:<resumo>` e `DONE:<messageId>:<resumo>`. O resumo é comparado antes do estado, por isso o 422 vale também durante o `PENDING`. O conteúdo em si não vai para o Redis.
- **Depois de um 503 ou das 24 horas:** a chave está livre, e qualquer conteúdo é aceito.

**Alternativas:** 202 original, descartada pelo motivo acima; 409, descartada porque já significa "repita com a mesma chave"; guardar o corpo para comparar, descartada por ocupar o Redis e guardar dado pessoal.

### 5. Pedido estrito, resposta tolerante
O esquema do pedido usa `additionalProperties: false`; os de resposta, não. Um `cc` ignorado em silêncio faria o cliente achar que a cópia saiu. O preço é pequeno: aceitar um campo novo depois é compatível.

O "ao menos um entre `text` e `html`" usa `if/then`, e não `anyOf`: a validação é a mesma, mas com `anyOf` o `openapi-typescript`, previsto para o front, gera o pedido como `unknown`.

### 6. Limites que os documentos não definem
São propostas desta mudança, para a revisão do tech lead:

| Campo | Limite | Motivo |
| --- | --- | --- |
| `to`, `replyTo` | 254 caracteres | Tamanho máximo prático de um endereço |
| `subject` | Sem quebra de linha | Impede injeção de cabeçalho no e-mail |
| `metadata` | Chave de 1 a 64, valor de até 256 | É gravado no banco por 90 dias, e hoje só o número de pares tem limite |
| `Idempotency-Key` | ASCII visível (`^[!-~]+$`) | Vira parte de uma chave no Redis |

Um KB equivale a 1.024 bytes, e o limite vale para o corpo do pedido inteiro, em bytes.

### 7. `type` do erro é `about:blank`
Cada status tem um só significado nesta API, então o cliente decide pelo `status`. A RFC 9457 prevê `about:blank` para esse caso. **Alternativa:** uma URI por erro; exigiria uma página ou um registro que ninguém pediu. `errors` usa o nome do campo como chave (`to`, `metadata.pedido`, `Idempotency-Key`).

### 8. `default` para falha não prevista
Um erro interno precisa do mesmo formato. Uma resposta `default` cobre isso sem somar um código às listas da Especificação. No envio, a orientação é a do 503: repetir com a mesma chave.

### 9. Ordem das verificações
O contrato descreve a ordem do UC-01: token, conteúdo e tamanho, cota, chave de idempotência. Consequência: repetir uma chave já aceita com a cota esgotada pode dar 429 antes do 202 original ou do 422. Basta o cliente repetir depois do `Retry-After`. A cota conta mensagens enviadas (RN-17), por isso a consulta não declara 429.

### 10. Ferramentas da verificação
Vitest e Ajv já estão no SAD. Entram também:

- `@seriousme/openapi-schema-validator`: valida contra o esquema oficial 3.1, usa o mesmo Ajv e acusou erro de estrutura e referência quebrada no teste que fiz com o rascunho.
- `ajv-formats`, para `email`, `uuid` e `date-time`, e `yaml`, para ler o arquivo.

**Alternativa:** Redocly CLI, com mais regras de estilo, porém bem mais dependências para um arquivo. O teste compila os esquemas com o Ajv no dialeto 2020-12, confere todos os exemplos e prova os casos inválidos da spec. O PB-22 reaproveita essa base para conferir as respostas reais.

### 11. A API de Envio lê o status direto do banco, só nas colunas da resposta
O `GET` precisa de `mensagem` e `mensagem_status`, e o SAD dizia que a API só lia tokens e projetos. Decisão do autor do projeto: leitura por coluna, sem destinatário, assunto nem `metadata`. A permissão é criada com o banco e o código (PB-06 e PB-22). Com ela, a consulta do Prisma precisa listar os campos em `select`; sem isso, ele pede todas as colunas e o banco recusa. **Alternativa:** pedir o status à API do Portal; a consulta pararia quando o portal caísse.

## Risks / Trade-offs

- [O contrato fechar sem revisão] → A ADR-07 ainda é "Proposta"; os limites da decisão 6 ficam destacados para o tech lead.
- [Cliente montar o corpo de novo a cada tentativa, por exemplo com a hora atual, e receber 422 numa repetição legítima] → O contrato orienta a repetir com o mesmo conteúdo e explica que o 422 indica que a chave já pertence a um pedido anterior.
- [Cliente reagir ao 422 trocando a chave numa repetição, e o destinatário receber dois e-mails] → O contrato e o guia (PB-29) orientam a só usar chave nova se for outro e-mail.
- [`format: email` aceitar endereço que o SMTP recusa] → O contrato só garante a forma; a falha aparece como `falhou` na consulta.
- [Contrato e código divergirem] → Só o PB-22 fecha isso, comparando as respostas reais com o contrato.

## Open Questions

Não muda o contrato; é para o PB-22:

- O SAD cita "limite por IP" entre as defesas contra token vazado, mas só o define para as rotas do portal. Se valer para a API de Envio, o 429 do envio já comporta; na consulta, seria um acréscimo.
