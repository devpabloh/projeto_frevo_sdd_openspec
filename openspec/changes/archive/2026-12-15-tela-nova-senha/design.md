# Design

## Context

Motivação e escopo estão em `proposal.md`. O que condiciona a solução, observado em `repos/frevo-frontend`:

- Todos os componentes visuais já existem: `AuthLayout`, `BrandPanel`, `IconTile`, `PasswordInput`, `Button`, `ButtonLink` e `TextLink`.
- A RN-02 está escrita dentro de `signupSchema.ts`, e a revalidação da confirmação, em `SignupForm.tsx`.
- `ForgotPassword.tsx` tem a estrutura que as duas telas repetem: link de volta, ícone em quadro, título e texto.
- Referência visual aprovada: `docs/telas/04b-nova-senha-*` e `docs/telas/04c-link-vencido-*`.

## Goals / Non-Goals

**Goals:**

- Uma só definição da regra da senha no front.
- Deixar um ponto único para ligar a API depois, como nas outras telas.

**Non-Goals:**

- Definir o formato do link enviado por e-mail ou ler dados dele.
- Criar a variante Success do Alert.

## Decisions

### 1. Organização dos arquivos

| Arquivo em `src/` | Papel |
| --- | --- |
| `features/auth/passwordSchema.ts` | RN-02, extraída de `signupSchema.ts`, que passa a importá-la |
| `features/auth/NewPasswordForm.tsx` | Formulário de dois campos, com o esquema no próprio arquivo |
| `features/auth/RecoveryLayout.tsx` | Estrutura comum às telas 04, 04b e 04c: painel, link de volta, ícone, título e texto |
| `pages/NewPassword.tsx` e `pages/ExpiredLink.tsx` | Textos e conteúdo de cada tela |

`ForgotPassword.tsx` passa a usar `RecoveryLayout`, sem mudança visual. Alternativa: repetir a estrutura nas três páginas, descartada porque qualquer ajuste teria de ser feito três vezes.

A revalidação da confirmação é repetida no formulário novo: são três linhas, e abstraí-las para dois formulários custaria mais do que a repetição.

### 2. Duas rotas

`/nova-senha` e `/link-vencido` são rotas de topo com `lazy` e `ErrorBoundary: NotFound`. Na integração, o link do e-mail abre `/nova-senha`, e a resposta da API decide se a pessoa vê o formulário ou vai para `/link-vencido`. Alternativa: uma rota com dois estados; sem a API, não haveria como abrir nem testar o segundo.

### 3. Validação e integração

Iguais ao cadastro: `mode: 'onTouched'`, `noValidate` e `onSubmit` por propriedade, que recebe só a senha, sem a confirmação. `pages/NewPassword.tsx` passa uma função vazia, único ponto a trocar quando a API existir. Os dois campos usam `autocomplete="new-password"`.

### 4. Textos

| Tela | Painel da marca | Itens do painel |
| --- | --- | --- |
| 04b | "Falta pouco para voltar." e "Crie uma nova senha e entre de novo no seu painel." | Os três abaixo |
| 04c | "Acontece com todo mundo." e "Peça um novo link, crie outra senha e volte para o seu painel." | Os três abaixo |

Itens: "Link de uso único", "Suas aplicações continuam funcionando" e "Seus tokens não são afetados". Os demais textos são:

- **04b:** "Escolha a nova senha da sua conta. Depois de salvar, entre com ela." Regra: "Mínimo de 8 caracteres, com letras e números."
- **04c:** "O link para criar uma nova senha vale por 30 minutos e só pode ser usado uma vez. Peça um novo para continuar."

O ícone é `Lock` na 04b e `CircleAlert` na 04c, os dois no quadro com a cor da marca.

## Risks / Trade-offs

- [Salvar com dados válidos parece não fazer nada] → Temporário e especificado. A tela não deve ir para homologação como recuperação pronta.
- [`/nova-senha` abre para qualquer pessoa, sem link] → Sem efeito agora, porque nada é gravado. Na integração, abrir sem um link válido leva a `/link-vencido`.
- [O link do e-mail pode ficar no histórico do navegador] → A tratar na integração; o uso único e os 30 minutos limitam o risco.
- [O gerenciador de senhas não sabe de qual conta é a senha nova, e o navegador avisa no console que falta o campo de usuário] → Depende do e-mail, que só a API informa; resolver na integração.
- [Mexer em `signupSchema.ts` e `ForgotPassword.tsx` pode alterar telas prontas] → Os testes atuais continuam valendo, e as capturas são comparadas antes e depois.
