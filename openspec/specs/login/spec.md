# login Specification

## Purpose

Permitir que uma pessoa com conta entre no portal F.R.E.V.O. com e-mail e senha, em uma tela acessível e que aponta erros de preenchimento antes do envio. Atende à US-02 e, no que cabe a esta tela, ao CA-02 e ao CA-03.

## Requirements

### Requirement: Tela de login
O portal SHALL oferecer, no endereço `/login`, uma tela pública com o título "Bem-vindo de volta", os campos E-mail e Senha e o botão Entrar (US-02).

#### Scenario: Abrir a tela
- **WHEN** a pessoa acessa `/login`
- **THEN** vê o título, os campos E-mail e Senha vazios, sem mensagens de erro, e o botão Entrar habilitado

#### Scenario: Opções fora do MVP
- **WHEN** a tela de login é exibida
- **THEN** ela não mostra "Lembrar de mim" nem "Gerar novo token de acesso"

#### Scenario: Sem navegação no topo
- **WHEN** a tela de login é exibida, em qualquer largura
- **THEN** ela não mostra cabeçalho de navegação

### Requirement: Caminhos para quem não consegue entrar
A tela de login SHALL oferecer o link "Esqueceu a senha?", para `/recuperar-senha`, e o link "Cadastre-se", para `/cadastro`.

#### Scenario: Recuperar a senha
- **WHEN** a pessoa aciona "Esqueceu a senha?"
- **THEN** o portal navega para `/recuperar-senha`

#### Scenario: Criar conta
- **WHEN** a pessoa aciona "Cadastre-se"
- **THEN** o portal navega para `/cadastro`

### Requirement: Validação do e-mail
O formulário SHALL exigir um e-mail preenchido e em formato válido, desconsiderando espaços no início e no fim.

#### Scenario: E-mail vazio
- **WHEN** a pessoa sai do campo E-mail sem preencher
- **THEN** vê "Informe o e-mail." junto do campo

#### Scenario: E-mail em formato inválido
- **WHEN** a pessoa preenche `pablo@` e sai do campo
- **THEN** vê "Informe um e-mail válido." junto do campo

#### Scenario: E-mail com espaços nas pontas
- **WHEN** a pessoa preenche ` pablo@frevo.dev ` e sai do campo
- **THEN** nenhum erro aparece e o valor considerado no envio é `pablo@frevo.dev`

### Requirement: Validação da senha
O formulário SHALL exigir apenas que a senha esteja preenchida e MUST NOT aplicar a regra de composição da RN-02, que vale para a criação e a troca de senha.

#### Scenario: Senha vazia
- **WHEN** a pessoa sai do campo Senha sem preencher
- **THEN** vê "Informe a senha." junto do campo

#### Scenario: Senha fora da regra de composição
- **WHEN** a pessoa preenche `abc` e sai do campo
- **THEN** nenhum erro aparece no campo Senha

#### Scenario: Senha com espaços
- **WHEN** a pessoa preenche uma senha com espaços no início ou no fim e envia
- **THEN** o valor considerado no envio mantém esses espaços

### Requirement: Momento da validação
O formulário SHALL validar cada campo quando a pessoa sai dele e todos os campos no envio, com o erro junto do campo (CA-03). Um erro visível SHALL desaparecer assim que o valor for corrigido.

#### Scenario: Digitação em andamento
- **WHEN** a pessoa digita pela primeira vez um e-mail ainda incompleto, sem sair do campo
- **THEN** nenhum erro aparece

#### Scenario: Clique em Entrar com um erro prestes a aparecer
- **WHEN** o campo em foco está inválido e a pessoa clica em Entrar
- **THEN** o clique é reconhecido, porque a mensagem de erro não desloca o botão

#### Scenario: Correção do valor
- **WHEN** o campo E-mail mostra um erro e a pessoa completa um e-mail válido
- **THEN** o erro desaparece sem que ela precise sair do campo

### Requirement: Envio com dados inválidos
O formulário MUST NOT concluir o envio enquanto houver campo inválido e SHALL levar o foco ao primeiro campo com erro (CA-03).

#### Scenario: Envio com os dois campos vazios
- **WHEN** a pessoa aciona Entrar sem preencher nada
- **THEN** vê o erro de cada campo e o foco vai para E-mail

#### Scenario: Envio só com a senha vazia
- **WHEN** a pessoa preenche um e-mail válido, deixa a senha vazia e pressiona Enter
- **THEN** vê "Informe a senha." e o foco vai para Senha

### Requirement: Envio válido sem integração
Enquanto a integração com a API do Portal não existir, o envio de dados válidos SHALL manter a pessoa na tela, sem requisição de rede e sem indicar que o acesso foi concedido.

#### Scenario: Envio com dados válidos
- **WHEN** a pessoa preenche e-mail e senha válidos e aciona Entrar
- **THEN** continua em `/login`, sem erros nos campos, sem mensagem de sucesso e sem requisição de rede

