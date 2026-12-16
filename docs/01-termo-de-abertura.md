# Termo de Abertura — F.R.E.V.O.

13/12/2026 · Pablo Henrique

## Visão de produto

O F.R.E.V.O. (Fila de Roteamento de EVentos e Operações) centraliza o envio de mensagens em um serviço único, assíncrono e rastreável, com acesso controlado por projeto e token. O MVP envia e-mail; a versão 2 abre o mesmo serviço para WhatsApp, Telegram e outros canais.

Hoje, cada sistema que precisa notificar usuários implementa o próprio mecanismo de envio, com configurações, credenciais e tratamento de falhas próprios. Isso gera retrabalho e inconsistência, e o problema se multiplica a cada novo canal.

Cada projeto cadastrado também escolhe a configuração da sua fila (volume, retenção, tamanho das mensagens e retentativas) dentro de limites definidos pelo F.R.E.V.O., sem acesso direto ao Kafka.

## Problemas que o F.R.E.V.O. resolve

Dez problemas, agrupados por quem os sente, justificam o projeto.

**Para os times de desenvolvimento**

1. **Retrabalho:** cada sistema reimplementa envio de e-mail, retentativas e tratamento de erros, e o esforço se repete a cada projeto novo.
2. **Acoplamento ao provedor:** trocar o servidor de e-mail ou adicionar um canal exige mudar o código de cada aplicação.
3. **Envio síncrono:** a aplicação espera o envio terminar; se o provedor fica lento ou indisponível, a experiência degrada ou a operação falha.

**Para a segurança**

4. **Credenciais espalhadas:** senhas de SMTP e chaves de provedores ficam replicadas em vários sistemas e ambientes, o que aumenta o risco de vazamento e dificulta a rotação.
5. **Falta de controle de acesso:** não há como saber nem limitar quais aplicações enviam mensagens em nome da organização, nem revogar esse acesso de forma centralizada.

**Para a gestão e a governança**

6. **Falta de rastreabilidade:** não é possível confirmar se uma mensagem foi enviada, entregue ou se falhou, nem quando.
7. **Mensagens perdidas:** falhas temporárias do provedor fazem mensagens se perderem sem aviso, porque não há fila nem reprocessamento.
8. **Sem visão consolidada:** não há indicadores de volume, taxa de falha ou uso por sistema para apoiar decisões de capacidade e custo.
9. **Auditoria e LGPD:** sem registro central, fica difícil responder quem enviou qual dado pessoal, para quem e quando.

**Para a evolução da plataforma**

10. **Custo crescente por canal:** sem uma camada comum, incluir WhatsApp, Telegram ou SMS significaria repetir integração, credenciais e regras em cada sistema.

## Objetivos

O projeto tem nove objetivos, cada um com indicador e meta verificáveis no encerramento do MVP.

| # | Objetivo | Indicador | Meta |
| --- | --- | --- | --- |
| 1 | Desacoplar as aplicações dos provedores de envio | Sistemas que enviam e-mail sem SMTP próprio | 100% dos sistemas integrados ao F.R.E.V.O. |
| 2 | Eliminar o retrabalho dos times na implementação de envios | Tempo para um sistema novo começar a enviar | Integração em até 1 dia, usando a documentação |
| 3 | Reduzir os riscos de segurança no envio de mensagens | Credenciais de SMTP fora do F.R.E.V.O.; tokens com rotação | Nenhuma credencial replicada; todo token revogável na hora |
| 4 | Controlar quais aplicações podem enviar mensagens | Projetos com token emitido após aprovação | 100% dos acessos via cadastro e aprovação de projeto |
| 5 | Garantir a entrega com retentativa e reprocessamento | Mensagens perdidas sem registro | Zero; toda falha vai para a fila de erros e pode ser reprocessada |
| 6 | Dar visibilidade à gestão sobre os envios | Mensagens com status rastreável (recebida, enviada, falhou) | 100%, com painel de volume e falhas por sistema |
| 7 | Permitir auditoria e apoiar o cumprimento da LGPD | Registro de quem enviou o quê, para quem e quando | Histórico consultável, com prazo de retenção definido |
| 8 | Preparar a plataforma para novos canais (v2) | Esforço para adicionar um canal | Novo canal sem mudança nos sistemas já integrados |
| 9 | Permitir que cada projeto ajuste sua fila com segurança | Configurações de fila aplicadas dentro dos limites | 100% validadas e aplicadas pelo F.R.E.V.O.; nenhuma alteração direta no cluster |

