# Tasks

`frevo-common` e os serviços de back-end não têm tarefas nesta mudança. Os caminhos são relativos a `repos/frevo-frontend`, e a implementação parte do código da mudança `reenvio-recuperacao-60s`.

## 1. frevo-frontend: reaproveitamento

- [ ] 1.1 Guardar capturas de `/cadastro` e `/recuperar-senha` em 375, 768 e 1440 px, nos dois temas, com e sem erro; verificar que são 24 imagens
- [ ] 1.2 Extrair a RN-02 de `signupSchema.ts` para `src/features/auth/passwordSchema.ts`; verificar que os testes do cadastro passam sem alteração
- [ ] 1.3 Criar `src/features/auth/RecoveryLayout.tsx` e usá-lo em `ForgotPassword.tsx`; verificar que os testes da página passam sem alteração

## 2. frevo-frontend: telas e rotas

- [ ] 2.1 Criar `src/features/auth/NewPasswordForm.tsx`; verificar com testes dos cenários de "Validação da nova senha", "Confirmação da nova senha", "Envio com dados inválidos", "Mostrar e ocultar as senhas" e "Campos acessíveis", e de que `onSubmit` recebe só a senha
- [ ] 2.2 Criar `src/pages/NewPassword.tsx` com os textos da decisão 4 e registrar `/nova-senha`; verificar com testes de rota: a tela abre sem cabeçalho, "Voltar para o login" leva a `/login`, e o envio válido não chama `fetch`, não muda a tela nem expõe a senha na URL, no armazenamento ou no console
- [ ] 2.3 Criar `src/pages/ExpiredLink.tsx` e registrar `/link-vencido`; verificar com testes de rota: a tela abre sem cabeçalho, com a validade e o uso único, e os dois links levam a `/login` e a `/recuperar-senha`

## 3. frevo-frontend: verificação integrada

- [ ] 3.1 Rodar `npm run format:check`, `npm run lint`, `npm run typecheck`, `npm run test:run` e `npm run build`; verificar que todos passam
- [ ] 3.2 Comparar as duas telas com `docs/telas/04b-nova-senha-*` e `docs/telas/04c-link-vencido-*` nas três larguras e nos dois temas, e abrir em 767, 1023 e 1024 px; verificar que não há diferença, rolagem horizontal nem sobreposição
- [ ] 3.3 Percorrer as duas telas com o teclado e medir o contraste nos dois temas, com erros visíveis e o cursor sobre os botões; verificar a ordem de foco da spec e o mínimo de 4,5:1
- [ ] 3.4 Clicar com o mouse em Salvar nova senha com um campo inválido em foco; verificar que o erro aparece no primeiro clique e que o botão não se desloca
- [ ] 3.5 Repetir as capturas da tarefa 1.1; verificar que são idênticas às anteriores
