# Design

## Context

- O modelo de dados está no `docs/03` (desenho e regras) e no `docs/02` (lista de campos). O `frevo-common` tem só os status da mensagem.
- O prazo de retenção e a versão do PostgreSQL da ATI não estão definidos.
- Testei em uma cópia fora do projeto, com Node 26.15, Prisma 7.10.1 e PostgreSQL 17: as 13 tabelas, as restrições, a detecção de divergência, a instalação do zero e o pacote usado por um serviço isolado funcionaram.

## Goals / Non-Goals

**Goals:**
- Uma única fonte do esquema, com tipos para os três serviços.
- Regras simples e permanentes garantidas no banco.
- Não travar decisões em aberto: o que ainda pode mudar deve mudar com uma migração compatível.

**Non-Goals:**
- Repositórios, consultas prontas ou camada de acesso: nascem com a história que precisar.
- Validar no banco as faixas da fila (RN-13 a RN-18), que são da aplicação (RF-21) e ainda podem mudar.

## Decisions

### 1. Tabelas em português, código em inglês
As tabelas e colunas usam os nomes dos documentos. No TypeScript, os modelos ficam em inglês (`User.passwordHash` para `usuario.senha_hash`), como no restante do código, ligados por `@map`. Os valores continuam em português, sem acento: `pendente`, `com_erro`. **Alternativa:** português também no código; misturaria os idiomas em cada consulta.

| Tabela | Modelo | Tabela | Modelo |
| --- | --- | --- | --- |
| `usuario` | `User` | `config_fila_historico` | `QueueConfigHistory` |
| `verificacao_usuario` | `UserVerification` | `mensagem` | `Message` |
| `projeto` | `Project` | `mensagem_status` | `MessageStatusEntry` |
| `projeto_membro` | `ProjectMember` | `supressao` | `Suppression` |
| `solicitacao` | `Request` | `envio_diario` | `DailyCount` |
| `token` | `Token` | `auditoria` | `AuditEntry` |
| `config_fila` | `QueueConfig` | | |

### 2. Listas de valores com `CHECK`
Segue a regra do `docs/03`, estendida de dois campos para todos os que têm lista fechada:

| Campo | Valores |
| --- | --- |
| `usuario.papel` | `usuario`, `aprovador`, `gestor`, `administrador` |
| `verificacao_usuario.tipo` | `confirmar_email`, `redefinir_senha` |
| `projeto.status` | `pendente`, `ativo`, `recusado`, `desativado` |
| `projeto_membro.papel_no_projeto` | `responsavel`, `membro` |
| `solicitacao.tipo` | `acesso`, `configuracao`, `renovacao` |
| `solicitacao.status` | `pendente`, `aprovada`, `recusada` |
| `token.status` | `ativo`, `revogado` |
| `config_fila.status` | `pendente`, `aplicada`, `com_erro`, `pendente_capacidade` |
| `mensagem.status`, `mensagem_status.status` | `recebida`, `enviada`, `falhou` |

"Expirado" não é status do token: sai da data `expira_em`, sem depender de um job para virar. Perfil, vazão e canal ficam sem `CHECK`, porque são as listas com mais chance de crescer.

O `CHECK` é escrito à mão no SQL. O Prisma não o enxerga, então um teste confere cada lista.

### 3. E-mails em minúsculas
`usuario.email`, `mensagem.destinatario` e `supressao.email` só aceitam minúsculas; quem grava converte antes. Assim o índice único vale para qualquer grafia, e a supressão e a busca por destinatário não perdem registros. O e-mail é enviado com o endereço original, que segue no Kafka. **Alternativas:** tipo `citext`, uma extensão que a ATI precisaria liberar; índice sobre `lower()`, que o Prisma não descreve.

### 4. Dados pessoais da mensagem podem ser nulos
Destinatário, assunto e `metadata` são opcionais no banco, embora obrigatórios na criação da mensagem (exceto `metadata`). A limpeza e a remoção por destinatário gravam nulo. Com isso, 90 dias ou outro prazo é só configuração do job (PB-31).

### 5. Datas da mensagem sem valor automático
`mensagem.criada_em` e `mensagem_status.registrado_em` são informadas por quem grava. O consumidor pode gravar minutos depois do aceite, e uma data automática esconderia isso. O `messageId` também vem da API de Envio. Nas outras tabelas, data e UUID v7 são automáticos.

### 6. Exclusão restrita
As ligações recusam excluir o registro pai. As exceções são `verificacao_usuario`, que sai com o usuário, e `mensagem_status`, que sai com a mensagem. A exclusão de conta (RF-44) tira os dados pessoais e mantém a linha do usuário, ou muda a regra com uma migração compatível; o PB-50 decide.

### 7. Cliente gerado, fora do Git
O Prisma gera o cliente em TypeScript em `src/db/generated`, e o `prepare` o recria a cada `npm install`, sem precisar de banco. Ele vai compilado no pacote. A entrada `@frevo/common/db` exporta `PrismaClient`, `Prisma` e `createDatabase(url)`. A URL é recebida por parâmetro, porque em produção vem de um arquivo do Vault. O código gerado fica fora do lint e da cobertura.

### 8. Testes com Testcontainers
Os testes sobem um PostgreSQL, aplicam as migrações e conferem as garantias da spec; levam cerca de 8 segundos. Outro teste compara migrações e esquema com `prisma migrate diff --exit-code`. **Alternativa:** usar o banco do `compose.yaml`; mais rápido, mas mistura os testes com os dados de quem desenvolve.

### 9. Prisma 7.10.1, com uma dependência corrigida
Versão exata, porque `latest` já aponta para a 8 em teste. A linha de comando traz `effect` 3.20.0, com falha de severidade alta, e a definição de pronto não aceita. `overrides` para `^3.22.1` resolve, e migração e geração continuaram funcionando. Ele precisa estar no `package.json` da raiz e no do `frevo-common`, porque o npm só lê o da pasta em que instala. A falha não chega aos serviços, que recebem só o cliente.

### 10. PostgreSQL 17 no desenvolvimento
`postgres:17-alpine`, no `compose.yaml` e nos testes, com a versão em um lugar por arquivo. O esquema não usa nada exclusivo dela: o UUID v7 é gerado pelo Prisma, e não pelo banco.

## Risks / Trade-offs

- [A versão do PostgreSQL da ATI ser mais antiga] → Nada no esquema depende da 17; ao saber a versão, troca-se a imagem e os testes confirmam.
- [Runner sem Docker] → Já é a decisão 3 do `docs/03`; a alternativa prevista é um PostgreSQL do próprio pipeline, e os testes aceitam a URL de um banco pronto por variável de ambiente.
- [Serviço esquecer de converter o e-mail para minúsculas] → O banco recusa, e o erro aparece no primeiro teste em vez de virar conta duplicada.
- [O encarregado pedir para não guardar o assunto] → Basta parar de gravar; a coluna já aceita nulo.
- [Alteração de configuração pendente sem lugar para os valores pedidos] → `config_fila` guarda uma configuração por projeto, e o RF-24 precisa manter a atual enquanto a nova espera aprovação. O PB-21 acrescenta o campo, em migração compatível.
- [Docker desligado faz o `check` falhar] → O README explica, e a mensagem do Testcontainers aponta a causa.

## Migration Plan

Primeira migração, em banco vazio: nada a converter e nenhum serviço em uso. Para desfazer, recria-se o banco local.

## Open Questions

- Qual versão do PostgreSQL a ATI oferece? Entra nos chamados do PB-02.
- O prazo de retenção e o tratamento do assunto (decisão 9) continuam com o encarregado de dados. Não mudam este esquema.
