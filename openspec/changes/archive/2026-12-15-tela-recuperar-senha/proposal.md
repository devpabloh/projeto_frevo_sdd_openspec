# Proposal

## Why

O link "Esqueceu a senha?" do login leva à página 404 (US-03). Entregar a tela 04 · Recuperar senha adianta a parte do PB-11 que não depende da API do Portal e completa as telas públicas de acesso, com os componentes já criados no login e no cadastro.

## What Changes

- Nova rota pública `/recuperar-senha` com a tela 04: campo E-mail, botão Enviar link de recuperação, aviso "Não recebeu o e-mail?" e dois caminhos de volta ao login.
- Validação do e-mail no navegador, ao sair do campo e ao enviar, com o erro junto do campo.
- Mesmo comportamento visual do login e do cadastro: sem cabeçalho, três formatos de tela e temas claro e escuro.
- Dois componentes novos em `src/components/ui`, previstos no Design System: o aviso de informação (Alert) e o ícone em quadro. São novos também três ícones.
- O aviso não promete "um novo link após 60 segundos", porque nenhum documento tem essa regra.

### Requisitos atendidos

| ID | Cobertura nesta mudança |
| --- | --- |
| PB-11, US-03, RF-04 | Parcial: só a tela de pedido do link |
| RN-04 | A tela informa a validade de 30 minutos; quem a aplica é o servidor |
| CA-01 | Tela 04, temas claro e escuro |
| CA-02, RNF-14, RNF-15 | Tela 04: larguras, contraste, teclado e labels |
| CA-03 | Parte do navegador, no formulário de recuperação |

### Fora da mudança

- Chamada à API e envio do e-mail.
- Mensagem de sucesso, igual para e-mail cadastrado ou não (CA-07): depende da API e não aparece nas imagens.
- Telas de criar a nova senha e de link usado ou vencido (US-03, CA-07). Elas não têm protótipo nem constam da lista de telas a prototipar da Especificação.
- Espera de 60 segundos para pedir outro link. A divergência continua registrada no Design System, a confirmar.
- Cabeçalho na tela, que as imagens `04-recuperar-senha` mostram.

O PB-11 continua aberto depois desta mudança.

## Capabilities

### New Capabilities

- `recuperar-senha`: recuperação do acesso por link enviado ao e-mail da conta; nesta mudança, a tela de pedido do link, a validação do campo e a acessibilidade.

### Modified Capabilities

Nenhuma. A spec `login` já prevê o link para `/recuperar-senha`.

## Impact

- **`repos/frevo-frontend`**: rota, página, formulário, dois componentes, três ícones e testes.
- **Workspace**: `docs/05-design-system.md` (componentes e divergências).
- **Dependências novas**: nenhuma.
- **APIs e banco**: sem impacto. `frevo-common`, `frevo-portal-api`, `frevo-ingest-api` e `frevo-email-worker` não mudam.
- **Pré-requisito**: o código do login e do cadastro, que está na branch `feat/tela-cadastro` do front e ainda não foi integrado à `main`.
