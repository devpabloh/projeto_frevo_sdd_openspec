# cadastro Specification

## Purpose

Permitir que uma pessoa crie sua conta no portal F.R.E.V.O. informando nome, e-mail, organização e senha, em uma tela acessível e que aponta erros de preenchimento antes do envio. Atende à US-01 e, no que cabe a esta tela, ao CA-02 e ao CA-03.

## Requirements

### Requirement: Tela de cadastro
O portal SHALL oferecer, no endereço `/cadastro`, uma tela pública com o título "Crie sua conta", os campos Nome completo, E-mail, Organização, Senha e Confirmar senha e o botão Criar conta (US-01).

#### Scenario: Abrir a tela
- **WHEN** a pessoa acessa `/cadastro`
- **THEN** vê o título, os cinco campos vazios, sem mensagens de erro, a regra da senha junto do campo Senha e o botão Criar conta habilitado

#### Scenario: Sem navegação no topo
- **WHEN** a tela de cadastro é exibida, em qualquer largura
- **THEN** ela não mostra cabeçalho de navegação

#### Scenario: Aceite de termos
- **WHEN** a tela de cadastro é exibida
- **THEN** ela não mostra a caixa de aceite dos Termos de uso e da Privacidade

### Requirement: Caminho para quem já tem conta
A tela de cadastro SHALL oferecer o link "Entrar", para `/login`.

#### Scenario: Ir para o login
- **WHEN** a pessoa aciona "Entrar"
- **THEN** o portal navega para `/login`

### Requirement: Textos de acordo com o MVP
Os textos da tela MUST NOT prometer Client ID ou token sem a aprovação do projeto (RN-05), nem recursos fora do MVP.

#### Scenario: Painel da marca
- **WHEN** o painel da marca é exibido
- **THEN** ele informa que o Client ID vem depois da aprovação do projeto e não cita webhooks nem fila de arquivos

### Requirement: Validação do nome e da organização
O formulário SHALL exigir Nome completo e Organização preenchidos, desconsiderando espaços no início e no fim.

#### Scenario: Nome vazio
- **WHEN** a pessoa sai do campo Nome completo sem preencher ou só com espaços
- **THEN** vê "Informe o nome completo." junto do campo

#### Scenario: Organização vazia
- **WHEN** a pessoa sai do campo Organização sem preencher ou só com espaços
- **THEN** vê "Informe a organização." junto do campo

#### Scenario: Espaços nas pontas
- **WHEN** a pessoa preenche ` ATI-PE ` em Organização e envia o formulário com os demais campos válidos
- **THEN** o valor considerado no envio é `ATI-PE`

### Requirement: Validação do e-mail
O formulário SHALL exigir um e-mail preenchido e em formato válido, desconsiderando espaços no início e no fim, e MUST NOT recusar um e-mail pelo domínio, verificação que cabe ao servidor (RN-28).

#### Scenario: E-mail vazio
- **WHEN** a pessoa sai do campo E-mail sem preencher
- **THEN** vê "Informe o e-mail." junto do campo

#### Scenario: E-mail em formato inválido
- **WHEN** a pessoa preenche `pablo@` e sai do campo
- **THEN** vê "Informe um e-mail válido." junto do campo

#### Scenario: Domínio qualquer
- **WHEN** a pessoa preenche um e-mail em formato válido, de qualquer domínio, e sai do campo
- **THEN** nenhum erro aparece no campo E-mail

### Requirement: Validação da senha
O formulário SHALL exigir uma senha com no mínimo 8 caracteres, com pelo menos uma letra e um número (RN-02), sem alterar o valor digitado.

#### Scenario: Senha vazia
- **WHEN** a pessoa sai do campo Senha sem preencher
- **THEN** vê "Informe a senha." junto do campo

#### Scenario: Senha fora da regra
- **WHEN** a pessoa preenche `abc1`, `abcdefgh` ou `12345678` e sai do campo
- **THEN** vê "Use no mínimo 8 caracteres, com letras e números." junto do campo, antes de enviar

#### Scenario: Senha válida
- **WHEN** a pessoa preenche `segredo1` ou `ação 2026!` e sai do campo
- **THEN** nenhum erro aparece no campo Senha

### Requirement: Confirmação da senha
O formulário SHALL exigir que Confirmar senha seja igual a Senha.

#### Scenario: Confirmação vazia
- **WHEN** a pessoa sai do campo Confirmar senha sem preencher
- **THEN** vê "Confirme a senha." junto do campo

#### Scenario: Senhas diferentes
- **WHEN** a pessoa preenche uma confirmação diferente da senha e sai do campo, mesmo com outros campos inválidos
- **THEN** vê "As senhas não são iguais." junto do campo Confirmar senha

#### Scenario: Senha alterada depois da confirmação
- **WHEN** a confirmação já foi preenchida e a pessoa altera a senha
- **THEN** o erro da confirmação aparece ou desaparece conforme os dois valores passam a ser diferentes ou iguais

#### Scenario: Confirmação ainda não visitada
- **WHEN** a pessoa preenche a senha sem ter passado por Confirmar senha
- **THEN** nenhum erro aparece em Confirmar senha

### Requirement: Momento da validação
O formulário SHALL validar cada campo quando a pessoa sai dele e todos os campos no envio, com o erro junto do campo (CA-03). Um erro visível SHALL desaparecer assim que o valor for corrigido.

#### Scenario: Digitação em andamento
- **WHEN** a pessoa digita pela primeira vez uma senha ainda incompleta, sem sair do campo
- **THEN** nenhum erro aparece e a regra da senha continua visível

