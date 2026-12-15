# Design System — F.R.E.V.O.

Referência visual para quem desenvolve e para a IA. Tokens lidos do Figma em 15/12/2026, com cinco ajustes de contraste no tema claro ainda não replicados lá (veja Pendências no Figma).

## Como usar em uma mudança

1. Tela existente: abra a imagem em `docs/telas/`, confira a seção Divergências e siga os tokens deste documento.
2. Detalhe que a imagem não mostra (espaçamento exato, variante, estado): consulte o link do frame pelo MCP do Figma.
3. Tela sem imagem e sem frame: pare e peça o protótipo antes de propor a interface.
4. Cores, fontes e raios vêm de `repos/frevo-frontend/src/styles/tokens.css`. Não escreva cor fixa em componente.
5. Confira cada tela em 375, 768 e 1440 px, nos temas claro e escuro (RNF-14).

## Figma

| Página | Link |
| --- | --- |
| Design System | https://www.figma.com/design/roQuCaEsecj924siknEDUY?node-id=0-1 |
| Templates | https://www.figma.com/design/roQuCaEsecj924siknEDUY?node-id=2-32 |
| Screens | https://www.figma.com/design/roQuCaEsecj924siknEDUY?node-id=2-33 |

Esses links abrem a página inteira, que é grande demais para uma consulta. Para implementar, use o link do frame na tabela abaixo.

## Telas

As imagens ficam em `docs/telas/`, no padrão `tela-tema-largura.png`. Foram montadas a partir das partes exportadas do Figma (cabeçalho, corpo e rodapé).

| Tela | Histórias | 375 px | 768 px | 1440 px | Frame no Figma |
| --- | --- | --- | --- | --- | --- |
| 01 · Home | — | [claro](telas/01-home-claro-375.png) · [escuro](telas/01-home-escuro-375.png) | [claro](telas/01-home-claro-768.png) · [escuro](telas/01-home-escuro-768.png) | [claro](telas/01-home-claro-1440.png) · [escuro](telas/01-home-escuro-1440.png) | (cole o link) |
| 02 · Cadastro | US-01 | [claro](telas/02-cadastro-claro-375.png) · [escuro](telas/02-cadastro-escuro-375.png) | [claro](telas/02-cadastro-claro-768.png) · [escuro](telas/02-cadastro-escuro-768.png) | [claro](telas/02-cadastro-claro-1440.png) · [escuro](telas/02-cadastro-escuro-1440.png) | (cole o link) |
| 03 · Login | US-02 | [claro](telas/03-login-claro-375.png) · [escuro](telas/03-login-escuro-375.png) | [claro](telas/03-login-claro-768.png) · [escuro](telas/03-login-escuro-768.png) | [claro](telas/03-login-claro-1440.png) · [escuro](telas/03-login-escuro-1440.png) | (cole o link) |
| 04 · Recuperar senha | US-03 | [claro](telas/04-recuperar-senha-claro-375.png) · [escuro](telas/04-recuperar-senha-escuro-375.png) | [claro](telas/04-recuperar-senha-claro-768.png) · [escuro](telas/04-recuperar-senha-escuro-768.png) | [claro](telas/04-recuperar-senha-claro-1440.png) · [escuro](telas/04-recuperar-senha-escuro-1440.png) | (cole o link) |
| 05b · Token gerado | US-07, US-08 | [claro](telas/05b-token-gerado-claro-375.png) · [escuro](telas/05b-token-gerado-escuro-375.png) | [claro](telas/05b-token-gerado-claro-768.png) · [escuro](telas/05b-token-gerado-escuro-768.png) | [claro](telas/05b-token-gerado-claro-1440.png) · [escuro](telas/05b-token-gerado-escuro-1440.png) | (cole o link) |
| 06 · Configurações | US-04, US-08, US-09, US-18 | [claro](telas/06-configuracoes-claro-375.png) · [escuro](telas/06-configuracoes-escuro-375.png) | [claro](telas/06-configuracoes-claro-768.png) · [escuro](telas/06-configuracoes-escuro-768.png) | [claro](telas/06-configuracoes-claro-1440.png) · [escuro](telas/06-configuracoes-escuro-1440.png) | (cole o link) |
| 07 · 404 | — | [claro](telas/07-404-claro-375.png) · [escuro](telas/07-404-escuro-375.png) | [claro](telas/07-404-claro-768.png) · [escuro](telas/07-404-escuro-768.png) | [claro](telas/07-404-claro-1440.png) · [escuro](telas/07-404-escuro-1440.png) | (cole o link) |

