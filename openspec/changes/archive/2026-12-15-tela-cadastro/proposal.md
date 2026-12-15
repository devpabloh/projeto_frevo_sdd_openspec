# Proposal

## Why

O portal não tem tela de cadastro: hoje o link "Cadastre-se" do login leva à página 404 (US-01). Entregar a interface e a validação dos campos adianta a parte do PB-09 que não depende da API do Portal, aproveitando os componentes criados no login.

## What Changes

- Nova rota pública `/cadastro` com a tela 02 · Cadastro: campos Nome completo, E-mail, Organização, Senha e Confirmar senha, botão Criar conta e link para o login.
- Validação no navegador, ao sair do campo e ao enviar, com o erro junto do campo. A senha segue a RN-02 e a confirmação precisa ser igual à senha.
- Mesmo comportamento visual do login: sem cabeçalho, três formatos de tela e temas claro e escuro.
- Textos da imagem que prometem algo fora do MVP, ou antes da aprovação do projeto, são trocados (RN-05).
- Os componentes do login são reaproveitados. Só o `PasswordInput` ganha uma opção, para que os dois botões de mostrar senha tenham nomes diferentes. São novos apenas dois ícones.

### Requisitos atendidos

| ID | Cobertura nesta mudança |
| --- | --- |
| PB-09, US-01, RF-01 | Parcial: só a interface e a validação dos campos |
| RN-02 | Parte do navegador; o servidor repete a validação |
| RN-05 | Os textos da tela não prometem Client ID sem aprovação |
| CA-01 | Tela 02, temas claro e escuro |
| CA-02, RNF-14, RNF-15 | Tela 02: larguras, contraste, teclado e labels |
| CA-03 | Parte do navegador, no formulário de cadastro |

### Fora da mudança

- Chamada à API, criação da conta e e-mail já cadastrado (RN-01, CA-06).
- Domínios autorizados e confirmação por link (RN-28, PB-42). A lista de domínios ainda não foi decidida e quem a aplica é o servidor.
- Aviso "verifique seu e-mail" depois do envio: depende da API e da tela Confirmar e-mail, ainda sem protótipo.
- Caixa "Aceito os Termos de uso e a Privacidade": não há requisito nem textos. Fica registrada como pendência no Design System, a decidir antes de a API do cadastro ficar pronta.
- Cabeçalho na tela, que as imagens `02-cadastro` mostram.

O PB-09 continua aberto depois desta mudança.

## Capabilities

### New Capabilities

- `cadastro`: criação de conta no portal; nesta mudança, a tela, a validação dos campos e a acessibilidade.

### Modified Capabilities

Nenhuma. A spec `login` já prevê o link para `/cadastro`.

## Impact

- **`repos/frevo-frontend`**: rota, página, formulário, `PasswordInput`, dois ícones e testes. A regra de e-mail do login passa para um arquivo comum, sem mudar o comportamento.
- **Workspace**: `docs/05-design-system.md` (componentes, divergências e pendência dos termos).
- **Dependências novas**: nenhuma.
- **APIs e banco**: sem impacto. `frevo-common`, `frevo-portal-api`, `frevo-ingest-api` e `frevo-email-worker` não mudam.
- **Pré-requisito**: o código da mudança `tela-login`, que está na branch `feat/tela-login` do front e ainda não foi integrado à `main`.
