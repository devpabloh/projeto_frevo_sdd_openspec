# F.R.E.V.O. — workspace

Documentação do projeto, mudanças do OpenSpec e ambiente de desenvolvimento do back-end.

| Pasta | Conteúdo |
| --- | --- |
| `docs/` | Termo de Abertura, requisitos, arquitetura, planejamento e design |
| `openspec/` | Regras em vigor (`specs/`) e mudanças (`changes/`) |
| `repos/` | Os repositórios de código. Cada pasta é um repositório Git separado e fica fora do Git deste |

## Preparar o ambiente

1. Use o Node.js 26, a versão do `.nvmrc`. Com o fnm: `fnm install` na primeira vez e `fnm use` a cada terminal; com o nvm, `nvm install` e `nvm use`. Confira com `node -v`: se os dois estiverem instalados, um pode esconder o outro.
2. Tenha em `repos/` os quatro repositórios do back-end: `frevo-common`, `frevo-portal-api`, `frevo-ingest-api` e `frevo-email-worker`.
3. Na raiz, rode `npm install`. Ele instala as dependências dos quatro, liga o `@frevo/common` aos serviços, gera o cliente do banco e ativa os hooks de commit.
4. Tenha o Docker ligado (Rancher Desktop ou Docker Desktop, com a integração com o WSL). Os testes do `frevo-common` também precisam dele.
5. Suba o PostgreSQL local e crie as tabelas:

   ```bash
   docker compose up -d --wait
   cd repos/frevo-common
   cp .env.example .env
   npx prisma migrate deploy
   ```

   `docker compose stop` desliga o banco e mantém os dados; `docker compose down -v` apaga tudo.

O `frevo-frontend` é separado: tem o próprio `npm install` e os próprios comandos.

## Trabalhar no back-end

Entre na pasta do repositório e use os comandos do README dele, como `npm run dev` e `npm test`. Uma mudança no `@frevo/common` aparece nos serviços sem compilar nem publicar.

Antes de abrir um PR, rode na raiz:

```bash
npm run check
```

Ele confere formatação, lint, tipos, testes e build nos quatro repositórios. Enquanto o pipeline do time de infraestrutura não existir, essa é a verificação que protege a `main`.

A cada commit, os hooks formatam e conferem os arquivos alterados e exigem a mensagem no padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/), como `feat: adiciona cadastro`.

## Dependências

Para adicionar uma a um serviço, rode na raiz `npm install <pacote> -w frevo-portal-api`. Cada repositório tem também o próprio `package-lock.json` (ADR-02); atualize-o dentro da pasta dele:

```bash
npm install --package-lock-only --workspaces=false
```

O do `frevo-ingest-api` só pode ser gerado depois que o `@frevo/common` for publicado no registro do GitLab.
