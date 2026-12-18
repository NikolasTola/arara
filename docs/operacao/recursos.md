# Recursos de infraestrutura

> Atualizado em 17/12/2026 · SaaS de gestão para lojas de aluguel de vestidos
> Versão do documento: 1.0.0

Inventário de todos os recursos de nuvem do projeto: o que é, onde fica, por que existe e se já foi criado. Todo recurso criado, alterado ou removido em qualquer provedor entra aqui, no mesmo PR ou commit em que a mudança acontece. Valores secretos (senhas, tokens, chaves) nunca entram neste documento.

O ID da conta AWS aparece como `<ID_DA_CONTA>`. Ele não é um segredo, mas fica fora do repositório. Para consultar: `aws sts get-caller-identity --profile arara`.

## Sumário

1. [Visão geral](#1-visão-geral)
2. [AWS](#2-aws)
3. [Neon](#3-neon)
4. [Cloudflare](#4-cloudflare)
5. [Sentry](#5-sentry)
6. [GitHub](#6-github)
7. [Pendências de segurança](#7-pendências-de-segurança)
8. [Histórico de mudanças](#8-histórico-de-mudanças)

---

## 1. Visão geral

| Provedor | Recurso | Para que serve | Status |
| --- | --- | --- | --- |
| AWS | Conta e usuário `arara-admin` | Administração do dia a dia | Criado |
| AWS | Orçamentos `gasto-zero` e `gasto-mensal` | Alerta de qualquer cobrança (RNF-28) | Criado |
| AWS | Pilha `CDKToolkit` (bootstrap do CDK) | Base para o CDK fazer deploy | Criado em 17/12/2026 |
| AWS | Provedor OIDC do GitHub | Deixa a AWS confiar em tokens do GitHub Actions | Criado em 17/12/2026 |
| AWS | Função `arara-github-deploy` | Deploy pelo GitHub Actions sem chaves | Criado em 17/12/2026 |
| AWS | Parâmetros `/arara/producao/*` | Segredos da API | Pendente (DEV-009) |
| AWS | Pilha `AraraApi` (Lambda, Function URL, logs) | A API em produção | Pendente (DEV-011) |
| Neon | Projeto em `us-east-1` | Banco PostgreSQL | Pendente (DEV-009) |
| Cloudflare | Buckets R2 `arara-fotos` e `arara-backups` | Fotos e backups do banco | Pendente (DEV-009) |
| Cloudflare | Projeto do Pages | Frontend e proxy `/api` | Pendente (DEV-012) |
| Sentry | Projetos `arara-api` e `arara-web` | Erros do backend e do frontend | Pendente (DEV-009) |
| GitHub | Variáveis e segredos do Actions | Configuração do CI e do deploy | Pendente (DEV-009) |

---

## 2. AWS

Todos os recursos ficam na Virgínia do Norte (`us-east-1`), junto do banco no Neon (ADR-016, R-08). Os recursos de IAM são globais. Os recursos criados à mão ou pela CLI levam a tag `projeto=arara`.

### 2.1 Conta e acesso

| Recurso | Detalhes | Motivo |
| --- | --- | --- |
| Conta AWS | Plano gratuito, com créditos de boas-vindas | Hospedar a API (ADR-016). Precisa ir para o plano pago antes de completar 6 meses, ou será fechada (`custos.md`, seção 4). |
| Usuário IAM `arara-admin` | Políticas `AdministratorAccess` e `IAMUserChangePassword`. Sem chaves de acesso. | Uso diário no console e na CLI, sem usar o usuário raiz. Na CLI, o acesso é pelo `aws login`, que gera credenciais temporárias no perfil `arara`. |

Acesso pela CLI nesta máquina:

```bash
aws login --profile arara      # abre o navegador; credenciais temporárias
aws sts get-caller-identity --profile arara
```

O CDK não lê o perfil do `aws login` diretamente. Antes de um comando do CDK local, exporte as credenciais:

```bash
eval "$(aws configure export-credentials --profile arara --format env)"
```

### 2.2 Orçamentos (AWS Budgets)

| Orçamento | Limite | Alertas | Motivo |
| --- | --- | --- | --- |
| `gasto-zero` | US$ 1 por mês | Gasto real acima de US$ 0,01 | Avisar de qualquer cobrança real (RNF-28, ADR-008). |
| `gasto-mensal` | US$ 5 por mês | Gasto real acima de 85% e de 100%; previsão acima de 100% | Segunda camada: avisa se a conta caminha para um gasto fora do esperado (custo estimado: R$ 0,03/mês na AWS). |

### 2.3 Bootstrap do CDK — pilha `CDKToolkit`

Criada em 17/12/2026 com `cdk bootstrap aws://<ID_DA_CONTA>/us-east-1 --tags projeto=arara` (versão 34 do bootstrap, qualificador padrão `hnb659fds`).

**Motivo:** o AWS CDK (ADR-016) precisa de um bucket para enviar o pacote do Lambda e de funções IAM com permissões separadas para cada fase do deploy. O bootstrap cria isso uma vez por conta e região. Sem ele, `cdk deploy` não funciona.

| Recurso | Nome | Para que serve |
| --- | --- | --- |
| Bucket S3 | `cdk-hnb659fds-assets-<ID_DA_CONTA>-us-east-1` | Guarda os pacotes de deploy (o `.zip` do Lambda). É o único item com custo na AWS, cerca de R$ 0,03/mês (`custos.md`). Os pacotes antigos devem ser limpos (DEV-011). |
| Política do bucket | — | Exige conexão segura (HTTPS) no acesso ao bucket. |
| Repositório ECR | `cdk-hnb659fds-container-assets-<ID_DA_CONTA>-us-east-1` | Imagens Docker do CDK. **Não é usado**: a API é empacotada com esbuild, não em container. Vazio, não gera custo. Faz parte do bootstrap padrão. |
| Função IAM | `cdk-hnb659fds-deploy-role-…` | Assumida pelo CDK para iniciar o deploy no CloudFormation. |
| Função IAM | `cdk-hnb659fds-file-publishing-role-…` | Assumida pelo CDK para enviar arquivos ao bucket. |
| Função IAM | `cdk-hnb659fds-image-publishing-role-…` | Envio de imagens ao ECR. Não usada. |
| Função IAM | `cdk-hnb659fds-lookup-role-…` | Consultas de leitura à conta durante o `cdk synth`. |
| Função IAM | `cdk-hnb659fds-cfn-exec-role-…` | Usada pelo CloudFormation para criar os recursos de fato. Tem `AdministratorAccess` (padrão do bootstrap). Só o CloudFormation pode assumi-la. |
| Parâmetro SSM | `/cdk-bootstrap/hnb659fds/version` | Versão do bootstrap, conferida pelo CDK a cada deploy. |

As funções do bootstrap só podem ser assumidas por identidades da própria conta. Nenhuma outra conta foi autorizada.

### 2.4 Deploy pelo GitHub Actions (OIDC)

Criados em 17/12/2026 pela CLI.

**Motivo:** o deploy automático (ADR-015, ADR-016, DEV-011) precisa de acesso à AWS. Com OIDC, o GitHub Actions troca um token assinado por credenciais temporárias de cerca de 1 hora, sem nenhuma chave da AWS guardada no GitHub. Não há chave para vazar nem para trocar periodicamente.

| Recurso | Nome / ARN | Configuração |
| --- | --- | --- |
| Provedor de identidade OIDC | `arn:aws:iam::<ID_DA_CONTA>:oidc-provider/token.actions.githubusercontent.com` | Público (audiência): `sts.amazonaws.com`. Só registra o GitHub como emissor confiável. Sozinho, não dá acesso a nada. |
| Função IAM | `arn:aws:iam::<ID_DA_CONTA>:role/arara-github-deploy` | Sessão máxima de 1 hora. Política de confiança e permissões abaixo. |

**Política de confiança (quem pode assumir a função):** só workflows do repositório `NikolasTola/arara` rodando na branch `main`. PRs de outras branches e forks são recusados.

```json
{
  "Effect": "Allow",
  "Principal": { "Federated": "arn:aws:iam::<ID_DA_CONTA>:oidc-provider/token.actions.githubusercontent.com" },
  "Action": "sts:AssumeRoleWithWebIdentity",
  "Condition": {
    "StringEquals": {
      "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
      "token.actions.githubusercontent.com:sub": "repo:NikolasTola/arara:ref:refs/heads/main"
    }
  }
}
```

**Política de permissões (em linha, `assumir-funcoes-cdk`):** a função não mexe em nenhum recurso diretamente. Ela só pode assumir as funções do bootstrap do CDK (seção 2.3), que fazem o deploy.

```json
{
  "Effect": "Allow",
  "Action": "sts:AssumeRole",
  "Resource": "arn:aws:iam::<ID_DA_CONTA>:role/cdk-hnb659fds-*"
}
```

**Uso no GitHub:** o ARN da função vai na variável do Actions `AWS_DEPLOY_ROLE_ARN`. O job de deploy precisa de `permissions: id-token: write`.

**Se o repositório mudar de nome ou de dono,** o valor do `sub` precisa ser atualizado, ou o deploy passa a ser recusado.

### 2.5 Recursos ainda não criados

| Recurso | Quando | Motivo |
| --- | --- | --- |
| Parâmetros `SecureString` em `/arara/producao/*` (Parameter Store, chave `alias/aws/ssm`) | DEV-009, depois do R2 e do Sentry; o `DATABASE_URL` na DEV-018 | Segredos lidos pelo Lambda na inicialização (ADR-016). Nível padrão, sem custo. |
| Pilha `AraraApi`: função Lambda (Node.js 22, arm64, 512 MB, 30 s), Function URL com autenticação `NONE`, grupo de logs com retenção de 30 dias, função IAM de execução | DEV-011, pelo CDK | A API em produção (ADR-016). |

---

## 3. Neon

| Recurso | Configuração | Motivo | Status |
| --- | --- | --- | --- |
| Projeto do Neon | Região AWS US East (N. Virginia), `us-east-1`; tamanho máximo de 0,25 CU | Banco PostgreSQL (ADR-005), na mesma região da API (ADR-016). | Pendente |

## 4. Cloudflare

| Recurso | Configuração | Motivo | Status |
| --- | --- | --- | --- |
| Bucket R2 `arara-fotos` | CORS liberado para o endereço do site; token de acesso próprio | Fotos dos itens, com saída gratuita (ADR-007). | Pendente |
| Bucket R2 `arara-backups` | Regra que apaga arquivos com mais de 30 dias; token de acesso próprio | Backup diário do banco (ADR-015). | Pendente |
| Projeto do Cloudflare Pages | Variáveis `API_URL` e `SEGREDO_PROXY`; prévias de PR desativadas | Frontend (ADR-004) e proxy `/api` até a Function URL (ADR-016). | Pendente (DEV-012) |

## 5. Sentry

| Recurso | Motivo | Status |
| --- | --- | --- |
| Projeto `arara-api` | Erros do backend (ADR-015). | Pendente |
| Projeto `arara-web` | Erros do frontend (ADR-015). | Pendente |

## 6. GitHub

| Recurso | Motivo | Status |
| --- | --- | --- |
| Variável `AWS_DEPLOY_ROLE_ARN` | ARN da função `arara-github-deploy` (seção 2.4). | Pendente |
| Segredo `DATABASE_URL_OWNER` | Migrations e backup no Neon. | Pendente |
| Demais variáveis e segredos do Actions | A lista completa será definida em `docs/operacao/variaveis.md` (DEV-011). | Pendente |

---

## 7. Pendências de segurança

Encontradas na verificação de 17/12/2026:

- [ ] **Ativar o MFA no usuário raiz.** A conta está sem MFA no raiz.
- [ ] **Ativar o MFA no usuário `arara-admin`.** Ele tem `AdministratorAccess` e está sem MFA.

---

## 8. Histórico de mudanças

| Data | Mudança | Responsável |
| --- | --- | --- |
| Antes de 17/12/2026 | Conta AWS, usuário `arara-admin` e orçamentos `gasto-zero` e `gasto-mensal` | Humano, pelo console |
| 17/12/2026 | Bootstrap do CDK em `us-east-1` (pilha `CDKToolkit`) | IA, pela CLI com o perfil `arara` |
| 17/12/2026 | Provedor OIDC do GitHub e função `arara-github-deploy` com a política `assumir-funcoes-cdk` | IA, pela CLI com o perfil `arara` |
