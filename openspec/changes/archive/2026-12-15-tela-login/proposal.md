# Proposal

## Why

O portal ainda não tem tela de login, a porta de entrada da área logada (US-02). Entregar agora a interface e a validação dos campos adianta a parte do PB-10 que não depende da API do Portal e cria os componentes que as telas 02, 03 e 04 compartilham.

## What Changes

- Nova rota pública `/login` com a tela 03 · Login: título, campos E-mail e Senha, botão Entrar e links para recuperar a senha e para o cadastro.
- Validação no navegador, ao sair do campo e ao enviar, com o erro junto do campo.
- Botão para mostrar e ocultar a senha.
- Três formatos de tela: formulário direto no fundo até 767 px, cartão de 768 a 1023 px e painel da marca a partir de 1024 px.
- Temas claro e escuro, conforme a preferência do sistema da pessoa.
- Componentes novos em `src/components/ui`: Input, PasswordInput, BrandPanel (painel da marca), Logo e TextLink. O Button existente ganha as variantes do Design System. A Navbar pública também fica pronta, para a tela 01 · Home, sem uso no login.
- Ajuste de cinco tokens do tema claro (`bg-brand`, `bg-brand-hover`, `text-brand`, `border-focus` e `status-error-fg`) para atingir o contraste de 4,5:1, com a atualização de `docs/05-design-system.md`.

### Requisitos atendidos

| ID | Cobertura nesta mudança |
| --- | --- |
| PB-10, US-02, RF-02 | Parcial: só a interface e a validação dos campos |
| CA-01 | Tela 03, temas claro e escuro |
| CA-02, RNF-14, RNF-15 | Tela 03: larguras, contraste, teclado e labels |
| CA-03 | Parte do navegador, no formulário de login; a validação no servidor fica para a API |

### Fora da mudança

- Chamada a `POST /auth/login`, sessão, CSRF e redirecionamento para a área logada (CA-04, CA-06).
- Mensagens de credencial inválida e de bloqueio por 15 minutos (RF-07, RN-03, CA-08) e sair (RF-03): dependem da API.
- "Lembrar de mim" e "Gerar novo token de acesso", que aparecem na imagem mas não têm requisito no MVP (Design System, Divergências). Por isso não são criados o Checkbox, o separador "ou" nem a variante de contorno do Button.
- Cabeçalho na tela de login: as imagens `03-login` o mostram, mas a tela fica sem navegação no topo.
- Telas de cadastro e de recuperação de senha. Até existirem, os links para elas mostram a página 404.
- Botão para a pessoa trocar o tema.

O PB-10 continua aberto depois desta mudança.

## Capabilities

### New Capabilities

- `login`: entrada no portal com e-mail e senha; nesta mudança, a tela, a validação dos campos e a acessibilidade.

### Modified Capabilities

Nenhuma.

## Impact

- **`repos/frevo-frontend`**: rotas, componentes de interface, tokens do tema claro, ativação do tema em todo o portal, `index.html` e testes.
- **Workspace**: `docs/05-design-system.md` (cores, ativação do tema, larguras, componentes, divergências e pendências).
- **Dependências novas no front**: `react-hook-form`, `zod` e `@hookform/resolvers` (as duas primeiras já previstas no documento de arquitetura) e `@fontsource/inter`.
- **Figma**: os cinco tokens ajustados precisam ser replicados manualmente.
- **APIs e banco**: sem impacto. `frevo-common`, `frevo-portal-api`, `frevo-ingest-api` e `frevo-email-worker` não mudam.