As metas 1 e 2 são comparadas com uma linha de base levantada no M1: quantos sistemas enviam e-mail hoje com SMTP próprio e quanto tempo um time leva para implementar um envio. O status "entregue" não é medido no MVP, porque o SMTP não confirma a entrega na caixa do destinatário.

## Escopo do MVP

O MVP entrega o envio de e-mail de ponta a ponta, com portal, aprovação de acesso, tokens e configuração da fila por projeto.

1. **Front-end:** home, cadastro com confirmação de e-mail, login, recuperação de senha, configurações e 404, conforme o Design System F.R.E.V.O. no Figma. O cadastro de projeto inclui a seção "Configuração da fila".
2. **Banco de dados:** usuários, projetos, solicitações e aprovações, tokens (hash, expiração, status), configurações de fila e seu histórico de alterações, mensagens, histórico de status, membros dos projetos e lista de supressão.
3. **API do Portal:** autenticação, usuários, projetos, aprovação, ciclo de vida do token, configuração da fila, consulta de status e administração de usuários e papéis.
4. **API de Envio:** recebimento de mensagens de e-mail, validação de token e publicação no Kafka.
5. **Worker de E-mail:** envio via SMTP, retentativas conforme a configuração do projeto, fila de erros, pausa do consumo com o SMTP fora do ar e atualização de status.
6. **Configuração da fila por projeto:**
   - perfis prontos (Padrão, Alto volume, Retenção longa) com ajuste dentro de faixas permitidas;
   - validação no portal e aplicação automática no Kafka pela Admin API, com nome de tópico gerado pelo sistema;
   - aprovação para perfis acima do Padrão e para alterações após a criação;
   - histórico de quem alterou, quando e de qual valor para qual.
7. **Infraestrutura:** tópicos do Kafka, políticas do cluster (criação automática de tópicos desligada, ACLs, cotas por projeto), Redis para tokens e domínio de e-mail com SPF, DKIM e DMARC.
8. **Documentação de integração:** exemplo em cURL e em pelo menos uma linguagem, incluindo como escolher o perfil da fila e como repetir pedidos com a mesma chave de idempotência (409, 422 e 503).

## Regras da configuração da fila

O projeto pede a configuração; o F.R.E.V.O. valida, registra e aplica. A aplicação cliente nunca fala com o Kafka e só escolhe entre valores permitidos.

| Configuração | Projeto escolhe? | Limite | Motivo |
| --- | --- | --- | --- |
| Nome do tópico | Não, gerado pelo sistema | `frevo.<canal>.p.<id do projeto>` | Evita colisão e nomes indevidos |
| Partições | Sim, dentro da faixa | 1 a 6; acima de 3 com aprovação | Cada partição consome recurso e não pode ser reduzida depois |
| Retenção por tempo | Sim, por opções | 3 ou 7 dias; 7 dias com aprovação; máximo de 7 dias | Uso de disco, LGPD e folga para o SMTP fora do ar (mínimo de 3 dias) |
| Retenção por tamanho | Não, fixa | 256 MB por partição | Impede que um projeto encha o disco do cluster |
| Tamanho máximo da mensagem | Sim, opções restritas | 256 KB, 512 KB ou 900 KB; anexos fora do MVP | Mensagens grandes degradam o desempenho |
| Fator de replicação | Não, fixo | 1 no MVP (broker único); 3 com três brokers | Durabilidade das mensagens |
| min.insync.replicas | Não, fixo | 1 no MVP (broker único); 2 com três brokers | Durabilidade das mensagens |
| cleanup.policy | Não, fixa | `delete` | `compact` muda o comportamento da fila |
| Compressão | Não, fixa | `lz4` | Sem ganho em deixar livre |
| Vazão (cota) | Sim, por perfil | Baixa, média ou alta, em mensagens/s por projeto, na API de Envio, com cota diária em bytes | Um projeto não sufoca os outros |
| Retentativas do worker | Sim, dentro da faixa | 1 a 5, intervalo mínimo de 30 s | Protege o SMTP e a reputação do domínio |
| Demais configurações do Kafka | Não | Bloqueadas | Fora da lista, não existem para o usuário |

**Perfis**

