# Especificação de Requisitos — F.R.E.V.O.

13/12/2026 · Pablo Henrique

## Introdução

Este documento especifica o que o MVP do F.R.E.V.O. deve fazer e como deve se comportar, servindo de base para desenvolvimento, testes e homologação.

**Propósito.** Detalhar os requisitos do MVP aprovado no Termo de Abertura para o time de desenvolvimento, o QA e o tech lead. Cada item tem um ID (RF, RNF, RN, US, UC, CA) para ser referenciado em tasks, testes e revisões.

**Escopo.** O MVP cobre portal web, API do Portal, API de Envio, Worker de E-mail, configuração da fila por projeto e a infraestrutura associada. WhatsApp, Telegram, SMS, templates visuais, confirmação de leitura, filas por prioridade, SDKs, recuperação de token pela tela pública, anexos, múltiplos destinatários por mensagem e webhooks de status ficam fora, conforme o Termo de Abertura.

**Referências**

- [Termo de Abertura — F.R.E.V.O.](01-termo-de-abertura.md)
- [Design System e telas no Figma](https://www.figma.com/design/roQuCaEsecj924siknEDUY)
- Contrato da API de Envio (OpenAPI 3.1): arquivo `ingest-api.yaml`, no repositório `frevo-ingest-api`; fechado no marco M1, com a revisão do tech lead

**Glossário**

| Termo | Significado |
| --- | --- |
| Projeto | Sistema cliente cadastrado no portal que quer enviar mensagens |
| Solicitação | Pedido de acesso de um projeto, sujeito a aprovação |
| Client ID | Identificador público de um projeto aprovado |
| Token de acesso | Segredo usado pela aplicação cliente no header `Authorization: Bearer`; exibido uma única vez |
| Mensagem | Pedido de envio de e-mail recebido pela API de Envio |
| Tópico | Fila do Kafka onde as mensagens de um projeto e canal são publicadas |
| Perfil de fila | Conjunto pré-definido de configurações do tópico (Padrão, Alto volume, Retenção longa) |
| Fila de erros (DLQ) | Tópico para onde vão mensagens que esgotaram as retentativas |
| Aprovador | Pessoa que aprova solicitações de acesso e perfis acima do Padrão |
| Administrador | Pessoa que opera o F.R.E.V.O. (reprocessamento, desativação de projetos) |
| SPF, DKIM, DMARC | Registros de DNS que autenticam o domínio remetente de e-mail |
| Idempotência | Garantia de que a mesma requisição repetida gera um único envio |
| Lista de supressão | Endereços que tiveram falha permanente e não recebem novos envios do projeto por um prazo |
| Consumidor de status | Leitor dos tópicos, com consumer group próprio, que grava "recebida" no banco logo após a publicação |

## Visão geral

O F.R.E.V.O. separa o portal, usado por pessoas, da API de Envio, usada por sistemas; as duas compartilham banco e Redis, e só o F.R.E.V.O. acessa o Kafka.

**Atores**

| Ator | Tipo | O que faz |
| --- | --- | --- |
| Usuário | Pessoa | Cria conta, cadastra projetos, gerencia tokens e a configuração da fila, consulta mensagens |
| Aprovador | Pessoa | Aprova ou recusa solicitações de acesso e perfis de fila acima do Padrão |
| Administrador | Pessoa | Reprocessa a fila de erros, desativa projetos e usuários, atribui papéis, consulta a auditoria e acompanha o painel |
| Gestor | Pessoa | Consulta o painel de volume e falhas |
| Aplicação cliente | Sistema | Envia mensagens pela API de Envio com Client ID e token |
| Worker de E-mail | Sistema interno | Consome as filas, envia pelo SMTP e atualiza o status |
| Kafka, Redis, SMTP, Vault | Sistemas externos | Fila, cache de tokens, envio de e-mail e segredos |

```mermaid
flowchart LR
  pessoas["Pessoas<br/>4 papéis do portal"] --> front["Front-end<br/>portal web"]
  front --> portal["API do Portal<br/>projetos e tokens"]
  portal --> pg[("PostgreSQL<br/>dados e status")]
  apps["Aplicações<br/>sistemas clientes"] --> envio["API de Envio<br/>recebe mensagens"]
  envio --> kafka[["Kafka<br/>tópicos e DLQ"]]
  kafka --> worker["Worker de e-mail<br/>status, pausa e DLQ"]
  portal -- Admin API --> kafka
  worker -- atualiza status --> pg
  envio -- "token, cota, chave" --> redis[("Redis<br/>tokens, cota, chaves")]
  worker -- envia --> smtp["SMTP<br/>domínio com SPF/DKIM"]
```

O portal grava os hashes de token no banco e no Redis; a API de Envio só os lê, e por isso continua aceitando mensagens mesmo com o portal fora do ar. Todos os segredos vêm do Vault.

## Requisitos funcionais

O MVP tem 47 requisitos funcionais em oito módulos; o RF-19 saiu do MVP e mantém o ID.

**Autenticação e usuários**

| ID | O sistema deve… |
| --- | --- |
| RF-01 | Permitir o cadastro de conta com nome, e-mail, organização e senha, só com e-mail de domínio autorizado e confirmado por link antes do primeiro acesso. |
| RF-02 | Permitir entrar com e-mail e senha. |
| RF-03 | Permitir sair, encerrando a sessão. |
| RF-04 | Permitir recuperar a senha por um link enviado ao e-mail da conta. |
| RF-05 | Permitir editar o perfil: nome, organização, função e foto. |
| RF-06 | Permitir alterar a senha informando a senha atual. |
| RF-07 | Bloquear temporariamente o login após tentativas inválidas seguidas. |

**Projetos e aprovação**

| ID | O sistema deve… |
| --- | --- |
| RF-08 | Permitir cadastrar um projeto com nome, descrição, sistema de origem, finalidade, declaração de envio de dados sensíveis e perfil de fila. |
| RF-09 | Enviar a solicitação de acesso do projeto para aprovação. |
| RF-10 | Listar ao aprovador as solicitações pendentes. |
| RF-11 | Permitir ao aprovador aprovar ou recusar uma solicitação, com justificativa na recusa. |
| RF-12 | Mostrar ao solicitante o status da solicitação: pendente, aprovada ou recusada. |
| RF-13 | Permitir ao administrador desativar um projeto, que deixa de aceitar envios. |

**Tokens de acesso**

| ID | O sistema deve… |
| --- | --- |
| RF-14 | Gerar um Client ID e o primeiro token quando a solicitação for aprovada. |
| RF-15 | Exibir o token uma única vez, com opção de copiar. |
| RF-16 | Permitir gerar um novo token, escolhendo manter o atual válido por 24h ou revogá-lo na hora. |
| RF-17 | Permitir revogar um token. |
| RF-18 | Listar os tokens do projeto com nome, final, data de criação, expiração e status. |
| RF-19 | Fora do MVP (decisão de 14/12/2026): gerar um novo token pela tela pública de recuperação. Um token perdido é substituído pelo portal (RF-16). |

**Configuração da fila**

| ID | O sistema deve… |
| --- | --- |
| RF-20 | Permitir escolher um perfil de fila e ajustar os campos permitidos. |
| RF-21 | Validar a configuração contra as faixas permitidas antes de salvar. |
| RF-22 | Encaminhar para aprovação as configurações acima do perfil Padrão. |
| RF-23 | Aplicar a configuração aprovada no Kafka (tópico e cota) sem intervenção manual. |
| RF-24 | Permitir solicitar a alteração da configuração de um projeto já ativo. |
| RF-25 | Registrar o histórico de alterações da configuração. |

**Envio de mensagens (API de Envio)**

| ID | O sistema deve… |
| --- | --- |
| RF-26 | Receber pedidos de envio de e-mail com um destinatário, assunto, corpo (texto ou HTML) e chave de idempotência. |
| RF-27 | Validar o token e o conteúdo de cada pedido. |
| RF-28 | Publicar a mensagem no tópico do projeto e devolver um `messageId`. |
| RF-29 | Aplicar a cota de envio do projeto. |
| RF-30 | Permitir consultar o status de uma mensagem pelo `messageId`. |

**Processamento (Worker de E-mail)**

| ID | O sistema deve… |
| --- | --- |
| RF-31 | Consumir as mensagens dos tópicos e enviá-las pelo SMTP. |
| RF-32 | Repetir o envio em falhas temporárias da mensagem, conforme as retentativas do projeto, e pausar o consumo, sem gastar tentativas, enquanto o SMTP estiver indisponível. |
| RF-33 | Mover para a fila de erros as mensagens que esgotarem as retentativas ou tiverem falha permanente. |
| RF-34 | Atualizar o status de cada mensagem: recebida, enviada ou falhou. |

**Status, auditoria e painel**

| ID | O sistema deve… |
| --- | --- |
| RF-35 | Listar no portal as mensagens do projeto, com filtro por status e período. |
| RF-36 | Mostrar o detalhe de uma mensagem com seu histórico de status. |
| RF-37 | Permitir ao administrador reprocessar mensagens da fila de erros, dentro da retenção de 7 dias; a tela mostra quando cada mensagem expira. |
| RF-38 | Registrar em auditoria login, aprovações, ações sobre tokens, alterações de configuração, ações administrativas (papéis, desativação de usuário ou projeto, reprocessamento, remoção de dados) e acesso ao detalhe de mensagens. |
| RF-39 | Exibir um painel com volume e falhas de envio por projeto. |

**Administração e dados pessoais**

| ID | O sistema deve… |
| --- | --- |
| RF-40 | Permitir ao administrador atribuir papéis (usuário, aprovador, gestor, administrador); o primeiro administrador é criado na implantação. |
| RF-41 | Permitir ao administrador desativar um usuário, encerrando as sessões dele. |
| RF-42 | Permitir ao responsável adicionar e remover membros do projeto, mantendo ao menos um responsável ativo. |
| RF-43 | Permitir ao administrador consultar a auditoria com filtro por usuário, ação e período. |
| RF-44 | Permitir ao usuário excluir a própria conta, mantendo só o registro de auditoria. |
| RF-45 | Permitir ao administrador localizar e remover os dados de mensagens por endereço de destinatário. |
| RF-46 | Manter uma lista de supressão por projeto: endereço com falha permanente não recebe novos envios até expirar ou ser liberado. |
| RF-47 | Avisar por e-mail os responsáveis do projeto 30 dias antes da expiração de um token (validade de 6 meses), para que o responsável solicite a renovação. |
| RF-48 | Permitir ao responsável solicitar a renovação do acesso do projeto, que passa por aprovação; aprovada, a validade passa a mais 6 meses. |

## Requisitos não funcionais

Segurança, confiabilidade e rastreabilidade pesam mais que desempenho bruto no MVP.

| ID | Categoria | Requisito |
| --- | --- | --- |
| RNF-01 | Segurança | Senhas armazenadas apenas como hash Argon2id (ADR-08). |
| RNF-02 | Segurança | Tokens armazenados apenas como hash e nunca exibidos após a criação. |
| RNF-03 | Segurança | Segredos (SMTP, banco, Kafka, Redis) lidos apenas do Vault; nenhum segredo no código, na imagem ou em ConfigMap. Os segredos chegam aos pods pelo Vault Agent Injector, como arquivos, nunca como variáveis de ambiente. |
| RNF-04 | Segurança | Toda comunicação entre componentes e com clientes usa HTTPS/TLS. |
| RNF-05 | Segurança | As aplicações clientes não têm acesso ao Kafka; só a conta de serviço do F.R.E.V.O. administra tópicos (ACLs). |
| RNF-06 | Segurança | Revogação de token efetiva na API de Envio em até 1 minuto. |
| RNF-07 | Desempenho | API de Envio responde em até 500 ms (p95) no volume do MVP (50 mil mensagens por dia, pico de 20 mensagens/s, dentro da capacidade calculada da VM do Kafka; teto de 100 mil por dia antes de ampliar o disco). |
| RNF-08 | Confiabilidade | Nenhuma mensagem aceita (202) é perdida, inclusive após reinício do worker e com o SMTP fora do ar por até 3 dias (retenção mínima do tópico); a exceção é a perda do disco do broker único, registrada como risco aceito (RNF-10). |
| RNF-09 | Confiabilidade | A API de Envio continua aceitando mensagens com o portal fora do ar. |
| RNF-10 | Confiabilidade | No MVP, broker único: replicação 1, min.insync.replicas 1 e fsync a cada mensagem (log.flush.interval.messages=1); a perda do disco perde mensagens aceitas e é risco aceito. Replicação 3 e min.insync.replicas 2 quando houver três brokers. |
| RNF-11 | Observabilidade | Logs estruturados com `messageId` em todos os componentes; métricas de volume, latência e falhas; alertas de fila de erros e uso de disco. |
| RNF-12 | LGPD | Histórico de mensagens retido pelo prazo definido com a área de proteção de dados e removido ou anonimizado automaticamente depois. |
| RNF-13 | LGPD | Destinatário e assunto das mensagens visíveis apenas para membros do próprio projeto e administradores; o corpo não é armazenado nem exibido no portal. |
| RNF-14 | Usabilidade | Telas conforme o Design System, sem quebra em 375, 768 e 1440 px. |
| RNF-15 | Acessibilidade | Contraste mínimo de 4,5:1 em texto, navegação por teclado e labels em todos os campos. |
| RNF-16 | Compatibilidade | Portal funciona nas duas últimas versões de Chrome, Edge e Firefox. |
| RNF-17 | Implantação | Deploy no OpenShift via GitLab CI + Argo CD, em homologação e produção. |
| RNF-18 | Integração | Um desenvolvedor novo envia o primeiro e-mail em até 1 dia usando só a documentação. |
| RNF-19 | Disponibilidade | API de Envio com 99,5% de disponibilidade mensal (proposta), com janelas de manutenção combinadas para o broker único; nenhuma mensagem aceita perdida (RPO zero) e recuperação em até 1 hora (RTO). |
| RNF-20 | Confiabilidade | Entrega pelo menos uma vez, sem garantia de ordem entre mensagens; a chave de partição é o messageId. |
| RNF-21 | Confiabilidade | Com o Redis indisponível, a API de Envio recusa os pedidos com 503 (falha fechada), porque sem cota e idempotência não há como aceitar com segurança. |
| RNF-22 | Segurança | Homologação não envia e-mail para endereços reais: usa um SMTP de teste e tokens frv\_test\_. A exceção é uma lista de endereços liberados (as caixas de teste do piloto e do time), usada para validar SPF, DKIM e DMARC (CA-33). |

## Regras de negócio

As regras valem independentemente da tecnologia; mudá-las exige atualizar este documento.

**Contas e acesso**

| ID | Regra |
| --- | --- |
| RN-01 | O e-mail é único por conta. |
| RN-02 | A senha tem no mínimo 8 caracteres, com letras e números. |
| RN-03 | Após 5 tentativas de login inválidas seguidas, por conta ou por IP, o login fica bloqueado por 15 minutos. |
| RN-04 | O link de recuperação de senha é de uso único e vale 30 minutos. Um novo link para o mesmo e-mail só pode ser pedido 60 segundos depois do anterior, com a mesma resposta para e-mail cadastrado ou não. |
| RN-05 | Nenhum projeto recebe Client ID ou token sem aprovação. |
| RN-06 | O solicitante não pode aprovar a própria solicitação. |
| RN-27 | Um projeto tem ao menos um responsável ativo; os tokens pertencem ao projeto, não à pessoa. Desativar ou excluir o único responsável de um projeto fica bloqueado até outro responsável ser nomeado. |
| RN-28 | O cadastro só aceita e-mail de domínio autorizado (proposta: domínios do Governo de PE) e só libera o acesso depois da confirmação por link de uso único, válido por 24h. |

**Tokens**

| ID | Regra |
| --- | --- |
| RN-07 | Cada Client ID tem no máximo 2 tokens ativos; ao gerar um terceiro, o mais antigo é revogado. |
| RN-08 | Ao gerar um novo token, o atual fica válido por 24h ou é revogado na hora, conforme a escolha do usuário. |
| RN-09 | O token é exibido uma única vez, no momento da criação. |
| RN-10 | Fora do MVP, junto com o RF-19. |
| RN-11 | Projeto desativado tem todos os tokens revogados. |
| RN-29 | A validade de 6 meses é do acesso do projeto: tokens gerados por rotação (US-08) herdam a data de expiração atual, e só uma renovação aprovada estende o prazo. Sem aprovação até a data, a API de Envio passa a recusar os tokens do projeto. |

**Configuração da fila**

| ID | Regra |
| --- | --- |
| RN-12 | O nome do tópico é gerado pelo sistema no formato `frevo.<canal>.p.<id do projeto>`, com tópico de retentativa `frevo.<canal>.p.<id>.retry`; a fila de erros é `frevo.<canal>.dlq`. O prefixo `p.` impede colisão com nomes reservados. Fora de produção, nomes de tópicos e consumer groups levam o ambiente na frente (dev. ou hml.), porque desenvolvimento e homologação dividem o mesmo broker. |
| RN-13 | Partições: de 1 a 6; acima de 3, com aprovação. Não podem ser reduzidas depois da criação. |
| RN-14 | Retenção por tempo: 3 ou 7 dias; 7 dias com aprovação (perfil Retenção longa). Máximo de 7 dias. Retenção por tamanho fixa em 256 MB por partição, com segment.bytes de 32 MB e segment.ms de 6 h, para caber no disco de 20 GB do broker de produção; em desenvolvimento e homologação, 64 MB por partição. |
| RN-15 | Tamanho máximo da mensagem: 256 KB, 512 KB ou 900 KB por projeto; o teto de 900 KB deixa margem para os cabeçalhos no limite de 1 MB do Kafka. Anexos ficam fora do MVP. |
| RN-16 | Replicação 1 e min.insync.replicas 1 no MVP, porque o Kafka roda em broker único (VM dedicada), com fsync a cada mensagem; cleanup.policy delete e compressão lz4 são fixos. Com três brokers, passa a replicação 3 e min.insync.replicas 2. |
| RN-17 | Vazão por perfil, aplicada como cota de mensagens por segundo por projeto na API de Envio: baixa 1 msg/s, média 5 msg/s, alta 20 msg/s (proposta, a confirmar com o volume do M1). Além do pico, cada perfil tem uma cota diária em bytes que cabe no espaço do tópico durante a retenção: Padrão 256 MB/dia, Retenção longa 110 MB/dia, Alto volume 512 MB/dia. |
| RN-18 | Retentativas do worker: de 1 a 5, com intervalo mínimo de 30 s, crescente a cada tentativa, só para falha temporária da mensagem (4xx). Falha permanente (5xx, destinatário inválido) vai direto para a fila de erros. Falha de infraestrutura do SMTP (sem conexão, timeout, 421) pausa o consumo sem gastar tentativas. |
| RN-19 | Perfis: Padrão (3 partições, 3 dias, vazão média) aplicado após a aprovação do projeto; Alto volume (6 partições, vazão alta) e Retenção longa (7 dias) exigem aprovação. |
| RN-20 | Cada projeto pode alterar a configuração no máximo 1 vez por dia. |
| RN-21 | Um tópico só é removido com o projeto desativado e a fila vazia. |
| RN-22 | Nenhum tópico é criado se o total de partições, contando os tópicos de retentativa, ultrapassar o teto de 44 partições em produção (80 por ambiente na VM de desenvolvimento e homologação), calculado pelo disco (SAD, Capacidade do Kafka). |

**Mensagens**

| ID | Regra |
| --- | --- |
| RN-23 | Pedidos com a mesma chave de idempotência e o mesmo conteúdo, do mesmo projeto, em até 24h, são aceitos uma única vez; a mesma chave com outro conteúdo é recusada, e o cliente é avisado de que o novo e-mail não foi enviado; depois de 24h, a mesma chave gera uma mensagem nova. O envio é pelo menos uma vez: se o worker cair depois de entregar ao SMTP e antes de gravar o status, o destinatário pode receber o e-mail duplicado. |
| RN-24 | O status de uma mensagem segue a ordem: recebida → enviada ou falhou; uma mensagem que falhou volta a recebida só por reprocessamento, dentro dos 7 dias da fila de erros. Gravações fora de ordem (o consumidor de status depois do worker) nunca fazem o status voltar. |
| RN-25 | Cada mensagem tem exatamente um destinatário. |
| RN-26 | Endereço com falha permanente entra na lista de supressão do projeto por 30 dias (proposta); envios para ele terminam como "falhou", com o motivo "endereço suprimido", sem chegar ao SMTP. |

## Histórias de usuário

Dezoito histórias, uma delas (US-10) fora do MVP, cobrem as interações de pessoas com o portal; cada uma aponta seus requisitos, regras, tela e critérios de aceite (CA) do Termo de Abertura.

### US-01 · Criar conta

**Como** desenvolvedor de um sistema, **quero** criar uma conta no portal, **para** cadastrar meus projetos.

- **Dado** que informo nome, e-mail, organização e uma senha válida, **quando** envio o cadastro, **então** recebo um link de confirmação no e-mail e só entro no portal depois de confirmar.
- **Dado** que o e-mail já está cadastrado, **quando** envio o cadastro, **então** vejo a mesma resposta de um cadastro novo ("verifique seu e-mail"), e o dono do endereço recebe um aviso de que já tem conta.
- **Dado** que a senha não atende à regra, **quando** saio do campo, **então** vejo o erro antes de enviar.

RF-01 · RN-01, RN-02, RN-28 · Tela 02 Cadastro · CA-03, CA-06

### US-02 · Entrar

**Como** usuário, **quero** entrar com e-mail e senha, **para** acessar meus projetos.

- **Dado** credenciais corretas, **quando** clico em Entrar, **então** vou para a área logada.
- **Dado** 5 tentativas erradas seguidas, **quando** tento de novo, **então** vejo que o acesso está bloqueado por 15 minutos.

RF-02, RF-03, RF-07 · RN-03 · Tela 03 Login · CA-04, CA-06, CA-08

### US-03 · Recuperar senha

**Como** usuário que esqueceu a senha, **quero** receber um link de redefinição, **para** voltar a acessar o portal.

- **Dado** um e-mail cadastrado, **quando** peço a recuperação, **então** recebo um link válido por 30 minutos.
- **Dado** um link já usado ou vencido, **quando** abro o link, **então** vejo que ele expirou e posso pedir outro.
- **Dado** um link válido e uma nova senha válida, **quando** salvo, **então** a senha muda, todas as minhas sessões são encerradas e vou para o login, com a mensagem "Senha alterada. Entre com a nova senha."
- **Dado** um e-mail não cadastrado, **quando** peço a recuperação, **então** vejo a mesma mensagem de sucesso, sem revelar se a conta existe.

RF-04 · RN-02, RN-04 · Telas 04 Recuperar senha, 04b Criar nova senha e 04c Link vencido · CA-07

### US-04 · Editar perfil e senha

**Como** usuário, **quero** atualizar meus dados e minha senha, **para** manter a conta correta e segura.

- **Dado** que estou em Configurações, **quando** altero nome ou organização e salvo, **então** os dados são atualizados.
- **Dado** a senha atual correta e uma nova senha válida, **quando** clico em Atualizar senha, **então** a senha muda, minhas outras sessões são encerradas e meus tokens não são afetados.

RF-05, RF-06 · RN-02 · Tela 06 Configurações · CA-09

### US-05 · Cadastrar projeto e solicitar acesso

**Como** responsável por um sistema, **quero** cadastrar meu projeto com o perfil de fila, **para** pedir acesso ao F.R.E.V.O.

- **Dado** nome, descrição e perfil Padrão, **quando** envio a solicitação, **então** ela aparece como "Pendente".
- **Dado** que ajusto as partições para 8, **quando** salvo, **então** vejo o erro "máximo de 6 partições".
- **Dado** que escolho o perfil Alto volume, **quando** envio, **então** vejo que a configuração depende de aprovação.

RF-08, RF-09, RF-12, RF-20, RF-21 · RN-13 a RN-19 · Tela a prototipar: Novo projeto · CA-10, CA-37, CA-38

### US-06 · Aprovar ou recusar solicitação

**Como** aprovador, **quero** avaliar as solicitações pendentes, **para** liberar só os projetos autorizados.

- **Dado** uma solicitação pendente, **quando** aprovo, **então** o projeto recebe Client ID, primeiro token e tópico com a configuração pedida.
- **Dado** uma solicitação pendente, **quando** recuso sem justificativa, **então** o sistema exige a justificativa.
- **Dado** que sou o solicitante, **quando** abro minha própria solicitação, **então** não vejo a opção de aprovar.

RF-10, RF-11, RF-22, RF-23 · RN-05, RN-06 · Tela a prototipar: Solicitações · CA-11, CA-39, CA-40

### US-07 · Receber Client ID e token

**Como** responsável por um projeto aprovado, **quero** ver meu Client ID e meu token, **para** configurar minha aplicação.

- **Dado** um projeto recém-aprovado, **quando** abro o projeto, **então** vejo o token uma única vez, com botão de copiar.
- **Dado** que fechei a tela, **quando** volto ao projeto, **então** vejo só o final do token (`••••a9f2`).

RF-14, RF-15, RF-18 · RN-09 · Tela 05b Token gerado · CA-12

### US-08 · Gerar novo token

**Como** responsável por um projeto, **quero** gerar um novo token, **para** trocar o segredo sem parar minha aplicação.

- **Dado** 1 token ativo, **quando** gero um novo escolhendo "manter válido por 24h", **então** vejo o novo token e o anterior aparece como "Expira em 24h".
- **Dado** 1 token ativo, **quando** gero um novo escolhendo "revogar agora", **então** o anterior é recusado pela API de Envio em até 1 minuto.
- **Dado** 2 tokens ativos, **quando** gero um novo, **então** o mais antigo é revogado.

RF-16, RF-18 · RN-07, RN-08 · Telas 06 Configurações e 05b Token gerado · CA-13, CA-14, CA-15

### US-09 · Revogar token

**Como** responsável por um projeto, **quero** revogar um token, **para** cortar o acesso de um segredo comprometido.

- **Dado** um token ativo, **quando** confirmo a revogação, **então** ele aparece como "Revogado" e a API de Envio o recusa em até 1 minuto.

RF-17 · Tela 06 Configurações · CA-15

### US-10 · Recuperar token pela tela pública (fora do MVP)

*Retirada do MVP em 14/12/2026: quem perdeu o token entra no portal e gera outro (US-08); quem perdeu também a senha usa a recuperação de senha (US-03). A história fica registrada para a v2.*

**Como** responsável que perdeu o token, **quero** gerar um novo sem entrar no portal, **para** restabelecer minha aplicação rapidamente.

- **Dado** e-mail e Client ID corretos, **quando** peço o novo token, **então** recebo um código de 6 dígitos por e-mail.
- **Dado** o código correto em até 10 minutos, **quando** confirmo, **então** vejo o novo token uma única vez.
- **Dado** e-mail e Client ID que não combinam, **quando** peço o token, **então** vejo uma mensagem genérica, sem revelar qual dado está errado.

RF-19 · RN-07, RN-08, RN-10 · Telas 05 Recuperar token e 05b Token gerado · CA-16

### US-11 · Alterar a configuração da fila

**Como** responsável por um projeto ativo, **quero** ajustar a configuração da fila, **para** acompanhar o volume do meu sistema.

- **Dado** que aumento a retenção de 3 para 7 dias, **quando** salvo, **então** a alteração vai para aprovação e fica no histórico.
- **Dado** que tento reduzir as partições, **quando** abro o campo, **então** vejo que partições não podem ser reduzidas.
- **Dado** que já alterei hoje, **quando** tento alterar de novo, **então** vejo que só é possível amanhã.

RF-24, RF-25 · RN-13, RN-14, RN-20 · Tela a prototipar: Configuração da fila · CA-39, CA-41

### US-12 · Consultar mensagens do projeto

**Como** responsável por um projeto, **quero** ver as mensagens enviadas e seu status, **para** responder ao suporte sobre um e-mail específico.

- **Dado** mensagens do meu projeto, **quando** filtro por "Falhou" e pelos últimos 7 dias, **então** vejo só essas mensagens.
- **Dado** uma mensagem, **quando** abro o detalhe, **então** vejo o histórico de status com data e hora e o motivo da falha.

RF-35, RF-36 · RN-24 · Tela a prototipar: Mensagens · CA-26, CA-27

### US-13 · Reprocessar a fila de erros

**Como** administrador, **quero** reprocessar mensagens que falharam, **para** recuperar envios após uma falha do provedor.

- **Dado** mensagens na fila de erros, **quando** seleciono e reprocesso, **então** elas voltam a "recebida" e, se o envio der certo, passam a "enviada".
- Dado uma mensagem na fila de erros há mais de 7 dias, quando abro a fila, então ela aparece como expirada e sem a opção de reprocessar, porque o corpo já foi apagado.

RF-37 · RN-24 · Tela a prototipar: Fila de erros · CA-24

### US-14 · Ver o painel de envios

**Como** gestor, **quero** ver volume e falhas por projeto, **para** apoiar decisões de capacidade e custo.

- **Dado** envios no período, **quando** abro o painel, **então** vejo total enviado, total com falha e taxa de falha por projeto.

RF-39 · Tela a prototipar: Painel · CA-26

### US-15 · Administrar usuários e papéis

**Como** administrador, **quero** definir o papel de cada usuário e desativar contas, **para** manter aprovadores e gestores em dia e cortar o acesso de quem saiu.

- Dado um usuário ativo, quando atribuo o papel Aprovador, então ele passa a ver a fila de solicitações.
- Dado um usuário que saiu da organização, quando o desativo, então as sessões dele são encerradas e ele não entra mais.
- Dado que sou o único administrador, quando tento remover meu próprio papel, então o sistema impede.

RF-40, RF-41 · Tela a prototipar: Usuários

### US-16 · Gerenciar membros do projeto

**Como** responsável por um projeto, **quero** adicionar outros membros, **para** que o projeto não dependa de uma única pessoa.

- Dado um projeto ativo, quando adiciono um usuário como membro, então ele vê o projeto e gerencia tokens e configuração.
- Dado que sou o único responsável, quando tento sair do projeto, então o sistema pede outro responsável antes.

RF-42 · RN-27 · Tela a prototipar: Membros do projeto

### US-17 · Consultar a auditoria

**Como** administrador, **quero** consultar a auditoria, **para** responder quem fez o quê e quando.

- Dado ações registradas, quando filtro por usuário e período, então vejo ação, alvo, data e IP.

RF-38, RF-43 · Tela a prototipar: Auditoria

### US-18 · Renovar o acesso do projeto

**Como** responsável por um projeto, **quero** solicitar a renovação antes de o acesso vencer, **para** que minha aplicação não pare de enviar.

- Dado o aviso de que o acesso vence em 30 dias, quando solicito a renovação, então ela aparece como "Pendente" na fila do aprovador.
- Dado a renovação aprovada, quando abro o projeto, então vejo a nova data de expiração, e os tokens atuais continuam válidos.
- Dado que gero um novo token por rotação, quando ele é criado, então ele herda a data de expiração atual do acesso.
- Dado que a renovação não foi aprovada até a data, quando o acesso vence, então a API de Envio passa a recusar os tokens com 401.

RF-47, RF-48 · RN-29 · Telas 06 Configurações e Solicitações

## Casos de uso

Três casos de uso descrevem os fluxos sem tela, entre sistemas, onde os caminhos alternativos são o ponto principal.

### UC-01 · Enviar mensagem de e-mail

**Ator principal:** aplicação cliente · **Pré-condição:** projeto ativo com token válido · **Pós-condição:** mensagem publicada no tópico com status "recebida"

**Fluxo principal**

1. A aplicação envia `POST /v1/messages` com o token e a chave de idempotência nos cabeçalhos, e destinatário, assunto e corpo no corpo da requisição.
2. A API de Envio valida o token no Redis (consulta o banco se não estiver em cache).
3. A API valida o conteúdo contra o esquema e o tamanho máximo do projeto.
4. A API verifica a cota do projeto.
5. A API reserva a chave de idempotência, publica a mensagem no tópico `frevo.email.p.<id>` e, com a confirmação do Kafka, retorna **202** com o `messageId`. A API de Envio não grava no banco: o consumidor de status lê o tópico e grava a mensagem com status "recebida" (SAD, ADR-06).

**Fluxos alternativos**

- **2a.** Token ausente, inválido, expirado ou revogado → **401**; nada é gravado. Projeto desativado cai aqui, porque seus tokens são revogados (RN-11).
- **2b.** Redis indisponível → **503**; nada é aceito (RNF-21).
- **3a.** Conteúdo inválido → **400** com a lista de erros.
- **3b.** Corpo acima do tamanho máximo do projeto → **413**.
- **4a.** Cota excedida → **429** com o tempo para nova tentativa.
- **5a.** Chave de idempotência já usada pelo projeto nas últimas 24h, com o mesmo conteúdo e publicação confirmada → **202** com o `messageId` original; nenhum novo envio.
- **5b.** Chave de idempotência em processamento por outra requisição do mesmo projeto, com o mesmo conteúdo → **409** com `Retry-After`; a aplicação repete com a mesma chave depois do intervalo.
- **5c.** Kafka indisponível → **503**; a mensagem não é aceita, a reserva da chave é liberada e a aplicação pode tentar de novo com a mesma chave.
- **5d.** Chave de idempotência já usada nas últimas 24h, ou em processamento, com outro conteúdo → **422**; o novo e-mail não é enviado, e a aplicação usa uma chave nova se for outro e-mail.

RF-26 a RF-30 · RN-15, RN-17, RN-23, RN-25 · CA-17 a CA-21

### UC-02 · Processar e entregar mensagem

**Ator principal:** Worker de E-mail · **Atores secundários:** Kafka, servidor SMTP · **Pré-condição:** mensagem com status "recebida" no tópico

**Fluxo principal**

1. O worker consome a mensagem do tópico do projeto.
2. O worker verifica, pelo `messageId`, se a mensagem já está "enviada" e se o destinatário não está na lista de supressão.
3. O worker envia o e-mail pelo SMTP.
4. O worker atualiza o status para "enviada", com data e hora, e confirma o consumo.

**Fluxos alternativos**

- **2a.** Mensagem já "enviada" (reprocessada após reinício) → o worker confirma o consumo sem reenviar.
- **2b.** Destinatário na lista de supressão → status "falhou" com o motivo "endereço suprimido", sem chegar ao SMTP.
- **3a.** SMTP indisponível (sem conexão, timeout, 421) → o worker pausa o consumo e retoma quando o SMTP responder; nenhuma tentativa é gasta e as mensagens esperam no tópico, dentro da retenção.
- **3b.** Falha temporária da mensagem (4xx) → a mensagem vai para o tópico de retentativa e é repetida após o intervalo, até o limite do projeto (1 a 5).
- **3c.** Falha permanente (5xx, destinatário inválido) ou retentativas esgotadas → a mensagem vai para a fila de erros com status "falhou" e o motivo; na falha permanente, o endereço entra na lista de supressão.
- **4a.** Worker reinicia depois de enviar e antes de gravar o status → a mensagem é processada de novo e o destinatário pode receber duplicata (RN-23).

RF-31 a RF-34, RF-46 · RN-18, RN-23, RN-24, RN-26 · CA-22 a CA-25

### UC-03 · Aplicar configuração da fila

**Ator principal:** API do Portal · **Ator secundário:** Kafka (Admin API) · **Pré-condição:** solicitação ou alteração de configuração aprovada

**Fluxo principal**

1. A API do Portal lê a configuração aprovada do projeto.
2. A API confere se o total de partições do cluster, contando os tópicos de retentativa, continua abaixo do teto.
3. A API cria ou altera o tópico `frevo.<canal>.p.<id>` e o tópico de retentativa com as configurações do projeto e os valores fixos (replicação, min.insync.replicas, cleanup.policy, compressão).
4. A API aplica a cota de vazão do projeto na API de Envio (`rate-limiter-flexible`).
5. A API registra a alteração no histórico e marca a configuração como "aplicada".

**Fluxos alternativos**

- **2a.** Teto de partições atingido → a configuração fica "pendente de capacidade" e o administrador é avisado por e-mail.
- **3a.** Pedido de redução de partições → recusado antes de chegar ao Kafka.
- **3b.** Kafka recusa a operação → a configuração fica "com erro", o motivo é registrado e o administrador é avisado por e-mail; o projeto continua com a configuração anterior.

RF-22 a RF-25 · RN-12 a RN-22 · CA-39 a CA-42

## Critérios de aceite

Os 42 critérios detalham os resumos do Termo de Abertura e são verificados em homologação no marco indicado; o CA-16 saiu do MVP junto com a US-10, e o critério geral de aceite é verificado em produção no M7.

| ID | Critério | Origem | Marco |
| --- | --- | --- | --- |
| CA-01 | As 6 telas do MVP (01 Home, 02 Cadastro, 03 Login, 04 Recuperar senha, 06 Configurações, 07 404) e as telas da área logada seguem o Design System, em tema claro e escuro. | RNF-14 | M3 |
| CA-02 | Nenhuma tela quebra em 375, 768 e 1440 px; o portal funciona nas duas últimas versões de Chrome, Edge e Firefox, com contraste mínimo de 4,5:1, navegação por teclado e labels em todos os campos. | RNF-14 a RNF-16 | M3 |
| CA-03 | Os formulários validam os campos antes do envio e mostram o erro junto do campo (senha fora da regra aparece ao sair do campo); o servidor repete a validação. | US-01 | M3 |
| CA-04 | As rotas da área logada exigem sessão: sem sessão, o usuário vai para o login e, depois de entrar, volta à rota pedida. | US-02 | M3 |
| CA-05 | Uma rota inexistente mostra a tela 07 · 404, com link para a home. | RNF-14 | M3 |
| CA-06 | A conta só é liberada depois da confirmação do e-mail por link de uso único (24h) e com domínio autorizado; um e-mail já cadastrado recebe a mesma resposta de um cadastro novo, e o dono do endereço recebe um aviso; o login leva à área logada e o logout encerra a sessão no servidor. | US-01, US-02, RN-01, RN-28 | M3 |
| CA-07 | A recuperação de senha envia um link de uso único válido por 30 minutos; link usado ou vencido mostra que expirou; e-mail não cadastrado recebe a mesma mensagem de sucesso. | US-03, RN-04 | M3 |
| CA-08 | Após 5 tentativas erradas seguidas, por conta ou por IP, o login fica bloqueado por 15 minutos e a tela informa o bloqueio. | US-02, RN-03 | M3 |
| CA-09 | A senha fica guardada só como hash Argon2id; a troca de senha exige a senha atual e encerra as outras sessões; nome, organização, função e foto são editáveis. | US-04, RNF-01 | M3 |
| CA-10 | O cadastro de projeto cria uma solicitação "Pendente", e nenhum Client ID ou token existe antes da aprovação. | US-05, RN-05 | M4 |
| CA-11 | O aprovador vê as solicitações pendentes e aprova ou recusa; a recusa exige justificativa; o solicitante não vê a opção de aprovar a própria solicitação. | US-06, RN-06 | M4 |
| CA-12 | Na aprovação, o projeto recebe Client ID e primeiro token; o token aparece uma única vez, com botão de copiar, e depois só o final (••••a9f2); o banco guarda só o HMAC. | US-07, RN-09, RNF-02 | M4 |
| CA-13 | Com 1 token ativo, gerar outro com "manter válido por 24h" deixa o anterior como "Expira em 24h", aceito pela API de Envio até expirar. | US-08, RN-08 | M4 |
| CA-14 | Com 2 tokens ativos, gerar um terceiro revoga o mais antigo. | US-08, RN-07 | M4 |
| CA-15 | Um token revogado, pela revogação ou pela opção "revogar agora", é recusado com 401 pela API de Envio em até 1 minuto. | US-08, US-09, RNF-06 | M4 |
| CA-16 | Fora do MVP, junto com a US-10. | US-10 | — |
| CA-17 | Um pedido válido em `POST /v1/messages` responde 202 com `messageId` e status "recebida", e a mensagem está publicada no tópico do projeto. | UC-01, RF-26, RF-28 | M5 |
| CA-18 | Token ausente, inválido, expirado ou revogado responde 401; conteúdo inválido responde 400 com os erros por campo; corpo acima do tamanho do projeto responde 413; nada é publicado. | UC-01, RF-27 | M5 |
| CA-19 | Repetir com a mesma `Idempotency-Key` e o mesmo conteúdo em até 24h devolve 202 com o mesmo `messageId`, sem novo envio; a mesma chave com outro conteúdo devolve 422, sem envio; repetir enquanto o primeiro pedido é publicado devolve 409 com `Retry-After`; depois de um 503, o retry com a mesma chave publica a mensagem. | UC-01, RN-23 | M5 |
| CA-20 | Acima da cota do projeto, a API responde 429 com `Retry-After`, sem afetar a cota dos outros projetos. | UC-01, RF-29, RN-17 | M5 |
| CA-21 | A API de Envio responde em até 500 ms no p95, medido no teste de carga com o volume do MVP. | RNF-07 | M5 |
| CA-22 | O worker envia o e-mail pelo SMTP com o remetente do projeto, e o status passa a "enviada", com data e hora. | UC-02, RF-31, RF-34 | M5 |
| CA-23 | Falha temporária (4xx) é repetida com intervalo mínimo de 30 s, crescente, até o limite do projeto; falha permanente (5xx) vai direto para a fila de erros e põe o endereço na lista de supressão. | UC-02, RN-18, RN-26 | M5 |
| CA-24 | Mensagens na fila de erros aparecem como "falhou", com o motivo; o administrador as reprocessa, elas voltam a "recebida" e, se o envio der certo, passam a "enviada"; mensagens com mais de 7 dias na fila de erros aparecem como expiradas, sem a opção de reprocessar. | US-13, RF-33, RF-37 | M5 |
| CA-25 | Nenhuma mensagem aceita se perde: com o worker reiniciado no meio do processamento ou com o SMTP fora do ar por até 3 dias, todas são enviadas quando o serviço volta, sem passar pela fila de erros. | UC-02, RNF-08 | M5 |
| CA-26 | 100% das mensagens aceitas têm histórico de status com data e hora; o painel mostra total enviado, total com falha e taxa de falha por projeto no período. | US-12, US-14, RF-36, RF-39 | M5 |
| CA-27 | O responsável filtra as mensagens do próprio projeto por status e período e vê o detalhe com o motivo da falha; uma mensagem de outro projeto responde 404. | US-12, RF-35, RNF-13 | M5 |
| CA-28 | A auditoria registra login, aprovações, tokens, configuração, ações administrativas e acesso a mensagens, com quem, o quê e quando; o administrador a consulta por usuário, ação e período. | US-17, RF-38, RF-43 | M5 |
| CA-29 | A limpeza diária remove destinatário, assunto e metadata das mensagens com mais de 90 dias e mantém os números do painel; o administrador localiza e remove os dados de um destinatário. | RF-45, RNF-12 | M6 |
| CA-30 | O deploy em homologação e em produção acontece no OpenShift pelo GitLab CI e pelo Argo CD, promovendo a mesma imagem de um ambiente ao outro. | RNF-17 | M2 |
| CA-31 | Nenhum segredo fica no código, na imagem ou em ConfigMap: todos vêm do Vault, e a varredura de segredos do pipeline passa sem achados. | RNF-03 | M2 |
| CA-32 | O tópico do projeto, o de retentativa e a fila de erros existem com a configuração aprovada, retention.bytes de 256 MB por partição e a replicação do RN-16. | RNF-10, RN-12, RN-16 | M2 |
| CA-33 | O domínio remetente tem SPF, DKIM e DMARC válidos, verificados num e-mail real enviado a uma caixa de teste do piloto, liberada em homologação (RNF-22). | Termo de Abertura, premissa 4 | M6 |
| CA-34 | Todo o tráfego entre componentes e com os clientes usa TLS, e as aplicações clientes não alcançam o Kafka. | RNF-04, RNF-05 | M7 |
| CA-35 | O guia de integração tem exemplo em cURL e em pelo menos uma linguagem, e explica idempotência (409, 422 e 503) e a escolha do perfil da fila. | RNF-18 | M6 |
| CA-36 | Um desenvolvedor que não participou do projeto envia o primeiro e-mail em homologação em até 1 dia, usando só o guia. | RNF-18 | M6 |
| CA-37 | Ao cadastrar um projeto, o usuário escolhe um perfil e pode ajustar partições, retenção, tamanho máximo e retentativas dentro das faixas permitidas. | US-05, RF-20 | M4 |
| CA-38 | Valores fora das faixas ou campos não permitidos são rejeitados com 400 e mensagem clara (por exemplo, "máximo de 6 partições"). | US-05, RF-21 | M4 |
| CA-39 | Perfis acima do Padrão e alterações após a criação só são aplicados depois da aprovação. | US-06, US-11, RF-22 | M4 |
| CA-40 | A configuração aprovada é aplicada automaticamente no Kafka, com nome de tópico gerado pelo sistema e replicação, min.insync.replicas e cleanup.policy fixos. | US-06, UC-03, RF-23 | M4 |
| CA-41 | Toda alteração fica no histórico (quem, quando, de qual valor para qual), e a tela avisa que partições não podem ser reduzidas. | US-11, RF-25 | M4 |
| CA-42 | Uma tentativa de criar ou alterar tópico fora do F.R.E.V.O. é bloqueada pelo cluster. | UC-03, RNF-05 | M2 |

## Interfaces externas e modelo de dados

O contrato OpenAPI da API de Envio está no arquivo `ingest-api.yaml`, no repositório `frevo-ingest-api`, e é fechado no marco M1; abaixo estão os endpoints que ele cobre, os da API do Portal e as entidades.

**API de Envio** (aplicações clientes, autenticação por token)

| Método | Rota | Uso | Respostas |
| --- | --- | --- | --- |
| POST | `/v1/messages` | Enviar e-mail | 202, 400, 401, 409, 413, 422, 429, 503 |
| GET | `/v1/messages/{messageId}` | Consultar status de uma mensagem | 200, 401, 404, 503 |

**API do Portal** (pessoas, autenticação por sessão)

| Grupo | Rotas principais |
| --- | --- |
| Autenticação | `POST /auth/register`, `POST /auth/verify-email`, `POST /auth/login`, `POST /auth/logout`, `POST /auth/password/forgot`, `POST /auth/password/reset` |
| Perfil | `GET` e `PATCH /me`, `PUT /me/password`, `DELETE /me` |
| Projetos | `POST /projects`, `GET /projects`, `GET /projects/{id}`, `PATCH /projects/{id}/deactivate`, `GET`, `POST` e `DELETE /projects/{id}/members` |
| Aprovação | `GET /requests?status=pending`, `POST /requests/{id}/approve`, `POST /requests/{id}/reject` |
| Tokens | `GET /projects/{id}/tokens`, `POST /projects/{id}/tokens`, `DELETE /projects/{id}/tokens/{tokenId}` |
| Configuração da fila | `GET /projects/{id}/queue-config`, `PUT /projects/{id}/queue-config`, `GET /projects/{id}/queue-config/history` |
| Mensagens e painel | `GET /projects/{id}/messages`, `GET /messages/{id}`, `GET /dlq`, `POST /dlq/reprocess`, `GET /dashboard` |
| Administração | `GET /users`, `PATCH /users/{id}/role`, `PATCH /users/{id}/deactivate`, `GET /audit`, `GET` e `DELETE /recipients?email=`, `GET` e `DELETE /projects/{id}/suppressions` |

**Outros sistemas**

| Sistema | Uso pelo F.R.E.V.O. |
| --- | --- |
| Kafka | Tópicos `frevo.email.p.<id>` e `frevo.email.p.<id>.retry` por projeto e fila de erros `frevo.email.dlq`; Admin API para criar e alterar tópicos |
| Redis | Hashes de token (com cache negativo), cotas, chaves de idempotência e sessões; política de memória `noeviction` |
| PostgreSQL | Dados do portal, mensagens, histórico de status, supressões e auditoria |
| SMTP | Envio dos e-mails pelo domínio remetente com SPF, DKIM e DMARC; em homologação, um SMTP de teste (Mailpit) |
| Vault | Segredos de SMTP, banco, Kafka, Redis e a chave HMAC dos tokens |

**Modelo de dados**

| Entidade | Campos principais | Observação |
| --- | --- | --- |
| usuario | id, nome, email, organizacao, funcao, foto, senha\_hash, papel (usuário, aprovador, gestor, administrador), email\_confirmado\_em, ativo, bloqueado\_ate, criado\_em | E-mail único, gravado em minúsculas; foto de até 200 KB no próprio banco |
| verificacao\_usuario | id, usuario\_id, tipo (confirmar e-mail, redefinir senha), hash, expira\_em, usado\_em, criado\_em | Links de uso único, guardados em hash |
| projeto | id, nome, descricao, sistema\_origem, finalidade, dados\_sensiveis, remetente, client\_id, acesso\_expira\_em, status (pendente, ativo, recusado, desativado), criado\_em | Client ID gerado na aprovação |
| projeto\_membro | projeto\_id, usuario\_id, papel\_no\_projeto (responsável, membro), desde | Ao menos um responsável ativo (RN-27) |
| solicitacao | id, projeto\_id, tipo (acesso, configuração, renovação), status (pendente, aprovada, recusada), solicitante\_id, aprovador\_id, justificativa, decidida\_em, criada\_em | Histórico de decisões |
| token | id, projeto\_id, nome, hash, versao\_chave, final, criado\_em, expira\_em, revogado\_em, status (ativo, revogado) | Nunca guarda o token em texto; "expirado" vem da data, não do status; versao\_chave permite rotacionar a chave HMAC |
| config\_fila | projeto\_id, canal, perfil, particoes, retencao\_dias, tamanho\_max\_kb, vazao, retentativas, status (pendente, aplicada, com erro, pendente de capacidade) | Uma por projeto e canal |
| config\_fila\_historico | id, projeto\_id, canal, campo, valor\_anterior, valor\_novo, alterado\_por, alterado\_em | Auditoria das alterações |
| mensagem | id (messageId), projeto\_id, chave\_idempotencia, destinatario, assunto, metadata, status, tentativas, criada\_em | Um destinatário por mensagem, gravado em minúsculas; destinatário, assunto e metadata ficam vazios depois da limpeza (RNF-12) |
| mensagem\_status | id, mensagem\_id, status, motivo, dlq\_particao, dlq\_offset, registrado\_em | Partição e offset localizam a mensagem na fila de erros para o reprocessamento |
| supressao | projeto\_id, email, motivo, criada\_em, expira\_em | Endereços com falha permanente (RN-26) |
| envio\_diario | projeto\_id, dia, enviadas, falhas | Números do painel que ficam depois da limpeza (ADR-10) |
| auditoria | id, usuario\_id, acao, alvo, detalhes, ip, registrado\_em | Logins, aprovações, tokens, configuração, ações administrativas e acesso a mensagens |

## Protótipos

Oito telas já estão prototipadas no [Figma](https://www.figma.com/design/roQuCaEsecj924siknEDUY), em versão clara e escura e nos tamanhos 1440, 768 e 375 px; as telas 04b e 04c, aprovadas em 15/12/2026, existem só como imagens em `docs/telas/` e ainda não estão no Figma; dez telas ainda precisam ser desenhadas, e a 05 · Recuperar token saiu do MVP.

Para apontar uma tela específica, troque o nome da tela abaixo pelo link do frame: no Figma, botão direito no frame → *Copy link to selection*.

| Tela | Status | Histórias |
| --- | --- | --- |
| 01 · Home | Prototipada | — |
| 02 · Cadastro | Prototipada | US-01 |
| 03 · Login | Prototipada | US-02 |
| 04 · Recuperar senha | Prototipada | US-03 |
| 04b · Criar nova senha | Prototipada, só em imagem | US-03 |
| 04c · Link vencido | Prototipada, só em imagem | US-03 |
| 05 · Recuperar token | Fora do MVP | US-10 |
| 05b · Token gerado | Prototipada | US-07, US-08 |
| 06 · Configurações | Prototipada | US-04, US-08, US-09, US-18 |
| 07 · 404 | Prototipada | — |
| Confirmar e-mail | A prototipar | US-01 |
| Novo projeto (com configuração da fila) | A prototipar | US-05 |
| Solicitações (fila do aprovador) | A prototipar | US-06 |
| Configuração da fila (projeto ativo) | A prototipar | US-11 |
| Membros do projeto | A prototipar | US-16 |
| Mensagens do projeto e detalhe | A prototipar | US-12 |
| Fila de erros (administrador) | A prototipar | US-13 |
| Painel de envios | A prototipar | US-14 |
| Usuários (administrador) | A prototipar | US-15 |
| Auditoria (administrador) | A prototipar | US-17 |

Das dez telas a prototipar, a Confirmar e-mail é pública e segue as telas 02 a 04; as outras nove usam o template App. Todas reaproveitam os componentes já existentes (tabela de tokens, Badge, Alert, Input, opções de seleção) e devem ficar prontas antes do início do marco M4; a Confirmar e-mail, antes do M3.

## Matriz de rastreabilidade

Todos os 47 RF do MVP e os 9 objetivos do Termo de Abertura estão cobertos; o objetivo 8 (novos canais) é validado na revisão de arquitetura do M1, porque o MVP não entrega outro canal.

| Objetivo do TAP | Requisitos | Regras | Histórias e casos de uso | Critérios de aceite | Telas |
| --- | --- | --- | --- | --- | --- |
| 1 · Desacoplar as aplicações dos provedores | RF-26 a RF-31 | RN-15, RN-25 | UC-01, UC-02 | CA-17, CA-22 | — |
| 2 · Eliminar o retrabalho dos times | RF-26, RF-30, RNF-18 | — | UC-01 | CA-35, CA-36 | 01 Home |
| 3 · Reduzir riscos de segurança | RF-01, RF-14 a RF-18, RF-40, RF-41, RF-47, RF-48, RNF-01 a RNF-06, RNF-22 | RN-07 a RN-09, RN-11, RN-28, RN-29 | US-07 a US-09, US-15, US-18 | CA-12 a CA-15, CA-31, CA-34 | 05b, 06, Usuários |
| 4 · Controlar quais aplicações enviam | RF-01 a RF-13, RF-42 | RN-01 a RN-06, RN-27 | US-01 a US-06, US-16 | CA-03, CA-06 a CA-11 | 02, 03, 04, 06, Confirmar e-mail, Novo projeto, Solicitações, Membros do projeto |
| 5 · Garantir a entrega | RF-31 a RF-34, RF-37, RF-46, RNF-08, RNF-19 a RNF-21 | RN-18, RN-23, RN-24, RN-26 | UC-02, US-13 | CA-22 a CA-25 | Fila de erros |
| 6 · Dar visibilidade à gestão | RF-34 a RF-36, RF-39, RNF-11 | RN-24 | US-12, US-14 | CA-26, CA-27 | Mensagens, Painel |
| 7 · Auditoria e LGPD | RF-38, RF-43 a RF-45, RNF-12, RNF-13 | — | US-12, US-17 | CA-28, CA-29 | Mensagens, Auditoria |
| 8 · Preparar para novos canais | RF-28 | RN-12 | UC-01, UC-03 | Revisão de arquitetura (M1) | — |
| 9 · Configuração segura da fila | RF-20 a RF-25 | RN-12 a RN-22 | US-05, US-11, UC-03 | CA-37 a CA-42 | Novo projeto, Configuração da fila |
