# Tasks

`frevo-common` e os serviços de back-end não têm tarefas nesta mudança. Os caminhos dos grupos 1 a 3 são relativos a `repos/frevo-frontend`, e a implementação parte do código das telas de login e cadastro.

## 1. frevo-frontend: componentes de interface

- [x] 1.1 Criar `arrow-left.svg`, `send.svg` e `info.svg` em `src/assets/icons/`, com `currentColor` e o mesmo traço dos atuais; verificar que têm o mesmo `width`, `height`, `viewBox` e `stroke-width` de `mail.svg`
- [x] 1.2 Criar `Alert` (design, decisão 2); verificar com teste de que título e texto aparecem, o ícone fica fora da árvore de acessibilidade e não há `role="alert"`
- [x] 1.3 Criar `IconTile` (design, decisão 3); verificar com teste de que o ícone recebido é renderizado e fica fora da árvore de acessibilidade

## 2. frevo-frontend: formulário, tela e rota

- [x] 2.1 Criar `src/features/auth/ForgotPasswordForm.tsx`; verificar com testes dos cenários de "Validação do e-mail", "Envio com e-mail inválido" e "Campo acessível", e de que `onSubmit` recebe o e-mail sem espaços nas pontas
- [x] 2.2 Criar `src/pages/ForgotPassword.tsx` com os textos da decisão 6 e registrar `/recuperar-senha` com `lazy` em `src/app/router.tsx`; verificar com testes de rota: a tela abre sem cabeçalho e sem citar 60 segundos, os dois links levam a `/login` e "Esqueceu a senha?", no login, abre esta tela
- [x] 2.3 Testar o envio válido pela rota; verificar que a pessoa continua em `/recuperar-senha`, sem mensagem de sucesso, e que `fetch` não é chamado

## 3. frevo-frontend: verificação integrada

- [x] 3.1 Rodar `npm run format:check`, `npm run lint`, `npm run typecheck`, `npm run test:run` e `npm run build`; verificar que todos passam
- [x] 3.2 Comparar a tela com `docs/telas/04-recuperar-senha-*` em 375, 768 e 1440 px, nos dois temas, e abrir em 767, 1023 e 1024 px; verificar que não há rolagem horizontal, sobreposição nem diferença além das registradas no design
- [x] 3.3 Percorrer a tela só com o teclado e medir o contraste nos dois temas, com o texto de exemplo, o aviso, o erro visível e o cursor sobre o botão; verificar a ordem de foco da spec e o mínimo de 4,5:1
- [x] 3.4 Clicar com o mouse em Enviar link de recuperação com o e-mail inválido em foco; verificar que o erro aparece no primeiro clique e que o botão não se desloca
- [x] 3.5 Abrir `/login` e `/cadastro` nas três larguras; verificar que as telas não mudaram

## 4. Workspace: documentação

- [x] 4.1 Atualizar em `docs/05-design-system.md` a tabela de componentes: arquivos de Alert e Ícone em quadro e retirada da tela 04 da linha Navbar; verificar que cada arquivo citado existe
- [x] 4.2 No mesmo documento, registrar em Divergências, na tela 04, a ausência de cabeçalho, o texto do aviso em `text-primary` e os círculos do painel mais escuros no tema claro, e completar a linha dos 60 segundos com o texto usado; verificar que coincidem com o design
