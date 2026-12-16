# Planejamento do MVP — F.R.E.V.O.

13/12/2026 · Pablo Henrique

## Cadência e capacidade

Com os ajustes da revisão técnica de 14/12/2026, o backlog tem 210 pontos, 191 deles Must, para cerca de 163 pontos de capacidade em 19 sprints semanais (04/01 a 14/05/2027): faltam cerca de 28 pontos, cerca de 3 sprints. A escolha entre mais dedicação, uma segunda pessoa ou go-live cerca de 3 semanas depois está com o tech lead até o M1 (SAD, decisão em aberto 16).

- **Sprint:** 1 semana, de segunda a sexta. Planning na segunda, daily, review e retrospectiva na sexta — o mesmo ritmo do time.
- **Capacidade:** 1 pessoa com 50% de dedicação, cerca de 20 horas por semana.
- **Estimativa:** pontos na escala de Fibonacci (1, 2, 3, 5, 8). Item de 13 pontos ou mais é dividido antes de entrar na sprint.
- **Velocidade:** 9 pontos por sprint como referência inicial (\~2 horas por ponto). Após 3 sprints, a média real substitui essa referência e o roadmap é recalculado.
- **Folga:** a semana do Carnaval (S06, 08 a 12/02) conta como meia sprint; feriados de Sexta-feira Santa (26/03) e Tiradentes (21/04) já reduzem S12 e S16.
- **Corte de escopo:** se a velocidade ficar abaixo de 8, os itens *Could* saem primeiro e depois os *Should*, sem mexer nos *Must*.

Documentos de referência: [Termo de Abertura](01-termo-de-abertura.md), [Especificação de Requisitos](02-especificacao-de-requisitos.md) e [Documento de Arquitetura](03-documento-de-arquitetura.md).

## Roadmap e releases

Seis releases levam o MVP à produção em 14/05/2027, se a decisão de capacidade mantiver a data; cada uma fecha um marco do Termo de Abertura e entrega algo demonstrável em homologação.

```mermaid
gantt
  title Seis releases levam o MVP à produção em 14/05/2027
  dateFormat YYYY-MM-DD
  axisFormat %d/%m
  section Releases
  R0 · Fundação                  :r0, 2027-01-04, 2027-02-05
  R1 · Autenticação              :r1, 2027-01-18, 2027-02-19
  R2 · Projetos, tokens e fila   :r2, 2027-02-22, 2027-03-19
  R3 · Envio ponta a ponta       :r3, 2027-03-22, 2027-04-16
  R4 · Piloto                    :r4, 2027-04-19, 2027-04-30
  R5 · Go-live                   :crit, r5, 2027-05-03, 2027-05-14
  section Depois do go-live
  Acompanhamento                 :acomp, 2027-05-17, 2027-06-11
  Início da v2                   :milestone, v2, 2027-06-14, 0d
```

| Release | Sprints | Itens | Pontos (Must / total) | Entrega | Marco |
| --- | --- | --- | --- | --- | --- |
| R0 · Fundação | S01 a S05 | PB-01 a PB-07, PB-46 | 26 / 26 | Repositórios, pipeline e homologação prontos, com SMTP de teste | M1, M2 |
| R1 · Autenticação | S03 a S07 | PB-08 a PB-13, PB-42 | 32 / 32 | Cadastro com confirmação de e-mail, login, recuperação de senha e perfil em homologação | M3 |
| R2 · Projetos, tokens e fila | S08 a S11 | PB-14 a PB-19, PB-21, PB-41, PB-43, PB-44 | 49 / 52 | Projeto aprovado com token, tópicos configurados e papéis administrados | M4 |
| R3 · Envio ponta a ponta | S12 a S15 | PB-22 a PB-28, PB-39, PB-40, PB-47, PB-49 | 49 / 52 | E-mail enviado pela API, com status no portal e pausa com o SMTP fora do ar | M5 |
| R4 · Piloto | S16 e S17 | PB-29 a PB-35, PB-45, PB-50, PB-51 | 24 / 37 | Sistema piloto integrado em homologação | M6 |
| R5 · Go-live | S18 e S19 | PB-36 a PB-38, PB-48 | 11 / 11 | MVP em produção com aceite formal, runbook e plantão | M7 |

