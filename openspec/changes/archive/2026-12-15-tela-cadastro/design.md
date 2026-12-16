# Design

## Context

Motivação e escopo estão em `proposal.md`. O que condiciona a solução, observado em `repos/frevo-frontend`:

- `AuthLayout`, `BrandPanel`, `Input`, `PasswordInput`, `TextLink` e `Button` já atendem à tela, inclusive a ajuda (`hint`) e o espaço reservado para o erro no `Input`. Tema, fonte e tokens também estão prontos.
- `PasswordInput` nomeia o botão sempre como "Mostrar senha" ou "Ocultar senha". Com dois campos de senha, os dois botões teriam o mesmo nome.
- `loginSchema.ts` contém a regra de e-mail, igual à do cadastro.
- Faltam os ícones de pessoa e de prédio.
- O código do login está na branch `feat/tela-login`, ainda não integrado à `main`.
- Referência visual: `docs/telas/02-cadastro-*`. Foco e erro não aparecem nas imagens e seguem o que foi feito no login.

## Goals / Non-Goals

**Goals:**

- Reaproveitar os componentes do login sem mudar seu comportamento.
- Deixar um ponto único para ligar a API depois, como no login.

**Non-Goals:**

- Criar Checkbox ou componente de formulário genérico.
- Criar um indicador de força da senha.

## Decisions

### 1. Organização dos arquivos

| Arquivo em `src/` | Papel |
| --- | --- |
| `assets/icons/user.svg`, `building.svg` | Ícones novos, no mesmo traço dos atuais |
| `components/ui/PasswordInput.tsx` | Ganha uma propriedade opcional |
| `features/auth/emailSchema.ts` | Regra de e-mail, usada pelo login e pelo cadastro |
| `features/auth/signupSchema.ts`, `SignupForm.tsx` | Regras e formulário |
| `pages/Signup.tsx` | Junta layout, painel e formulário |

A regra de e-mail sai de `loginSchema.ts` para não existir em dois lugares; a tela de recuperar senha também vai usá-la.

### 2. Nome dos botões de mostrar senha

`PasswordInput` recebe `toggleTarget`, opcional, com valor padrão `"senha"`, e monta "Mostrar {alvo}". O cadastro usa "confirmação da senha" no segundo campo; o login não muda. Alternativa: montar o nome a partir do rótulo, descartada porque resultaria em "Mostrar confirmar senha".

### 3. Regra da senha

Mínimo de 8 caracteres, ao menos uma letra (`\p{L}`, que aceita acentos) e um dígito. Símbolos e espaços são aceitos, porque a RN-02 não os proíbe. Não há limite máximo: nenhum documento define um, e cabe à API decidir.

O campo vazio mostra "Informe a senha."; os demais casos, uma única mensagem com a regra inteira, no lugar da ajuda. O texto precisa caber em uma linha em 375 px: com duas, a mensagem passaria do espaço reservado no `Input` e deslocaria o botão.

### 4. Confirmação da senha

A igualdade é um `refine` do objeto, com o erro em `confirmPassword`. Verificado com o Zod instalado: ele roda mesmo com outros campos inválidos. Com a confirmação vazia, saem duas mensagens, e o formulário mostra a primeira, "Confirme a senha.".

Quando a senha muda, a confirmação é revalidada só se a pessoa já passou por ela (`trigger` no `onChange` da senha, condicionado a `isTouched`). Alternativa: a opção `deps` do React Hook Form, descartada porque também dispara na primeira saída do campo Senha e mostraria "Confirme a senha." antes da hora.

`confirmPassword` existe só para a conferência: `SignupForm` entrega a `onSubmit` nome, e-mail, organização e senha, os campos do RF-01.

### 5. Validação e integração

Iguais ao login: `mode: 'onTouched'`, `noValidate` e `onSubmit` por propriedade. `pages/Signup.tsx` passa uma função vazia, único ponto a trocar quando a API existir.

O domínio do e-mail não é verificado no navegador: a lista ainda é uma proposta, e mantê-la no front exigiria nova versão a cada mudança.

### 6. Preenchimento automático

`name`, `username` (E-mail), `organization` e `new-password` nos dois campos de senha. O e-mail usa `username`, como no login, para o gerenciador de senhas guardar o par certo.

### 7. Textos

| Local | Na imagem | Na tela | Motivo |
| --- | --- | --- | --- |
| Subtítulo | Comece a publicar mensagens em poucos minutos. | Cadastre seus projetos e acompanhe suas mensagens. | Publicar depende de aprovação (RN-05) |
| Painel, texto | Crie sua conta e receba seu Client ID para integrar qualquer sistema ao FREVO. | Crie sua conta, cadastre seu projeto e receba o Client ID depois da aprovação. | RN-05 |
| Painel, 2º item | Webhooks, fila de arquivos e e-mail | E-mail com retentativas e fila de erros | O MVP só envia e-mail |

Os demais textos seguem a imagem: título do painel "Comece a orquestrar suas filas hoje.", itens "API REST para qualquer linguagem" e "Até 2 tokens ativos por aplicação" (RN-07).

### 8. Espaçamento e rota

Sem a caixa de aceite, o botão fica a 24 px do campo Confirmar senha (20 px reservados para a mensagem mais 4 px). O campo Senha, que sempre mostra a regra, tem 16 px a mais abaixo, como na imagem. `/cadastro` é uma rota de topo com `lazy` e `ErrorBoundary: NotFound`, como `/login`.

## Risks / Trade-offs

- [Criar conta com dados válidos parece não fazer nada] → Temporário e especificado. A tela não deve ir para homologação como cadastro pronto.
- [E-mail de domínio não autorizado passa pela validação da tela] → O servidor recusa; a forma de avisar será definida no PB-42.
- [Contas criadas sem aceite de termos] → Nenhuma conta é criada nesta mudança. A pendência registrada no Design System pede a decisão antes da API.
- [Os textos novos não estão no Figma] → Ficam registrados em Divergências.
- [Formulário mais alto que o do login] → A página rola na vertical; a verificação inclui uma janela de 600 px de altura.
