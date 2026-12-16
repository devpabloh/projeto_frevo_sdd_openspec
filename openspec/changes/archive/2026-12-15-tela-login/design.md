# Design

## Context

Motivação e escopo estão em `proposal.md`. O que condiciona a solução, observado em `repos/frevo-frontend`:

- `src/components/ui/` só tem o `Button`, que usa `brand-500`. Essa cor não existe em `tokens.css`, então o botão hoje aparece sem fundo. `App.tsx` (sem uso) e `RootLayout.tsx` usam a mesma classe.
- `npm run format:check` falha nesses três arquivos, e o CI roda esse comando. Lint, typecheck e os 3 testes passam.
- Há uma única rota de topo, `/`, com o `RootLayout` provisório (Inicio e Sobre) e o `NotFound` como `ErrorBoundary`.
- O tema escuro depende de `data-theme="dark"` no `<html>`, e nada no código define esse atributo.
- Os tokens preveem a fonte Inter, mas nenhum arquivo a carrega.
- `vite-plugin-svgr` já está configurado e o logo está em `src/assets/logo.svg`, ainda sem commit. O arquivo tem só o símbolo, sem o nome.
- O front não faz parte dos npm workspaces da raiz, portanto não importa `@frevo/common`.
- O Figma não estava acessível no planejamento. Medidas vêm das imagens de `docs/telas/`; foco e erro não aparecem nelas e foram definidos aqui a partir dos tokens.

## Goals / Non-Goals

**Goals:**

- Deixar um ponto único para ligar a API depois, sem refazer o formulário.
- Criar componentes que as telas 02 e 04 reaproveitem sem mudança de contrato.
- Deixar o CI do front verde.

**Non-Goals:**

- Criar variantes ou componentes que esta tela não usa (Button de contorno e perigo, Checkbox, Card, Alert).
- Trocar o `RootLayout` provisório ou implementar as telas 01 e 07.
- Adicionar TanStack Query, cliente OpenAPI ou MSW.

## Decisions

### 1. Organização dos arquivos

| Arquivo em `src/` | Papel |
| --- | --- |
| `components/ui/Button.tsx`, `buttonVariants.ts` | `Button` e `ButtonLink` com as mesmas variantes |
| `components/ui/Input.tsx` | Rótulo, ícone, campo, ação à direita e mensagem |
| `components/ui/PasswordInput.tsx` | `Input` com o botão de mostrar e ocultar |
| `components/ui/TextLink.tsx` | Link de texto na cor da marca |
| `components/ui/Logo.tsx` | Símbolo, com ou sem o nome FREVO |
| `components/ui/Navbar.tsx` | Cabeçalho público, pronto para a tela 01 e sem uso no login |
| `components/ui/BrandPanel.tsx` | Painel da marca: recebe título, texto e itens |
| `lib/theme.ts` | Aplica a preferência de tema do sistema |
| `app/AuthLayout.tsx` | Fundo da página, formulário e painel nas três larguras |
| `features/auth/loginSchema.ts`, `LoginForm.tsx` | Regras e formulário |
| `pages/Login.tsx` | Junta layout, painel e formulário |

`buttonVariants.ts` fica separado porque o lint `react-refresh` não aceita exportar o `cva` no mesmo arquivo dos componentes. "Cadastrar" navega, então é um link com aparência de botão (`ButtonLink`), não um `button`.

O cartão de 768 a 1023 px é estilo do `AuthLayout`, não um componente `Card`: ele só existe em uma faixa de largura, e o Design System não lista o Card na tela 03.

### 2. React Hook Form com Zod, validação ao sair do campo

São as bibliotecas definidas no documento de arquitetura. `mode: 'onTouched'` valida na primeira saída do campo e, depois, a cada alteração, o que atende ao requisito "Momento da validação". O formulário usa `noValidate` para que as mensagens do navegador não concorram com as nossas. Em envio inválido, o React Hook Form já foca o primeiro campo com erro.

- E-mail: remove espaços das pontas, depois exige preenchimento e, só então, formato. Aparece uma mensagem por vez.
- Senha: só exige preenchimento, sem remover espaços. Aplicar a RN-02 no login não protege nada e poderia barrar uma senha existente se a regra mudar.

O esquema fica no front. Alternativa: `frevo-common`, descartada porque o front não consome esse pacote; o contrato do login virá do OpenAPI da API do Portal.

### 3. Ponto de integração

`LoginForm` recebe `onSubmit(dados)` e não conhece API nem rota. Nesta mudança, `pages/Login.tsx` passa uma função vazia. A integração troca só essa função e acrescenta o erro geral do formulário. Alternativa: simular o login e navegar, descartada porque sugeriria um acesso que não ocorreu.

### 4. Mensagem de erro com espaço reservado

Clicar em Entrar tira o foco do campo e faz o erro aparecer entre o pressionar e o soltar do botão do mouse. Se a mensagem empurrasse o conteúdo, o clique poderia se perder. O `Input` reserva sempre uma linha de 20 px abaixo do campo (4 px de respiro e 16 px de texto), usada pela ajuda ou pelo erro. Na imagem, o intervalo entre os campos é de 16 px; a diferença de 4 px é aceita.

