# Tasks

`frevo-common` e os serviços de back-end não têm tarefas nesta mudança. Os caminhos dos grupos 1 a 3 são relativos a `repos/frevo-frontend`, e a implementação parte do código da mudança `tela-recuperar-senha`.

## 1. frevo-frontend: ícones

- [x] 1.1 Guardar capturas de `/login`, `/cadastro` e `/recuperar-senha` em 375, 768 e 1440 px, nos dois temas, antes de alterar o código; verificar que são 18 imagens
- [x] 1.2 Instalar `lucide-react`; verificar que `npm ci` e `npm run build` terminam sem erro
- [x] 1.3 Trocar os 11 SVG pelos ícones do pacote, com 20 px definidos em `Button`, `Input` e `Alert` (design, decisão 1), e remover `src/assets/icons/`; verificar que `grep -rn "assets/icons" src` não tem resultado, que os testes atuais passam e que os ícones têm 20 px no navegador (28 px no `IconTile` e 14 px na lista do painel)

## 2. frevo-frontend: Input, Alert e token

- [x] 2.1 Ajustar foco e erro do `Input` (design, decisões 2 e 3); verificar no navegador, nos dois temas, a borda de 2 px, o halo de 4 px, a borda azul no campo com erro em foco e o contorno visível com `forced-colors` ativo
- [x] 2.2 Ajustar o estado desabilitado do `Input` (design, decisão 4); verificar com teste de que o campo fica desabilitado e o rótulo recebe a cor de desabilitado
- [x] 2.3 Mudar `--text-secondary` do tema claro para `#63646c` em `src/styles/tokens.css` e usar `text-secondary` no texto do `Alert`; verificar que `git diff` do arquivo de tokens mostra só essa linha

## 3. frevo-frontend: verificação integrada

- [x] 3.1 Rodar `npm run format:check`, `npm run lint`, `npm run typecheck`, `npm run test:run` e `npm run build`; verificar que todos passam
- [x] 3.2 Comparar as três telas com as capturas da tarefa 1.1 e o `Input` com `docs/componentes/input.png`; verificar que nenhum elemento mudou de posição e que só mudaram ícones, cor do texto secundário e estados do campo
- [x] 3.3 Medir o contraste das três telas nos dois temas, com erros visíveis, e percorrê-las com o teclado; verificar o mínimo de 4,5:1 e o foco visível em todos os controles

## 4. Workspace: documentação

- [x] 4.1 Acrescentar `lucide-react` à tabela de bibliotecas do front em `docs/03-documento-de-arquitetura.md`; verificar que o nome e a finalidade constam
- [x] 4.2 Atualizar `docs/05-design-system.md`: valor de `text/secondary`, linha na tabela de tokens a replicar, contagem de ajustes no topo, contrastes resolvidos e retirada da divergência do texto do aviso na tela 04; verificar que a tabela de cores coincide com `tokens.css`
- [x] 4.3 Atualizar `docs/06-componentes.md`: arquivo dos Icons, borda de 2 px e campo com erro em foco nos estados do Input, e contrastes do Alert e do Badge neutro; verificar que não há mais menção a SVG em `src/assets/icons/`
