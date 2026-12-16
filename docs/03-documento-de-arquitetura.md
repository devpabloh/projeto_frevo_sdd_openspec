# Documento de Arquitetura (SAD) — F.R.E.V.O.

13/12/2026 · Pablo Henrique

## Visão geral

O F.R.E.V.O. é composto por um front-end React e três serviços em Node.js com TypeScript — API do Portal, API de Envio e Worker de E-mail — que se comunicam de forma assíncrona pelo Kafka e rodam no OpenShift.

Este documento descreve a arquitetura do MVP e as decisões que a sustentam. Ele complementa o [Termo de Abertura](01-termo-de-abertura.md) e a [Especificação de Requisitos](02-especificacao-de-requisitos.md).

**Atributos de qualidade prioritários**

| Atributo | O que significa no F.R.E.V.O. | Como a arquitetura responde |
| --- | --- | --- |
| Segurança | Token vazado ou acesso indevido dispara mensagens em nome da organização | Tokens em hash, rotação e revogação, cotas, aplicações sem acesso ao Kafka, segredos no Vault |
| Confiabilidade | Nenhuma mensagem aceita pode se perder | Kafka com fsync por mensagem, entrega pelo menos uma vez, idempotência, retentativas, fila de erros e pausa do consumo com o SMTP fora do ar |
| Disponibilidade do envio | Problemas no portal não podem parar os envios | API de Envio separada do portal, sem dependência síncrona dele |
| Rastreabilidade | Saber o que aconteceu com cada mensagem | Histórico de status por `messageId`, logs estruturados, auditoria |
| Extensibilidade | Novos canais sem mexer nos sistemas clientes | Canal como atributo da mensagem e do tópico; um worker por canal |
| Manutenibilidade | Time de 1 pessoa com 50% de dedicação | Código comum num só pacote, uma só linguagem no front e no back, pouca infraestrutura própria |

**Restrições**

- Back-end em Node.js com TypeScript (ADR-14); front-end em React com TypeScript.
- Implantação no OpenShift, com GitLab CI + Argo CD e segredos no HashiCorp Vault.
- Kafka e Redis fornecidos pela infraestrutura; PostgreSQL como banco relacional.
- Autenticação própria no portal (login local) no MVP.

**Princípios**

1. As aplicações clientes só falam HTTP com a API de Envio; nunca acessam o Kafka.
2. Toda mensagem aceita (202) já está persistida e publicada.
3. Os serviços não guardam estado em memória; podem ter várias réplicas.
4. Configuração de fila é dado do portal, aplicada no Kafka pelo próprio F.R.E.V.O.

## C4 nível 1 — Contexto

O F.R.E.V.O. atende três tipos de usuário e depende de três sistemas fora do seu controle: o servidor SMTP, o cluster Kafka e o Vault da ATI.

```mermaid
flowchart LR
  usuario["Usuário e aprovador<br/><i>Pessoa</i>"] -- usa o portal --> frevo
  admin["Administrador e gestor<br/><i>Pessoa</i>"] -- administra --> frevo
  clientes["Sistemas clientes<br/><i>Sistema externo</i>"] -- API de Envio --> frevo
  frevo["<b>F.R.E.V.O.</b><br/>Fila de Roteamento de<br/>Eventos e Operações<br/><i>Sistema em foco</i>"]
  frevo -- e-mails --> smtp["Servidor SMTP<br/><i>Sistema externo</i>"]
  smtp -- entrega --> dest["Destinatários<br/><i>Pessoa</i>"]
  frevo -- mensagens --> kafka["Cluster Kafka<br/><i>Plataforma da ATI</i>"]
  frevo -- segredos --> vault["HashiCorp Vault<br/><i>Plataforma da ATI</i>"]
  classDef foco fill:#EAF2FF,stroke:#006FFD,stroke-width:2px
  class frevo foco
```

Pessoas usam o portal; sistemas clientes usam apenas a API de Envio. Os destinatários nunca interagem com o F.R.E.V.O.: recebem o e-mail pelo SMTP.

## C4 nível 2 — Containers

O F.R.E.V.O. constrói quatro containers — front-end, API do Portal, API de Envio e Worker de E-mail — e usa PostgreSQL, Redis, Kafka e SMTP da plataforma.

```mermaid
flowchart LR
  pessoas["Pessoas<br/>navegador"] --> front["Front-end<br/>React 19 · nginx"]
  front --> portal["API do Portal<br/>Node.js 26 · Express 5"]
  portal --> pg[("PostgreSQL<br/>dados e status")]
  clientes["Sistemas clientes<br/>HTTP + token"] --> envio["API de Envio<br/>Node.js 26 · Express 5"]
  envio --> kafka[["Kafka<br/>tópicos e DLQ"]]
  kafka --> worker["Worker de e-mail<br/>Node.js 26"]
  portal -- cria tópicos --> kafka
  worker -- grava status --> pg
  envio -- "token, cota, idempotência" --> redis[("Redis<br/>tokens e sessões")]
  worker -- envia --> smtp["Servidor SMTP<br/>TLS"]
  classDef own fill:#EAF2FF,stroke:#006FFD,stroke-width:2px
  class front,portal,envio,worker own
```

Em azul, os containers construídos pelo F.R.E.V.O.; os demais são da plataforma da ATI ou externos.

A API do Portal também grava sessões e hashes de token no Redis, todos os serviços leem segredos do Vault, e a API de Envio lê o PostgreSQL para validar um token fora do cache e para consultar o status de uma mensagem; essas ligações ficaram fora do desenho para não cruzar as linhas.

| Container | Tecnologia | Responsabilidade |
| --- | --- | --- |
| Front-end | React 19, Vite, Tailwind, nginx não-root | Portal: cadastro, login, projetos, tokens, configuração da fila, mensagens |
| API do Portal | Node.js 26, Express 5, Zod, Prisma, express-session | Contas, projetos, aprovação, tokens, configuração e provisionamento de tópicos, consultas, retenção |
| API de Envio | Node.js 26, Express 5, Zod, Prisma (leitura), cliente Kafka da Confluent, rate-limiter-flexible | Valida token, conteúdo, cota e idempotência; publica no Kafka; consulta o status das mensagens |
| Worker de E-mail | Node.js 26, cliente Kafka da Confluent, Nodemailer, Prisma | Consome, envia, pausa com o SMTP fora do ar, faz retentativas, move para a DLQ, aplica a supressão e grava status (inclusive pelo consumidor de status) |
| PostgreSQL | Plataforma da ATI | Dados do portal, metadados e status das mensagens, auditoria |
| Redis | Plataforma da ATI | Cache de tokens, cotas, chaves de idempotência, sessões |
| Kafka | Plataforma da ATI | Tópicos por projeto, tópicos de retentativa e fila de erros |

## C4 nível 3 — Componentes

Na API de Envio, o token é validado antes de qualquer outra etapa e a publicação no Kafka é a última; o worker só conhece a mensagem pelo tópico.

```mermaid
flowchart TB
  subgraph envio["API de Envio"]
    direction TB
    f["<b>TokenAuthMiddleware</b><br/>valida o token no Redis, sem Redis: 503"]
    c["<b>MessageController</b><br/>POST e GET /v1/messages, valida o corpo com Zod"]
    q["<b>QuotaService</b><br/>cota por projeto com rate-limiter-flexible no Redis"]
    i["<b>IdempotencyService</b><br/>chave PENDING (30 s), DONE após o publish"]
    p["<b>MessagePublisher</b><br/>produtor idempotente, acks=all"]
    f --> c --> q --> i --> p
  end
  subgraph worker["Worker de E-mail"]
    direction TB
    sp["<b>StatusProjector</b><br/>grupo frevo-status: grava recebida"]
    l["<b>MessageListener</b><br/>assina os tópicos, checa supressão"]
    co["<b>EmailComposer</b><br/>monta a mensagem com o remetente do projeto"]
    cb["<b>SmtpCircuitBreaker</b><br/>SMTP fora do ar: pausa o consumo"]
    s["<b>EmailSender</b><br/>Nodemailer via SMTP com TLS"]
    st["<b>StatusRecorder</b><br/>grava enviada ou falhou"]
    r["<b>RetryHandler</b><br/>4xx: tópico .retry, volta ao listener"]
    dl["<b>DltHandler</b><br/>5xx ou esgotadas: fila de erros e supressão"]
    l --> co --> cb --> s --> st
    s --> r
    s --> dl
  end
  p -- via Kafka --> sp
  p -- via Kafka --> l
```

A API do Portal segue a mesma organização em camadas (controller, serviço, repositório), com estes componentes principais:

