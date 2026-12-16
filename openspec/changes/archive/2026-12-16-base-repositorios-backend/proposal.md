# Proposal

## Why

Nenhum repositório do back-end tem base para receber código: faltam TypeScript, lint, formatação, hooks de commit e build. Só o `frevo-ingest-api` tem commits, com o contrato e seus testes. O PB-03 entrega essa base, da qual dependem o PB-06 (banco) e todo o código das APIs e do worker.

## What Changes

- **Quatro repositórios com a mesma base** (`frevo-common`, `frevo-ingest-api`, `frevo-portal-api` e `frevo-email-worker`): Node.js 26, TypeScript 6 `strict`, ESLint 10, Prettier, Husky, lint-staged, commitlint e Vitest com cobertura mínima de 80%, com as mesmas regras e os mesmos nomes de script do front.
- **Pacote comum utilizável:** o `@frevo/common` passa a ser compilado para publicação e, no desenvolvimento, continua servindo o código-fonte direto, sem compilar nem publicar (ADR-02).
- **Primeiro código comum de verdade:** os status da mensagem (`recebida`, `enviada`, `falhou`), conferidos contra o contrato no `frevo-ingest-api`. Substitui os arquivos de experimento: a constante `ola`, em `frevo-common/src/index.ts`, e `frevo-ingest-api/src/teste.ts`.
- **Pronto para o pipeline da Infraestrutura:** o pipeline é criado pelo time de infraestrutura, não por este projeto. Cada repositório oferece os comandos que ele precisa chamar, e o `docs/03` passa a listá-los.
- **Workspace:** versão do Node fixada, um comando que verifica os quatro repositórios e o passo a passo para preparar o ambiente.
- **Documentos:** `docs/03` registra como o pacote comum é servido, quem cria o pipeline e o que cada repositório oferece a ele; `docs/04` tira a criação do pipeline do PB-03 e do PB-05 e inclui o pedido dele nos chamados do PB-02.

**IDs atendidos:** PB-03; ADR-02 e ADR-14. Também prepara a definição de pronto do back-end em `docs/04`. O texto do PB-02 e do PB-05 muda, mas eles não são executados aqui.

**O que fica para depois, por depender de outras pessoas.** O PB-03 só termina com estes passos, que esta mudança não faz:

- criar os repositórios no subgrupo `frevo` do GitLab e enviar o código;
- publicar a primeira versão do `@frevo/common`, pelo pipeline da Infraestrutura;
- gerar o `package-lock.json` próprio do `frevo-ingest-api`, que precisa do pacote publicado.

**Fora da mudança:**

- Pipeline, no GitLab ou no GitHub, e tudo o que roda só nele: SAST, busca de segredos, análise de dependências e varredura de imagem.
- Imagem Docker e rotas de saúde: entram com o PB-07, quando houver o que implantar.
- Esquema do banco e Prisma (PB-06), Express, Kafka, Redis e qualquer regra de negócio.
- `compose.yaml` com os serviços locais: cada um entra com o item que o usa, começando pelo PostgreSQL no PB-06.
- Ajustes do front (PB-05) e os fluxos do GitHub Actions que ele já tem.

## Capabilities

### New Capabilities

Nenhuma. A mudança é de ferramentas e não altera o comportamento do sistema (`skip_specs: true`).

### Modified Capabilities

Nenhuma.

## Impact

- **Repositórios:** arquivos de configuração nos quatro; o teste do contrato no `frevo-ingest-api` é ajustado às regras de tipo e lint, sem mudar o que verifica; o script `test` dele passa a observar mudanças, e `test:run` roda uma vez, como no front.
- **Workspace:** `package.json`, `package-lock.json`, `.nvmrc`, `README.md`, `docs/03` e `docs/04`.
- **Ambiente de quem desenvolve:** passa a exigir o Node.js 26.
- **Dependências:** só de desenvolvimento, todas já previstas no `docs/03` ou em uso no front.
