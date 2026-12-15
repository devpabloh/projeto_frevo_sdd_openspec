# Design

## Context

Motivação e escopo estão em `proposal.md`. O que condiciona a solução:

- No login, `lucide-react` foi descartado para não acrescentar uma dependência por seis desenhos. Já são 11, as próximas telas usam dezenas, e `docs/06-componentes.md` agora define o pacote como regra.
- Os SVG atuais têm 20 px no próprio arquivo. O padrão do `lucide-react` é 24 px.
- Uma regra global em `src/index.css` dá a todo elemento em foco um contorno de 2 px, afastado 2 px.
- Medidas do Input em `docs/componentes/input.png`: borda de 1,5 px em foco e em erro; halo de 4 px em `border-focus` a 25%.
- `text-secondary` é usado em subtítulos, ajuda e texto de exemplo do Input e no botão de mostrar senha.

## Goals / Non-Goals

**Goals:**

- Deixar Input, Alert e ícones como referência para as próximas telas.
- Não deslocar nenhum elemento das três telas atuais.

**Non-Goals:**

- Trocar o `vite-plugin-svgr`, que continua necessário para o logo.

## Decisions

### 1. Ícones com `lucide-react`

Importação por nome (`import { Mail } from 'lucide-react'`), que deixa no build só os usados. Verificado na versão 1.92.0: os 41 nomes do documento existem, e o ícone já sai com `aria-hidden="true"`, o que dispensa a propriedade repetida no código.

O tamanho de 20 px fica nos componentes que recebem ícones (`Button`, `Input` e `Alert`), por classe, e não em cada uso. `IconTile` mantém 28 px. Alternativa: `size={20}` em cada importação, descartada por ser fácil de esquecer. Os ícones usados fora desses componentes, como a seta de "Voltar para o login", recebem `size-5` no local.

`send` e `building` têm desenho um pouco diferente do Figma; a diferença é aceita.

### 2. Borda de 2 px em foco e erro

O Figma usa 1,5 px, mas navegadores arredondam bordas para baixo em telas comuns, e ela apareceria com 1 px. A borda continua com 1 px e ganha 1 px por sombra interna. O total de 2 px é estável em qualquer tela e não muda o tamanho do campo nem desloca o texto.

### 3. Foco do Input

Borda em `border-focus` e halo externo de 4 px na mesma cor, a 25%, no lugar do contorno global. O contorno não é removido, e sim transparente, para o modo de alto contraste do sistema continuar mostrando o foco. O halo sozinho não teria contraste suficiente; quem indica o foco é a borda, com 4,55 no tema claro.

**Campo com erro e em foco:** o Figma não mostra. A borda fica azul, para o foco ser visível, e o erro continua indicado pela mensagem em vermelho e por `aria-invalid`. Ao sair do campo, a borda volta ao vermelho.

### 4. Desabilitado

Rótulo, ícone e texto em `text-disabled`, com a borda transparente sobre `bg-disabled`. Nenhuma tela atual usa o estado; a 06 · Configurações vai usar.

### 5. `text/secondary` em `#63646C`

| Fundo | Antes | Depois |
| --- | --- | --- |
| Página | 4,78 | 5,88 |
| Alert Info | 4,25 | 5,22 |
| Alert Error, o pior caso | 3,93 | 4,84 |
| Badge neutro | 3,95 | 4,86 |

Um token resolve todos os casos e mantém a hierarquia entre título e texto. Alternativa: `text-primary` em cada componente, como no Alert atual, descartada por perder essa hierarquia. O tema escuro não muda.

## Risks / Trade-offs

- [A cor do texto secundário muda nas três telas] → É o efeito desejado; a conferência visual cobre as três, nos dois temas.
- [Os ícones do Figma e do pacote podem se afastar em versões futuras] → A versão fica fixada pelo `package-lock.json`.
- [O campo em foco perde a borda vermelha] → A mensagem de erro permanece; registrado em `docs/06-componentes.md`.
- [O Figma continua com o `text/secondary` antigo] → Entra na tabela de tokens a replicar.