| Componente | Responsabilidade |
| --- | --- |
| AuthController e middlewares de segurança | Cadastro, confirmação de e-mail, login, logout, recuperação de senha, sessão e CSRF |
| ProjectService | Cadastro e desativação de projetos |
| MemberService | Membros do projeto, com ao menos um responsável ativo |
| ApprovalService | Fila de solicitações, aprovação e recusa, regra de não aprovar a própria |
| TokenService | Geração, rotação (24h ou revogação), limite de 2 ativos, versão da chave HMAC, sincronização com o Redis |
| QueueConfigService | Validação das faixas, perfis, histórico e envio para aprovação |
| TopicProvisioner | Cria e altera o tópico do projeto e o de retentativa pela Admin API do Kafka, respeitando o teto de partições |
| MessageQueryService | Listagem, detalhe e painel a partir do PostgreSQL |
| DlqReprocessService | Reenvio de mensagens da fila de erros para o tópico do projeto, a partir da partição e do offset gravados |
| SuppressionService | Consulta e liberação de endereços da lista de supressão |
| UserAdminService | Papéis, desativação de usuários e primeiro administrador |
| RecipientDataService | Localizar e remover dados de mensagens por destinatário (RF-45) |
| AuditService | Registro e consulta de ações sensíveis |
| RetentionJob | CronJob com a imagem da API do Portal: limpeza diária dos dados vencidos e gravação dos números diários do painel (ADR-10) |

## Integração

Três fluxos concentram a integração entre os componentes: o envio de uma mensagem, a validação e rotação de tokens e a aplicação da configuração da fila.

**Envio de uma mensagem**

```mermaid
sequenceDiagram
  participant App as Aplicação
  participant API as API de Envio
  participant R as Redis
  participant K as Kafka
  participant CS as Consumidor de status
  participant W as Worker
  participant PG as PostgreSQL
  participant SMTP as SMTP
  App->>API: 1 · POST
  API->>R: 2 · reserva (token, cota e chave PENDING)
  API->>K: 3 · publica
  API->>R: 4 · DONE após a confirmação
  API-->>App: 5 · 202 + id
  Note over K,PG: grupo frevo-status
  K->>CS: 6 · consome
  CS->>PG: 7 · recebida
  Note over K,SMTP: grupo de envio
  K->>W: 8 · consome
  W->>SMTP: 9 · envia
  W->>PG: 10 · enviada
```

No passo 2, a API também consulta a cota e reserva a chave de idempotência no Redis. O passo 6 é feito pelo consumidor de status, em consumer group próprio e separado do envio, para que a mensagem apareça no portal sem esperar o SMTP (ADR-06). Se o SMTP falhar no passo 7, a mensagem passa pelos tópicos de retentativa (intervalo mínimo de 30 s, até o limite do projeto) e, esgotadas as tentativas, vai para a fila de erros com status "falhou".

**Tópicos por projeto**

| Tópico | Uso |
| --- | --- |
| `frevo.email.p.<id>` | Mensagens do projeto, com a configuração aprovada; `<id>` é o UUID do projeto |
| `frevo.email.p.<id>.retry` | Retentativas do projeto: um único tópico, com o horário da próxima tentativa no cabeçalho (ADR-12) |
| `frevo.email.dlq` | Fila de erros compartilhada, com o projeto no cabeçalho e retenção de 7 dias; partição e offset de cada mensagem ficam em `mensagem_status` |

O worker assina os tópicos por padrão de nome, em listeners separados para os tópicos principais e os de retentativa, com `topic.metadata.refresh.interval.ms` de 30 s para enxergar um projeto novo em até meio minuto. O prefixo `p.` impede que o padrão pegue a fila de erros. O consumidor de status (`frevo-status`) assina os mesmos tópicos principais.

Cada mensagem no Kafka leva `messageId`, `projectId`, `idempotencyKey`, número da tentativa e o contexto de rastreio (OpenTelemetry) nos cabeçalhos; o corpo segue o esquema `EmailMessage` do contrato.

**Validação e rotação de tokens**

1. A API do Portal gera o token, grava o HMAC (com a versão da chave) no PostgreSQL e no Redis (`token:<tokenId>`) com TTL igual à expiração. A validade é do acesso do projeto: 6 meses, com aviso por e-mail 30 dias antes para o responsável solicitar a renovação, que passa por aprovação (RF-48). Tokens gerados por rotação herdam a data de expiração; só a renovação aprovada estende o prazo (RN-29).
2. A API de Envio extrai o `tokenId`, busca no Redis, recalcula o HMAC e compara em tempo constante; sem cache, consulta o PostgreSQL e repovoa. Um `tokenId` inexistente fica em cache negativo por 60 s, para que tokens aleatórios não virem consultas ao banco.
3. Na rotação com carência, o token anterior recebe TTL de 24h no Redis e data de expiração no banco; na revogação imediata, a chave é apagada do Redis.
4. Com o Redis indisponível, a API de Envio recusa os pedidos com 503 (falha fechada, RNF-21).

**Aplicação da configuração da fila**

1. O QueueConfigService valida as faixas e, se o perfil exigir, cria uma solicitação de aprovação.
2. Aprovada a configuração, o TopicProvisioner confere o teto de partições, contando o tópico de retentativa, e cria ou altera os dois tópicos pela Admin API, com o `@platformatic/kafka` (`createTopics`, `incrementalAlterConfigs`, `createPartitions`).
3. A cota de vazão é atualizada na API de Envio, que a aplica com o `rate-limiter-flexible`. Não há cota de produtor no Kafka por projeto: a API de Envio usa um único produtor, e uma cota no cluster limitaria todos os projetos juntos.
4. O resultado (aplicada, com erro ou pendente de capacidade) fica no histórico da configuração; nos dois últimos casos, o administrador recebe um e-mail.

## Stack tecnológica

O back-end usa Node.js 26 (LTS), TypeScript 6 e Express 5, com um repositório por serviço; o front-end segue o boilerplate `frevo_frontend` (React 19, Vite 8, TypeScript 6, Tailwind 4), com quatro bibliotecas a acrescentar e dois ajustes para o OpenShift.

**Back-end**

| Camada | Escolha | Por quê |
| --- | --- | --- |
| Linguagem | TypeScript 6 em modo `strict` | Mesma linguagem e mesma versão do front; o `typescript-eslint` ainda não aceita o TypeScript 7 |
| Ambiente | Node.js 26 (LTS), imagem `node:26-slim` ou UBI, sem root | Linha LTS mais recente, com suporte até abril de 2029 |
| Framework web | Express 5 | Erros de rotas assíncronas chegam ao tratador de erros sem código extra (ADR-09) |
| Organização e build | npm workspaces; `tsx` em desenvolvimento e `tsc` para a imagem | Um repositório por serviço e um pacote comum, reunidos numa pasta só no desenvolvimento (ADR-02); em produção roda JavaScript compilado, sem `tsx` |
| Validação | Zod 4 | Faixas da configuração da fila, conteúdo das mensagens e segredos lidos na subida; `z.strictObject` recusa campo desconhecido |
| Persistência | Prisma 7 com `@prisma/adapter-pg` + PostgreSQL | Consultas tipadas a partir do esquema. Fixar a versão 7: em dez/2026, instalar `prisma` sem versão traz a 8 ainda em release candidate |
| Migrações | Prisma Migrate | Esquema versionado junto do código, em SQL que pode ser editado |
| Mensageria (API de Envio e Worker) | `@confluentinc/kafka-javascript` | Produtor idempotente, lz4, assinatura por padrão de nome e pausa por partição |
| Mensageria (API do Portal) | `@platformatic/kafka` | Admin API completa: o cliente da Confluent não expõe `incrementalAlterConfigs`, necessário para alterar a fila de um projeto ativo |
| Cache e cotas | `redis` (node-redis) + `rate-limiter-flexible` | Validação de token sem ir ao banco; cota por projeto, em mensagens e em bytes, compartilhada entre réplicas |
| Sessão do portal | `express-session` + `connect-redis` | Sessão revogável e compartilhada entre réplicas (ADR-04) |
| Segurança HTTP | `helmet`, `csrf-sync`, `cors` (só em desenvolvimento) e `argon2` | Cabeçalhos, CSRF por sessão e hash de senha (ADR-04, ADR-08) |
| E-mail | Nodemailer | SMTP com TLS, sem dependência de fornecedor |
| Upload da foto | `multer`, em memória e limitado a 200 KB | Foto gravada no próprio banco |
| Documentação da API | Contrato OpenAPI versionado na API de Envio; `@asteasolutions/zod-to-openapi` + `swagger-ui-express` na API do Portal | Contrato da API de Envio é a referência para clientes (ADR-07) |
| Observabilidade | `pino` e `pino-http`, `@prometheus-io/client`, OpenTelemetry | Logs em JSON com campos sensíveis removidos, métricas e rastreio por `messageId`; o `@prometheus-io/client` é a biblioteca oficial do Prometheus |
| Testes | Vitest, Supertest, Ajv (com `ajv-formats`), `@seriousme/openapi-schema-validator` e `yaml` para o contrato, Testcontainers (PostgreSQL, Kafka, Redis, Toxiproxy e Mailpit) | Testes de integração reais, contrato verificado e o mesmo executor de testes do front |
| Qualidade | ESLint 10 com `typescript-eslint`, Prettier, Husky, lint-staged, commitlint, cobertura do Vitest, SonarQube (se disponível na ATI) | Mesmas regras do front; formatação e cobertura no pipeline |

**Repositórios do subgrupo `frevo` no GitLab**