R0 e R1 se sobrepõem de propósito: enquanto os chamados de infraestrutura andam, o desenvolvimento da autenticação começa localmente.

Os *Must* de R2 (49 pontos) e de R3 (49 pontos) não cabem em 4 sprints de 9 pontos. Sem mais capacidade, os *Should* de cada release vão para as semanas de acompanhamento e os *Must* que sobrarem empurram o go-live. A recuperação de token pela tela pública (US-10, antigo PB-20) saiu do MVP.

## Backlog priorizado

São 50 itens e 210 pontos, ordenados por dependência e valor: os 191 pontos *Must* cobrem o critério geral de aceite e todos os critérios de aceite dos marcos, e os 19 pontos *Should* são a folga do cronograma.

A prioridade segue MoSCoW, e a ordem das tabelas é a ordem de execução. Os pontos são a primeira estimativa e devem ser revistos na planning de cada release.

**Releases R0 a R2**

| # | ID | Item | Épico | Prioridade | Pts | Release | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | PB-01 | Validar ADRs e arquitetura com o tech lead | Fundação | Must | 2 | R0 | A fazer |
| 2 | PB-02 | Abrir chamados de infraestrutura (OpenShift, as duas VMs do Kafka com a de produção pronta até abril, Vault, Redis, PostgreSQL com a versão oferecida, DNS, SMTP, pipelines dos repositórios com a publicação do `@frevo/common`) | Fundação | Must | 2 | R0 | A fazer |
| 3 | PB-03 | Criar os repositórios do back-end no subgrupo frevo do GitLab (Node.js e TypeScript), com o pacote comum pronto para publicar (ADR-02); o pipeline é da Infraestrutura | Fundação | Must | 5 | R0 | A fazer |
| 4 | PB-04 | Escrever o contrato OpenAPI da API de Envio | Fundação | Must | 3 | R0 | A fazer |
| 5 | PB-05 | Ajustar o boilerplate do front (nginx não-root, configuração em runtime); o pipeline é da Infraestrutura | Fundação | Must | 3 | R0 | A fazer |
| 6 | PB-06 | Criar o esquema inicial do banco (primeira migração Prisma) | Fundação | Must | 3 | R0 | A fazer |
| 7 | PB-07 | Configurar manifestos e Argo CD em homologação, com os usuários de banco por serviço e suas permissões (SAD, Segurança) | Fundação | Must | 5 | R0 | A fazer |
| 8 | PB-46 | SMTP de teste (Mailpit) em homologação e tokens frv\_test\_ (RNF-22) | Fundação | Must | 3 | R0 | A fazer |
| 9 | PB-08 | Layout da área logada, rotas protegidas e cliente da API | Autenticação | Must | 3 | R1 | A fazer |
| 10 | PB-09 | US-01 Criar conta | Autenticação | Must | 5 | R1 | A fazer |
| 11 | PB-42 | Confirmação de e-mail e domínios autorizados no cadastro (RN-28) | Autenticação | Must | 3 | R1 | A fazer |
| 12 | PB-10 | US-02 Entrar e sair, com bloqueio por tentativas | Autenticação | Must | 5 | R1 | A fazer |
| 13 | PB-11 | US-03 Recuperar senha | Autenticação | Must | 5 | R1 | A fazer |
| 14 | PB-12 | US-04 Editar perfil e senha | Autenticação | Must | 3 | R1 | A fazer |
| 15 | PB-13 | Prototipar as 10 telas novas (Especificação, Protótipos) | Projetos e tokens | Must | 8 | R1 | A fazer |
| 16 | PB-14 | US-05 Cadastrar projeto com perfil de fila | Projetos e tokens | Must | 8 | R2 | A fazer |
| 17 | PB-15 | US-06 Aprovar ou recusar solicitação | Projetos e tokens | Must | 5 | R2 | A fazer |
| 18 | PB-43 | US-15 Administrar usuários e papéis, com o job de implantação inicial (primeiro administrador e frevo-interno) | Administração | Must | 8 | R2 | A fazer |
| 19 | PB-16 | UC-03 Provisionar tópico e cota | Projetos e tokens | Must | 8 | R2 | A fazer |
| 20 | PB-41 | Tópico de retentativa e assinatura dos tópicos pelo worker (ADR-12) | Projetos e tokens | Must | 3 | R2 | A fazer |
| 21 | PB-17 | US-07 Receber Client ID e primeiro token | Projetos e tokens | Must | 5 | R2 | A fazer |
| 22 | PB-18 | US-08 Gerar novo token (manter 24h ou revogar) | Projetos e tokens | Must | 5 | R2 | A fazer |
| 23 | PB-19 | US-09 Revogar token | Projetos e tokens | Must | 2 | R2 | A fazer |
| 24 | PB-21 | US-11 Alterar a configuração da fila com histórico | Projetos e tokens | Must | 5 | R2 | A fazer |
| 25 | PB-44 | US-16 Gerenciar membros do projeto | Administração | Should | 3 | R2 | A fazer |

