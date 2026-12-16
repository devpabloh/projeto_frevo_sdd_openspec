# Tasks

`frevo-common` e os serviços de back-end não têm tarefas nesta mudança. Os caminhos dos grupos 1 a 4 são relativos a `repos/frevo-frontend`, e a implementação parte do código da mudança `tela-login`.

## 1. frevo-frontend: ajustes no que já existe

- [x] 1.1 Criar `src/assets/icons/user.svg` e `building.svg` com `currentColor` e o mesmo traço dos atuais; verificar que têm o mesmo `width`, `height`, `viewBox` e `stroke-width` de `mail.svg`
- [x] 1.2 Acrescentar `toggleTarget` ao `PasswordInput`, com padrão "senha" (design, decisão 2); verificar com teste de "Mostrar/Ocultar confirmação da senha" e com o teste atual passando sem alteração
- [x] 1.3 Mover a regra de e-mail de `loginSchema.ts` para `src/features/auth/emailSchema.ts`; verificar que os testes do login passam sem alteração

## 2. frevo-frontend: formulário

- [x] 2.1 Criar `src/features/auth/signupSchema.ts` (design, decisões 3 e 4); verificar com testes de nome e organização vazios e com espaços, e-mail inválido e de qualquer domínio, senhas `abc1`, `abcdefgh` e `12345678` recusadas, `segredo1` e `ação 2026!` aceitas, confirmação vazia e senhas diferentes com outro campo inválido
- [x] 2.2 Criar `src/features/auth/SignupForm.tsx`; verificar com testes dos cenários de "Confirmação da senha", "Momento da validação", "Envio com dados inválidos", "Mostrar e ocultar as senhas" e "Campos acessíveis", e de que `onSubmit` recebe os quatro campos do RF-01, sem a confirmação

## 3. frevo-frontend: tela e rota

- [x] 3.1 Criar `src/pages/Signup.tsx` com os textos da decisão 7 e registrar `/cadastro` com `lazy` em `src/app/router.tsx`; verificar com testes de rota: a tela abre sem cabeçalho nem caixa de aceite, o painel não cita webhooks nem fila de arquivos, "Entrar" leva a `/login` e "Cadastre-se", no login, abre o cadastro
- [x] 3.2 Testar o envio válido pela rota; verificar que a pessoa continua em `/cadastro`, `fetch` não é chamado e a senha não aparece na URL, no armazenamento nem no console

## 4. frevo-frontend: verificação integrada

- [x] 4.1 Rodar `npm run format:check`, `npm run lint`, `npm run typecheck`, `npm run test:run` e `npm run build`; verificar que todos passam
- [x] 4.2 Comparar a tela com `docs/telas/02-cadastro-*` em 375, 768 e 1440 px, nos dois temas, e abrir em 767, 1023, 1024 e em 1024 por 600 px; verificar que não há rolagem horizontal, sobreposição nem diferença além das registradas no design
- [x] 4.3 Percorrer a tela só com o teclado e medir o contraste nos dois temas, com a regra da senha, com erros visíveis e com o cursor sobre Criar conta; verificar a ordem de foco da spec e o mínimo de 4,5:1
- [x] 4.4 Clicar com o mouse em Criar conta com um campo inválido em foco; verificar que os erros aparecem no primeiro clique e que o botão não se desloca
- [x] 4.5 Abrir `/login` nas três larguras; verificar que a tela não mudou

## 5. Workspace: documentação

- [x] 5.1 Atualizar `docs/05-design-system.md`: em Divergências, registrar na tela 02 a ausência de cabeçalho, o subtítulo novo, a caixa de aceite sem requisito e os círculos do painel mais escuros no tema claro; verificar que os textos coincidem com as decisões 7 e 8 do design
- [x] 5.2 No mesmo documento, retirar a tela 02 das linhas Navbar e Checkbox da tabela de componentes e registrar a pendência dos termos: requisito, textos e decisão antes da API do cadastro; verificar que o Checkbox não aparece como necessário ao MVP