A tela 05 · Recuperar token está em `docs/telas/fora-do-mvp/`, só como registro para a v2. **Não implemente.**

### Como cada tela muda com a largura

| Telas | 375 px | 768 px | 1440 px |
| --- | --- | --- | --- |
| 02, 03, 04 e 05b | Formulário direto no fundo, largura total | Formulário dentro de um Card centralizado | Duas metades: painel da marca à esquerda, formulário sem Card à direita |
| 06 Configurações | Abas no topo, campos em 1 coluna, tokens em cartões | Abas no topo, campos em 2 colunas, tokens em tabela | Menu lateral com Sair no lugar das abas; senhas em 3 colunas |
| 01 Home | Uma coluna; botões em largura total; sem o quadro Últimas mensagens | Uma coluna no topo; passos e cartões em 2 colunas | Topo em 2 colunas (texto e exemplo); passos em 4 colunas; cartões em 3 |
| Navbar pública | Logo, Entrar e Cadastrar | Igual ao 375 px | Também mostra Como funciona, Formas de uso, Documentação e Status |

Nas telas 02, 03, 04 e 05b, o formulário fica direto no fundo até 767 px, o Card vale de 768 a 1023 px e o painel da marca aparece a partir de 1024 px.

As telas a prototipar estão na Especificação de Requisitos, seção Protótipos. Acrescente uma linha aqui quando cada uma ficar pronta.

## Componentes

Antes de criar um componente, procure em `repos/frevo-frontend/src/components/ui/`. A lista abaixo foi feita a partir das telas: os nomes podem ser diferentes dos usados no Figma, e estados como foco, erro e desabilitado não aparecem nas imagens.

| Componente | Variantes vistas | Onde aparece | Arquivo |
| --- | --- | --- | --- |
| Button | primário, contorno, só texto, perigo; com ícone à esquerda ou à direita; alturas de 48 e 40 px | todas | `Button.tsx` (primário e só texto; contorno e perigo a criar) |
| Input | rótulo, ícone à esquerda, botão de mostrar senha, texto de ajuda, placeholder, erro | 02, 03, 04, 06 | `Input.tsx` e `PasswordInput.tsx` |
| Checkbox | marcado, desmarcado | nenhuma tela do MVP (veja Divergências, 02 e 03) | não criar por enquanto |
| Alert | informação (com borda à esquerda) | 04, 05b, 06 | a criar |
| Badge | sucesso, aviso, erro, neutro e marca, com ponto | 01, 05b, 06 | a criar |
| Card | padrão, perigo (borda vermelha), destaque (fundo da marca) | 01, 05b, 06 | a criar |
| Tabs | em linha no 768 px; em 2 colunas no 375 px | 06 | a criar |
| Menu lateral | item ativo, item normal, separador e Sair; só no 1440 px | 06 | a criar |
| Painel da marca | ícone, título, texto e lista de três itens; a partir de 1024 px | 02, 03, 04, 05b | `BrandPanel.tsx` |
| Logo | símbolo com ou sem o nome FREVO | 01 a 05b, 07 | `Logo.tsx` (no login, só no painel da marca) |
| Link de texto | cor da marca | 02, 03, 04 | `TextLink.tsx` |
| Tabela de tokens | tabela a partir de 768 px; cartões empilhados no 375 px | 06 | a criar |
| Campo com copiar | Client ID (claro), token (fundo invertido) | 05b, 06 | a criar |
| Lista de dados | rótulo à esquerda, valor à direita | 05b | a criar |
| Bloco de código | barra de título e botão copiar | 01 | a criar |
| Avatar | iniciais; pequeno no cabeçalho e grande no perfil | 06 | a criar |
| Ícone em quadro | informação, sucesso | 01, 04, 05b | a criar |
| Navbar | pública: logo, Entrar e Cadastrar; com links de navegação no 1440 px | 01, 04, 05b, 07 | `Navbar.tsx` (sem os links de navegação) |
| App Header | logado: notificações, avatar e menu; nome, e-mail e selo Console a partir de 768 px | 06 | a criar |
| Footer | três grupos de links | 01 | a criar |

