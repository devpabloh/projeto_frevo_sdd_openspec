# Proposal

## Why

A recuperação de senha (US-03) para no pedido do link: não há tela para criar a nova senha nem para avisar que o link venceu. Os protótipos 04b e 04c foram aprovados em 15/12/2026, e entregar a interface agora deixa pronta para a integração a parte de front do PB-11.

## What Changes

- Nova rota pública `/nova-senha` com a tela 04b: Nova senha, Confirmar nova senha e o botão Salvar nova senha, com validação no navegador.
- Nova rota pública `/link-vencido` com a tela 04c: aviso de que o link expirou e o botão Pedir novo link, que leva a `/recuperar-senha`.
- Mesmo comportamento visual das telas 02 a 04: sem cabeçalho, três formatos e temas claro e escuro.

### Requisitos atendidos

| ID | Cobertura nesta mudança |
| --- | --- |
| PB-11, US-03, RF-04 | Parcial: só a interface das telas 04b e 04c |
| RN-02 | Validação no navegador; o servidor também precisa aplicá-la |
| RN-04 | As telas informam a validade e o uso único; quem os aplica é o servidor |
| CA-01, CA-02, RNF-14, RNF-15 | Telas 04b e 04c: temas, larguras, contraste, teclado e labels |
| CA-03 | Parte do navegador, no formulário da nova senha |

### Fora da mudança

- Chamada à API: verificar o link, gravar a senha e encerrar as sessões.
- Ir ao login com "Senha alterada. Entre com a nova senha." (US-03). Sem a API nenhuma senha muda, e a mensagem seria falsa. Essa parte exige a variante Success do Alert, ainda a criar.
- Escolher sozinho entre as duas telas conforme o estado do link (CA-07).
- Criar as duas telas no Figma.

O PB-11 continua aberto depois desta mudança.

## Capabilities

### New Capabilities

- `nova-senha`: criação da nova senha a partir do link recebido por e-mail e aviso de link vencido; nesta mudança, as duas telas, a validação e a acessibilidade.

### Modified Capabilities

Nenhuma. O comportamento de `recuperar-senha` e de `cadastro` não muda.

## Impact

- **`repos/frevo-frontend`**: duas rotas, duas páginas, um formulário, a estrutura comum às telas de recuperação, a regra da senha extraída do cadastro e testes.
- **Workspace**: nenhum documento além dos já atualizados na aprovação dos protótipos (02, 03, 05 e 06).
- **Dependências novas**: nenhuma.
- **APIs e banco**: sem impacto agora. `frevo-common`, `frevo-portal-api`, `frevo-ingest-api` e `frevo-email-worker` não mudam.
- **Pré-requisito**: o código da mudança `reenvio-recuperacao-60s`, implementado e ainda sem commit.
