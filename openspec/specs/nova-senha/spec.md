# nova-senha Specification

## Purpose

Permitir que uma pessoa que pediu a recuperação crie uma nova senha a partir do link recebido por e-mail, ou peça outro quando o link não vale mais. Atende à US-03 e, no que cabe a estas telas, ao CA-02 e ao CA-03.

## Requirements

### Requirement: Tela de criar nova senha
O portal SHALL oferecer, no endereço `/nova-senha`, uma tela pública com o título "Crie uma nova senha", os campos Nova senha e Confirmar nova senha e o botão Salvar nova senha (US-03).

#### Scenario: Abrir a tela
- **WHEN** a pessoa acessa `/nova-senha`
- **THEN** vê o título, os dois campos vazios, sem mensagens de erro, a regra da senha junto do campo Nova senha e o botão Salvar nova senha habilitado

### Requirement: Tela de link vencido
O portal SHALL oferecer, no endereço `/link-vencido`, uma tela pública com o título "Este link expirou", que informa que o link vale por 30 minutos e só pode ser usado uma vez, e um caminho para pedir outro (US-03, RN-04, CA-07).

#### Scenario: Abrir a tela
- **WHEN** a pessoa acessa `/link-vencido`
- **THEN** vê o título, a validade de 30 minutos, o uso único e "Pedir novo link"

#### Scenario: Pedir outro link
- **WHEN** a pessoa aciona "Pedir novo link"
- **THEN** o portal navega para `/recuperar-senha`

### Requirement: Volta ao login sem cabeçalho
As duas telas SHALL oferecer "Voltar para o login", para `/login`, e MUST NOT mostrar cabeçalho de navegação.

#### Scenario: Voltar ao login
- **WHEN** a pessoa aciona "Voltar para o login" em qualquer uma das duas telas
- **THEN** o portal navega para `/login`

#### Scenario: Sem navegação no topo
- **WHEN** uma das duas telas é exibida, em qualquer largura
- **THEN** ela não mostra cabeçalho de navegação

### Requirement: Validação da nova senha
O formulário SHALL exigir uma senha com no mínimo 8 caracteres, com letras e números (RN-02). O erro SHALL aparecer junto do campo quando a pessoa sai dele ou envia, no lugar da regra, e desaparecer assim que o valor for corrigido (CA-03).

#### Scenario: Senha vazia
- **WHEN** a pessoa sai do campo Nova senha sem preencher
- **THEN** vê "Informe a senha." junto do campo

#### Scenario: Senha fora da regra
- **WHEN** a pessoa preenche `abcdefgh`, `12345678` ou `abc123` e sai do campo
- **THEN** vê "Use no mínimo 8 caracteres, com letras e números." junto do campo

#### Scenario: Digitação em andamento
- **WHEN** a pessoa digita pela primeira vez uma senha ainda incompleta, sem sair do campo
- **THEN** nenhum erro aparece e a regra da senha continua visível

#### Scenario: Correção do valor
- **WHEN** o campo mostra um erro e a pessoa completa uma senha válida
- **THEN** o erro desaparece sem que ela precise sair do campo e a regra volta a ser exibida

### Requirement: Confirmação da nova senha
O formulário SHALL exigir que Confirmar nova senha seja igual a Nova senha.

#### Scenario: Confirmação vazia
- **WHEN** a pessoa sai do campo Confirmar nova senha sem preencher
- **THEN** vê "Confirme a senha." junto do campo

#### Scenario: Confirmação diferente
- **WHEN** a pessoa preenche uma confirmação diferente da nova senha e sai do campo
- **THEN** vê "As senhas não são iguais." junto do campo Confirmar nova senha

#### Scenario: Senha alterada depois da confirmação
- **WHEN** a confirmação já foi preenchida e a pessoa altera a nova senha
- **THEN** o erro da confirmação aparece ou desaparece conforme os dois valores passam a ser diferentes ou iguais

#### Scenario: Confirmação ainda não visitada
- **WHEN** a pessoa preenche a nova senha sem ter passado pela confirmação
- **THEN** nenhum erro aparece em Confirmar nova senha

### Requirement: Envio com dados inválidos
O formulário MUST NOT concluir o envio enquanto houver campo inválido e SHALL levar o foco ao primeiro deles (CA-03).

#### Scenario: Envio com os campos vazios
- **WHEN** a pessoa aciona Salvar nova senha sem preencher nada
- **THEN** vê o erro dos dois campos e o foco vai para Nova senha

#### Scenario: Clique com um erro prestes a aparecer
- **WHEN** o campo em foco está inválido e a pessoa clica em Salvar nova senha
- **THEN** o clique é reconhecido, porque a mensagem de erro não desloca o botão