## Divergências entre telas e requisitos

Quando a imagem e a Especificação de Requisitos discordam, **vale a Especificação**. Corrija o Figma e apague a linha.

| Tela | O que a imagem mostra | O que o requisito diz |
| --- | --- | --- |
| 01 Home | Exemplo `POST .../topics/pedidos/messages` com `key` e `value`, no domínio `api.frevo.dev` | `POST /v1/messages` com `to`, `subject`, corpo e `Idempotency-Key`, no domínio da ATI (contrato da API de Envio) |
| 01 Home | "Crie um tópico: defina o nome" | O nome do tópico é gerado pelo sistema (RN-12) |
| 01 Home | Cadastro já entrega Client ID e token | Só depois da aprovação do projeto (RN-05) |
| 01 Home | Webhooks, SDK, fila de arquivos e consumo de mensagens | Fora do MVP, que só envia e-mail |
| 01 Home | Status entregue, pendente ou falhou | Recebida, enviada ou falhou (RF-34) |
| 02 Cadastro | Navbar no topo | A tela não tem cabeçalho de navegação, como o login (decisão de 15/12/2026) |
| 02 Cadastro | "Aceito os Termos de uso e a Privacidade" | Não há requisito nem textos; a tela não mostra a caixa (veja Pendências de requisito) |
| 02 Cadastro | "Comece a publicar mensagens em poucos minutos." | Publicar depende de aprovação (RN-05): "Cadastre seus projetos e acompanhe suas mensagens." |
| 02 Cadastro, 1440 px | "Crie sua conta e receba seu Client ID" | Só depois da aprovação do projeto (RN-05): "Crie sua conta, cadastre seu projeto e receba o Client ID depois da aprovação." |
| 02 Cadastro, 1440 px | "Webhooks, fila de arquivos e e-mail" | O MVP só envia e-mail: "E-mail com retentativas e fila de erros" |
| 02 Cadastro, 1440 px, claro | Círculos do painel da marca mais claros que o fundo | Mais escuros que o fundo, para o texto manter 4,5:1 (RNF-15) |
| 03 Login | Botão "Gerar novo token de acesso" | Leva à tela 05, fora do MVP (US-10) |
| 03 Login | "Lembrar de mim" | Não há requisito; a sessão dura no máximo 8 horas (SAD, Segurança) |
| 03 Login | Navbar no topo | A tela não tem cabeçalho de navegação (decisão de 15/12/2026) |
| 03 Login, 1440 px, claro | Círculos do painel da marca mais claros que o fundo | Mais escuros que o fundo, para o texto manter 4,5:1 (RNF-15) |
| 04 Recuperar senha | Novo link após 60 segundos | Não há regra; confirmar e registrar |
| 05b Token gerado | Cabeçalho público, com Entrar e Cadastrar | No MVP a pessoa já está logada (US-07, US-08): usar o App Header |
| 05b Token gerado | `frv_live_7Qm2x9KpL4vT8nRz3W` | `frv_live_<tokenId>_<segredo>` (ADR-05) |
| 06 Configurações | Foto de até 2 MB | Até 200 KB (modelo de dados) |
| 06 Configurações | E-mail como campo editável | O perfil edita nome, organização, função e foto (RF-05) |
| 06 Configurações | Tokens sem data de expiração | A lista mostra a expiração (RF-18) |
| 06 Configurações | Sem pedido de renovação do acesso | O responsável solicita a renovação (RF-48, US-18) |
| 06 Configurações | Aba Notificações | Não há requisito |
| 06 Configurações | Excluir a conta remove tópicos e revoga tokens | Os tokens são do projeto; o único responsável precisa nomear outro antes (RN-27) |
| 06 Configurações, claro, 375 e 768 px | Textos das abas sobrepostos | Seguir o tema escuro: 2 colunas no 375 px e em linha no 768 px |

