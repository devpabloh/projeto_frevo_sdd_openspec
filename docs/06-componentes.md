# Componentes — F.R.E.V.O.

Classificação dos 18 componentes da página Design System do Figma, exportados em 15/12/2026 no tema claro. As cores vêm dos tokens de `05-design-system.md`, e o tema escuro usa os mesmos tokens.

## Como usar em uma mudança

1. Procure o componente aqui e veja a coluna Arquivo. Se já existir, reaproveite ou acrescente uma variante.
2. Se não existir, abra a imagem em `docs/componentes/`, crie em `repos/frevo-frontend/src/components/ui/` e preencha a coluna Arquivo.
3. Use o nome desta tabela no código. Exceção: Link é `TextLink`, para não confundir com o `Link` do React Router.
4. A coluna Telas já considera as Divergências de `05-design-system.md`: por exemplo, 02, 03 e 04 não têm Navbar, e a 05b usa o App Header.
5. Antes de criar um estado que não está na imagem, veja a seção Estados que faltam.

## Formulário e ações

| Componente | Telas | Variantes | Estados | Medidas | Imagem | Arquivo |
| --- | --- | --- | --- | --- | --- | --- |
| Button | todas | Primary, Secondary (contorno), Ghost (só texto), Danger; com ícone à esquerda ou à direita | Default, Hover, Disabled | MD 40 px, LG 48 px de altura | [button](componentes/button.png) | `Button.tsx` (Primary e Ghost; Secondary e Danger a criar) |
| Input | 02, 03, 04, 04b, 06 | com ou sem ícone, com ou sem texto de apoio, com botão de mostrar senha | Vazio, Foco, Preenchido, Erro, Desabilitado (veja Estados do Input) | 48 px de altura | [input](componentes/input.png) | `Input.tsx` e `PasswordInput.tsx` |
| Checkbox | nenhuma por enquanto | com rótulo | Desmarcado, Marcado | caixa de 20 px | [checkbox](componentes/checkbox.png) | não criar por enquanto |
| Link | 02, 03, 04, 04b, 04c | Primário (marca, negrito), Secundário (cinza) | Default | texto de 14 px | [link](componentes/link.png) | `TextLink.tsx` (marca) |
| Divider | 06 (simples, no menu lateral) | Simples, Com texto | — | linha de 1 px | [divider](componentes/divider.png) | a criar |

### Estados do Input

Medidos em [input](componentes/input.png).

| Estado | Aparência |
| --- | --- |
| Foco | Borda de 2 px em `border-focus`, com halo externo de 4 px na mesma cor, a 25% |
| Erro | Borda de 2 px e mensagem em `status/error/fg` |
| Erro e foco (não está na imagem) | Borda e halo do foco, com a mensagem em `status/error/fg`; ao sair do campo, a borda volta à cor do erro |
| Desabilitado | Rótulo, ícone e texto em `text/disabled`, fundo `bg/disabled`, sem borda aparente |

No Figma a borda tem 1,5 px; no código são 2 px, porque o navegador costuma arredondar 1,5 para 1. O halo é claro demais para indicar o foco sozinho; a borda não pode ser retirada.

## Retorno e dados

| Componente | Telas | Variantes | Estados | Medidas | Imagem | Arquivo |
| --- | --- | --- | --- | --- | --- | --- |
| Alert | 04, 05b, 06 | Success, Warning, Error, Info; com ícone, título e descrição | — | borda esquerda colorida | [alert](componentes/alert.png) | `Alert.tsx` (Info; Success, Warning e Error a criar) |
| Badge | 01, 05b, 06 | Marca, Sucesso, Aviso, Erro, Neutro; com ponto | — | 24 px de altura | [badge](componentes/badge.png) | a criar |
| Avatar | 05b, 06 | Iniciais | — | MD 40 px, XL 96 px | [avatar](componentes/avatar.png) | a criar |
| Code Snippet | 01 | Barra com nome do arquivo e botão copiar | — | fundo escuro nos dois temas | [code-snippet](componentes/code-snippet.png) | a criar |

## Navegação e estrutura

| Componente | Telas | Variantes | Estados | Medidas | Imagem | Arquivo |
| --- | --- | --- | --- | --- | --- | --- |
| Navbar | 01, 07 | Desktop (com links), Tablet, Mobile | — | 72 px no 1440 e no 768; 64 px no 375 | [navbar](componentes/navbar.png) | `Navbar.tsx` (sem os links de navegação) |
| App Header | 05b, 06 | Desktop, Tablet (com nome, e-mail e selo Console), Mobile | — | 72 px no 1440 e no 768; 64 px no 375 | [app-header](componentes/app-header.png) | a criar |
| Footer | 01 | Desktop, Tablet, Mobile | — | fundo escuro nos dois temas | [footer](componentes/footer.png) | a criar |
| Nav Item | 06 | com ícone; menu lateral no 1440 | Normal, Ativo | 44 px de altura | [nav-item](componentes/nav-item.png) | a criar |
| Tab | 06 | no 375 e no 768 | Normal, Ativa | linha inferior de 2 px na ativa | [tab](componentes/tab.png) | a criar |

## Conteúdo e marca

| Componente | Telas | Variantes | Estados | Medidas | Imagem | Arquivo |
| --- | --- | --- | --- | --- | --- | --- |
| Feature Card | 01 | ícone, título e descrição | — | ícone em quadro de 48 px | [feature-card](componentes/feature-card.png) | a criar |
| Step Card | 01 | número, título e descrição | — | círculo de 40 px | [step-card](componentes/step-card.png) | a criar |
| Logo | todas | Símbolo, Completo, Completo sobre fundo escuro, Ícone de aplicativo | — | — | [logo](componentes/logo.png) | `Logo.tsx` |
| Icons | todas | 41 ícones | — | desenhados em 24 px, com traço de 2 px; usados em 20 px nas telas | [icons](componentes/icons.png) | pacote `lucide-react` |

