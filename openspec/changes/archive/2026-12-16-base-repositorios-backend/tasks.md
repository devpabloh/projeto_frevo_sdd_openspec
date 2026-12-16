# Tasks

## 1. frevo-common

- [x] 1.1 Configurar o repositório: `package.json` (scripts do front, `engines`, dependências de desenvolvimento, `lint-staged`), `.nvmrc`, os dois `tsconfig`, ESLint, Prettier, commitlint, Husky e Vitest com cobertura de 80%; verificar que `format:check`, `lint` e `typecheck` passam e que a instalação não traz vulnerabilidade alta
- [x] 1.2 Trocar `ola` pelos status da mensagem, com teste em `tests/`, e declarar as duas entradas em `exports`; verificar que `test:run` e `build` passam, que `npm pack --dry-run` lista só `dist`, `src`, `package.json` e `README.md` e que a publicação funciona em um registro npm local
- [x] 1.3 Escrever o `README.md`, com os comandos e como gerar uma versão; verificar rodando os comandos citados
- [x] 1.4 Gerar o `package-lock.json` próprio; verificar que `npm ci` e todos os scripts passam em uma cópia isolada, fora do workspace

## 2. frevo-portal-api

- [x] 2.1 Aplicar a mesma base, com o ponto de entrada mínimo, o `README.md` e o lockfile próprio; verificar `dev`, `build`, `start` e todos os scripts de verificação em uma cópia isolada

## 3. frevo-ingest-api

- [x] 3.1 Aplicar a mesma base e remover `src/teste.ts`, com um ponto de entrada mínimo, e atualizar o `README.md` para `test:run`; verificar que `dev` lê o código-fonte do pacote comum sem `dist`
- [x] 3.2 Dar tipos ao teste do contrato e incluir a comparação dos status com o pacote comum; verificar que `lint` e `typecheck` passam sem regra desligada, que os 117 testes continuam e que o novo falha se um status for trocado
- [x] 3.3 Verificar o repositório em uma cópia isolada, com o `@frevo/common` vindo de um registro npm local, sem gravar esse endereço em nenhum arquivo do projeto

## 4. frevo-email-worker

- [x] 4.1 Aplicar a mesma base, com o ponto de entrada mínimo, o `README.md` e o lockfile próprio; verificar `dev`, `build`, `start` e todos os scripts de verificação em uma cópia isolada

## 5. Workspace

- [x] 5.1 Fixar o Node 26 e criar o script `check`, que roda formatação, lint, tipos, testes e build nos quatro, com o pacote comum primeiro; verificar que passa depois de apagar `node_modules` e `dist` e que falha com um erro plantado
- [x] 5.2 Escrever no `README.md` como preparar o ambiente, trabalhar nos repositórios e rodar o `check` antes de cada PR; verificar seguindo o texto em uma cópia limpa
- [x] 5.3 Em `docs/03`, registrar na ADR-02 as duas entradas do pacote comum e, na seção do pipeline, que ele é criado pela Infraestrutura e a tabela de comandos; ajustar o item Pipeline do front; verificar que nenhum trecho atribui o pipeline a este projeto
- [x] 5.4 Em `docs/04`, tirar a criação do pipeline do PB-03 e do PB-05 e incluir no PB-02 o pedido dele, com a publicação do `@frevo/common`; verificar que os pontos e as contas das tabelas não mudaram

## 6. Verificação final

- [x] 6.1 Testar os hooks em cópias temporárias dos quatro repositórios; verificar que mensagem fora do padrão e erro de lint são recusados e que um commit correto passa
- [x] 6.2 Comparar a configuração dos quatro e rodar `openspec validate base-repositorios-backend --strict`; verificar que só diferem onde o `design.md` prevê e que a validação passa

## Workflow follow-up

Dependem de outras pessoas e encerram o PB-03:

- Criar os quatro repositórios no subgrupo `frevo` do GitLab e enviar o código.
- Publicar o `@frevo/common` pelo pipeline da Infraestrutura e gerar o `package-lock.json` do `frevo-ingest-api`.