- **Padrão:** 3 partições, retenção de 3 dias, vazão média. Aplicado após a aprovação do projeto.
- **Alto volume:** 6 partições, vazão alta. Exige aprovação.
- **Retenção longa:** retenção de 7 dias. Exige aprovação.

**Travas no fluxo**

- A API aceita só os campos da lista, validados com Zod; campo desconhecido ou valor fora da faixa retorna 400.
- Toda alteração fica no histórico; no máximo 1 alteração por dia por projeto; a tela avisa que partições não podem ser reduzidas.
- Um tópico só é removido com o projeto desativado e a fila vazia.

**Travas no cluster**

- `auto.create.topics.enable=false`.
- Só a conta de serviço do F.R.E.V.O. administra tópicos (ACLs); as aplicações não têm acesso ao cluster.
- Limites globais nos brokers (tamanho de mensagem, cotas padrão) e alerta de uso de disco.
- Antes de criar um tópico, o portal verifica o teto de partições do cluster combinado com a infraestrutura.
- Opcional: políticas de criação e alteração de tópicos no broker (`create.topic.policy.class.name`, `alter.config.policy.class.name`) repetindo as mesmas regras.

## Fora do escopo

Ficam para a versão 2 em diante:

- WhatsApp, Telegram, SMS e outros canais.
- Templates visuais de e-mail e confirmação de leitura.
- Filas por prioridade (mensagens urgentes passando na frente).
- SDKs oficiais por linguagem; recuperação de token pela tela pública, anexos, múltiplos destinatários por mensagem, bounce assíncrono e webhooks de status.

Fica fora em qualquer versão: acesso direto das aplicações ao Kafka e configuração livre de parâmetros do cluster.

## Stakeholders

Estevão e Pablo Henrique conduzem o projeto. As equipes de infraestrutura e de DNS e e-mail podem bloqueá-lo e precisam de chamados antecipados.

| Stakeholder | Papel no projeto | Interesse e responsabilidade | Poder | Interesse | Estratégia |
| --- | --- | --- | --- | --- | --- |
| Estevão | Tech Lead e solicitante | Define prioridades, aprova escopo e entregas; responde pelo Redis usado nos tokens | Alto | Alto | Gerenciar de perto |
| Pablo Henrique | Responsável técnico | System Design, Design System, organização das tasks, chamados de DNS, OpenShift, Vault, NAU.Pe e infraestrutura | Alto | Alto | Gerenciar de perto |
| Squad de desenvolvimento da GSA | Equipe do projeto e primeira usuária | Implementar e usar o serviço; quer integração simples | Médio | Alto | Manter informado e envolvido |
| Equipe de infraestrutura (OpenShift, Kafka, NAU.Pe) | Fornecedora de ambiente | Provisionar ambientes, cluster Kafka e permissões da conta de serviço | Alto | Baixo | Manter satisfeita |
| Equipe de DNS e e-mail | Fornecedora | SPF, DKIM, DMARC e SMTP | Alto | Baixo | Manter satisfeita |
| Segurança da informação e Vault | Consultada | Gestão de segredos e revisão do fluxo de tokens | Médio | Médio | Manter satisfeita |
| Aprovador das solicitações (a definir até o M2) | Operação do fluxo | Aprova acesso e perfis de fila acima do Padrão | Médio | Alto | Manter informado |
| Sistema piloto (a definir até o M2) | Primeiro cliente | Integrar e validar o MVP em uso real | Médio | Alto | Gerenciar de perto |
| Gerências SSD, GAS, GSD, GSE e GTD | Consumidoras futuras | Enviar mensagens sem implementar envio próprio | Baixo | Médio | Manter informadas |
| Gestores das gerências | Patrocínio e visibilidade | Indicadores de uso, falhas e custo | Alto | Médio | Manter satisfeitos |

```mermaid
quadrantChart
  title Estevão, Pablo e o sistema piloto pedem acompanhamento próximo
  x-axis Baixo interesse --> Alto interesse
  y-axis Baixo poder --> Alto poder
  quadrant-1 Gerenciar de perto
  quadrant-2 Manter satisfeitos
  quadrant-3 Monitorar
  quadrant-4 Manter informados
  Estevão: [0.85, 0.88]
  Pablo Henrique: [0.85, 0.78]
  Sistema piloto: [0.62, 0.58]
  Infraestrutura: [0.1, 0.88]
  DNS e e-mail: [0.1, 0.8]
  Gestores das gerências: [0.1, 0.72]
  Segurança da informação: [0.3, 0.56]
  Squad GSA: [0.78, 0.42]
  Aprovador a definir: [0.66, 0.32]
  Gerências consumidoras: [0.56, 0.16]
```

