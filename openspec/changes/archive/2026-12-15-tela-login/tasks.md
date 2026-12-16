# Tasks

`frevo-common` e os serviços de back-end não têm tarefas nesta mudança. Os caminhos dos grupos 1 a 5 são relativos a `repos/frevo-frontend`.

## 1. frevo-frontend: base

- [x] 1.1 Conferir que `src/assets/logo.svg` (exportado do Figma) está presente e incluí-lo no versionamento; verificar com `git ls-files src/assets/logo.svg` após adicioná-lo ao índice
- [x] 1.2 Instalar `react-hook-form`, `zod`, `@hookform/resolvers` e `@fontsource/inter`; verificar que `npm ci` e `npm run build` terminam sem erro
- [x] 1.3 Importar a Inter 400, 600 e 700 em `src/main.tsx` e ajustar `index.html` para `lang="pt-BR"` e título "F.R.E.V.O."; verificar em `npm run dev` que a fonte carrega da própria origem
- [x] 1.4 Ajustar os tokens do tema claro em `src/styles/tokens.css`: `--bg-brand`, `--text-brand` e `--border-focus` em `#006efa`, `--bg-brand-hover` em `#005fd9` e `--status-error-fg` em `#c62a36`; verificar que `git diff` mostra só essas cinco linhas
- [x] 1.5 Trocar `text-brand-500` por `text-brand` em `src/App.tsx` e `src/app/RootLayout.tsx`; verificar que `npx prettier --check` passa nos dois arquivos
- [x] 1.6 Criar os seis ícones em `src/assets/icons/` com `currentColor`; verificar que `npm run build` os importa com `?react` sem erro
- [x] 1.7 Criar `src/lib/theme.ts` e chamá-lo em `src/main.tsx` antes da renderização (design, decisão 10); verificar com testes, simulando `matchMedia`, de sistema escuro, sistema claro e mudança da preferência com a página aberta

## 2. frevo-frontend: componentes de interface

- [x] 2.1 Refazer o `Button` com tokens: variantes primário e só texto, alturas de 40 e 48 px, ícone à esquerda ou à direita, foco visível e desabilitado; criar `buttonVariants.ts` e `ButtonLink`; verificar com `Button.test.tsx` atualizado (clique, variantes, `className` externo, link com `href`) e `grep -rn "brand-500" src` sem resultado
- [x] 2.2 Criar `Input` com rótulo, ícone, ação à direita, ajuda, erro em espaço reservado e repasse de `ref`; verificar com testes de rótulo associado, `aria-invalid`, descrição acessível e foco pela `ref`
- [x] 2.3 Criar `PasswordInput` com o botão "Mostrar senha"/"Ocultar senha"; verificar com testes de alternância, valor preservado e formulário não enviado ao acionar o botão
- [x] 2.4 Criar `TextLink` e `Logo`; verificar com testes de `href` e de nome acessível, sem leitura duplicada do símbolo
- [x] 2.5 Criar `Navbar` com marca, Entrar e Cadastrar, para uso na tela 01; verificar com testes dos três destinos e da ausência dos quatro links de conteúdo
- [x] 2.6 Criar `BrandPanel` com título, texto, itens e círculos decorativos, mais escuros que o fundo no tema claro (design, decisão 6); verificar com teste de que o conteúdo recebido aparece e os elementos decorativos ficam fora da árvore de acessibilidade

## 3. frevo-frontend: formulário

- [x] 3.1 Criar `src/features/auth/loginSchema.ts`; verificar com testes de e-mail vazio, inválido e com espaços, senha vazia, senha `abc` aceita e senha com espaços preservada
- [x] 3.2 Criar `src/features/auth/LoginForm.tsx` com `mode: 'onTouched'`, `noValidate`, `autocomplete` de usuário e senha atual, e `onSubmit` por propriedade; verificar com testes dos cenários de "Momento da validação", "Envio com dados inválidos" e "Campos acessíveis"

## 4. frevo-frontend: tela e rota

- [x] 4.1 Criar `AuthLayout` em `src/app/` com os três formatos (design, decisão 7); verificar em `npm run dev` a 375, 767, 768, 1023, 1024 e 1440 px que o cartão só aparece de 768 a 1023 px e o painel só a partir de 1024 px
- [x] 4.2 Criar `src/pages/Login.tsx` com os textos da imagem e registrar `/login` com `lazy` em `src/app/router.tsx`; verificar com testes de rota: `/login` mostra a tela sem cabeçalho de navegação, "Esqueceu a senha?" e "Cadastre-se" navegam para os endereços definidos e o teste atual de 404 continua passando
- [x] 4.3 Testar o envio válido pela rota; verificar que a pessoa continua em `/login`, `fetch` não é chamado, "Lembrar de mim" e "Gerar novo token de acesso" não existem e a senha não aparece na URL, no armazenamento nem no console

## 5. frevo-frontend: verificação integrada

- [x] 5.1 Rodar `npm run format:check`, `npm run lint`, `npm run typecheck`, `npm run test:run` e `npm run build`; verificar que todos passam
- [x] 5.2 Comparar a tela com `docs/telas/03-login-*` nas três larguras e nos dois temas, alternando a preferência do sistema simulada nas ferramentas do navegador; verificar que não há rolagem horizontal, sobreposição nem diferença além das registradas no design
- [x] 5.3 Percorrer a tela só com o teclado e medir o contraste dos textos nos dois temas, com erro visível, com o cursor sobre Entrar e no texto do painel sobre os círculos; verificar a ordem de foco da spec e o mínimo de 4,5:1
- [x] 5.4 Conferir que clicar em Entrar com o campo E-mail inválido em foco mostra os erros no primeiro clique; verificar no navegador, com o mouse

## 6. Workspace: documentação

- [x] 6.1 Atualizar `docs/05-design-system.md`: valores claros de `bg/brand`, `text/brand` e `border/focus` (`#006EFA`), `bg/brand-hover` (`#005FD9`) e `status/error/fg` (`#C62A36`); pendências de contraste resolvidas e aviso para replicar os cinco valores no Figma; verificar que a tabela de cores coincide com `tokens.css`
- [x] 6.2 No mesmo documento, preencher a coluna Arquivo dos componentes criados e registrar em Divergências os círculos do painel e o login sem cabeçalho; verificar que cada arquivo citado existe
- [x] 6.3 No mesmo documento, registrar que o tema segue a preferência do sistema e que, nas telas 02, 03, 04 e 05b, o cartão vale de 768 a 1023 px e o painel da marca a partir de 1024 px; verificar que o texto coincide com as decisões 7 e 10 do design
