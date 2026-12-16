# Tasks

## 1. frevo-common

- [x] 1.1 Criar a branch `feat/esquema-banco` e instalar Prisma 7.10.1, adaptador e Testcontainers, com o `overrides` do `effect` na raiz e no repositório; verificar que `npm audit` não acusa falha alta nos dois
- [x] 1.2 Descrever as 13 tabelas em `prisma/schema.prisma`, com índices e ligações do `docs/03` e do `design.md`; verificar campo a campo contra a lista do `docs/02`
- [x] 1.3 Gerar a primeira migração com `--create-only` e acrescentar as restrições `CHECK`; verificar que ela se aplica em banco vazio e que aplicar de novo não muda nada
- [x] 1.4 Criar a entrada `@frevo/common/db`, com o cliente gerado no `prepare` e fora do Git, do lint e da cobertura; verificar que `npm ci` do zero, sem banco nem `DATABASE_URL`, deixa `typecheck` e `build` passando
- [x] 1.5 Testar em PostgreSQL real cada cenário da spec, com todas as listas de valores e um teste que compara migrações e esquema; verificar que os testes passam também com um banco pronto, informado por variável de ambiente, e falham ao retirar cada restrição e ao mudar o esquema sem migração
- [x] 1.6 Atualizar o `README.md` (usar o cliente, criar uma migração, escrever um `CHECK`, Docker) e o `package-lock.json` próprio; verificar seguindo os comandos e rodando `check` em cópia isolada
- [x] 1.7 Verificar o pacote: um serviço isolado, com o `@frevo/common` instalado do arquivo empacotado, consulta o banco em desenvolvimento e compilado, e quem importa só a entrada principal não carrega o Prisma

## 2. Workspace

- [x] 2.1 Criar `compose.yaml` com o PostgreSQL, dados em volume e porta só na própria máquina; verificar subir, aplicar as migrações pelo comando do README e manter os dados ao reiniciar
- [x] 2.2 Atualizar o `README.md` com o banco local e o Docker exigido pelo `check`; verificar em cópia limpa
- [x] 2.3 Atualizar `docs/02` e `docs/03`: campos novos, listas com `CHECK`, e-mail em minúsculas, entrada `/db` e Docker nos testes do `frevo-common`; verificar que desenho, lista e esquema têm os mesmos campos
- [x] 2.4 Em `docs/04`, citar no PB-07 os usuários de banco por serviço com suas permissões, e no PB-02 a versão do PostgreSQL; verificar que pontos e contas não mudaram

## 3. Verificação final

- [x] 3.1 Rodar `npm run check` na raiz e `openspec validate esquema-banco-inicial --strict`; verificar que os dois passam, que os outros três repositórios não mudaram e que nenhum container de teste ficou ligado