Infraestrutura e DNS têm pouco interesse no projeto, mas podem bloqueá-lo; por isso ficam em "manter satisfeitos", com chamados antecipados e prazos combinados.

**Matriz RACI** (R = executa, A = aprova, C = consultado, I = informado)

| Entrega | Estevão | Pablo | Squad GSA | Infra | DNS/E-mail | Segurança | Piloto |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Escopo e priorização | A | R | C | I | I | I | C |
| System Design e arquitetura | A | R | C | C | I | C | I |
| Design System e telas | A | R | C | – | – | – | I |
| APIs (Portal e Envio) e Worker | A | R | R | I | – | C | I |
| Configuração da fila e políticas do cluster | A | R | C | R | – | C | I |
| Ambientes OpenShift, Kafka e Vault | I | R (chamados) | I | A/R | – | C | – |
| Domínio de e-mail (SPF, DKIM, DMARC) | I | R (chamados) | – | – | A/R | I | – |
| Fluxo de aprovação de acesso | A | R | C | – | – | C | I |
| Homologação com o piloto | A | R | C | I | I | I | R |

## Premissas, restrições e riscos

O maior risco do cronograma é a dependência de outras equipes para Kafka, DNS e permissões do cluster.

**Premissas**

| # | Premissa | Se for falsa |
| --- | --- | --- |
| 1 | A infraestrutura disponibilizará o cluster Kafka (homologação e produção) antes do início da integração da API de Envio. | A API de Envio e o worker ficam bloqueados. |
| 2 | A conta de serviço do F.R.E.V.O. terá permissão para criar e alterar tópicos e aplicar cotas pela Admin API. | A configuração da fila vira processo manual por chamado. |
| 3 | O serviço de Redis existente poderá ser usado para cache e validação de tokens, com uma política de memória que não descarte chaves. | Será preciso provisionar outro Redis. |
| 4 | O domínio remetente terá SPF, DKIM e DMARC configurados pela equipe de DNS e e-mail. | Os e-mails caem no spam ou são rejeitados. |
| 5 | Haverá um servidor SMTP com limite de envio suficiente para o volume do MVP. | Ocorrerão bloqueios por limite em picos. |
| 6 | A autenticação do portal será própria (login local), sem integração com SSO no MVP. | Integrar ao SSO corporativo muda as telas e o fluxo de autenticação. |
| 7 | Os deploys seguirão o pipeline atual (GitLab CI + Argo CD), com segredos no Vault. | Será preciso montar outra esteira e outra gestão de segredos. |
| 8 | O time terá 1 pessoa com dedicação de 50% durante o projeto. | O cronograma estoura. |
| 9 | Haverá um responsável por aprovar solicitações de projeto e perfis de fila. | O fluxo de aprovação trava ou vira liberação automática. |
| 10 | Pelo menos um sistema piloto aceitará integrar ao F.R.E.V.O. durante o MVP. | Não haverá validação real nem medição dos objetivos. |

**Restrições**

- O MVP envia apenas e-mail.
- Infraestrutura obrigatória: OpenShift, Vault e o pipeline GitLab CI + Argo CD.
- Equipe de 1 pessoa com 50% de dedicação.
- A configuração da fila fica limitada aos campos e faixas da seção "Regras da configuração da fila".
- Kafka em duas VMs de 1 vCPU, 4 GB de RAM e 20 GB de disco, sem ampliação de disco: uma para produção e outra compartilhada por desenvolvimento e homologação, cada uma com broker único; APIs e front-end em pods no OpenShift.

**Riscos**