**Releases R3 a R5**

| # | ID | Item | Épico | Prioridade | Pts | Release | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 26 | PB-22 | UC-01 API de Envio: token, validação, publicação e consulta de status (RF-30) | Envio | Must | 8 | R3 | A fazer |
| 27 | PB-23 | Cota e idempotência na API de Envio (PENDING e DONE, ADR-06) | Envio | Must | 5 | R3 | A fazer |
| 28 | PB-39 | Consumidor de status (consumer group frevo-status) | Envio | Must | 3 | R3 | A fazer |
| 29 | PB-24 | UC-02 Worker: consumo, envio SMTP e status | Envio | Must | 8 | R3 | A fazer |
| 30 | PB-40 | Pausa do consumo com o SMTP fora do ar e classificação de falhas (ADR-11) | Envio | Must | 5 | R3 | A fazer |
| 31 | PB-25 | Retentativas e fila de erros | Envio | Must | 5 | R3 | A fazer |
| 32 | PB-47 | E-mails do portal pelo projeto interno (ADR-13) | Envio | Must | 2 | R3 | A fazer |
| 33 | PB-26 | US-12 Consultar mensagens e detalhe | Envio | Must | 5 | R3 | A fazer |
| 34 | PB-27 | Observabilidade: métricas, logs e alertas | Envio | Must | 5 | R3 | A fazer |
| 35 | PB-28 | US-13 Reprocessar fila de erros | Envio | Must | 3 | R3 | A fazer |
| 36 | PB-49 | Lista de supressão para falhas permanentes (RF-46) | Envio | Should | 3 | R3 | A fazer |
| 37 | PB-29 | Documentação de integração (cURL, uma linguagem, 409, 422 e 503) | Piloto | Must | 3 | R4 | A fazer |
| 38 | PB-30 | Integração do sistema piloto | Piloto | Must | 5 | R4 | A fazer |
| 39 | PB-31 | Jobs diários: retenção dos dados (ADR-10) e aviso de expiração de token (RF-47) | Piloto | Must | 5 | R4 | A fazer |
| 40 | PB-32 | RIPD com o encarregado de dados | Piloto | Must | 3 | R4 | A fazer |
| 41 | PB-34 | Teste de carga da API de Envio (p95 de 500 ms), na VM do Kafka de produção antes do go-live | Piloto | Must | 3 | R4 | A fazer |
| 42 | PB-35 | US-14 Painel de envios | Piloto | Must | 5 | R4 | A fazer |
| 43 | PB-33 | Localizar e remover dados por destinatário (RF-45) | Piloto | Should | 3 | R4 | A fazer |
| 44 | PB-45 | US-17 Consultar a auditoria | Administração | Should | 3 | R4 | A fazer |
| 45 | PB-50 | Excluir a própria conta (RF-44) | Administração | Should | 2 | R4 | A fazer |
| 46 | PB-36 | Ambiente de produção e promoção pelo Argo CD | Go-live | Must | 3 | R5 | A fazer |
| 47 | PB-37 | Revisão de segurança (cabeçalhos, varreduras, ASVS) | Go-live | Must | 3 | R5 | A fazer |
| 48 | PB-48 | Runbook, destino dos alertas e teste de restauração do backup | Go-live | Must | 3 | R5 | A fazer |
| 49 | PB-38 | Testes de fumaça e aceite formal | Go-live | Must | 2 | R5 | A fazer |
| 50 | PB-51 | US-18 Renovar o acesso do projeto com aprovação (pronto antes da primeira expiração, cerca de 6 meses após o piloto) | Projetos e tokens | Should | 5 | R4 | A fazer |

