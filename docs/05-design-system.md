# Design System — F.R.E.V.O.

Referência visual para quem desenvolve e para a IA. Tokens lidos do Figma em 15/12/2026.

## Como usar em uma mudança

1. Tela existente: abra a imagem em `docs/telas/` e siga os tokens deste documento.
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

| Tela | Histórias | Imagens | Frame no Figma |
| --- | --- | --- | --- |
| 01 · Home | — | `telas/01-home-1440.png`, `telas/01-home-375.png` | (cole o link do frame) |
| 02 · Cadastro | US-01 | `telas/02-cadastro-1440.png`, `telas/02-cadastro-375.png` | (cole o link do frame) |
| 03 · Login | US-02 | `telas/03-login-1440.png`, `telas/03-login-375.png` | (cole o link do frame) |
| 04 · Recuperar senha | US-03 | `telas/04-recuperar-senha-1440.png`, `telas/04-recuperar-senha-375.png` | (cole o link do frame) |
| 05b · Token gerado | US-07, US-08 | `telas/05b-token-gerado-1440.png`, `telas/05b-token-gerado-375.png` | (cole o link do frame) |
| 06 · Configurações | US-04, US-08, US-09, US-18 | `telas/06-configuracoes-1440.png`, `telas/06-configuracoes-375.png` | (cole o link do frame) |
| 07 · 404 | — | `telas/07-404-1440.png`, `telas/07-404-375.png` | (cole o link do frame) |

As telas a prototipar estão na Especificação de Requisitos, seção Protótipos. Acrescente uma linha aqui quando cada uma ficar pronta.

## Componentes

Antes de criar um componente, procure em `repos/frevo-frontend/src/components/ui/`. Registre aqui cada componente do Figma e o arquivo correspondente.

| Componente no Figma | Arquivo | Variantes |
| --- | --- | --- |
| (preencher) | | |

## Cores

O tema escuro é ativado com `data-theme="dark"` no elemento `<html>`. As classes valem para os dois temas.

| Token no Figma | Claro | Escuro | Classe no Tailwind |
| --- | --- | --- | --- |
| `bg/page` | #FFFFFF | #10131A | `bg-page` |
| `bg/subtle` | #F8F9FE | #141923 | `bg-subtle` |
| `bg/surface` | #FFFFFF | #1B2230 | `bg-surface` |
| `bg/muted` | #E8E9F1 | #283244 | `bg-muted` |
| `bg/inverse` | #1F2024 | #0C1017 | `bg-inverse` |
| `bg/inverse-subtle` | #2F3036 | #161D29 | `bg-inverse-subtle` |
| `bg/brand` | #006FFD | #0759C6 | `bg-brand` |
| `bg/brand-hover` | #2897FF | #0E64D5 | `bg-brand-hover` |
| `bg/brand-subtle` | #EAF2FF | #182E4B | `bg-brand-subtle` |
| `bg/disabled` | #E8E9F1 | #283244 | `bg-disabled` |
| `text/primary` | #1F2024 | #F8F9FE | `text-primary` |
| `text/secondary` | #71727A | #B9C4D5 | `text-secondary` |
| `text/tertiary` | #8F9098 | #99A8BE | `text-tertiary` |
| `text/on-brand` | #FFFFFF | #FFFFFF | `text-on-brand` |
| `text/inverse` | #FFFFFF | #F8F9FE | `text-inverse` |
| `text/inverse-secondary` | #C5C6CC | #B3C2D7 | `text-inverse-secondary` |
| `text/brand` | #006FFD | #6FBAFF | `text-brand` |
| `text/brand-light` | #6FBAFF | #B4DBFF | `text-brand-light` |
| `text/disabled` | #8F9098 | #8997AB | `text-disabled` |
| `border/default` | #D4D6DD | #52647E | `border-default` |
| `border/subtle` | #E8E9F1 | #334157 | `border-subtle` |
| `border/strong` | #C5C6CC | #667892 | `border-strong` |
| `border/focus` | #006FFD | #6FBAFF | `border-focus` |
| `border/inverse` | #494A50 | #334157 | `border-inverse` |
| `status/success/fg` | #298267 | #72DFB9 | `text-success-fg` |
| `status/success/accent` | #3AC0A0 | #3AC0A0 | `text-success-accent` |
| `status/success/bg` | #E7F4E8 | #15352F | `bg-success-bg` |
| `status/warning/fg` | #E86339 | #FFB37C | `text-warning-fg` |
| `status/warning/accent` | #FFB37C | #FF9D6A | `text-warning-accent` |
| `status/warning/bg` | #FFF4E4 | #3B2A20 | `bg-warning-bg` |
| `status/error/fg` | #ED3241 | #FF9EA7 | `text-error-fg` |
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

**Contraste no tema claro.** O RNF-15 exige 4,5:1 em texto, e estas combinações ficam abaixo. No tema escuro, as combinações verificadas passam.

| Combinação | Contraste | Ajuste possível |
| --- | --- | --- |
| `text/on-brand` sobre `bg/brand` | 4,48 | `#006EFA` |
| `text/brand` sobre `bg/page` | 4,48 | `#006EFA` |
| `text/on-brand` sobre `bg/brand-hover` | 3,02 | Usar um tom mais escuro que o `bg/brand` |
| `text/tertiary` sobre `bg/page` | 3,18 | Não usar em texto informativo |
| `status/success/fg` sobre `status/success/bg` | 4,13 | `#277A61` |
| `status/warning/fg` sobre `status/warning/bg` | 3,08 | `#B94F2D` |
| `status/error/fg` sobre `status/error/bg` | 3,36 | `#C62A36` |
| `status/info/fg` sobre `status/info/bg` | 3,97 | `#0066E9` |

**Tokens só no tema escuro.** `bg/danger` (`#B32640`), `bg/danger-hover` (`#B92B46`) e `bg/section` (`#0C1017`) não existem na coleção do tema claro. Ficaram fora do `tokens.css` até o valor claro ser definido.

**Espaçamento entre letras.** Os valores do `tokens.css` supõem que o Figma usa porcentagem. Confirme em Display, H1, H2, Label/S e Overline.
