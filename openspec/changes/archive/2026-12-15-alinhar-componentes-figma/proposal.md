# Proposal

## Why

As telas de login, cadastro e recuperar senha foram feitas sem acesso aos componentes do Figma, e foco, erro e ícones foram deduzidos. Com `docs/06-componentes.md` e as imagens em `docs/componentes/`, dá para alinhar o código antes que as próximas telas herdem as diferenças.

## What Changes

- Ícones passam a vir do pacote `lucide-react`, no lugar dos 11 SVG copiados em `src/assets/icons/`, que são removidos.
- O Input segue o Figma em foco (borda azul e halo), erro (borda mais grossa) e desabilitado (rótulo e ícone em cinza, sem borda aparente).
- `text/secondary` do tema claro vai de `#71727A` para `#63646C`, e o texto do Alert volta a ser cinza, como no Figma, com contraste suficiente.
- O documento de arquitetura passa a listar o `lucide-react`.

Nenhum texto, campo, rota ou regra de validação muda.

### Requisitos atendidos

| ID | Cobertura nesta mudança |
| --- | --- |
| PB-09, PB-10, PB-11 | Ajuste visual das telas 02, 03 e 04; os itens continuam abertos até a integração com a API |
| CA-01, RNF-14 | Input, Alert e ícones conforme o Design System, nos dois temas |
| CA-02, RNF-15 | Contraste de 4,5:1 e foco visível mantidos |

Não há RF nem RN envolvidos.

### Fora da mudança

- Componentes e variantes novos: Button Secondary e Danger, Alert Success, Warning e Error, Link secundário, Checkbox e os demais marcados "a criar".
- Outros contrastes pendentes: texto da marca sobre `bg/brand-subtle`, Badges e tokens do botão Danger.
- Foco de botões e links: continua o contorno atual, que o documento já descreve.
- Replicar no Figma o novo valor de `text/secondary`, tarefa manual de design.

## Capabilities

### New Capabilities

Nenhuma.

### Modified Capabilities

Nenhuma. As specs já pedem foco visível, erro junto do campo e contraste de 4,5:1, sem fixar a aparência; por isso a mudança declara `skip_specs`.

## Impact

- **`repos/frevo-frontend`**: `Input`, `PasswordInput`, `Button`, `Alert`, `BrandPanel`, `IconTile`, os três formulários, a página de recuperar senha, `tokens.css` e testes.
- **Workspace**: `docs/03-documento-de-arquitetura.md`, `docs/05-design-system.md` e `docs/06-componentes.md`.
- **Dependência nova no front**: `lucide-react` (licença ISC, compatível com o React 19).
- **Figma**: `text/secondary` entra na lista de tokens a replicar.
- **APIs e banco**: sem impacto. `frevo-common`, `frevo-portal-api`, `frevo-ingest-api` e `frevo-email-worker` não mudam.
- **Pré-requisito**: o código da mudança `tela-recuperar-senha`, implementado e ainda sem commit.