**Fora do MVP (v2):** WhatsApp, Telegram e SMS; templates visuais e confirmação de leitura; filas por prioridade; SDKs oficiais; recuperação de token pela tela pública (US-10, antigo PB-20); anexos; múltiplos destinatários por mensagem; bounce assíncrono; webhooks de status.

## Definição de Pronto para Iniciar (DoR)

Um item só entra na sprint quando todos os pontos abaixo estão atendidos; o que faltar volta para refinamento.

- [ ] História escrita no formato "Como… quero… para…" ou caso de uso com fluxos alternativos, referenciando o RF da Especificação de Requisitos.
- [ ] Critérios de aceite no formato Dado / Quando / Então, com os CA correspondentes.
- [ ] Regras de negócio (RN) identificadas.
- [ ] Tela prototipada no Figma e linkada, quando houver interface.
- [ ] Contrato da API definido (rota, payload e erros) quando o item envolve back-end.
- [ ] Dependências resolvidas ou com data: chamados de infraestrutura, itens anteriores do backlog, decisões em aberto.
- [ ] Estimado em até 8 pontos; acima disso, dividido.
- [ ] Entendido por quem vai desenvolver e pelo QA, sem dúvida aberta.

## Definição de Pronto (DoD)

Um item só vai para "Feito" com a lista do item completa; uma release só é entregue com a lista da release completa.

**Item do backlog**

- [ ] Código revisado e aprovado em merge request por outra pessoa do time (ou pelo tech lead).
- [ ] Critérios de aceite atendidos e demonstrados na review de sexta.
- [ ] Back-end: lint, typecheck e testes unitários e de integração (Vitest) passando no pipeline; cobertura do código novo de pelo menos 80%.
- [ ] Front: lint, typecheck e testes (Vitest + Testing Library) passando; telas conferidas em 375, 768 e 1440 px.
- [ ] Acessibilidade básica: labels, navegação por teclado e contraste mínimo de 4,5:1.
- [ ] Nenhuma vulnerabilidade alta ou crítica nas varreduras de dependências e de imagem.
- [ ] Nenhum segredo no código; novas configurações sensíveis cadastradas no Vault.
- [ ] Contrato OpenAPI e migrações Prisma atualizados, quando aplicável.
- [ ] Logs sem dados pessoais não mascarados; métricas e alertas novos registrados, quando aplicável.
- [ ] Implantado em homologação pelo Argo CD e validado lá.
- [ ] Documentação atualizada: Especificação de Requisitos, SAD ou guia de integração, se o item mudou algum deles.
- [ ] Migrações Prisma compatíveis com a versão anterior do código (expand/contract), para que o rollback funcione.
- [ ] Nos itens PB-23, PB-24 e PB-40: teste de falha no pipeline (Testcontainers com Toxiproxy) que derruba o Kafka e o SMTP e verifica o CA-19 e o CA-25.

**Release**

- [ ] Todos os itens *Must* da release em "Feito".
- [ ] Critérios de aceite do marco correspondente (Termo de Abertura) verificados em homologação.
- [ ] Teste de regressão dos fluxos das releases anteriores.
- [ ] Notas da release publicadas (o que entrou, o que ficou para depois).
- [ ] Aceite do tech lead registrado na review.
- [ ] Para a R5: aceite formal do MVP, plano de rollback, runbook, plantão definido, teste de restauração do backup e monitoramento ativo em produção.