## Pendências de requisito

**Aceite dos termos no cadastro.** Decidir antes de a API do cadastro ficar pronta, para que nenhuma conta seja criada sem o aceite, se ele for exigido. Faltam:

- o requisito na Especificação (hoje o RF-01 pede só nome, e-mail, organização e senha);
- os textos dos Termos de uso e da Privacidade, com o encarregado de dados;
- onde gravar a data do aceite e a versão do texto.

## Cores

O tema segue a preferência do sistema da pessoa: `src/lib/theme.ts` ativa o escuro com `data-theme="dark"` no elemento `<html>`. Não há botão de troca. As classes valem para os dois temas.

| Token no Figma | Claro | Escuro | Classe no Tailwind |
| --- | --- | --- | --- |
| `bg/page` | #FFFFFF | #10131A | `bg-page` |
| `bg/subtle` | #F8F9FE | #141923 | `bg-subtle` |
| `bg/surface` | #FFFFFF | #1B2230 | `bg-surface` |
| `bg/muted` | #E8E9F1 | #283244 | `bg-muted` |
| `bg/inverse` | #1F2024 | #0C1017 | `bg-inverse` |
| `bg/inverse-subtle` | #2F3036 | #161D29 | `bg-inverse-subtle` |
| `bg/brand` | #006EFA | #0759C6 | `bg-brand` |
| `bg/brand-hover` | #005FD9 | #0E64D5 | `bg-brand-hover` |
| `bg/brand-subtle` | #EAF2FF | #182E4B | `bg-brand-subtle` |
| `bg/disabled` | #E8E9F1 | #283244 | `bg-disabled` |
| `text/primary` | #1F2024 | #F8F9FE | `text-primary` |
| `text/secondary` | #71727A | #B9C4D5 | `text-secondary` |
| `text/tertiary` | #8F9098 | #99A8BE | `text-tertiary` |
| `text/on-brand` | #FFFFFF | #FFFFFF | `text-on-brand` |
| `text/inverse` | #FFFFFF | #F8F9FE | `text-inverse` |
| `text/inverse-secondary` | #C5C6CC | #B3C2D7 | `text-inverse-secondary` |
| `text/brand` | #006EFA | #6FBAFF | `text-brand` |
| `text/brand-light` | #6FBAFF | #B4DBFF | `text-brand-light` |
| `text/disabled` | #8F9098 | #8997AB | `text-disabled` |
| `border/default` | #D4D6DD | #52647E | `border-default` |
| `border/subtle` | #E8E9F1 | #334157 | `border-subtle` |
| `border/strong` | #C5C6CC | #667892 | `border-strong` |
| `border/focus` | #006EFA | #6FBAFF | `border-focus` |
| `border/inverse` | #494A50 | #334157 | `border-inverse` |
| `status/success/fg` | #298267 | #72DFB9 | `text-success-fg` |
| `status/success/accent` | #3AC0A0 | #3AC0A0 | `text-success-accent` |
| `status/success/bg` | #E7F4E8 | #15352F | `bg-success-bg` |
| `status/warning/fg` | #E86339 | #FFB37C | `text-warning-fg` |
| `status/warning/accent` | #FFB37C | #FF9D6A | `text-warning-accent` |
| `status/warning/bg` | #FFF4E4 | #3B2A20 | `bg-warning-bg` |
| `status/error/fg` | #C62A36 | #FF9EA7 | `text-error-fg` |
| `status/error/accent` | #FF616D | #FF7D8A | `text-error-accent` |
| `status/error/bg` | #FFE2E5 | #3E232B | `bg-error-bg` |
| `status/info/fg` | #006FFD | #6FBAFF | `text-info-fg` |
| `status/info/bg` | #EAF2FF | #182E4B | `bg-info-bg` |

## Tipografia

