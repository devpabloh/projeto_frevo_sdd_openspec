# Design

## Context

Motivação e escopo estão em `proposal.md`. O que condiciona a solução, observado em `repos/frevo-frontend`:

- `AuthLayout`, `BrandPanel`, `Input`, `Button`, `TextLink` e `emailSchema` já atendem à tela sem mudança. O `Button` aceita o ícone à esquerda e o `Input`, o texto de exemplo.
- Não existem o Alert nem o ícone em quadro. O Design System prevê os dois: o Alert nas telas 04, 05b e 06; o ícone em quadro nas telas 01, 04 e 05b.
- Faltam os ícones de seta para a esquerda, avião de papel e informação.
- O teste do login já espera que "Esqueceu a senha?" leve a `/recuperar-senha`.
- O código do login e do cadastro está na branch `feat/tela-cadastro`, ainda não integrado à `main`.
- Referência visual: `docs/telas/04-recuperar-senha-*`.

## Goals / Non-Goals

**Goals:**

- Criar Alert e ícone em quadro que as outras telas reaproveitem.
- Deixar um ponto único para ligar a API depois, como no login e no cadastro.

**Non-Goals:**

- Criar variantes que esta tela não usa (Alert de sucesso ou erro, ícone em quadro verde).
- Preparar a mensagem de sucesso ou a tela de nova senha.

## Decisions

### 1. Organização dos arquivos

| Arquivo em `src/` | Papel |
| --- | --- |
| `assets/icons/arrow-left.svg`, `send.svg`, `info.svg` | Ícones novos, no mesmo traço dos atuais |
| `components/ui/Alert.tsx` | Aviso de informação: título e texto |
| `components/ui/IconTile.tsx` | Ícone em quadro, na cor da marca |
| `features/auth/ForgotPasswordForm.tsx` | Formulário de um campo |
| `pages/ForgotPassword.tsx` | Junta layout, painel, aviso e formulário |

O esquema tem um campo só, com `emailSchema`, e fica dentro do arquivo do formulário.

### 2. Aviso de informação

Fundo `info-bg`, borda esquerda de 4 px e ícone em `info-fg`, cantos de 12 px. O texto usa `text-primary`, e não o cinza da imagem: `text-secondary` sobre `info-bg` dá 4,25 no tema claro, abaixo do mínimo. Com `text-primary`, são 14,4 no claro e 13,0 no escuro. O ícone é decorativo.

O aviso é conteúdo fixo da página, por isso não usa `role="alert"`, que o faria ser anunciado como urgente.

### 3. Ícone em quadro

Quadro de 56 px, fundo `brand-subtle`, cantos de 16 px, com o ícone de cadeado a 28 px. É decorativo (`aria-hidden`).

### 4. "Voltar para o login"

É um `TextLink` com `className` para a cor do texto principal e o ícone à esquerda, sem variante nova. Os dois links para o login têm textos diferentes e o mesmo destino, como na imagem.

### 5. Validação e integração

Iguais ao login: `mode: 'onTouched'`, `noValidate` e `onSubmit` por propriedade. `pages/ForgotPassword.tsx` passa uma função vazia, único ponto a trocar quando a API existir. O campo usa `autocomplete="username"`, como nas outras telas.

### 6. Textos

| Local | Na imagem | Na tela | Motivo |
| --- | --- | --- | --- |
| Aviso | Confira a caixa de spam. Você pode pedir um novo link após 60 segundos. | Confira a caixa de spam ou peça um novo link. | Não há regra de 60 segundos |

Os demais seguem a imagem. No painel: título "Acontece com todo mundo.", texto "Em poucos passos você cria uma nova senha e volta para o seu painel." e itens "Link válido por 30 minutos", "Suas aplicações continuam funcionando" e "Seus tokens não são afetados". Os dois últimos são verdadeiros no MVP: o token é do projeto e independe da senha da pessoa.

### 7. Espaçamento e rota

O botão fica a 24 px do campo (20 px reservados para a mensagem mais 4 px), como no cadastro. `/recuperar-senha` é uma rota de topo com `lazy` e `ErrorBoundary: NotFound`.

## Risks / Trade-offs

- [Enviar com e-mail válido parece não fazer nada] → Temporário e especificado. A tela não deve ir para homologação como recuperação pronta.
- [O aviso fala em pedir um novo link, mas nenhum é enviado ainda] → Mesmo caso; o texto passa a valer com a API.
- [A US-03 depende de telas sem protótipo: nova senha e link vencido] → Registradas em Fora da mudança; precisam ser desenhadas antes da integração.
- [O texto do aviso fica mais escuro que no Figma] → Registrado em Divergências.