#### Scenario: Clique em Criar conta com um erro prestes a aparecer
- **WHEN** o campo em foco está inválido e a pessoa clica em Criar conta
- **THEN** o clique é reconhecido, porque a mensagem de erro não desloca o botão

#### Scenario: Correção do valor
- **WHEN** o campo Senha mostra um erro e a pessoa completa uma senha válida
- **THEN** o erro desaparece sem que ela precise sair do campo e a regra da senha volta a ser exibida

### Requirement: Envio com dados inválidos
O formulário MUST NOT concluir o envio enquanto houver campo inválido e SHALL levar o foco ao primeiro campo com erro (CA-03).

#### Scenario: Envio com todos os campos vazios
- **WHEN** a pessoa aciona Criar conta sem preencher nada
- **THEN** vê um erro em cada campo e o foco vai para Nome completo

#### Scenario: Envio com senhas diferentes
- **WHEN** só a confirmação está errada e a pessoa pressiona Enter
- **THEN** vê "As senhas não são iguais." e o foco vai para Confirmar senha

### Requirement: Envio válido sem integração
Enquanto a integração com a API do Portal não existir, o envio de dados válidos SHALL manter a pessoa na tela, sem requisição de rede e sem indicar que a conta foi criada.

#### Scenario: Envio com dados válidos
- **WHEN** a pessoa preenche todos os campos com valores válidos e aciona Criar conta
- **THEN** continua em `/cadastro`, sem erros nos campos, sem mensagem de sucesso e sem requisição de rede

### Requirement: Sigilo da senha
A tela de cadastro MUST NOT expor a senha nem a confirmação na URL, no armazenamento do navegador ou no console.

#### Scenario: Depois de um envio válido
- **WHEN** a pessoa envia o formulário com dados válidos
- **THEN** a senha não aparece na URL, no `localStorage`, no `sessionStorage` nem no console

### Requirement: Mostrar e ocultar as senhas
Os campos Senha e Confirmar senha SHALL começar ocultos e oferecer, cada um, um botão que alterna só a exibição do próprio valor, com nome acessível que identifica o campo e a próxima ação.

#### Scenario: Mostrar só a senha
- **WHEN** a pessoa aciona "Mostrar senha"
- **THEN** o valor de Senha fica legível, o de Confirmar senha continua oculto e o formulário não é enviado

#### Scenario: Mostrar só a confirmação
- **WHEN** a pessoa aciona "Mostrar confirmação da senha"
- **THEN** o valor de Confirmar senha fica legível, o botão passa a se chamar "Ocultar confirmação da senha" e o campo Senha continua oculto

### Requirement: Campos acessíveis
Cada campo SHALL ter um rótulo visível associado a ele, e a ajuda ou o erro SHALL estar associado ao campo para tecnologias assistivas, sem depender só da cor (CA-02).

#### Scenario: Regra da senha
- **WHEN** o campo Senha recebe o foco, sem erro
- **THEN** a regra da senha faz parte da sua descrição acessível

#### Scenario: Campo com erro
- **WHEN** um campo mostra erro
- **THEN** ele é identificado como inválido e a mensagem em texto faz parte da sua descrição acessível

#### Scenario: Preenchimento automático
- **WHEN** a pessoa usa o preenchimento do navegador ou um gerenciador de senhas
- **THEN** os campos são reconhecidos como nome, usuário, organização e, nos dois últimos, senha nova

### Requirement: Uso por teclado
Todos os controles da tela SHALL ser alcançáveis e acionáveis pelo teclado, na ordem visual e com indicação visível de foco (CA-02).

#### Scenario: Percorrer o formulário
- **WHEN** a pessoa pressiona Tab a partir de Nome completo
- **THEN** o foco passa por E-mail, Organização, Senha, mostrar senha, Confirmar senha, mostrar confirmação da senha, Criar conta e "Entrar", com contorno visível em cada um

### Requirement: Adaptação à largura
A tela SHALL mostrar o formulário direto no fundo até 767 px, em um cartão de 768 a 1023 px e ao lado do painel da marca a partir de 1024 px, sem rolagem horizontal nem conteúdo sobreposto ou cortado em 375, 768 e 1440 px (CA-02).

#### Scenario: Largura de 375 px
- **WHEN** a tela é aberta em 375 px
- **THEN** o formulário ocupa a largura disponível, direto sobre o fundo da página, sem o painel da marca

#### Scenario: Largura de 768 px
- **WHEN** a tela é aberta em 768 px
- **THEN** o formulário aparece em um cartão centralizado na horizontal, sem o painel da marca

#### Scenario: Largura de 1440 px
- **WHEN** a tela é aberta em 1440 px
- **THEN** o painel da marca ocupa a metade esquerda e o formulário, sem cartão, a metade direita

#### Scenario: Janela mais baixa que o formulário
- **WHEN** a tela é aberta em 1024 por 600 px
- **THEN** a página rola na vertical, todo o formulário pode ser alcançado e o painel da marca acompanha a altura da página

### Requirement: Contraste nos dois temas
A tela SHALL seguir o tema claro ou escuro do portal, com contraste mínimo de 4,5:1 em todo texto, incluindo a regra da senha, mensagens de erro, texto do painel da marca e botão sob o cursor (CA-01, CA-02).

#### Scenario: Ajuda e erro
- **WHEN** a regra da senha ou uma mensagem de erro é exibida, em qualquer um dos temas
- **THEN** o texto tem contraste de pelo menos 4,5:1 com o fundo

#### Scenario: Botão sob o cursor
- **WHEN** a pessoa passa o cursor sobre Criar conta, em qualquer um dos temas
- **THEN** o texto do botão mantém contraste de pelo menos 4,5:1