| Estilo no Figma | Fonte e peso | Tamanho/linha | Classe |
| --- | --- | --- | --- |
| Display/XL | Inter 700 | 56/64 px | `text-display-xl` |
| Display/L | Inter 700 | 44/52 px | `text-display-l` |
| Heading/H1 | Inter 700 | 32/40 px | `text-h1` |
| Heading/H2 | Inter 700 | 24/32 px | `text-h2` |
| Heading/H3 | Inter 600 | 20/28 px | `text-h3` |
| Heading/H4 | Inter 600 | 16/24 px | `text-h4` |
| Body/L | Inter 400 | 18/28 px | `text-body-l` |
| Body/M | Inter 400 | 16/24 px | `text-body-m` |
| Body/S | Inter 400 | 14/20 px | `text-body-s` |
| Label/L | Inter 600 | 16/24 px | `text-label-l` |
| Label/M | Inter 600 | 14/20 px | `text-label-m` |
| Label/S | Inter 600 | 12/16 px | `text-label-s` |
| Caption | Inter 400 | 12/16 px | `text-caption` |
| Overline | Inter 700 | 12/16 px | `text-overline-s` |
| Code/M | JetBrains Mono 400 | 14/22 px | `text-code-m` `font-mono` |
| Code/S | JetBrains Mono 400 | 12/18 px | `text-code-s` `font-mono` |

## Espaçamento e raio

| Token no Figma | Valor | Classe |
| --- | --- | --- |
| `spacing/2xs` | 4 px | `p-1`, `gap-1` |
| `spacing/xs` | 8 px | `p-2`, `gap-2` |
| `spacing/sm` | 12 px | `p-3`, `gap-3` |
| `spacing/md` | 16 px | `p-4`, `gap-4` |
| `spacing/lg` | 24 px | `p-6`, `gap-6` |
| `spacing/xl` | 32 px | `p-8`, `gap-8` |
| `spacing/2xl` | 48 px | `p-12`, `gap-12` |
| `spacing/3xl` | 64 px | `p-16`, `gap-16` |
| `spacing/4xl` | 96 px | `p-24`, `gap-24` |
| `radius/sm` | 8 px | `rounded-sm` |
| `radius/md` | 12 px | `rounded-md` |
| `radius/lg` | 16 px | `rounded-lg` |
| `radius/xl` | 24 px | `rounded-xl` |
| `radius/full` | 999 px | `rounded-full` |

O espaçamento usa a escala numérica do Tailwind. Não crie tokens como `--spacing-md`: no Tailwind 4 eles alteram também classes como `max-w-md`.

## Pendências no Figma

**Tokens a replicar.** O `tokens.css` já usa estes valores no tema claro para atender ao RNF-15. Atualize o Figma e apague esta tabela.

| Token | No Figma | No código |
| --- | --- | --- |
| `bg/brand` | #006FFD | #006EFA |
| `bg/brand-hover` | #2897FF | #005FD9 |
| `text/brand` | #006FFD | #006EFA |
| `border/focus` | #006FFD | #006EFA |
| `status/error/fg` | #ED3241 | #C62A36 |

**Contraste no tema claro.** O RNF-15 exige 4,5:1 em texto, e estas combinações ficam abaixo. No tema escuro, as combinações verificadas passam.

| Combinação | Contraste | Ajuste possível |
| --- | --- | --- |
| `text/tertiary` sobre `bg/page` | 3,18 | Não usar em texto informativo |
| `status/success/fg` sobre `status/success/bg` | 4,13 | `#277A61` |
| `status/warning/fg` sobre `status/warning/bg` | 3,08 | `#B94F2D` |
| `status/info/fg` sobre `status/info/bg` | 3,97 | `#0066E9` |

**Tokens só no tema escuro.** `bg/danger` (`#B32640`), `bg/danger-hover` (`#B92B46`) e `bg/section` (`#0C1017`) não existem na coleção do tema claro. Ficaram fora do `tokens.css` até o valor claro ser definido. Na tela 06 clara, o botão Excluir conta usa `#ED3241`, o valor do `status/error/fg` no Figma; com texto branco, o contraste fica em 4,09, abaixo do exigido.

**Espaçamento entre letras.** Os valores do `tokens.css` supõem que o Figma usa porcentagem. Confirme em Display, H1, H2, Label/S e Overline.
