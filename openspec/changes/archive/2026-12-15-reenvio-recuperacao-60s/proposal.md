# Proposal

## Why

A tela 04 do Figma informa que um novo link pode ser pedido após 60 segundos, mas não havia regra para isso e o aviso ficou sem o prazo. Em 15/12/2026 o prazo foi confirmado e entrou na RN-04.

## What Changes

- O aviso "Não recebeu o e-mail?" passa a dizer: "Confira a caixa de spam. Você pode pedir um novo link após 60 segundos."

### Requisitos atendidos

| ID | Cobertura nesta mudança |
| --- | --- |
| PB-11, US-03, RF-04 | Orientação da tela; o item continua aberto até a integração com a API |
| RN-04 | Só o texto do prazo |

### Fora da mudança

- Fazer valer os 60 segundos: cabe à API do Portal, que ainda não existe. A contagem ou o bloqueio do botão na tela entra na integração.

## Capabilities

### New Capabilities

Nenhuma.

### Modified Capabilities

- `recuperar-senha`: o aviso passa a informar o tempo de espera.

## Impact

- **`repos/frevo-frontend`**: texto da página de recuperar senha e o teste dela.
- **Workspace**: RN-04 em `docs/02-especificacao-de-requisitos.md` e divergência retirada de `docs/05-design-system.md`.
- **Outros repositórios, APIs e banco**: sem impacto agora. O `frevo-portal-api` precisará cumprir a RN-04.
