# banco-de-dados Specification

## Purpose

O que o banco de dados do F.R.E.V.O. garante a todos os serviços, sem depender do código de cada um: quais valores aceita, quais dados pessoais guarda e podem ser apagados, e como o esquema evolui.

## Requirements

### Requirement: Valores conhecidos
O banco SHALL recusar, em status, papéis e tipos, qualquer valor fora das listas do modelo de dados.

#### Scenario: Status de mensagem desconhecido
- **WHEN** um serviço grava uma mensagem com o status "entregue"
- **THEN** o banco recusa a gravação e mantém o valor anterior

#### Scenario: Valores previstos
- **WHEN** um serviço grava cada valor previsto no modelo de dados
- **THEN** o banco aceita todos

### Requirement: Um e-mail por conta
O banco MUST impedir duas contas com o mesmo e-mail, inclusive quando a única diferença são letras maiúsculas (RN-01).

#### Scenario: E-mail repetido
- **WHEN** já existe a conta "ana@ati.pe.gov.br" e outra é gravada com o mesmo e-mail
- **THEN** o banco recusa a segunda

#### Scenario: E-mail com maiúsculas
- **WHEN** um serviço grava uma conta com o e-mail "Ana@ati.pe.gov.br"
- **THEN** o banco recusa, porque só aceita e-mail em minúsculas

### Requirement: Aprovação por outra pessoa
O banco MUST recusar uma solicitação em que o aprovador é o próprio solicitante (RN-06).

#### Scenario: Aprovar o próprio pedido
- **WHEN** uma solicitação é gravada com a mesma pessoa como solicitante e aprovador
- **THEN** o banco recusa a gravação

#### Scenario: Solicitação ainda sem decisão
- **WHEN** uma solicitação é gravada sem aprovador
- **THEN** o banco aceita

### Requirement: Mensagem gravada uma única vez
O banco SHALL guardar uma única mensagem por `messageId`, e MUST aceitar a mesma chave de idempotência em mensagens diferentes, porque ela pode ser reaproveitada depois de 24 horas (RN-23).

#### Scenario: Mesma mensagem recebida duas vezes
- **WHEN** a mesma mensagem é gravada de novo com a opção de ignorar repetidas
- **THEN** continua existindo uma só, sem erro e sem alteração

#### Scenario: Chave reaproveitada
- **WHEN** duas mensagens do mesmo projeto têm `messageId` diferentes e a mesma chave de idempotência
- **THEN** o banco guarda as duas

### Requirement: Dados pessoais apagáveis
O banco SHALL permitir apagar destinatário, assunto e `metadata` de uma mensagem mantendo o projeto, o status, as tentativas, a data e o histórico, qualquer que seja o prazo de retenção (RNF-12).

#### Scenario: Limpeza de uma mensagem vencida
- **WHEN** destinatário, assunto e `metadata` de uma mensagem são apagados
- **THEN** a mensagem e todo o seu histórico de status continuam no banco

#### Scenario: Localizar por destinatário
- **WHEN** as mensagens de um destinatário são procuradas pelo endereço em minúsculas
- **THEN** todas as mensagens dele são encontradas, mesmo que o sistema cliente tenha enviado o endereço com maiúsculas

### Requirement: Sem corpo de e-mail nem credencial em texto
O banco MUST NOT ter campo para o corpo do e-mail (RNF-13) e MUST guardar senhas, tokens e links de uso único só como hash.

#### Scenario: Campos das tabelas
- **WHEN** as colunas do banco são listadas
- **THEN** nenhuma guarda o corpo do e-mail, a senha, o token ou o link em texto

### Requirement: Histórico preservado
O banco MUST recusar a exclusão de um projeto ou usuário que ainda tenha registros ligados a ele, exceto os links de confirmação e de nova senha, que saem com o usuário.

#### Scenario: Excluir projeto com mensagens
- **WHEN** um serviço tenta excluir um projeto que tem mensagens
- **THEN** o banco recusa, e o projeto e as mensagens continuam

#### Scenario: Excluir usuário com auditoria
- **WHEN** um serviço tenta excluir um usuário com registros de auditoria
- **THEN** o banco recusa, e os registros continuam

#### Scenario: Auditoria sem usuário
- **WHEN** uma ação sem conta conhecida é registrada, como um login com e-mail inexistente
- **THEN** o banco aceita o registro sem usuário

### Requirement: Esquema mudado só por migração
O esquema SHALL ser criado e alterado só por migrações versionadas no `frevo-common`, que MUST poder ser aplicadas de novo sem efeito.

#### Scenario: Banco vazio
- **WHEN** as migrações são aplicadas em um banco vazio
- **THEN** todas as tabelas são criadas, iguais às descritas no código

#### Scenario: Aplicar de novo
- **WHEN** as migrações são aplicadas em um banco já atualizado
- **THEN** nada muda e nenhum erro ocorre

#### Scenario: Esquema alterado sem migração
- **WHEN** alguém altera a descrição do esquema no código e não cria a migração
- **THEN** a verificação do repositório falha