### Ícones

Correspondem à biblioteca Lucide. Use o pacote `lucide-react` e importe só os necessários; não copie SVG à mão. `key`, `zap`, `trash`, `send` e `building` têm pequenas diferenças de desenho na versão atual.

Na ordem da imagem: `mail`, `lock`, `eye`, `eye-off`, `user`, `user-plus`, `log-in`, `log-out`, `key`, `arrow-right`, `arrow-left`, `menu`, `x`, `check`, `circle-check`, `triangle-alert`, `circle-alert`, `info`, `copy`, `refresh-cw`, `settings`, `bell`, `shield`, `send`, `layers`, `zap`, `code`, `terminal`, `chevron-right`, `chevron-down`, `file`, `server`, `database`, `activity`, `book-open`, `building`, `camera`, `trash`, `globe`, `search`, `house`.

## Aparecem nas telas, mas não no Design System

| Elemento | Detalhe | Tela | Arquivo |
| --- | --- | --- | --- |
| Painel da marca | ícone, título, texto e lista de três itens; a partir de 1024 px | 02, 03, 04, 05b | `BrandPanel.tsx` |
| Ícone em quadro | informação e sucesso | 01, 04, 05b | `IconTile.tsx` (informação; sucesso a criar) |
| Card | padrão, perigo (borda vermelha), destaque (fundo da marca) | 01, 05b, 06 | a criar |
| Menu lateral | conjunto de Nav Item, separador e Sair; só no 1440 px | 06 | a criar |
| Tabela de tokens | tabela a partir de 768 px; cartões empilhados no 375 px | 06 | a criar |
| Campo com copiar | Client ID (claro), token (fundo invertido) | 05b, 06 | a criar |
| Lista de dados | rótulo à esquerda, valor à direita | 05b | a criar |

## Estados que faltam

Não estão no Figma. Até serem desenhados, siga a coluna da direita.

| Componente | Falta | Enquanto isso |
| --- | --- | --- |
| Button, Link, Tab, Nav Item | Foco pelo teclado (RNF-15) | Contorno de 2 px em `border-focus`, afastado 2 px (regra global em `src/index.css`). A borda do Input em foco não serviria: some sobre o botão azul |
| Checkbox | Erro e desabilitado | Não é preciso agora: nenhuma tela do MVP usa Checkbox (veja Divergências, 02 e 03, em `05-design-system.md`) |
| Button | Carregando | Desabilitar e manter a largura, com indicador e texto |
| Link, Tab, Nav Item | Hover | Perguntar |

Para as telas a prototipar ainda não há Select, área de texto, janela de confirmação, tabela genérica, paginação nem estado vazio.

## Contraste no tema claro

O RNF-15 exige 4,5:1 em texto. Valores medidos com as cores exportadas do Figma; estados desabilitados não entram. A última coluna diz se o `tokens.css` já foi corrigido.

| Onde | No Figma | Correção | Fica | No código |
| --- | --- | --- | --- | --- |
| Button Primary | 4,48 | `bg/brand` em `#006EFA` | 4,55 | corrigido |
| Button Primary, hover | 3,02 | `bg/brand-hover` em `#005FD9` | 5,77 | corrigido |
| Button Danger | 4,09 | `bg/danger` em `#C62A36` | 5,55 | pendente, token não existe no claro |
| Button Danger, hover | 2,92 | `bg/danger-hover` em `#A8232E` | 7,13 | pendente, token não existe no claro |
| Descrição do Alert | 3,93 a 4,40 | `text/secondary` em `#63646C` | 4,84 ou mais | corrigido |
| Badge Neutro | 3,95 | `text/secondary` em `#63646C` | 4,86 | token corrigido; Badge a criar |
| Texto da marca sobre `bg/brand-subtle` (Secondary em hover, Nav Item ativo, Badge Marca, Avatar) | 3,97 | texto em `#005FD9` | 5,12 | pendente (4,04 com o `#006EFA` atual) |
| Placeholder e texto do Divider | 3,18 | usar `text/secondary` | 5,88 | Input corrigido; Divider a criar |

Os textos dos Badges de sucesso, aviso e erro estão em `05-design-system.md`, seção Pendências no Figma.

## Textos de exemplo que não valem

São só amostra. Não copie para o código.

| Componente | Exemplo | Requisito |
| --- | --- | --- |
| Checkbox | "Lembrar de mim" | Não há requisito |
| Code Snippet | Rota `/v1/topics/pedidos/messages` em `api.frevo.dev` | `POST /v1/messages`, no domínio da ATI |
| Step Card | "Cadastre-se e receba seu Client ID e token" | Só depois da aprovação (RN-05) |
| Alert de aviso | "Seu token expira em 3 dias. Gere um novo" | Token novo herda a data; é preciso pedir a renovação (RN-29) |
| Alert de informação | "Enviamos um link de recuperação para o endereço informado" | A mensagem é a mesma para e-mail não cadastrado (CA-07): "Se houver uma conta com esse e-mail, enviamos um link" |
| Footer | "SDKs e exemplos" | SDKs fora do MVP |
| Footer | Termos de uso, Privacidade, Acessibilidade, Central de ajuda, Fale conosco e Status do serviço | Essas páginas não existem nem têm requisito; confirmar antes de criar o Footer |