### Requirement: Sigilo da senha
A tela de login MUST NOT expor a senha digitada na URL, no armazenamento do navegador ou no console.

#### Scenario: Depois de um envio válido
- **WHEN** a pessoa envia o formulário com dados válidos
- **THEN** a senha não aparece na URL, no `localStorage`, no `sessionStorage` nem no console

### Requirement: Mostrar e ocultar a senha
O campo Senha SHALL começar oculto e oferecer um botão que alterna a exibição do valor, com nome acessível que descreve a próxima ação.

#### Scenario: Mostrar a senha
- **WHEN** a senha está oculta e a pessoa aciona "Mostrar senha"
- **THEN** o valor fica legível, o botão passa a se chamar "Ocultar senha" e o formulário não é enviado

#### Scenario: Ocultar a senha
- **WHEN** a senha está visível e a pessoa aciona "Ocultar senha"
- **THEN** o valor volta a ficar oculto, sem ser alterado

### Requirement: Campos acessíveis
Cada campo SHALL ter um rótulo visível associado a ele, e o erro SHALL estar associado ao campo para tecnologias assistivas, sem depender só da cor (CA-02).

#### Scenario: Campo com erro
- **WHEN** um campo mostra erro
- **THEN** ele é identificado como inválido e a mensagem em texto faz parte da sua descrição acessível

#### Scenario: Preenchimento automático
- **WHEN** a pessoa usa um gerenciador de senhas
- **THEN** os campos são reconhecidos como usuário e senha atual

### Requirement: Uso por teclado
Todos os controles da tela SHALL ser alcançáveis e acionáveis pelo teclado, na ordem visual e com indicação visível de foco (CA-02).

#### Scenario: Percorrer o formulário
- **WHEN** a pessoa pressiona Tab a partir do campo E-mail
- **THEN** o foco passa por Senha, mostrar senha, "Esqueceu a senha?", Entrar e "Cadastre-se", com contorno visível em cada um

### Requirement: Adaptação à largura
A tela SHALL mostrar o formulário direto no fundo até 767 px, em um cartão de 768 a 1023 px e ao lado do painel da marca a partir de 1024 px, sem rolagem horizontal nem conteúdo sobreposto ou cortado em 375, 768 e 1440 px (CA-02).

#### Scenario: Largura de 375 px
- **WHEN** a tela é aberta em 375 px
- **THEN** o formulário ocupa a largura disponível, direto sobre o fundo da página, sem o painel da marca

#### Scenario: Largura de 768 px
- **WHEN** a tela é aberta em 768 px
- **THEN** o formulário aparece em um cartão centralizado na horizontal, sem o painel da marca

#### Scenario: Limite entre o cartão e o painel
- **WHEN** a largura passa de 1023 px para 1024 px
- **THEN** o cartão deixa de aparecer e o painel da marca passa a ocupar a metade esquerda, com todo o texto visível

#### Scenario: Largura de 1440 px
- **WHEN** a tela é aberta em 1440 px
- **THEN** o painel da marca ocupa a metade esquerda e o formulário, sem cartão, a metade direita

### Requirement: Contraste nos dois temas
A tela SHALL funcionar nos temas claro e escuro com contraste mínimo de 4,5:1 em todo texto, incluindo mensagens de erro, texto do painel da marca e botões sob o cursor (CA-02).

#### Scenario: Erro no tema claro
- **WHEN** um campo mostra erro no tema claro
- **THEN** a mensagem tem contraste de pelo menos 4,5:1 com o fundo

#### Scenario: Texto do painel sobre os círculos
- **WHEN** o painel da marca é exibido no tema claro
- **THEN** os círculos decorativos são mais escuros que o fundo do painel e o texto sobre eles mantém contraste de pelo menos 4,5:1

#### Scenario: Botão sob o cursor
- **WHEN** a pessoa passa o cursor sobre Entrar, em qualquer um dos temas
- **THEN** o texto do botão mantém contraste de pelo menos 4,5:1

### Requirement: Tema conforme o sistema
O portal SHALL usar o tema claro ou escuro conforme a preferência do sistema da pessoa e MUST NOT oferecer botão de troca de tema nesta versão da tela.

#### Scenario: Sistema no tema escuro
- **WHEN** a pessoa com preferência por tema escuro abre `/login`
- **THEN** fundo, campos, textos e painel usam as cores do tema escuro do Design System

#### Scenario: Sistema no tema claro ou sem preferência
- **WHEN** a pessoa com preferência por tema claro, ou sem preferência definida, abre `/login`
- **THEN** a tela usa as cores do tema claro

#### Scenario: Preferência alterada com a tela aberta
- **WHEN** a preferência do sistema muda enquanto `/login` está aberta
- **THEN** o tema acompanha a mudança sem recarregar a página e sem apagar o que foi digitado
