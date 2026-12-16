# Design

## Context

- O `frevo-common`, o `frevo-portal-api` e o `frevo-email-worker` não têm commits. O `frevo-ingest-api` está na `main` do GitHub, com o contrato.
- O pipeline é criado pelo time de infraestrutura (decisão do autor do projeto, em linha com o marco M2 do Termo de Abertura). O destino do código é o GitLab da ATI; hoje o front, o workspace e o `frevo-ingest-api` estão no GitHub.
- Os quatro são npm workspaces: as dependências ficam no `node_modules` da raiz. Cada repositório precisa também funcionar sozinho, porque é assim que o pipeline da Infraestrutura vai recebê-lo.
- Testei a abordagem em uma cópia fora do projeto, com Node 26.15 e um registro npm local no lugar do GitLab: desenvolvimento sem compilar o pacote comum, hooks recusando commit ruim, publicação, `package-lock.json` próprio e instalação isolada funcionaram.

## Goals / Non-Goals

**Goals:**
- Os mesmos comandos em todos os repositórios, iguais aos do front.
- Tudo o que o pipeline precisar verificar no código pode ser rodado na máquina, com os mesmos scripts.
- A Infraestrutura montar o pipeline só com a tabela de comandos, sem conhecer o projeto.

**Non-Goals:**
- Compartilhar a configuração em um pacote.
- Estrutura de pastas dos serviços, que nasce com o primeiro código de cada um.

## Decisions

### 1. Configuração repetida em cada repositório
Cada um tem os próprios `tsconfig.json`, `eslint.config.js`, `.prettierrc`, `commitlint.config.js` e `.husky/`. São arquivos pequenos, e o repositório funciona sozinho. **Alternativa:** um pacote de configuração; seria mais um repositório e mais uma publicação para manter, e o lint passaria a depender do registro.

### 2. `@frevo/common` com duas entradas
```json
"exports": {
  ".": {
    "frevo-source": "./src/index.ts",
    "types": "./dist/index.d.ts",
    "default": "./dist/index.js"
  }
}
```
No desenvolvimento, `tsx`, `tsc` e Vitest usam a condição `frevo-source` e leem o código-fonte: mudou no comum, aparece no serviço. Em produção vale o compilado. O pacote publicado leva `dist` e `src`, para a verificação de tipos e os testes funcionarem também com ele instalado do registro. **Alternativas:** apontar só para o código-fonte, como hoje, que não serve para produção; apontar só para o compilado, que obriga a compilar a cada mudança e esconde erro de versão velha.

Consequência: o `build` de um serviço usa o compilado, então no workspace o pacote comum é compilado antes. No pipeline ele já vem pronto do registro.

### 3. Dois arquivos do TypeScript
`tsconfig.json` verifica `src`, `tests` e configurações, sem gerar arquivos. `tsconfig.build.json` gera só `src` em `dist`, sem a condição `frevo-source`. Módulos `nodenext`, com a extensão `.js` nos imports, que é o que o Node executa. Testes ficam em `tests/`, para não irem para o pacote nem para a imagem.

### 4. Serviços sem código ganham só um ponto de entrada
`frevo-portal-api` e `frevo-email-worker` recebem um `src/index.ts` de uma linha, que prova `dev`, `build` e `start`, e não dependem do `@frevo/common` até usarem algo dele. O Vitest aceita a ausência de testes só nesses dois, até o primeiro teste. **Alternativa:** subir um Express com rota de saúde; traria decisões do PB-07 e do PB-10 para cá.

### 5. Status da mensagem como primeiro código comum
Já estão definidos na RN-24 e no contrato, e banco, worker e API vão usá-los. Um teste no `frevo-ingest-api` compara a lista do pacote com a do `ingest-api.yaml`: prova a ligação entre os repositórios e impede que as duas divirjam. Os nomes no código ficam em inglês, como no front; os valores, em português, como no contrato.

### 6. Lint com tipos, sem exceção para o teste do contrato
As regras são as do front (`recommendedTypeChecked`). O teste do contrato lê YAML sem tipo e hoje gera 75 erros de lint e 2 de tipo. Ele ganha tipos para as partes do contrato que usa. **Alternativa:** desligar as regras naquele arquivo; abriria exceção logo no primeiro teste.

### 7. Cobertura de 80% sobre o código de `src`
Segue a definição de pronto. O ponto de entrada (`src/index.ts`) fica fora da conta. O limite vale para o repositório inteiro, e não só para o código novo, porque tudo é novo.

### 8. O que cada repositório oferece ao pipeline
Esta tabela vai para o `docs/03`, e a Infraestrutura decide como usá-la:

| Necessidade | Comando |
| --- | --- |
| Instalar | `npm ci`, com Node.js 26 e `HUSKY=0` |
| Verificar | `npm run format:check`, `npm run lint`, `npm run typecheck`, `npm run test:run` |
| Compilar | `npm run build`, que gera `dist/` |
| Publicar (só `frevo-common`) | `npm publish`, a cada tag `v*` igual à versão do `package.json` |

Nenhum arquivo de pipeline entra nos repositórios por esta mudança. **Alternativa:** entregar um `.gitlab-ci.yml` inicial; descartada, porque a Infraestrutura tem o próprio modelo.

### 9. Nenhum endereço de registro no código
O `@frevo/common` é publicado e instalado pelo registro npm do GitLab, com endereço e credencial fornecidos pelo pipeline. Um `.npmrc` no repositório traria endereço e, com o tempo, token para o código. Na máquina, o pacote vem do workspace e não usa registro.

### 10. Node.js 26 fixado
`.nvmrc` com `26` e `engines` nos quatro e no workspace, como pede a ADR-14.

## Risks / Trade-offs

- [O pipeline da Infraestrutura usar outra versão do Node ou outros comandos] → A tabela do `docs/03` acompanha o pedido do PB-02, e `engines` avisa quando a versão é outra.
- [Sem pipeline, um erro chegar à `main`] → Até ele existir, só os hooks e o `check` do workspace protegem, e os hooks podem ser pulados. Rodar o `check` antes de cada PR fica no README.
- [O `frevo-ingest-api` sem `package-lock.json` próprio até a publicação] → É o único que depende do pacote comum. Até lá, um `npm ci` fora do workspace falha nele; a publicação vem primeiro.
- [Configurações iguais divergirem] → O comando do workspace roda os mesmos scripts nos quatro; mudança de regra deve ir para todos.

## Open Questions

- O subgrupo `frevo` já existe, e quem dá acesso? Não muda os arquivos, só quando enviar o código.
- O modelo de pipeline da Infraestrutura publica pacotes npm? Se não, a publicação do `@frevo/common` precisa entrar no pedido do PB-02.
