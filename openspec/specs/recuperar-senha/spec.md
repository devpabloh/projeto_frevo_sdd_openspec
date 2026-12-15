# recuperar-senha Specification

## Purpose

Permitir que uma pessoa que esqueceu a senha peça, pelo e-mail da conta, um link para criar uma nova e voltar ao portal F.R.E.V.O. Atende à US-03 e, no que cabe a esta tela, ao CA-02 e ao CA-03.

## Requirements

### Requirement: Tela de recuperar senha
O portal SHALL oferecer, no endereço `/recuperar-senha`, uma tela pública com o título "Esqueceu sua senha?", o campo E-mail e o botão Enviar link de recuperação, e SHALL informar que o link vale por 30 minutos (US-03, RN-04).

#### Scenario: Abrir a tela
- **WHEN** a pessoa acessa `/recuperar-senha`
- **THEN** vê o título, a explicação com a validade do link, o campo E-mail vazio, sem mensagem de erro, e o botão Enviar link de recuperação habilitado

#### Scenario: Sem navegação no topo
- **WHEN** a tela é exibida, em qualquer largura
- **THEN** ela não mostra cabeçalho de navegação

### Requirement: Volta ao login
A tela SHALL oferecer os links "Voltar para o login", antes do título, e "Entrar", depois do formulário, ambos para `/login`.

#### Scenario: Voltar pelo topo
- **WHEN** a pessoa aciona "Voltar para o login"
- **THEN** o portal navega para `/login`

#### Scenario: Voltar pelo rodapé do formulário
- **WHEN** a pessoa aciona "Entrar"
- **THEN** o portal navega para `/login`

### Requirement: Orientação para quem não recebeu o e-mail
A tela SHALL mostrar o aviso "Não recebeu o e-mail?" com a orientação de conferir a caixa de spam e MUST NOT informar um tempo de espera para pedir outro link, enquanto essa regra não existir.

#### Scenario: Aviso exibido
- **WHEN** a tela é exibida
- **THEN** o aviso orienta a conferir a caixa de spam ou pedir um novo link, sem citar 60 segundos

### Requirement: Validação do e-mail
O formulário SHALL exigir um e-mail preenchido e em formato válido, desconsiderando espaços no início e no fim. O erro SHALL aparecer junto do campo quando a pessoa sai dele ou envia, e desaparecer assim que o valor for corrigido (CA-03).

#### Scenario: E-mail vazio
- **WHEN** a pessoa sai do campo E-mail sem preencher
- **THEN** vê "Informe o e-mail." junto do campo

#### Scenario: E-mail em formato inválido
- **WHEN** a pessoa preenche `pablo@` e sai do campo
- **THEN** vê "Informe um e-mail válido." junto do campo

#### Scenario: Digitação em andamento
- **WHEN** a pessoa digita pela primeira vez um e-mail ainda incompleto, sem sair do campo
- **THEN** nenhum erro aparece

#### Scenario: Correção do valor
- **WHEN** o campo mostra um erro e a pessoa completa um e-mail válido
- **THEN** o erro desaparece sem que ela precise sair do campo

### Requirement: Envio com e-mail inválido
O formulário MUST NOT concluir o envio enquanto o e-mail for inválido e SHALL levar o foco ao campo (CA-03).

#### Scenario: Envio com o campo vazio
- **WHEN** a pessoa aciona Enviar link de recuperação sem preencher o e-mail
- **THEN** vê "Informe o e-mail." e o foco vai para o campo

#### Scenario: Clique com um erro prestes a aparecer
- **WHEN** o campo em foco está inválido e a pessoa clica em Enviar link de recuperação
- **THEN** o clique é reconhecido, porque a mensagem de erro não desloca o botão

### Requirement: Envio válido sem integração
Enquanto a integração com a API do Portal não existir, o envio de um e-mail válido SHALL manter a pessoa na tela, sem requisição de rede, sem indicar que o link foi enviado e sem revelar se a conta existe.

#### Scenario: Envio com e-mail válido
- **WHEN** a pessoa preenche um e-mail válido e aciona Enviar link de recuperação
- **THEN** continua em `/recuperar-senha`, sem erro no campo, sem mensagem de sucesso e sem requisição de rede

### Requirement: Campo acessível
O campo E-mail SHALL ter um rótulo visível associado a ele, que não depende do texto de exemplo, e o erro SHALL estar associado ao campo para tecnologias assistivas, sem depender só da cor (CA-02).

#### Scenario: Campo com erro
- **WHEN** o campo mostra erro
- **THEN** ele é identificado como inválido e a mensagem em texto faz parte da sua descrição acessível

#### Scenario: Preenchimento automático
- **WHEN** a pessoa usa um gerenciador de senhas
- **THEN** o campo é reconhecido como usuário

### Requirement: Uso por teclado
Todos os controles da tela SHALL ser alcançáveis e acionáveis pelo teclado, na ordem visual e com indicação visível de foco (CA-02).

#### Scenario: Percorrer a tela
- **WHEN** a pessoa pressiona Tab a partir do início da página
- **THEN** o foco passa por "Voltar para o login", E-mail, Enviar link de recuperação e "Entrar", com contorno visível em cada um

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

### Requirement: Contraste nos dois temas
A tela SHALL seguir o tema claro ou escuro do portal, com contraste mínimo de 4,5:1 em todo texto, incluindo o texto de exemplo do campo, o aviso, a mensagem de erro, o painel da marca e o botão sob o cursor (CA-01, CA-02).

#### Scenario: Texto do aviso
- **WHEN** o aviso é exibido, em qualquer um dos temas
- **THEN** o título e o texto têm contraste de pelo menos 4,5:1 com o fundo do aviso

#### Scenario: Botão sob o cursor
- **WHEN** a pessoa passa o cursor sobre Enviar link de recuperação, em qualquer um dos temas
- **THEN** o texto do botão mantém contraste de pelo menos 4,5:1