No erro, o campo recebe `aria-invalid`, borda `error-fg` e a mensagem ligada por `aria-describedby`. O foco usa contorno de 2 px com `--border-focus`.

### 5. Tokens do tema claro

| Token | De | Para | Contraste resultante |
| --- | --- | --- | --- |
| `--bg-brand` | `#006ffd` | `#006efa` | 4,55 com texto branco |
| `--bg-brand-hover` | `#2897ff` | `#005fd9` | 5,77 com texto branco |
| `--text-brand` | `#006ffd` | `#006efa` | 4,55 sobre branco |
| `--border-focus` | `#006ffd` | `#006efa` | 4,55 sobre branco |
| `--status-error-fg` | `#ed3241` | `#c62a36` | 5,55 sobre branco |

O tema escuro já atinge 4,5:1 nessas combinações. `text-tertiary` (3,18) não é usado em texto, nem no placeholder; serve só para ícones decorativos. `--status-info-fg` não muda, porque a tela não o usa. O logo mantém as cores originais.

### 6. Círculos do painel da marca

Na imagem, os círculos são mais claros que o fundo e passam por baixo do título e do terceiro item da lista. Com branco a 8% sobre `#006efa`, o contraste do texto cai para cerca de 4,05. No tema claro, os círculos usarão `bg-inverse` a 10%, mais escuros que o fundo, com contraste de 5,2. No escuro, seguem a imagem: `text-on-brand` a 8%, com contraste de 5,5. Alternativa: afastar os círculos do texto, descartada porque a sobreposição volta conforme a altura da janela. Os círculos e os ícones de marcação são decorativos (`aria-hidden`).

### 7. Larguras

- Base: formulário na largura total, com 16 px de margem.
- `md` (768 px): cartão de 480 px, centralizado, com 40 px internos.
- `lg` (1024 px): duas metades; formulário de 400 px, sem cartão.

Em 1024 px, cada metade tem 512 px. Para o título de 44 px caber sem quebras ruins, o painel usa 48 px de margem interna em `lg` e os 80 px da imagem a partir de `xl` (1280 px). O `h1` da página é "Bem-vindo de volta"; o título do painel é um parágrafo, para não criar um segundo título principal.

### 8. Rotas

`/login` é uma segunda rota de topo, com `ErrorBoundary: NotFound`, carregada com `lazy` como a rota `/sobre`. Assim, a navegação do `RootLayout` provisório não aparece no login, que também não usa a Navbar: a tela ocupa a altura toda da janela. Os caminhos `/login`, `/cadastro` e `/recuperar-senha` não estão nos documentos; são definidos aqui, em português como `/sobre`.

### 9. Ícones e fonte

Os seis ícones (carta, cadeado, olho, olho cortado, seta e marca de seleção) são SVG locais em `src/assets/icons/`, importados com `vite-plugin-svgr` e pintados com `currentColor`. Alternativa: `lucide-react`, descartada por acrescentar uma dependência fora da arquitetura para seis desenhos.

A Inter vem de `@fontsource/inter`, nos pesos 400, 600 e 700. Ela é servida pelo próprio portal, sem exigir exceção na `Content-Security-Policy`, e mantém o nome `Inter` que está no token.

### 10. Tema conforme o sistema

`lib/theme.ts` lê `prefers-color-scheme`, define ou remove `data-theme="dark"` no `<html>` e acompanha mudanças da preferência. `main.tsx` chama a função antes de renderizar, então ela vale para todo o portal. A escolha não é salva, porque não há botão de troca.

Alternativas descartadas: `@media (prefers-color-scheme)` em `tokens.css`, que duplicaria os valores do tema escuro e complicaria um botão futuro; e script dentro do `index.html`, que a `Content-Security-Policy` sem `unsafe-inline` bloquearia.

## Risks / Trade-offs

- [O código e o Figma divergem até os tokens serem replicados] → O Design System registra a pendência com os valores novos.
- [Entrar com dados válidos parece não fazer nada] → Comportamento temporário e especificado. A tela não deve ir para homologação como login pronto.
- [Links de cadastro e recuperação mostram 404] → Aceito até as telas 02 e 04; os endereços já ficam definidos.
- [Medidas tiradas da imagem podem diferir do frame] → A conferência visual compara com `docs/telas/`; diferenças de até 4 px são aceitas.
- [A mudança dos tokens afeta todo o front] → Hoje só o Button e o login os usam.
- [No tema escuro, a página pode piscar em branco até o JavaScript carregar] → Aceito: nenhum conteúdo aparece antes de o tema ser aplicado. Se incomodar, um script externo no `<head>` resolve sem mudar o restante.
- [As telas provisórias também passam a seguir o tema do sistema] → Elas não definem fundo nem cor de texto próprios; serão refeitas nas mudanças das telas 01 e 07.