### Requirement: Envio válido sem integração
Enquanto a integração com a API do Portal não existir, o envio válido SHALL manter a pessoa na tela, sem requisição de rede e sem indicar que a senha foi alterada.

#### Scenario: Envio com senhas válidas e iguais
- **WHEN** a pessoa preenche os dois campos corretamente e aciona Salvar nova senha
- **THEN** continua em `/nova-senha`, sem erros, sem mensagem de sucesso e sem requisição de rede

### Requirement: Sigilo da senha
A tela de criar nova senha MUST NOT expor a senha nem a confirmação na URL, no armazenamento do navegador ou no console.

#### Scenario: Depois do envio
- **WHEN** a pessoa envia o formulário, com dados válidos ou inválidos
- **THEN** a URL, o armazenamento do navegador e o console não contêm a senha nem a confirmação

### Requirement: Mostrar e ocultar as senhas
Os dois campos SHALL começar ocultos e oferecer, cada um, um botão que alterna só a exibição do próprio valor, com nome acessível que identifica o campo e a próxima ação.

#### Scenario: Mostrar só a nova senha
- **WHEN** a pessoa aciona "Mostrar nova senha"
- **THEN** o valor fica legível, o botão passa a se chamar "Ocultar nova senha", a confirmação continua oculta e o formulário não é enviado

#### Scenario: Mostrar só a confirmação
- **WHEN** a pessoa aciona "Mostrar confirmação da nova senha"
- **THEN** o valor da confirmação fica legível e o de Nova senha continua oculto

### Requirement: Campos acessíveis
Cada campo SHALL ter um rótulo visível associado a ele, e a regra e os erros SHALL estar associados ao campo para tecnologias assistivas, sem depender só da cor (CA-02).

#### Scenario: Campo com erro
- **WHEN** um campo mostra erro
- **THEN** ele é identificado como inválido e a mensagem em texto faz parte da sua descrição acessível

#### Scenario: Gerenciador de senhas
- **WHEN** a pessoa usa um gerenciador de senhas
- **THEN** os dois campos são reconhecidos como nova senha

### Requirement: Uso por teclado
Todos os controles das duas telas SHALL ser alcançáveis e acionáveis pelo teclado, na ordem visual e com indicação visível de foco (CA-02).

#### Scenario: Percorrer a tela de nova senha
- **WHEN** a pessoa pressiona Tab a partir do início de `/nova-senha`
- **THEN** o foco passa por "Voltar para o login", Nova senha, mostrar nova senha, Confirmar nova senha, mostrar confirmação da nova senha e Salvar nova senha, visível em cada um

#### Scenario: Percorrer a tela de link vencido
- **WHEN** a pessoa pressiona Tab a partir do início de `/link-vencido`
- **THEN** o foco passa por "Voltar para o login" e "Pedir novo link", visível em cada um

### Requirement: Adaptação à largura
As duas telas SHALL mostrar o conteúdo direto no fundo até 767 px, em um cartão de 768 a 1023 px e ao lado do painel da marca a partir de 1024 px, sem rolagem horizontal nem conteúdo sobreposto ou cortado em 375, 768 e 1440 px (CA-02).

#### Scenario: Largura de 375 px
- **WHEN** uma das telas é aberta em 375 px
- **THEN** o conteúdo ocupa a largura disponível, direto sobre o fundo da página, sem o painel da marca

#### Scenario: Largura de 768 px
- **WHEN** uma das telas é aberta em 768 px
- **THEN** o conteúdo aparece em um cartão centralizado na horizontal, sem o painel da marca

#### Scenario: Largura de 1440 px
- **WHEN** uma das telas é aberta em 1440 px
- **THEN** o painel da marca ocupa a metade esquerda e o conteúdo, sem cartão, a metade direita

### Requirement: Contraste nos dois temas
As duas telas SHALL seguir o tema claro ou escuro do portal, com contraste mínimo de 4,5:1 em todo texto, incluindo a regra da senha, as mensagens de erro, o painel da marca e os botões sob o cursor (CA-01, CA-02).

#### Scenario: Regra e erros
- **WHEN** a regra da senha ou uma mensagem de erro é exibida, em qualquer um dos temas
- **THEN** o texto tem contraste de pelo menos 4,5:1 com o fundo

#### Scenario: Botão sob o cursor
- **WHEN** a pessoa passa o cursor sobre Salvar nova senha ou Pedir novo link, em qualquer um dos temas
- **THEN** o texto do botão mantém contraste de pelo menos 4,5:1