| Repositório | Conteúdo |
| --- | --- |
| `frevo-common` | Pacote `@frevo/common`: modelo de domínio, esquema, cliente e migrações Prisma, esquemas Zod, validação e hash de token, formato das mensagens no Kafka |
| `frevo-portal-api` | API do Portal: autenticação, projetos, aprovação, tokens, configuração da fila, consultas |
| `frevo-ingest-api` | API de Envio: recebimento, validação, cota e publicação; contrato `ingest-api.yaml` |
| `frevo-email-worker` | Consumo, envio SMTP, retentativas, fila de erros e status |
| `frevo-frontend` | Portal web |
| `frevo-workspace` | Ambiente de desenvolvimento: npm workspaces, serviços locais e documentação do projeto |

Pasta de trabalho no desenvolvimento:

```text
frevo-workspace/
├── package.json              # npm workspaces apontando para repos/*
├── compose.yaml              # PostgreSQL, Redis, Kafka e Mailpit locais
├── docs/                     # estes documentos
└── repos/                    # fora do Git do workspace; cada pasta é um repositório
    ├── frevo-common/
    ├── frevo-portal-api/
    ├── frevo-ingest-api/
    ├── frevo-email-worker/
    └── frevo-frontend/
```

**Front-end**

Já definido no boilerplate: React 19, React Router 8, Vite 8, TypeScript 6, Tailwind 4 (com `cva` e `tailwind-merge`), Vitest 5 com Testing Library, ESLint 10 (com `jsx-a11y`), Prettier, Husky, lint-staged e commitlint.

A acrescentar:

| Biblioteca | Para quê |
| --- | --- |
| TanStack Query | Chamadas à API, cache e estados de carregamento e erro |
| React Hook Form + Zod | Formulários e validação (cadastro, configuração da fila) |
| lucide-react | Ícones da interface, os mesmos do Design System |
| openapi-typescript + openapi-fetch | Tipos e cliente HTTP gerados do contrato OpenAPI |
| MSW | Simular a API nos testes de componentes |

Ajustes no boilerplate para o ambiente da ATI:

1. **Imagem não-root.** O OpenShift executa containers com usuário aleatório sem privilégio, e o `nginx:alpine` escuta na porta 80 como root. Trocar por `nginxinc/nginx-unprivileged` na porta 8080.
2. **Configuração em tempo de execução.** Hoje `VITE_API_URL` entra no build, o que exige uma imagem por ambiente. Ler a URL de um `config.js` montado no deploy permite promover a mesma imagem de homologação para produção pelo Argo CD.
3. **Pipeline.** O repositório usa GitHub Actions e ghcr.io; na ATI, o pipeline equivalente é criado pelo time de infraestrutura, com as mesmas etapas (format, lint, typecheck, testes, build).