| Risco | Probabilidade | Impacto | Resposta |
| --- | --- | --- | --- |
| Atraso no provisionamento de Kafka, OpenShift ou permissões do cluster | Alta | Alto | Abrir todos os chamados na primeira semana e acompanhar na review |
| Token vazado usado para envio em massa | Média | Alto | Cotas por projeto, um destinatário por mensagem, rotação e revogação imediata |
| F.R.E.V.O. vira ponto único de falha para as notificações | Média | Alto | Réplicas, monitoramento e alertas; worker retoma pendentes após reinício; runbook e plantão definidos antes do go-live |
| Domínio remetente em blacklist ou e-mails no spam | Média | Alto | SPF, DKIM e DMARC antes do piloto; limite de retentativas e lista de supressão para falhas permanentes |
| Configurações de fila esgotam recursos do cluster | Baixa | Alto | Faixas fixas, aprovação acima do Padrão, teto de partições |
| Mensagens duplicadas geram e-mails repetidos | Média | Médio | Chave de idempotência por mensagem |
| Histórico com dados pessoais retido além do necessário | Média | Médio | Prazo de retenção definido e limpeza automática |
| Dedicação de 50% insuficiente para o prazo | Alta | Médio | Após a revisão técnica de 14/12/2026, os Must somam 191 pontos para cerca de 163 de capacidade: decidir até o M1 entre mais dedicação, uma segunda pessoa ou go-live cerca de 3 semanas depois |
| Canais da v2 puxados para dentro do MVP | Média | Médio | Escopo do MVP fechado neste termo; novos canais só na v2 |
| Patrocinador, aprovador ou sistema piloto não definidos a tempo | Média | Alto | Patrocinador até o M0; aprovador e piloto até o M2, antes do M4 e do M6 que dependem deles |
| Broker Kafka único: a perda do disco perde mensagens aceitas, e um reinício para o envio | Baixa | Alto | fsync a cada mensagem, alerta de disco, janelas de manutenção combinadas e pedido de três brokers antes de ampliar o uso |
| Disco de 20 GB limita a produção a cerca de 11 projetos | Média | Médio | Teto de 44 partições e cota diária em bytes; ao passar de 8 projetos ou de 60% do disco, pedir mais disco ou três brokers |
| Perda dos dados do Redis | Baixa | Médio | Risco aceito: chaves de idempotência das últimas 24h somem (possível duplicata), sessões caem (novo login) e os tokens são recarregados do banco |
| API de Envio pública em produção: token vazado usável de fora da rede do Estado | Média | Alto | Cota por projeto, limite por IP, revogação em até 1 minuto, alertas de pico de 401 e de volume; depois do MVP, faixas de IP de origem por projeto |

## Critérios de aceite do MVP

O MVP está aceito quando um sistema piloto, com token emitido após aprovação e fila configurada no portal, envia e-mails pela API de Envio e o status de cada mensagem aparece corretamente no portal, em homologação e em produção.

A lista completa (CA-01 a CA-42) fica no documento de requisitos; aqui vai o resumo por entrega.

| Entrega | Critérios principais | IDs |
| --- | --- | --- |
| Front-end | 6 telas conforme o Design System, sem quebra em 375, 768 e 1440 px; validação de formulários; rotas protegidas; tela 404 | CA-01 a CA-05 |
| Autenticação e usuários | Cadastro, login e logout; senha só em hash; recuperação por link único de 30 min; bloqueio após 5 tentativas | CA-06 a CA-09 |
| Projetos, aprovação e tokens | Aprovação obrigatória; token exibido uma vez e guardado como hash; máximo de 2 tokens ativos; escolha entre manter por 24h ou revogar; revogação efetiva em até 1 min | CA-10 a CA-15 |
| API de Envio | 202 com `messageId`; 401 e 400 para token ou payload inválido; idempotência; 429 acima da cota; até 500 ms (p95) | CA-17 a CA-21 |
| Worker de E-mail | Envio via SMTP; retentativas com intervalo crescente; fila de erros com reprocessamento; nenhuma perda após reinício ou com o SMTP fora do ar | CA-22 a CA-25 |
| Rastreabilidade e auditoria | Histórico de status de 100% das mensagens; consulta por projeto; quem enviou o quê, para quem e quando; retenção aplicada | CA-26 a CA-29 |
| Infraestrutura e segurança | Deploy em OpenShift via GitLab CI + Argo CD; segredos no Vault; tópicos criados; SPF, DKIM e DMARC válidos; TLS entre componentes | CA-30 a CA-34 |
| Documentação | Guia com cURL e uma linguagem; um desenvolvedor novo envia o primeiro e-mail em até 1 dia | CA-35 e CA-36 |
| Configuração da fila | Ver lista abaixo | CA-37 a CA-42 |

