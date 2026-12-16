# Proposal

## Why

As APIs e o worker ainda não têm onde gravar nada: o modelo de dados existe só nos documentos. O PB-06 cria o banco a partir dele, e o cadastro, o login, os projetos, os tokens e o histórico de mensagens dependem dele.

## What Changes

- **Esquema do banco no `frevo-common`:** as 13 tabelas do `docs/03`, descritas no Prisma e criadas pela primeira migração.
- **Regras garantidas pelo próprio banco:** valores aceitos em cada status, papel e tipo; e-mail único sem diferenciar maiúsculas; ninguém aprova a própria solicitação; foto de até 200 KB.
- **Dados pessoais apagáveis:** destinatário, assunto e `metadata` podem ser apagados mantendo a mensagem e o status. O esquema não depende do prazo de retenção, que segue em aberto (decisão 9 do `docs/03`).
- **Cliente do banco para os serviços:** nova entrada `@frevo/common/db`, separada da principal, para quem não usa o banco não carregá-lo.
- **Testes com PostgreSQL de verdade:** os testes do `frevo-common` sobem um banco temporário no Docker. Também falham se o esquema e as migrações divergirem.
- **PostgreSQL local:** `compose.yaml` na raiz do workspace.

**Campos acrescentados aos documentos**, que não os preveem:

| Campo | Motivo |
| --- | --- |
| `mensagem_status.id` | A tabela estava sem chave primária, e o Prisma exige uma |
| `criado_em` ou `criada_em` em `usuario`, `verificacao_usuario`, `projeto` e `solicitacao` | Ordenar a fila de aprovação e controlar os 60 segundos entre links (RN-04) |
| `config_fila_historico.canal` na lista do `docs/02` | Já está no desenho do `docs/03`, e só falta na lista |

**IDs atendidos:** PB-06; ADR-02, ADR-05, ADR-10 e ADR-14; RN-01, RN-06, RN-24 e RN-25; RNF-12 e RNF-13 no que depende do esquema. Prepara RF-45 e CA-29.

**Fora da mudança:**

- Usar o banco nas APIs e no worker: entra com cada história.
- Usuários de banco por serviço e suas permissões, inclusive a leitura por coluna da API de Envio: dependem dos nomes criados pela Infraestrutura e entram no PB-07, cujo texto passa a citá-los.
- Rodar a migração em homologação e produção (PB-07).
- Limpeza diária (PB-31), remoção por destinatário (PB-33) e exclusão de conta (PB-50).
- Primeiro administrador e projeto interno (PB-43) e dados de exemplo.
- Particionamento de `mensagem`, previsto só para volume maior.
- Redis, Kafka e Mailpit no `compose.yaml`.

## Capabilities

### New Capabilities

- `banco-de-dados`: o que o banco garante a todos os serviços, sem depender do código de cada um.

### Modified Capabilities

Nenhuma.

## Impact

- **`frevo-common`:** pasta `prisma/`, `src/db/`, testes e dependências (`@prisma/client`, `@prisma/adapter-pg`; em desenvolvimento, `prisma` e Testcontainers).
- **Workspace:** `compose.yaml`, `package.json`, `package-lock.json`, `README.md`, `docs/02`, `docs/03` e `docs/04`.
- **Quem desenvolve:** `npm run check` passa a exigir o Docker ligado.
- **Pipeline da Infraestrutura:** os testes do `frevo-common` precisam de Docker no runner (decisão 3 do `docs/03`).
- **Serviços atuais:** nenhum muda.