Fontes: [versões do Node.js](https://nodejs.org/en/about/previous-releases), [confluent-kafka-javascript](https://github.com/confluentinc/confluent-kafka-javascript), [@platformatic/kafka](https://github.com/platformatic/kafka), [Prisma Migrate — personalizar migrações](https://www.prisma.io/docs/orm/prisma-migrate/workflows/customizing-migrations), [repositório frevo\_frontend](https://github.com/devpabloh/frevo_frontend).

## Architecture Decision Records

Quatorze decisões sustentam a arquitetura; três já estão aceitas pelo Termo de Abertura e onze estão propostas para validação com o tech lead no marco M1.

| ADR | Decisão | Status |
| --- | --- | --- |
| ADR-01 | Separar API do Portal, API de Envio e Worker de E-mail | Aceita |
| ADR-02 | Um repositório por serviço, com um pacote comum | Proposta |
| ADR-03 | Kafka como fila, sem acesso das aplicações; um tópico por projeto e canal | Aceita |
| ADR-04 | Sessão com cookie HttpOnly e express-session no portal, em vez de JWT | Proposta |
| ADR-05 | Tokens de API aleatórios guardados como HMAC-SHA-256, com cache no Redis | Proposta |
| ADR-06 | Kafka como fonte da verdade do envio: publicar antes de gravar status | Proposta |
| ADR-07 | Contrato OpenAPI primeiro na API de Envio | Proposta |
| ADR-08 | Login local no MVP, senhas com Argon2id | Aceita |
| ADR-09 | Express 5 com I/O assíncrono, um processo por pod | Proposta |
| ADR-10 | Retenção do histórico por limpeza diária agendada | Proposta |
| ADR-11 | Pausar o consumo com o SMTP indisponível, em vez de gastar retentativas | Proposta |
| ADR-12 | Topologia de tópicos: ID imutável no nome, um tópico de retentativa por projeto, fila de erros compartilhada | Proposta |
| ADR-13 | E-mails do próprio portal enviados pelo F.R.E.V.O., por um projeto interno | Proposta |
| ADR-14 | Back-end em Node.js com TypeScript | Proposta |

### ADR-01 · Separar Portal, Envio e Worker

**Contexto.** Pessoas e sistemas usam o F.R.E.V.O. de formas diferentes: autenticação, volume e disponibilidade exigida não são os mesmos. **Decisão.** Três serviços implantados separadamente: API do Portal (pessoas), API de Envio (sistemas) e Worker de E-mail. **Consequências.** O envio continua com o portal fora do ar e cada serviço escala sozinho. Em troca, há três deploys e o código comum precisa de um pacote compartilhado (ADR-02).

### ADR-02 · Um repositório por serviço e um pacote comum

**Contexto.** Os três serviços são implantados separadamente (ADR-01), mas compartilham o esquema do banco, validações e o formato das mensagens, e uma única pessoa mantém todos. **Decisão.** No GitLab, o subgrupo `frevo` tem um repositório por serviço, um para o front-end e um para o código comum (`frevo-common`), publicado como pacote npm privado (`@frevo/common`) no registro do GitLab. No desenvolvimento, o repositório `frevo-workspace` reúne todos numa pasta só, com npm workspaces, para que uma alteração no código comum apareça nos serviços sem publicar o pacote: o `package.json` do `frevo-common` tem, para cada parte do pacote (a principal e a `/db`, com o cliente do banco), uma entrada para o código-fonte, usada só no desenvolvimento pela condição `frevo-source`, e outra para o compilado, usada em produção. **Consequências.** Cada serviço tem pipeline, versão e permissões próprios, e nenhum importa código do outro. Em troca, uma mudança no código comum exige publicar uma versão nova do pacote e atualizá-la em cada serviço, nessa ordem. Cada serviço mantém o próprio `package-lock.json`, gerado com `npm install --package-lock-only --workspaces=false`, porque o npm workspaces só cria o da raiz. **Alternativa descartada.** Um só repositório para os três serviços: mudanças num único merge, mas com pipeline, versões e permissões compartilhados.

### ADR-03 · Kafka sem acesso das aplicações; tópico por projeto

**Contexto.** Cada projeto pode escolher a configuração da fila, dentro de limites, e as aplicações usam qualquer linguagem. **Decisão.** As aplicações só chamam a API de Envio por HTTP. O F.R.E.V.O. cria um tópico `frevo.<canal>.p.<id>` por projeto, aplicando a configuração aprovada pela Admin API (nomes e retentativas no ADR-12). Só a conta de serviço do F.R.E.V.O. tem ACL de administração, e a criação automática de tópicos fica desligada. **Consequências.** Nenhuma aplicação precisa de cliente Kafka nem de credencial do cluster. O número de partições cresce com os projetos, por isso há um teto (RN-22).

### ADR-04 · Sessão com cookie no portal

**Contexto.** O portal é uma SPA servida no mesmo domínio da API do Portal; o logout e a revogação precisam ser imediatos. **Decisão.** Sessão no servidor com `express-session` e `connect-redis`, cookie `HttpOnly`, `Secure`, `SameSite=Strict`, e proteção CSRF com `csrf-sync`. O front e a API ficam no mesmo domínio (`/api` atrás da mesma rota). **Consequências.** Nenhum token fica acessível ao JavaScript e o logout invalida a sessão na hora. Se no futuro o portal for consumido por outro domínio ou integrar SSO, a decisão é revista. **Alternativa descartada.** JWT em `localStorage`: exposto a XSS e sem revogação imediata.

### ADR-05 · Formato e armazenamento dos tokens de API

**Contexto.** O token é validado em toda requisição da API de Envio; precisa ser rápido de validar e inútil se o banco vazar. **Decisão.** Token no formato `frv_live_<tokenId>_<segredo>`, com segredo de 256 bits aleatórios. Guardado como HMAC-SHA-256 com uma chave (pepper) lida do Vault. A API de Envio busca pelo `tokenId` no Redis, recalcula o HMAC e compara em tempo constante; se não achar, consulta o banco e repovoa o cache. **Consequências.** Validação em microssegundos; um vazamento do banco não expõe tokens utilizáveis. Bcrypt e Argon2 ficam só para senhas, que têm pouca entropia. Revogar = apagar a chave no Redis e marcar no banco (RNF-06). O registro guarda a versão da chave HMAC, para que a chave possa ser trocada sem invalidar todos os tokens de uma vez. Validade padrão de 6 meses, cache negativo de 60 s para tokenId inexistente e tokens frv\_test\_ em homologação, que passam por todo o fluxo mas não chegam ao SMTP.

### ADR-06 · Kafka como fonte da verdade do envio

**Contexto.** Gravar no banco e publicar no Kafka na mesma requisição cria o risco de um dar certo e o outro não (escrita dupla). **Decisão.** A API de Envio reserva a chave de idempotência no Redis de forma provisória e só a marca como aceita depois que o Kafka confirma a publicação (produtor idempotente, `acks=all`). A chave `idem:<projeto>:<chave>` passa por três estados:

- **Livre:** a requisição grava `PENDING:<messageId>:<resumo>` com `SET NX` e TTL de 30 s, e publica no tópico.
- **PENDING (30 s):** outra requisição com a mesma chave e o mesmo conteúdo recebe **409** com `Retry-After`. Se a publicação falhar, a API apaga a reserva por um script Lua que só apaga se o valor ainda for o seu `PENDING`, e responde **503**. Se o pod cair antes de publicar, o TTL libera a chave.
- **DONE (24h):** gravado como `DONE:<messageId>:<resumo>` só depois da confirmação do Kafka; a API então responde **202**. Uma requisição repetida, com o mesmo conteúdo, recebe 202 com o `messageId` original.

O `<resumo>` é o SHA-256 do conteúdo do pedido, depois da validação e em forma normalizada: a ordem dos campos e os espaços do JSON não contam. Ele é comparado antes do estado; se for diferente, em `PENDING` ou em `DONE`, a API responde **422** e não publica nada, para o cliente saber que o novo e-mail não foi enviado (RN-23). O conteúdo em si não vai para o Redis.

A API de Envio não grava no banco; só lê, para validar um token fora do cache e para responder à consulta de status (`GET /messages/{messageId}`). Um consumidor de status, no serviço `frevo-email-worker` mas com consumer group próprio (`frevo-status`), lê os tópicos dos projetos e grava a mensagem com status "recebida" logo depois da publicação; os status seguintes vêm do worker de envio. Como os dois consumer groups andam separados, o portal enxerga a mensagem mesmo com o SMTP lento ou o envio parado. Uma mensagem que o consumidor de status não consegue gravar depois de 3 tentativas vai para a fila de erros, com o motivo, em vez de travar a partição. **Consequências.** Toda mensagem com 202 está gravada em disco no Kafka (fsync por mensagem, RN-16), sem escrita dupla, e um 503 nunca deixa a chave presa: o retry com a mesma chave publica de novo. O TTL do `PENDING` precisa ser maior que o tempo máximo de publicação, por isso o produtor usa `request.timeout.ms=5000` e `message.timeout.ms=10000`; com o Kafka fora do ar, o 503 sai em até 10 s. `linger.ms=0` evita que o produtor segure cada mensagem à espera de um lote. Um timeout em que o Kafka gravou a mensagem mas a confirmação se perdeu gera duplicata no retry; o desenho aceita duplicar para não perder. O status no portal aparece com atraso de segundos. Retentativas e fila de erros seguem o ADR-12; com o SMTP fora do ar, o consumo pausa (ADR-11). **Alternativa descartada.** Transactional outbox: mais robusta, mas exige tabela, publicador e monitoramento extras para o tamanho do time.

### ADR-07 · Contrato OpenAPI primeiro na API de Envio

**Contexto.** A API de Envio é o contrato público usado por sistemas de outros times. **Decisão.** O arquivo `ingest-api.yaml` (OpenAPI 3.1) fica versionado no repositório `frevo-ingest-api` e é a referência; o código implementa o contrato e testes com Ajv verificam a aderência das respostas. A API do Portal é documentada a partir dos esquemas Zod, com `zod-to-openapi`. O front gera tipos dos dois contratos com openapi-typescript. **Consequências.** Mudanças de contrato são revisadas antes do código. Mudança incompatível exige nova versão (`/v2`).

### ADR-08 · Login local no MVP

**Contexto.** O Termo de Abertura define autenticação própria no MVP. **Decisão.** Cadastro e login com e-mail e senha; senha com Argon2id (pacote `argon2`); bloqueio após 5 tentativas (RN-03). **Consequências.** O F.R.E.V.O. passa a guardar credenciais e responde por recuperação de senha. Uma futura integração com SSO entra como outra forma de login que cria a mesma sessão, sem mudar o restante.

### ADR-09 · Express 5 com I/O assíncrono

**Contexto.** A API de Envio precisa de alta concorrência e passa a maior parte do tempo esperando Redis e Kafka. **Decisão.** Express 5 com `async/await` e um processo Node.js por pod. **Consequências.** Código simples, fácil de testar e depurar, e muitas requisições simultâneas por processo. Em troca, uma tarefa pesada de CPU trava todas as requisições do pod: o Argon2id roda fora do event loop (o pacote `argon2` usa as threads do libuv), o corpo é limitado a 900 KB e a escala é por réplicas, não por threads.

### ADR-10 · Retenção por limpeza agendada

**Contexto.** O histórico de mensagens tem dados pessoais e prazo de retenção (RNF-12). **Decisão.** Um CronJob diário do OpenShift, com a imagem da API do Portal e `concurrencyPolicy: Forbid`, remove o conteúdo e os destinatários das mensagens vencidas, mantendo só dados agregados e o status. No Kafka, a retenção do tópico (máximo de 7 dias) já limita o tempo. **Consequências.** A limpeza não depende das réplicas do portal nem de trava no banco; como um CronJob pode, em casos raros, rodar duas vezes, o job é idempotente. O painel mantém os números históricos; se o volume crescer muito, a tabela passa a ser particionada por mês.

### ADR-11 · Pausar o consumo com o SMTP indisponível

**Contexto.** Com o SMTP fora do ar, o worker consumiria cada mensagem, falharia, gastaria as retentativas e mandaria tudo para a fila de erros em poucos minutos. **Decisão.** O worker separa três tipos de falha. Falha de infraestrutura (sem conexão, timeout, 421) abre um circuit breaker e pausa as partições em consumo (`consumer.pause()`); um teste periódico de conexão (`transporter.verify()`, do Nodemailer) retoma o consumo. A pausa vale só para as partições já atribuídas: a cada rebalanceamento com o circuito aberto, o worker pausa também as partições novas. Falha temporária da mensagem (4xx) vai para o tópico de retentativa. Falha permanente (5xx, destinatário inválido) vai direto para a fila de erros e põe o endereço na lista de supressão. **Consequências.** Uma queda do SMTP só acumula mensagens no tópico, sem perda, desde que dure menos que a retenção mínima de 3 dias (RN-14). O alerta passa a ser "consumo pausado há mais de 5 minutos", e não uma enxurrada na fila de erros.

### ADR-12 · Topologia de tópicos

**Contexto.** Os clientes Kafka para Node.js não trazem retentativa com atraso pronta, e o desenho precisa respeitar a criação automática desligada, as ACLs e o número de retentativas variável por projeto (RN-18). **Decisão.** Nomes com ID imutável e prefixo reservado: `frevo.<canal>.p.<id>` para as mensagens e `frevo.<canal>.p.<id>.retry` para as retentativas, os dois criados pelo TopicProvisioner; fila de erros `frevo.<canal>.dlq`, compartilhada, com retenção de 7 dias. A retentativa usa um tópico só por projeto, com o horário da próxima tentativa e o número da tentativa no cabeçalho; um listener próprio lê o limite do projeto e pausa a partição até o horário. O worker assina os tópicos por padrão de nome, com `topic.metadata.refresh.interval.ms` de 30 s e `partition.assignment.strategy=cooperative-sticky`, para que um projeto novo não interrompa a leitura dos outros. Partição e offset de cada mensagem na fila de erros ficam em `mensagem_status`. **Consequências.** Cada projeto ocupa as partições do tópico principal e do de retentativa, e o teto (RN-22) conta os dois. Um nome de projeto nunca colide com um tópico do sistema. O reprocessamento lê só os offsets do projeto, sem varrer a fila de erros. **Alternativa descartada.** Um tópico por atraso (30 s, 2 min, 10 min): dispensa pausar a partição, mas fixa os intervalos e multiplica as partições contadas no teto.

### ADR-13 · E-mails do portal pelo próprio F.R.E.V.O.

**Contexto.** O portal envia e-mails (confirmação de cadastro, recuperação de senha, avisos ao administrador). Enviar direto pelo SMTP espalharia credenciais, o problema 4 do Termo de Abertura. **Decisão.** A API do Portal envia esses e-mails pela API de Envio, com um projeto interno (`frevo-interno`) criado na implantação. Até a R3, quando a API de Envio fica pronta, uma implementação da mesma interface envia direto ao SMTP de teste da homologação. **Consequências.** O F.R.E.V.O. passa a ser o primeiro cliente de si mesmo, e as credenciais de SMTP ficam só no worker. Se a API de Envio cair, a recuperação de senha também para; o alerta da API de Envio cobre os dois casos.

### ADR-14 · Back-end em Node.js com TypeScript

**Contexto.** O front-end usa TypeScript, e uma única pessoa mantém o front e o back. Os serviços passam a maior parte do tempo esperando banco, Redis, Kafka e SMTP. **Decisão.** Os três serviços usam Node.js 26 com TypeScript, Express 5, Zod e Prisma. **Consequências.** Uma só linguagem no projeto inteiro, com as mesmas ferramentas de lint, formatação, commit e teste. Em troca, sessão, CSRF, consumo com pausa e agendamento são montados com bibliotecas menores e código próprio, o que exige mais testes. São dois clientes Kafka, um por função, porque nenhum cobre sozinho assinatura por padrão de nome e alteração de tópicos. O cliente da Confluent é um binário nativo, então cada atualização do Node.js exige uma versão compatível dele.

## Modelo de dados

Treze tabelas no PostgreSQL, todas ligadas ao projeto ou ao usuário; o corpo dos e-mails não é gravado no banco (ver LGPD).

```mermaid
erDiagram
  usuario ||--o{ verificacao_usuario : "verifica"
  usuario ||--o{ projeto_membro : "participa"
  projeto ||--o{ projeto_membro : "tem"
  projeto ||--o{ token : "tem"
  projeto ||--o{ config_fila : "configura"
  config_fila ||--o{ config_fila_historico : "registra"
  projeto ||--o{ mensagem : "envia"
  mensagem ||--o{ mensagem_status : "historico"
  projeto ||--o{ solicitacao : "recebe"
  projeto ||--o{ envio_diario : "agrega"
  projeto ||--o{ supressao : "bloqueia"
  usuario ||--o{ auditoria : "gera"
  usuario ||--o{ solicitacao : "aprova"

  usuario {
    uuid id PK
    string email UK
    string senha_hash
    string papel
    boolean ativo
    timestamptz bloqueado_ate
    timestamptz criado_em
  }
  verificacao_usuario {
    uuid id PK
    uuid usuario_id FK
    string tipo
    string hash
    timestamptz expira_em
    timestamptz usado_em
    timestamptz criado_em
  }
  projeto {
    uuid id PK
    string client_id UK
    string nome
    string descricao
    string remetente
    timestamptz acesso_expira_em
    string finalidade
    boolean dados_sensiveis
    string status
  }
  projeto_membro {
    uuid projeto_id PK, FK
    uuid usuario_id PK, FK
    string papel_no_projeto
    timestamptz desde
  }
  token {
    uuid id PK
    uuid projeto_id FK
    string hash "HMAC"
    int versao_chave
    timestamptz expira_em
    string status
  }
  config_fila {
    uuid projeto_id PK, FK
    string canal PK
    string perfil
    int particoes
    int retencao_dias
    int tamanho_max_kb
    string vazao
    int retentativas
    string status
  }
  config_fila_historico {
    uuid id PK
    uuid projeto_id FK
    string canal FK
    string campo
    string valor_anterior
    string valor_novo
    uuid alterado_por FK
  }
  mensagem {
    uuid id PK "messageId"
    uuid projeto_id FK
    string chave_idempotencia
    string destinatario
    string assunto
    string status
    int tentativas
  }
  mensagem_status {
    uuid id PK
    uuid mensagem_id FK
    string status
    string motivo
    int dlq_particao
    bigint dlq_offset
    timestamptz registrado_em
  }
  envio_diario {
    uuid projeto_id PK, FK
    date dia PK
    int enviadas
    int falhas
  }
  supressao {
    uuid projeto_id PK, FK
    string email PK
    string motivo
    timestamptz expira_em
  }
  auditoria {
    uuid id PK
    uuid usuario_id FK
    string acao
    string alvo
    string ip
    timestamptz registrado_em
  }
  solicitacao {
    uuid id PK
    uuid projeto_id FK
    string tipo
    string status
    uuid aprovador_id FK
    timestamptz criada_em
  }
```

O desenho mostra as chaves e os campos principais; a lista completa de campos está na [Especificação de Requisitos](02-especificacao-de-requisitos.md). A `solicitacao` também referencia o usuário solicitante e o aprovador, ligações omitidas no desenho.

**Regras do esquema**

- Chaves primárias em UUID (v7, ordenável por tempo; `@default(uuid(7))` no Prisma); datas em `timestamptz`.
- Índices únicos em `usuario.email`, `projeto.client_id` e `(supressao.projeto_id, email)`; a mensagem é única só pelo `messageId`, a chave primária. A chave de idempotência tem índice comum em `(mensagem.projeto_id, chave_idempotencia)`: quem garante a idempotência é o Redis, na janela de 24h, e uma chave reaproveitada depois disso gera outra mensagem.
- O status só avança: o consumidor de status grava "recebida" com `INSERT ... ON CONFLICT (id) DO NOTHING` (`createMany` com `skipDuplicates`), e o worker atualiza com uma condição que nunca volta o status (`updateMany` com o status atual no `where`: recebida para enviada ou falhou). Só o reprocessamento leva "falhou" de volta a "recebida" (RN-24).
- Índice em `mensagem (projeto_id, criada_em)` para listagem e painel; `mensagem (destinatario)` para localizar dados por destinatário (RF-45); `mensagem_status (mensagem_id, registrado_em)` para o histórico.
- Status, papéis e tipos como texto com restrição `CHECK`, não como enum do banco, para facilitar novas opções; o `CHECK` é escrito no SQL da migração, gerada com `prisma migrate dev --create-only`. Os valores são em português, sem acento (`com_erro`). Perfil, vazão e canal não têm `CHECK`, porque são as listas com mais chance de crescer.
- E-mails só em minúsculas em `usuario.email`, `mensagem.destinatario` e `supressao.email`, com `CHECK`: quem grava converte antes, e o envio usa o endereço original, que segue no Kafka.
- Outras regras garantidas no banco: o aprovador não pode ser o solicitante (RN-06) e a foto tem até 200 KB.
- `mensagem.destinatario`, `assunto` e `metadata` aceitam nulo, para a limpeza apagar os dados pessoais e manter o status, qualquer que seja o prazo de retenção (RNF-12).
- Excluir um projeto ou usuário com registros ligados é recusado; só `verificacao_usuario` sai com o usuário, e `mensagem_status` com a mensagem. `auditoria.usuario_id` aceita nulo, para ações sem conta conhecida.
- Esquema criado e evoluído só por migrações Prisma (`prisma/migrations/<data>_<nome>/migration.sql`, no `frevo-common`), sempre compatíveis com a versão anterior do código (expand/contract); nenhuma alteração manual em produção.
- `mensagem` e `mensagem_status` podem ser particionadas por mês se o volume passar de alguns milhões de linhas (ADR-10).
- A tabela técnica `_prisma_migrations`, criada pelo Prisma Migrate, fica fora do desenho.

## Contratos da API

A API de Envio tem um contrato OpenAPI 3.1 versionado, o arquivo `ingest-api.yaml` do repositório `frevo-ingest-api`, que é a referência (ADR-07); a tabela abaixo é só um resumo. A API do Portal é documentada a partir dos esquemas Zod, com as rotas listadas na [Especificação de Requisitos](02-especificacao-de-requisitos.md).

Convenções para as duas APIs:

- Versão no caminho (`/v1`); mudança incompatível gera `/v2`.
- JSON em camelCase; datas em ISO 8601 com fuso (UTC).
- Erros no formato *Problem Details* (RFC 9457): `type`, `title`, `status`, `detail` e `errors` por campo.
- Paginação por cursor nas listas (`cursor`, `limit` até 100).
- Todo response tem `X-Request-Id` para rastreio.

| Rota | Respostas | Observação |
| --- | --- | --- |
| `POST /v1/messages` | 202, 400, 401, 409, 413, 422, 429, 503 | Exige `Idempotency-Key`; campo desconhecido é recusado com 400 |
| `GET /v1/messages/{messageId}` | 200, 401, 404, 503 | Só mensagens do próprio projeto; não devolve dados do e-mail |

Qualquer falha não prevista usa o mesmo formato de erro. 409, 429 e 503 trazem `Retry-After`, em segundos.

O remetente não é informado pelo cliente: o F.R.E.V.O. usa o endereço configurado para o projeto no domínio autenticado, o que protege a reputação do domínio. O `GET /messages/{messageId}` pode responder 404 nos primeiros segundos após o 202, até o consumidor de status gravar a mensagem a partir do Kafka (ADR-06); a documentação de integração deve avisar isso.

O guia de integração deve dizer que **409** e **503** significam "tente de novo com a mesma `Idempotency-Key`". O 409 indica que outra requisição com a mesma chave ainda está sendo publicada: repita depois do `Retry-After`. O 503 indica que a mensagem não foi aceita e a chave foi liberada: repita com backoff. Trocar a chave num retry pode gerar e-mail duplicado.

O guia também deve explicar o **422**: a chave já foi usada com outro conteúdo e o novo e-mail não foi enviado. Se for outro e-mail, o cliente usa uma chave nova; se for um retry, envia o mesmo conteúdo do pedido original. Um sistema que monta o e-mail de novo a cada tentativa, por exemplo com a hora atual no texto, recebe 422 num retry legítimo.

A API não garante ordem entre mensagens (a chave de partição é o `messageId`) e não envia webhooks no MVP: o cliente consulta o status pelo `GET`. O corpo da requisição é limitado ao tamanho do projeto, no máximo 900 KB (RN-15), e o `metadata` é gravado com a mensagem, com a mesma retenção.

## Segurança

Pessoas se autenticam por sessão no portal; sistemas, por token de projeto na API de Envio; e cada serviço acessa banco, Kafka e Redis com credenciais próprias vindas do Vault. A referência de verificação é o OWASP ASVS nível 2.

**Autenticação de pessoas (API do Portal)**

- Login com e-mail e senha; senha com Argon2id e mínimo de 8 caracteres com letras e números (ADR-08).
- Sessão no servidor (`express-session` + Redis), cookie `HttpOnly`, `Secure`, `SameSite=Strict`, expiração por inatividade de 30 minutos e máxima de 8 horas (ADR-04). O `express-session` só controla a inatividade; o limite de 8 horas é conferido por um middleware, pela data do login gravada na sessão.
- Proteção CSRF com `csrf-sync`; novo ID de sessão a cada login (`req.session.regenerate()`).
- Bloqueio por 15 minutos após 5 tentativas erradas, por conta e por IP.
- Recuperação de senha por link de uso único (30 min) com token guardado em hash; respostas iguais para e-mail existente ou não.
- Troca de senha encerra as outras sessões do usuário; a recuperação de senha encerra todas (US-03). Para isso, o portal mantém no Redis a lista de sessões de cada usuário, também usada ao desativar uma conta (RF-41).
- Cadastro só com e-mail de domínio autorizado, confirmado por link de uso único (24h) antes do primeiro acesso (RN-28).
- Proposta: TOTP obrigatório para aprovador e administrador (decisão em aberto 15).

**Autenticação de sistemas (API de Envio)**

- `Authorization: Bearer frv_live_<tokenId>_<segredo>`, validado por HMAC-SHA-256 com chave do Vault e comparação em tempo constante (ADR-05).
- O token identifica o projeto; nenhum dado do corpo da requisição escolhe o projeto ou o tópico.
- No máximo 2 tokens ativos por projeto; revogação efetiva em até 1 minuto (cache do Redis apagado na hora).
- O prefixo `frv_live_` permite que ferramentas de varredura de segredos (GitLab Secret Detection) encontrem tokens vazados em repositórios.
- Tokens frv\_test\_ em homologação passam por todo o fluxo, mas o worker não os entrega ao SMTP. Validade padrão de 6 meses, com aviso 30 dias antes para a renovação.

**Autorização**

Papéis (RBAC) no portal, combinados com verificação de membro do projeto em cada rota:

| Ação | Usuário | Gestor | Aprovador | Administrador |
| --- | --- | --- | --- | --- |
| Cadastrar projeto e solicitar acesso | Sim | Sim | Sim | Sim |
| Ver e gerenciar tokens, membros e configuração do projeto | Só dos próprios projetos | Só dos próprios projetos | Só dos próprios projetos | Todos |
| Ver mensagens (destinatário, assunto, status) | Só dos próprios projetos | Só dos próprios projetos | Só dos próprios projetos | Todos |
| Aprovar ou recusar solicitações | Não | Não | Sim, exceto as próprias | Sim, exceto as próprias |
| Ver painel geral | Não | Sim | Sim | Sim |
| Reprocessar fila de erros, desativar projeto | Não | Não | Não | Sim |
| Atribuir papéis, desativar usuários, consultar auditoria, remover dados por destinatário | Não | Não | Não | Sim |

A verificação de membro é feita no back-end (um middleware de autorização por rota, com checagem do projeto), não só no front; um ID de projeto de outra pessoa retorna 404, sem revelar que existe.

**Segredos e infraestrutura**

- Segredos de SMTP, banco, Kafka, Redis e a chave HMAC vêm do Vault; nada em código, imagem ou ConfigMap; os segredos chegam aos pods pelo Vault Agent Injector, como arquivos em /vault/secrets.
- Um usuário de banco por serviço, com privilégio mínimo, e um usuário separado só para as migrações.
- O usuário da API de Envio só tem leitura: tokens e projetos, para validar o token, e o status das mensagens, para a consulta. Nas mensagens, a permissão é por coluna: em `mensagem`, `id`, `projeto_id`, `status` e `tentativas`; em `mensagem_status`, `mensagem_id`, `status`, `motivo` e `registrado_em`. Destinatário, assunto e `metadata` ficam fora do alcance dela. A consulta sempre filtra pelo projeto do token.
- Kafka com autenticação (SASL/SCRAM ou mTLS, conforme o cluster da ATI) e ACLs: a API de Envio só produz, o worker consome os tópicos dos projetos e produz nos tópicos de retentativa e na fila de erros, e só a API do Portal administra tópicos.
- Containers sem root, sistema de arquivos somente leitura e NetworkPolicies no OpenShift liberando só o tráfego necessário.

**Proteção das APIs**

- TLS em todo tráfego; HSTS no portal.
- Cabeçalhos de segurança no front: `Content-Security-Policy` sem `unsafe-inline`, `X-Content-Type-Options`, `Referrer-Policy`, `frame-ancestors 'none'`. Nas APIs, o `helmet` aplica os cabeçalhos.
- Portal e API no mesmo domínio: sem CORS liberado em homologação e produção. O middleware `cors` só é ligado em desenvolvimento local, para a origem do Vite.
- Cota por projeto na API de Envio (`rate-limiter-flexible` + Redis) e limite por IP nas rotas públicas do portal (login, cadastro, recuperações). O `trust proxy` do Express é configurado para a Route do OpenShift; sem isso, todos os acessos parecem vir do mesmo IP.
- Corpo limitado a 900 KB (RN-15); validação de todos os campos; HTML do e-mail enviado como recebido; o portal não guarda nem exibe o corpo.
- Logs nunca registram senha, token, cookie ou corpo do e-mail; e-mails de destinatários aparecem mascarados (`p***@dominio`).
- Um destinatário por mensagem (RN-25), cota por projeto e lista de supressão limitam o estrago de um token vazado e protegem a reputação do domínio.
- Produção é pública, então um token vazado pode ser usado de fora da rede do Estado. A defesa é a cota por projeto, o limite por IP, a revogação em até 1 minuto e os alertas de pico de 401 e de volume. Proposta para depois do MVP: o projeto declarar as faixas de IP de origem dos sistemas clientes.

**Cadeia de software**

- Análise de dependências e de imagem no pipeline (GitLab Dependency Scanning e Container Scanning, ou Trivy) e SAST.
- Imagens base fixadas por versão e atualizadas mensalmente.

## LGPD e proteção de dados

O F.R.E.V.O. trata dados pessoais de dois grupos — usuários do portal e destinatários das mensagens — e pode transportar dados sensíveis no conteúdo dos e-mails; por isso a recomendação é elaborar um RIPD antes da produção. As definições abaixo são técnicas e precisam ser validadas pelo encarregado de dados da ATI.

**Papéis no tratamento (a validar com o encarregado)**

- **Dados dos usuários do portal:** o F.R.E.V.O. (ATI) decide o tratamento — atua como controlador.
- **Destinatários e conteúdo das mensagens:** quem decide enviar e o que enviar é o sistema cliente; o F.R.E.V.O. transporta — atua como operador em nome do órgão dono do sistema cliente.

**Inventário de dados pessoais**

| Dado | Titular | Finalidade | Onde fica | Retenção proposta |
| --- | --- | --- | --- | --- |
| Nome, e-mail, organização, função, foto | Usuário do portal | Conta e responsabilização pelos projetos | PostgreSQL | Enquanto a conta existir |
| Senha (hash Argon2id) | Usuário do portal | Autenticação | PostgreSQL | Enquanto a conta existir |
| IP, data e ação (auditoria) | Usuário do portal | Segurança e auditoria | PostgreSQL | 5 anos (proposta, a validar com o encarregado) |
| Endereço do destinatário | Destinatário | Entregar a mensagem e rastrear o status | Kafka, PostgreSQL | Kafka: até 7 dias; banco: 90 dias, depois removido |
| Assunto e metadata | Destinatário e terceiros citados | Rastrear a mensagem no suporte | PostgreSQL | 90 dias, depois removidos |
| Corpo do e-mail | Destinatário e terceiros citados | Entregar a mensagem | Kafka e fila de erros | Até 7 dias (retenção do tópico); não gravado no banco |
| Status e histórico de envio | Destinatário (indireto) | Rastreabilidade | PostgreSQL | 90 dias detalhado; depois só números agregados |
| Lista de supressão | Destinatário | Proteger a reputação do domínio | PostgreSQL | 30 dias (proposta) |

Tokens e hashes de token não são dados pessoais, mas são credenciais e seguem as regras da seção Segurança.

**Dados sensíveis**

O F.R.E.V.O. não pede dados sensíveis, mas o corpo de um e-mail pode conter, por exemplo, informação de saúde ou de processo administrativo, conforme o sistema cliente. Por isso:

1. **Minimização:** o banco guarda destinatário, assunto, metadata e status; o corpo existe apenas no Kafka e na fila de erros, que expiram em até 7 dias.
2. **Acesso restrito:** destinatário e assunto só são visíveis para membros do projeto e administradores; o portal não exibe o corpo, e o acesso ao detalhe fica na auditoria.
3. **Criptografia:** TLS em trânsito; criptografia em repouso no PostgreSQL e nos volumes do Kafka, conforme oferecido pela infraestrutura.
4. **Logs:** nunca registram corpo nem assunto; destinatários aparecem mascarados.
5. **Termo de uso:** ao solicitar acesso, o responsável declara a finalidade e se enviará dados sensíveis (campos `finalidade` e `dados_sensiveis` do projeto, RF-08); o aprovador considera isso na aprovação.

**Direitos dos titulares**

- Usuários do portal podem consultar, corrigir e excluir a própria conta (RF-05, RF-44); a exclusão mantém só o registro de auditoria exigido.
- Pedidos de destinatários chegam pelo órgão dono do sistema cliente; o administrador localiza e remove os registros por endereço de e-mail (RF-45).

**Incidentes**

Vazamento de token, de banco ou envio indevido em massa segue o processo de resposta a incidentes da ATI: revogar tokens afetados, preservar logs e auditoria, avisar o encarregado e o órgão dono do sistema cliente, que avalia a comunicação à ANPD e aos titulares nos prazos da regulamentação.

**RIPD**

A LGPD não exige o RIPD para todo tratamento, mas permite que a ANPD o solicite a agentes do Poder Público (art. 32) e determine sua elaboração (art. 38), e ele é recomendado quando há alto risco. Três fatores apontam para elaborar o RIPD do F.R.E.V.O.:

- tratamento pelo Poder Público;
- centralização das comunicações de vários sistemas num só ponto;
- possibilidade de dados sensíveis no conteúdo.

Recomendação: elaborar o RIPD com o encarregado até o marco M5 (PB-32, Must no Planejamento), usando o [Guia para elaboração de RIPD](https://www.gov.br/governodigital/pt-br/privacidade-e-seguranca/ppsi-2.0/arquivos/guia-para-elaboracao-de-ripds-v0-1-31072026.pdf) e o [Modelo de RIPD](https://www.gov.br/governodigital/pt-br/privacidade-e-seguranca/ppsi-2.0/arquivos/modelo-de-ripd-v1-0-31072026.pdf) da Secretaria de Governo Digital, e usando o inventário acima como ponto de partida.

## Implantação e operação

Cada componente vira uma imagem própria, implantada pelo Argo CD em dois namespaces do OpenShift (homologação e produção) a partir do mesmo artefato.

**Componentes no OpenShift**

| Componente | Réplicas iniciais | Escala | Exposição |
| --- | --- | --- | --- |
| Front-end (nginx não-root, porta 8080) | 2 | Fixa | Route pública do portal |
| API do Portal | 2 | Fixa | Mesma Route, caminho `/api/portal` |
| API de Envio | 2 | HPA por CPU, até 6 | Mesma Route do portal, caminho /api/ingest |
| Worker de E-mail | 2 | Até o número de partições dos tópicos | Sem exposição |
| Jobs (migrações, implantação inicial e tarefas diárias), com a imagem da API do Portal | 1 por execução | Não se aplica | Sem exposição |

**Domínios e exposição**

| Ambiente | Domínio | Visibilidade | Porta do pod |
| --- | --- | --- | --- |
| Produção | frevo.gsa.ati.pe.gov.br | Pública, conforme o chamado | 8080 |
| Homologação | frevo-hml.gsa.ati.pe.gov.br | Rede interna do Estado (VPN ou rede conectada) | 8080 |
| Desenvolvimento | frevo-dev.gsa.ati.pe.gov.br | Rede interna do Estado (VPN ou rede conectada) | 8080 |

Em cada ambiente, portal e APIs ficam no mesmo domínio, separados por caminho: o front-end em `/`, a API do Portal em `/api/portal` e a API de Envio em `/api/ingest` (ADR-04). IPs de pod mudam a cada reinício, então não aparecem em configuração nem em regra de firewall: as NetworkPolicies usam labels. Se os IPs de origem do chamado forem os IPs de saída dos namespaces (10.239.3.18 em produção; 10.239.3.240 em homologação; 10.239.2.171 em desenvolvimento), o firewall de cada VM do Kafka libera só esses endereços.

Em homologação, o worker entrega a um SMTP de teste (Mailpit) e os tokens `frv_test_` não saem do F.R.E.V.O.: nenhum e-mail chega a endereço real, exceto os de uma lista de liberados (as caixas de teste do piloto e do time), que passam pelo SMTP real para validar SPF, DKIM e DMARC (RNF-22, CA-33).

**Implantação inicial.** Um job do Argo CD, que roda depois das migrações e só com o banco vazio, cria o primeiro administrador com o e-mail vindo do Vault, sem senha (ele define a senha pelo fluxo de recuperação), cria o projeto `frevo-interno`, gera o token dele e o grava no Vault, no caminho da API do Portal. O mesmo job, com um parâmetro de rotação, troca esse token. Um CronJob diário, com a imagem da API do Portal, avisa por e-mail os responsáveis de cada projeto 30 dias antes da expiração dos tokens, para que solicitem a renovação (RF-47).

**Pipeline (GitLab CI + Argo CD)**

O pipeline é criado e mantido pelo time de infraestrutura (Termo de Abertura, marco M2); os repositórios do projeto não trazem arquivos de pipeline. Ele precisa cobrir estas etapas:

1. Em cada merge request: formatação, lint, testes unitários e de integração (Testcontainers), análise de dependências e SAST.
2. Na branch principal: build da imagem do serviço, varredura da imagem e envio ao registro com a tag do commit.
3. Atualização da tag no repositório de manifestos (Kustomize ou Helm) de homologação; o Argo CD sincroniza.
4. Promoção para produção pela mesma tag, após homologação, por merge request no repositório de manifestos.

O `frevo-common` não gera imagem: a cada tag, o pipeline dele publica o pacote no registro npm do GitLab.

O que cada repositório do back-end oferece ao pipeline:

| Necessidade | Comando |
| --- | --- |
| Instalar | `npm ci`, com Node.js 26 e a variável `HUSKY=0` |
| Verificar | `npm run format:check`, `npm run lint`, `npm run typecheck` e `npm run test:run`; os testes do `frevo-common` precisam de Docker no runner ou de um PostgreSQL informado em `TEST_DATABASE_URL` |
| Compilar | `npm run build`, que gera `dist/` |
| Publicar (só `frevo-common`) | `npm publish`, a cada tag `v*` igual à versão do `package.json` |

O endereço e a credencial do registro npm do GitLab, para publicar e instalar o `@frevo/common`, vêm do pipeline; nenhum dos dois fica no código.

As migrações Prisma (`prisma migrate deploy`) rodam num job do Argo CD antes da nova versão (hook PreSync); nenhum serviço altera o esquema. Nos jobs, o Vault Agent Injector usa `agent-pre-populate-only`, porque o container auxiliar, se continuar rodando, impede o job de terminar. Toda migração é compatível com a versão anterior do código (expand/contract), para que o rollback pelo Argo CD funcione.

**Saúde e ciclo de vida**

- Probes de liveness e readiness em rotas próprias (`/health/live` e `/health/ready`), inclusive no worker, que abre uma porta interna só para saúde e métricas.
- Desligamento gracioso ao receber `SIGTERM`: a API termina as requisições em andamento; o worker conclui a mensagem atual antes de confirmar o consumo.
- Limites de CPU e memória definidos por serviço e revistos após o piloto.

**Observabilidade**

| Sinal | Como | Alerta |
| --- | --- | --- |
| Métricas | `@prometheus-io/client` + Prometheus (ServiceMonitor) | Taxa de 5xx acima de 1%; latência p95 da API de Envio acima de 500 ms |
| Fila | Lag dos consumer groups de envio e de status; tamanho da fila de erros | Lag crescente por 10 min; lag do consumidor de status acima de 1 min; falhas temporárias esgotadas na fila de erros (falhas permanentes só no painel) |
| SMTP | Estado do circuit breaker do worker (ADR-11) | Consumo pausado há mais de 5 min |
| Logs | JSON estruturado com `messageId` e `X-Request-Id`, coletado pelo logging do cluster | — |
| Rastreio | OpenTelemetry da API de Envio ao worker, com o `messageId` propagado no cabeçalho do Kafka | — |
| Infraestrutura | Disco e CPU da VM do Kafka, memória do Redis e conexões do PostgreSQL | Disco acima de 75%; memória do Redis acima de 80% |
| Segurança | Auditoria de login, tokens e configuração | Pico de 401 por projeto ou de bloqueios de login |

Os alertas vão para o canal e a escala definidos na decisão em aberto 13. O runbook (Kafka fora, SMTP fora, Redis fora, token vazado, fila de erros cheia) fica pronto antes do go-live (PB-48).

**Continuidade**

- Backup diário do PostgreSQL pela infraestrutura, com teste de restauração antes do go-live (PB-48).
- Kafka em broker único no MVP: o fsync a cada mensagem protege contra a queda da VM, mas a perda do disco perde as mensagens retidas (risco aceito, decisão em aberto 20); um reinício do broker deixa a API de Envio respondendo 503 até ele voltar.
- Se o SMTP cair, o worker pausa o consumo (ADR-11) e as mensagens se acumulam no tópico até ele voltar, dentro da retenção mínima de 3 dias.
- Se o Redis cair, a API de Envio recusa os pedidos com 503 (RNF-21) e os clientes repetem com a mesma chave.
- Meta proposta de disponibilidade da API de Envio: 99,5% mensal (RNF-19).
- Se o Redis perder os dados, é risco aceito: as chaves de idempotência das últimas 24h somem (um retry pode gerar duplicata), as sessões caem (todos entram de novo) e os tokens são recarregados do banco.

**Capacidade do Kafka**

O Kafka roda em duas VMs de 1 vCPU, 4 GB de RAM e 20 GB de disco, uma só para produção e outra compartilhada por desenvolvimento e homologação; os números abaixo são da VM de produção, e o disco não será ampliado. Cada VM roda um broker único com KRaft (broker e controller no mesmo processo); as APIs e o front-end rodam em pods no OpenShift. O disco é o limite: o Kafka apaga por tempo, consumido ou não, então o espaço ocupado é volume diário × dias de retenção × tamanho médio.

| Item | Valor | Motivo |
| --- | --- | --- |
| Espaço útil para tópicos | \~14 GB | 20 GB menos a margem do alerta de 75% e \~1 GB de offsets, metadados e índices |
| Tamanho médio no disco | \~9 KB por mensagem (hipótese) | E-mail HTML de \~20 KB com lz4 (\~3:1), cabeçalhos e 10% de retentativas |
| `retention.bytes` | 256 MB por partição | Cabe no disco com vários projetos |
| `segment.bytes` e `segment.ms` | 32 MB e 6 h | O Kafka apaga segmentos inteiros; sem `segment.ms`, a retenção de 3 dias chega a 10 |
| Teto de partições | 44 de projetos e retentativas + 3 da fila de erros | 47 × 288 MB ≈ 13,5 GB; cerca de 11 projetos no perfil Padrão |
| Heap da JVM do broker | 1 GB | O resto da memória fica para o cache de página, de onde os consumidores leem |
| Durabilidade | `log.flush.interval.messages=1` | Com replicação 1, o fsync por mensagem protege contra a queda da VM |

| Retenção | Mensagens de 9 KB em média | Pior caso, 33 KB |
| --- | --- | --- |
| 3 dias | \~518 mil por dia | \~141 mil por dia |
| 7 dias | \~222 mil por dia | \~61 mil por dia |

O volume do MVP fica em 50 mil mensagens por dia, com pico de 20 msg/s, e o teto operacional em 100 mil por dia antes de ampliar o disco. A cota diária em bytes de cada perfil (RN-17) impede que um projeto passe do espaço do próprio tópico durante a retenção: Padrão 256 MB/dia, Retenção longa 110 MB/dia, Alto volume 512 MB/dia. O pico de 20 msg/s (\~180 KB/s) é pouco para um broker; a capacidade real de 1 vCPU com TLS é medida no teste de carga (PB-34), com `kafka-producer-perf-test`, registros de 9 KB e `acks=all`.

**VM compartilhada de desenvolvimento e homologação**

Dois ambientes no mesmo broker só funcionam isolados por nome, por conta e por disco:

- **Prefixo de ambiente em tudo.** Tópicos `dev.frevo.email.p.<id>` e `hml.frevo.email.p.<id>`, filas de erros `dev.frevo.email.dlq` e `hml.frevo.email.dlq`, consumer groups `dev.frevo-status` e `hml.frevo-status` (e os do worker). Sem o prefixo, os consumidores de um ambiente entram no grupo do outro e consomem as mensagens dele, e a fila de erros vira uma só. Em produção, sem prefixo.
- **Uma conta de serviço por ambiente**, com ACLs só no próprio prefixo e cota de produtor no broker por conta, para que um ambiente não sufoque o outro.
- **Disco dividido.** `retention.bytes` de 64 MB por partição, segmentos de 16 MB, retenção de 1 dia em desenvolvimento e de 3 dias em homologação; teto de 80 partições por ambiente (160 × 80 MB ≈ 12,8 GB).
- **Teste de carga na VM de produção**, antes do go-live e com a VM ainda vazia; os tópicos de teste são apagados depois. Na VM compartilhada, a medida misturaria dois ambientes em 1 vCPU e pararia o desenvolvimento.
- **Teto de produção.** Com 20 GB, cabem cerca de 11 projetos no perfil Padrão. Ao passar de 8 projetos ou de 60% do disco, pedir mais disco ou três brokers.

## Decisões em aberto

Vinte pontos dependem de outras equipes ou do tech lead e precisam de resposta até o fim do marco M1 (15/01/2027), exceto onde indicado. As já resolvidas aparecem como "Decidido".

| # | Decisão | Opções ou proposta | Quem responde |
| --- | --- | --- | --- |
| 1 | Autenticação do Kafka | SASL/SCRAM ou mTLS; ambientes definidos: uma VM para produção e outra para desenvolvimento e homologação, com prefixo de ambiente; teto de 44 partições em produção (Capacidade do Kafka) | Infraestrutura |
| 2 | Como os segredos do Vault chegam aos pods | Decidido: Vault Agent Injector, com os segredos montados como arquivos em /vault/secrets, lidos na subida de cada serviço e validados com Zod, nunca como variáveis de ambiente | Infraestrutura |
| 3 | Docker disponível nos runners do GitLab para Testcontainers | Decidido: a esteira usa o runner compartilhado do time de infraestrutura. Em aberto: se ele oferece Docker-in-Docker para o Testcontainers; se não, os testes de integração usam services do GitLab CI (PostgreSQL, Kafka, Redis e Toxiproxy como containers do job). Também em aberto: liberar no runner o acesso a registry.npmjs.org, binaries.prisma.sh (binário do Prisma Migrate) e github.com (binário do cliente Kafka) | Infraestrutura |
| 4 | Domínio do portal e exposição da API de Envio | Decidido: frevo.gsa.ati.pe.gov.br, frevo-hml.gsa.ati.pe.gov.br e frevo-dev.gsa.ati.pe.gov.br, com portal e APIs no mesmo domínio (Domínios e exposição). Produção pública, conforme o chamado; riscos e mitigação em Proteção das APIs | Infraestrutura e tech lead |
| 5 | Redis: usar a instância existente para tokens, sessões, cotas e idempotência | Mesma instância com prefixos ou instâncias separadas; nos dois casos, política de memória `noeviction` ou `volatile-*` | Tech lead e infraestrutura |
| 6 | Pilha de observabilidade disponível | Prometheus, Grafana, Loki, coletor OpenTelemetry | Infraestrutura |
| 7 | SonarQube e varredura de imagens no pipeline | Ferramentas já usadas na ATI | Tech lead |
| 8 | Endereço remetente por projeto | Campo `remetente` no cadastro, sempre no domínio autenticado | Tech lead |
| 9 | Papéis LGPD, prazos de retenção e RIPD | Propostas na seção LGPD; retenção e tratamento do assunto até o M1, porque mudam o esquema; RIPD até o M5 | Encarregado de dados |
| 10 | Localizar e remover dados por destinatário | Proposta: RF-45 | Tech lead e encarregado |
| 11 | Aprovação das onze ADRs propostas | ADR-02, 04, 05, 06, 07, 09, 10, 11, 12, 13 e 14 | Tech lead |
| 12 | Volume do MVP | 50 mil mensagens por dia e pico de 20 msg/s, dentro da capacidade da VM (Capacidade do Kafka); falta o piloto confirmar o volume real | Tech lead e sistema piloto |
| 13 | Destino dos alertas e plantão após o go-live | Proposta: canal do time e escala entre o responsável técnico e o tech lead, com runbook | Tech lead (até o M5) |
| 14 | Patrocinador, aprovador e sistema piloto | Proposta: patrocinador até o M0; aprovador e piloto até o M2 | Tech lead |
| 15 | MFA para aprovador e administrador | Proposta: TOTP obrigatório para os dois papéis | Tech lead e segurança da informação |
| 16 | Capacidade do time | Os Must somam 191 pontos para cerca de 163 de capacidade; opções: mais dedicação, uma segunda pessoa ou go-live cerca de 3 semanas depois | Tech lead |
| 17 | Domínios autorizados no cadastro | Proposta: domínios do Governo de PE | Tech lead |
| 18 | Validade padrão dos tokens | Decidido: 6 meses de validade do acesso do projeto, com aviso por e-mail 30 dias antes; a renovação passa por aprovação (RF-48, RN-29) | Tech lead e segurança da informação |
| 19 | Retenção da auditoria e da lista de supressão | Proposta: 5 anos e 30 dias | Encarregado de dados (até o M5) |
| 20 | Broker único do Kafka | Proposta: aceitar no MVP, com fsync por mensagem e janelas de manutenção combinadas, e pedir três brokers antes de ampliar o uso; a perda do disco perde mensagens aceitas. O disco de 20 GB não será ampliado, então o teto de produção é de cerca de 11 projetos | Tech lead e infraestrutura |