**Critérios da configuração da fila**

- **CA-37:** Ao cadastrar um projeto, o usuário escolhe um perfil e pode ajustar partições, retenção, tamanho máximo e retentativas dentro das faixas permitidas.
- **CA-38:** Valores fora das faixas ou campos não permitidos são rejeitados com 400 e mensagem clara.
- **CA-39:** Perfis acima do Padrão e alterações após a criação só são aplicados depois da aprovação.
- **CA-40:** A configuração aprovada é aplicada automaticamente no Kafka, com nome de tópico gerado pelo sistema e replicação, min.insync.replicas e cleanup.policy fixos.
- **CA-41:** Toda alteração fica no histórico (quem, quando, de qual valor para qual), e a tela avisa que partições não podem ser reduzidas.
- **CA-42:** Uma tentativa de criar ou alterar tópico fora do F.R.E.V.O. é bloqueada pelo cluster.

## Marcos e cronograma

Com início em 04/01/2027, o go-live fica previsto para 14/05/2027 e o encerramento do MVP para 11/06/2027.

```mermaid
gantt
  title Go-live em 14/05/2027, com o MVP encerrado em 11/06/2027
  dateFormat YYYY-MM-DD
  axisFormat %d/%m
  section Marcos
  M0 · Kickoff                   :milestone, m0, 2027-01-04, 0d
  M1 · Design e arquitetura      :m1, 2027-01-04, 2027-01-15
  M2 · Ambientes                 :m2, 2027-01-11, 2027-02-05
  M3 · Autenticação              :m3, 2027-01-18, 2027-02-19
  M4 · Projetos, tokens e fila   :m4, 2027-02-22, 2027-03-19
  M5 · Envio ponta a ponta       :m5, 2027-03-22, 2027-04-16
  M6 · Piloto e documentação     :m6, 2027-04-19, 2027-04-30
  M7 · Produção (go-live)        :crit, m7, 2027-05-03, 2027-05-14
  M8 · Acompanhamento            :m8, 2027-05-17, 2027-06-11
```

O M4 tem uma semana a mais por causa da configuração da fila. O caminho crítico passa pelo M2, que depende da infraestrutura, e o Carnaval (semana de 08/02) já está descontado no M3.

| Marco | Entrega | Concluído quando | Depende de |
| --- | --- | --- | --- |
| M0 · Kickoff | TAP aprovado | TAP assinado pelo tech lead e pelo patrocinador | — |
| M1 · Design e arquitetura | System design, modelo de dados, contrato da API (OpenAPI), chamados de infraestrutura abertos | Arquitetura validada; chamados de OpenShift, Kafka, permissões do cluster, Vault, Redis, DNS e SMTP registrados | M0 |
| M2 · Ambientes | Namespaces no OpenShift, pipeline, Vault, tópicos e políticas do Kafka, Redis e banco | CA-30 a CA-32 e CA-42 em homologação | Infraestrutura |
| M3 · Autenticação | Telas e API de cadastro, login, recuperação de senha e perfil | CA-01 a CA-09 | M1, M2 |
| M4 · Projetos, tokens e fila | Cadastro de projeto, aprovação, tokens e configuração da fila | CA-10 a CA-15 e CA-37 a CA-41 | M3, aprovador definido |
| M5 · Envio ponta a ponta | API de Envio, Worker de E-mail, fila de erros e status no portal | CA-17 a CA-28 em homologação | M2, M4, SMTP |
| M6 · Piloto e documentação | Sistema piloto integrado, documentação e domínio de e-mail validado | CA-29, CA-33, CA-35 e CA-36 | M5, piloto definido |
| M7 · Produção | Deploy em produção, monitoramento ativo e aceite formal | Critério geral de aceite atendido em produção | M6 |
| M8 · Acompanhamento | Medição dos indicadores, lições aprendidas e planejamento da v2 | Relatório de indicadores apresentado e TAP encerrado | M7 + 4 semanas de uso |

## Aprovação

Este termo autoriza o início do projeto F.R.E.V.O. com o escopo, os objetivos e os marcos descritos acima.

| Nome | Papel | Assinatura | Data |
| --- | --- | --- | --- |
| Estevão | Tech Lead e solicitante |  |  |
| Pablo Henrique | Responsável técnico |  |  |
| Patrocinador (a definir até o M0) | Gestor responsável |  |  |
