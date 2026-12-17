# Backlog de desenvolvimento — v1

> Atualizado em 17/12/2026 · Público: a IA que vai desenvolver o sistema, e quem revisa o trabalho dela.
> Versão do documento: 2.1.0 · Infraestrutura: AWS Lambda e Neon na Virgínia do Norte, `us-east-1` (ADR-016)

Este backlog leva o projeto do repositório vazio até a v1 em uso na loja piloto. As tarefas estão **em ordem de execução**, da mais prioritária para a menos prioritária. Cada uma tem dependências, referências aos documentos do projeto e critérios de aceite verificáveis.

---

## Sumário

1. [Como usar este backlog](#1-como-usar-este-backlog)
2. [Documentos de referência](#2-documentos-de-referência)
3. [Decisões que este backlog assume](#3-decisões-que-este-backlog-assume)
4. [Convenções de implementação](#4-convenções-de-implementação)
5. [Matriz de permissões](#5-matriz-de-permissões)
6. [Índice das tarefas](#6-índice-das-tarefas)
7. [Tarefas](#7-tarefas)

---

## 1. Como usar este backlog

Regras para a IA que executa as tarefas:

1. **Siga a ordem.** Só comece uma tarefa quando todas as tarefas listadas em "Depende de" estiverem concluídas.
2. **Uma tarefa por branch e por pull request.** Nome da branch: `dev-NNN-descricao-curta`. O título do PR começa com o ID (ex.: `DEV-021 · Login com e-mail e senha`).
3. **Leia as referências antes de codar.** Requisitos (RF/RNF), histórias (US), casos de uso (UC), ADRs e telas citadas na tarefa são a especificação. Em caso de conflito, a ordem de precedência é: ADR mais recente > este backlog > histórias > requisitos > modelo de dados > protótipo.
4. **Não amplie o escopo.** Implemente só o que a tarefa pede. Ideias extras viram uma nota no PR, não código.
5. **Tarefas marcadas como Humano** exigem acesso a contas, cartão ou decisões de negócio. A IA prepara o que puder (scripts, instruções, arquivos de configuração) e para, listando o que o humano precisa fazer.
6. **Se algo estiver ambíguo**, escolha a opção mais simples que atenda aos critérios de aceite, registre a escolha na descrição do PR e, se for uma decisão de arquitetura, crie um ADR novo em `docs/ADRs/`.
7. **Ao concluir**, marque a caixa da tarefa neste arquivo no mesmo PR.

**Definição de pronto** (vale para toda tarefa de código):

- Todos os critérios de aceite da tarefa atendidos.
- Lint, verificação de tipos e testes passando no CI.
- Testes automatizados novos para toda regra de negócio implementada.
- Nenhum segredo no código; variáveis novas documentadas em `.env.example`.
- Telas conferidas em 360 px de largura.
- Documentação em `docs/` atualizada quando a tarefa muda algo descrito lá.

---

## 2. Documentos de referência

Todos já estão na pasta `docs/` do repositório. Em `docs/operacao/` existe só o tutorial de configuração das plataformas; os outros arquivos dessa pasta são criados pelas tarefas de deploy, backup e documentação.

| Arquivo | Conteúdo |
| --- | --- |
| `docs/ideacao/requisitos.md` | Requisitos funcionais (RF), não funcionais (RNF) e restrições (R) da v1 |
| `docs/ideacao/requisitos-proximas-versoes.md` | Requisitos da v2, da v3 e da evolução do SaaS (fora do escopo deste backlog) |
| `docs/ideacao/historias-de-usuario.md` | Histórias de usuário (US) com critérios de aceite |
| `docs/ideacao/casos-de-uso.md` | Atores e casos de uso (UC) |
| `docs/ideacao/modelo-de-dados.md` | Tabelas, campos, regras e índices |
| `docs/ideacao/custos.md` | Limites gratuitos e custos de cada serviço |
| `docs/ADRs/` | Decisões de arquitetura ADR-001 a ADR-016. O ADR-016 substitui o ADR-006 |
| `docs/operacao/configuracao-plataformas.md` | Tutorial que o humano segue para criar as contas e os recursos (DEV-009) |
| `docs/prototipos/v1/telas/` | Wireframes das telas 01 a 22 (PNG, nomeados pelo número da tela) |
| `docs/prototipos/v1/00-visao-geral.png` | Todas as telas numa imagem só |

Os documentos de `docs/ideacao/` estão na versão 1.1.0, já alinhados aos perfis `admin` e `atendente` (ADR-010), ao fluxo de senhas (ADR-011) e à API no AWS Lambda (ADR-016).

---

## 3. Decisões que este backlog assume

Pontos que estavam em aberto nos documentos. O backlog segue a opção abaixo; se o dono do produto decidir diferente, ajuste as tarefas citadas.

| Ponto em aberto | Opção assumida | Tarefas afetadas |
| --- | --- | --- |
| Administração da plataforma (R-12) | Linha de comando (CLI) na v1; painel web é desejável | DEV-025, DEV-049, DEV-050 |
| Domínio próprio | Não é necessário na v1. O sistema funciona no endereço `*.pages.dev`, e o domínio entra quando o dono do produto registrar | DEV-012, DEV-052, DEV-058 |

Os pontos sobre senhas, compartilhamento pelo atendente e região, que estavam aqui, já foram decididos nos ADR-010, ADR-011 e ADR-016.

Escolhas de implementação que ainda não têm ADR (a tarefa DEV-002 registra como ADR-017). As escolhas de infraestrutura (Lambda, adaptador, esbuild, CDK, proxy e segredos) já estão no ADR-016.

| Tema | Escolha |
| --- | --- |
| Gerenciador de pacotes e monorepo | pnpm workspaces |
| Runtime | Node.js 22 LTS, local e no Lambda (`nodejs22.x`, arm64) |
| ORM e migrations | Drizzle ORM + drizzle-kit; SQL manual para RLS, funções e triggers |
| Validação | Zod, com esquemas compartilhados em `packages/shared` |
| Autenticação | Better Auth (ADR-009), mapeado para a tabela `usuarios` |
| Frontend | React + Vite + React Router + TanStack Query + React Hook Form |
| Estilo | Tailwind CSS, visual simples seguindo os wireframes |
| Testes | Vitest (unidade e integração) e Playwright (ponta a ponta) |
| Logs | pino, em JSON |
| Armazenamento de fotos | `@aws-sdk/client-s3` e `@aws-sdk/s3-request-presigner` apontando para o R2 |
| Planilha | `exceljs` para ler `.xlsx` e gerar o modelo |
| Identificadores | UUID v7 gerado na aplicação (biblioteca `uuidv7`) |

---

## 4. Convenções de implementação

**Estrutura do repositório:**

```
/
├── apps/
│   ├── api/          # NestJS (ADR-003)
│   └── web/          # React + Vite (ADR-004); functions/ tem o proxy /api do Cloudflare Pages
├── packages/
│   └── shared/       # esquemas Zod, tipos e constantes compartilhados
├── infra/            # AWS CDK em TypeScript: função Lambda, Function URL, logs (ADR-016)
├── db/               # migrations SQL e seeds
├── scripts/          # CLI da plataforma, backup, utilitários
├── docs/
│   ├── ADRs/         # decisões de arquitetura
│   ├── ideacao/      # requisitos, histórias, casos de uso, modelo de dados, custos
│   ├── prototipos/   # wireframes por versão (v1/telas)
│   └── operacao/     # criada pelas tarefas: contas, variáveis, deploy, backup, CLI
└── .github/workflows # CI, deploy e backup
```

**Módulos da API** (ADR-003): `acesso` (login, sessão, usuários), `plataforma` (lojas, módulos), `configuracao` (tipos, grades, categorias, etiquetas) e `catalogo` (itens, fotos, peças, busca, importação). Um módulo não acessa tabelas de outro diretamente: usa o serviço público dele.

**API HTTP:**

- Prefixo `/v1`, JSON, nomes de rotas e campos em português sem acento (`/v1/itens`, `tipoItemId`).
- O frontend chama a API sempre em `/api` no próprio endereço do site. O proxy (Pages Function em produção, servidor do Vite em desenvolvimento) remove o `/api` e encaminha para a API: `/api/v1/itens` chega como `/v1/itens`. Sem CORS (ADR-016).
- Em produção, a API recusa com 403 toda requisição sem o cabeçalho `x-arara-proxy` igual a `SEGREDO_PROXY`. O IP do cliente vem do cabeçalho `x-arara-ip`, preenchido pelo proxy.
- A API roda no Lambda: nada que precise valer entre requisições fica na memória do processo, nenhum trabalho continua depois da resposta e requisição e resposta têm no máximo 6 MB.
- Erros sempre no formato `{ "erro": { "codigo": "ITEM_TIPO_TRAVADO", "mensagem": "texto para o usuário", "detalhes": {} } }`.
- Paginação: `?pagina=1&tamanhoPagina=20`; resposta `{ itens, total, pagina, tamanhoPagina }`.
- Dinheiro em centavos (inteiro); datas em ISO 8601 UTC; a tela converte para R$ e fuso de São Paulo.
- Toda rota, exceto login e `/health`, exige sessão; toda rota de dados da loja passa pelo guarda de perfil e de módulo (DEV-024).

**Banco:** seguir `docs/ideacao/modelo-de-dados.md` e ADR-014. Toda consulta de dados da loja roda dentro de uma transação com `app.tenant_id` definido (DEV-020). A aplicação nunca usa o usuário dono do banco.

**Frontend:** mobile first (360 px), português do Brasil, seguir os wireframes em `docs/prototipos/v1/telas/`. Botões e menus de admin não aparecem para o atendente; o backend bloqueia de qualquer forma.

**Ambientes:** `local` (API como servidor HTTP comum e Postgres no Docker) e `producao` (AWS Lambda e Neon em `us-east-1`). Na v1 não há ambiente de homologação; as prévias de PR do Cloudflare Pages ficam desativadas para não acessarem dados de produção.

---

## 5. Matriz de permissões

Base do guarda de perfil (DEV-024). Definida pelo ADR-010.

| Funcionalidade | Admin | Atendente |
| --- | --- | --- |
| Entrar, sair, trocar senha no primeiro acesso | Sim | Sim |
| Ver catálogo, filtros, ficha do item, buscar por código | Sim | Sim |
| Ver fotos e compartilhar fotos | Sim | Sim |
| Ver itens e peças inativos | Sim | Não |
| Cadastrar, editar, desativar itens, fotos e peças | Sim | Não |
| Tipos de item, grades, categorias e etiquetas | Sim | Não |
| Importar planilha | Sim | Não |
| Gerenciar usuários e redefinir senhas da loja | Sim | Não |

A administração da plataforma (criar e suspender lojas, módulos, redefinir qualquer senha) não pertence a nenhum perfil de loja: é feita pela CLI, com credenciais de banco do operador.

---

## 6. Índice das tarefas

| ID | Tarefa | Responsável | Prioridade | Depende de |
| --- | --- | --- | --- | --- |
| **Fase 1 — Repositório e ambiente local** | | | | |
| DEV-001 | Criar o monorepo e as ferramentas de código | IA | Essencial | — |
| DEV-002 | Registrar o ADR-017 com as escolhas de implementação | IA | Essencial | DEV-001 |
| DEV-003 | Criar o pacote `shared` | IA | Essencial | DEV-001 |
| DEV-004 | Criar o esqueleto da API | IA | Essencial | DEV-003 |
| DEV-005 | Criar o esqueleto do frontend | IA | Essencial | DEV-003 |
| DEV-006 | Banco local e Drizzle | IA | Essencial | DEV-004 |
| DEV-007 | Estrutura de testes | IA | Essencial | DEV-005, DEV-006 |
| DEV-008 | CI no GitHub Actions | IA | Essencial | DEV-007 |
| **Fase 2 — Plataformas e deploy** | | | | |
| DEV-009 | Criar contas e recursos nas plataformas | Humano | Essencial | — |
| DEV-010 | Empacotar a API para o Lambda | IA | Essencial | DEV-004 |
| DEV-011 | Infraestrutura com CDK e deploy da API no Lambda | IA + Humano | Essencial | DEV-008, DEV-009, DEV-010 |
| DEV-012 | Deploy do frontend e do proxy `/api` no Cloudflare Pages | IA + Humano | Essencial | DEV-009, DEV-011 |
| DEV-013 | Sentry e compressão de respostas | IA | Essencial | DEV-011, DEV-012 |
| DEV-014 | Backup diário e restauração | IA + Humano | Essencial | DEV-009, DEV-011 |
| **Fase 3 — Banco de dados** | | | | |
| DEV-015 | Migrations das tabelas de acesso | IA | Essencial | DEV-006 |
| DEV-016 | Migrations das tabelas de configuração | IA | Essencial | DEV-015 |
| DEV-017 | Migrations das tabelas do catálogo | IA | Essencial | DEV-016 |
| DEV-018 | RLS, papéis do banco, função de login e busca | IA | Essencial | DEV-017 |
| DEV-019 | Teste automatizado de isolamento entre lojas | IA | Essencial | DEV-018 |
| **Fase 4 — Núcleo do backend** | | | | |
| DEV-020 | Contexto da loja em cada requisição | IA | Essencial | DEV-018 |
| DEV-021 | Login, sessão e logout | IA | Essencial | DEV-020 |
| DEV-022 | Limite de tentativas de login | IA | Essencial | DEV-021 |
| DEV-023 | Troca de senha obrigatória no primeiro acesso | IA | Essencial | DEV-021 |
| DEV-024 | Guardas de perfil e de módulo | IA | Essencial | DEV-021 |
| DEV-025 | CLI da plataforma: criar loja e redefinir senha | IA | Essencial | DEV-021 |
| **Fase 5 — Núcleo do frontend** | | | | |
| DEV-026 | Cliente da API, sessão e rotas protegidas | IA | Essencial | DEV-021 |
| DEV-027 | Tela 01 · Entrar | IA | Essencial | DEV-026 |
| DEV-028 | Tela 02 · Definir senha no primeiro acesso | IA | Essencial | DEV-023, DEV-027 |
| DEV-029 | Estrutura do app, menu e componentes base | IA | Essencial | DEV-024, DEV-027 |
| **Fase 6 — Configuração da loja** | | | | |
| DEV-030 | Tipos de item: API e tela 14 | IA | Essencial | DEV-024, DEV-029 |
| DEV-031 | Grade de tamanhos: API e tela 15 | IA | Essencial | DEV-030 |
| DEV-032 | Categorias: API e tela 16 | IA | Essencial | DEV-029 |
| DEV-033 | Etiquetas: API e tela 17 | IA | Essencial | DEV-029 |
| **Fase 7 — Catálogo** | | | | |
| DEV-034 | API de itens | IA | Essencial | DEV-031, DEV-032, DEV-033 |
| DEV-035 | Tela 08 · Cadastrar e editar item | IA | Essencial | DEV-034 |
| DEV-036 | API de fotos com R2 | IA | Essencial | DEV-034 |
| DEV-037 | Tela 09 · Fotos do item | IA | Essencial | DEV-036 |
| DEV-038 | API de peças | IA | Essencial | DEV-034 |
| DEV-039 | Telas 10 e 11 · Adicionar e editar peças | IA | Essencial | DEV-038 |
| DEV-040 | Tela 05 · Ficha do item | IA | Essencial | DEV-035, DEV-037, DEV-039 |
| **Fase 8 — Busca** | | | | |
| DEV-041 | API de busca e filtros | IA | Essencial | DEV-038 |
| DEV-042 | Telas 03 e 04 · Catálogo e filtros | IA | Essencial | DEV-041, DEV-040 |
| DEV-043 | Tela 06 · Buscar peça pelo código | IA | Essencial | DEV-040 |
| **Fase 9 — Importação por planilha** | | | | |
| DEV-044 | Modelo da planilha | IA | Essencial | DEV-038 |
| DEV-045 | API de importação | IA | Essencial | DEV-044 |
| DEV-046 | Telas 18, 19 e 20 · Importação | IA | Essencial | DEV-045 |
| **Fase 10 — Usuários da loja** | | | | |
| DEV-047 | API de usuários da loja | IA | Importante | DEV-024 |
| DEV-048 | Telas 12 e 13 · Usuários | IA | Importante | DEV-047, DEV-029 |
| **Fase 11 — Administração da plataforma** | | | | |
| DEV-049 | CLI: suspender lojas e gerenciar módulos | IA | Importante | DEV-025 |
| DEV-050 | Painel web da plataforma (telas 21 e 22) | IA | Desejável | DEV-049 |
| **Fase 12 — Desejáveis** | | | | |
| DEV-051 | Compartilhar fotos pelo celular | IA | Desejável | DEV-040 |
| DEV-052 | Confirmação de e-mail | IA + Humano | Desejável | DEV-047 |
| **Fase 13 — Qualidade, LGPD e lançamento** | | | | |
| DEV-053 | Testes de ponta a ponta | IA | Essencial | DEV-046, DEV-048 |
| DEV-054 | Revisão de usabilidade no celular e acessibilidade | IA | Essencial | DEV-053 |
| DEV-055 | Desempenho e consumo dos limites gratuitos | IA | Essencial | DEV-053 |
| DEV-056 | LGPD: termos, privacidade, exportação e exclusão | IA + Humano | Essencial | DEV-049 |
| DEV-057 | Documentação de operação | IA | Essencial | DEV-055, DEV-056 |
| DEV-058 | Lançamento na loja piloto | Humano + IA | Essencial | DEV-057 |

---

## 7. Tarefas

### Fase 1 — Repositório e ambiente local

#### DEV-001 · Criar o monorepo e as ferramentas de código

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** — · **Referências:** R-01, R-10, RNF-20

**O que fazer:**

- Monorepo com pnpm workspaces na estrutura da seção 4 (`apps/api`, `apps/web`, `packages/shared`, `db`, `scripts`, `docs`).
- TypeScript em modo estrito com `tsconfig` base compartilhado.
- ESLint e Prettier com a mesma configuração para todo o monorepo; EditorConfig; `.nvmrc` com Node 22.
- Scripts na raiz: `dev`, `build`, `lint`, `typecheck`, `test`, `format`.
- Manter a pasta `docs/` como está e atualizar o `README.md` da raiz com o objetivo do sistema, a estrutura de pastas e como rodar localmente.
- `.gitignore` e `.env.example` na raiz.

**Critérios de aceite:**

- `pnpm install`, `pnpm lint`, `pnpm typecheck` e `pnpm build` rodam sem erro num clone limpo.
- O README explica como subir o projeto do zero.

#### DEV-002 · Registrar o ADR-017 com as escolhas de implementação

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-001 · **Referências:** seção 3

**O que fazer:**

- Em `docs/ADRs/`, garantir um arquivo por ADR (`001-multi-tenant.md` a `016-api-no-aws-lambda.md`). Se os ADRs estiverem num arquivo só, separar sem alterar o conteúdo. O ADR-006 continua, com o status "Substituída pelo ADR-016".
- Criar `docs/ADRs/017-escolhas-de-implementacao.md` com a tabela de escolhas da seção 3 e a justificativa de cada uma.

**Critérios de aceite:**

- Cada ADR tem status, contexto, decisão, alternativas e consequências.
- `docs/ADRs/README.md` lista todos os ADRs com status.

#### DEV-003 · Criar o pacote `shared`

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-001 · **Referências:** RNF-20, ADR-002

**O que fazer:**

- Pacote `@app/shared` consumido pela API e pelo frontend.
- Estrutura: `schemas/` (Zod), `constantes/` (códigos de perfil `admin` e `atendente`, códigos de módulo, situações de peça e de loja), `erros/` (códigos de erro da API), `formatos/` (centavos ↔ reais, normalização de texto sem acento).
- Função `normalizarTexto` (minúsculas, sem acento, espaços aparados), usada nas etiquetas e na busca.

**Critérios de aceite:**

- API e frontend importam o pacote sem configuração extra.
- Testes de unidade para `normalizarTexto` e para a conversão de centavos.

#### DEV-004 · Criar o esqueleto da API

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-003 · **Referências:** ADR-003, RNF-21, RNF-27

**O que fazer:**

- Projeto NestJS em `apps/api` com os módulos vazios `acesso`, `plataforma`, `configuracao` e `catalogo`.
- Criação da aplicação numa função única, usada por dois pontos de entrada: `main.ts` (servidor HTTP, para desenvolvimento local) e `lambda.ts` (handler do Lambda, completado na DEV-010).
- Configuração lida de variáveis de ambiente e validada com Zod na inicialização (a API não sobe com variável faltando).
- Rota `GET /health` (sem autenticação) que responde `{ status: "ok", versao }` e testa a conexão com o banco.
- Filtro global de erros no formato da seção 4.
- Logs em JSON com pino, com identificador de requisição em cada linha; o campo `tenant_id` entra quando houver sessão (DEV-020).
- Sem CORS. Guarda global que, quando `SEGREDO_PROXY` está definido, recusa com 403 requisições sem o cabeçalho `x-arara-proxy` correspondente (seção 4).

**Critérios de aceite:**

- `pnpm --filter api dev` sobe a API localmente.
- Uma exceção não tratada vira resposta 500 no formato padrão, sem expor detalhes internos.
- Cada log tem `requestId`.
- Requisição sem o cabeçalho do proxy recebe 403 quando `SEGREDO_PROXY` está definido.

#### DEV-005 · Criar o esqueleto do frontend

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-003 · **Referências:** ADR-004, RNF-13, RNF-15

**O que fazer:**

- Projeto React + Vite em `apps/web` com React Router, TanStack Query, React Hook Form e Tailwind.
- Página inicial temporária que chama `/health` e mostra o resultado.
- Layout base mobile first, `lang="pt-BR"`, fonte do sistema, cores neutras.
- O cliente chama a API sempre em `/api`. O servidor de desenvolvimento do Vite encaminha `/api` para a API local, removendo o prefixo e enviando o cabeçalho `x-arara-proxy` com o valor do `.env` local.

**Critérios de aceite:**

- `pnpm --filter web dev` abre a página e mostra o status da API.
- Sem rolagem horizontal em 360 px.

#### DEV-006 · Banco local e Drizzle

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-004 · **Referências:** ADR-005, ADR-014, RNF-22

**O que fazer:**

- `docker-compose.yml` com o Postgres na mesma versão principal do projeto no Neon (anotada no tutorial, parte 5) e as extensões `pg_trgm` e `unaccent` disponíveis.
- Drizzle configurado na API; migrations em `db/migrations`, aplicadas por `pnpm db:migrate`.
- Script `pnpm db:reset` (só local) que recria o banco, aplica migrations e roda seeds.
- Duas conexões configuráveis: `DATABASE_URL_OWNER` (migrations) e `DATABASE_URL` (aplicação, sem privilégio para ignorar RLS — o papel é criado em DEV-018).

**Critérios de aceite:**

- `docker compose up -d` e `pnpm db:migrate` funcionam num clone limpo.
- A rota `/health` responde `ok` com o banco local.

#### DEV-007 · Estrutura de testes

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-005, DEV-006 · **Referências:** RNF-23, ADR-015

**O que fazer:**

- Vitest em `shared`, `api` e `web`.
- Testes de integração da API contra um Postgres real (banco de teste criado e migrado antes da suíte, limpo entre testes).
- Utilitário de testes para criar loja, usuários (admin e atendente) e sessão autenticada — completado depois de DEV-021.
- Playwright configurado em `apps/web/e2e` com um teste de fumaça que abre a página inicial.

**Critérios de aceite:**

- `pnpm test` roda todas as suítes localmente.
- `pnpm test:e2e` roda o teste de fumaça.

#### DEV-008 · CI no GitHub Actions

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-007 · **Referências:** RNF-23, ADR-015

**O que fazer:**

- Workflow `ci.yml` em todo push e PR: instalar com cache do pnpm, lint, typecheck, testes (com Postgres como serviço do job) e build.
- Proteção da branch principal exigindo o CI verde (configuração documentada para o humano aplicar no GitHub).

**Critérios de aceite:**

- Um PR com erro de tipo ou teste quebrado falha no CI.
- O CI completo leva menos de 10 minutos.

### Fase 2 — Plataformas e deploy

#### DEV-009 · Criar contas e recursos nas plataformas

- [ ] Concluída

**Responsável:** Humano · **Prioridade:** Essencial · **Depende de:** — · **Referências:** ADR-004, ADR-005, ADR-007, ADR-008, ADR-016, R-05, R-07, RNF-28, `docs/ideacao/custos.md`

**O que fazer (humano, seguindo `docs/operacao/configuracao-plataformas.md`, partes 4 a 9):**

- AWS: criar a conta no plano gratuito, com lembrete para migrar para o plano pago antes de 6 meses; MFA no usuário raiz; usuário `arara-admin` para uso diário; orçamento de gasto zero no AWS Budgets.
- AWS: bootstrap do CDK em `us-east-1`, pelo CloudShell.
- AWS: provedor OIDC do GitHub e função `arara-github-deploy`, que só aceita a branch `main` deste repositório e só pode assumir os papéis do bootstrap do CDK (`cdk-hnb659fds-*`).
- Neon: projeto na região AWS US East (N. Virginia), `us-east-1`, com tamanho máximo de 0,25 CU.
- Cloudflare R2: buckets `arara-fotos` e `arara-backups`, regra de 30 dias no `arara-backups`, CORS no `arara-fotos` e um token de acesso para cada bucket.
- Sentry: projetos `arara-api` e `arara-web`.
- Parameter Store: os 5 parâmetros iniciais em `/arara/producao/` (o `DATABASE_URL` entra na DEV-018).
- GitHub: 5 variáveis e 3 segredos do Actions.
- O domínio próprio não é necessário nesta tarefa.

**Papel da IA nesta tarefa:** nenhum código. Se o humano relatar um problema no tutorial, a IA corrige o tutorial num PR.

**Critérios de aceite:**

- O checklist da parte 10 do tutorial está completo.
- O orçamento de gasto zero está ativo.

#### DEV-010 · Empacotar a API para o Lambda

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-004 · **Referências:** R-02, ADR-003, ADR-016

**O que fazer:**

- `apps/api/src/lambda.ts`: handler com `@codegenie/serverless-express`, que cria a aplicação NestJS na primeira invocação e a reaproveita nas seguintes.
- Carregador de configuração que, quando a variável `PARAMETROS_PREFIXO` existe (só no Lambda), lê todos os parâmetros desse caminho no Parameter Store, com descriptografia, numa única chamada `GetParametersByPath`, antes de validar a configuração com Zod. Localmente, a configuração continua vindo do `.env`.
- Script `pnpm --filter api build:lambda` que gera, com esbuild, um único arquivo JavaScript para Node 22 em arm64, com source maps, e o compacta em `apps/api/dist-lambda/`.
- Nenhuma dependência nativa compilada (o pacote é gerado no CI em x86 e roda em arm64). Se alguma biblioteca exigir, registrar no PR e trocar por uma alternativa em JavaScript puro.

**Critérios de aceite:**

- Teste automatizado que chama o handler com um evento de Function URL para `GET /health` e recebe 200.
- O pacote compactado tem menos de 10 MB.
- `pnpm --filter api dev` continua subindo a API como servidor HTTP comum.

#### DEV-011 · Infraestrutura com CDK e deploy da API no Lambda

- [ ] Concluída

**Responsável:** IA + Humano · **Prioridade:** Essencial · **Depende de:** DEV-008, DEV-009, DEV-010 · **Referências:** ADR-016, ADR-015, RNF-22, RNF-27

**O que fazer:**

- Projeto AWS CDK v2 em TypeScript na pasta `infra/` (workspace do pnpm), com uma pilha `AraraApi` em `us-east-1`:
  - Função Lambda com runtime Node.js 22, arm64, 512 MB, tempo limite de 30 segundos e o pacote da DEV-010.
  - Function URL com autenticação `NONE` (a API faz a própria autenticação e recusa quem não vem do proxy).
  - Grupo de logs com retenção de 30 dias.
  - Permissão para a função ler só os parâmetros de `/arara/producao/*` e descriptografá-los com a chave `alias/aws/ssm`.
  - Variáveis de ambiente sem segredo: `PARAMETROS_PREFIXO=/arara/producao/`, `NODE_ENV=production`, `R2_ACCOUNT_ID`, nome do bucket de fotos e versão do deploy.
  - Saída (output) com o endereço da Function URL.
- Workflow `deploy-api.yml` ao juntar na branch `main`:
  1. Instala, testa e gera o pacote da DEV-010.
  2. Aplica as migrations no Neon com o segredo `DATABASE_URL_OWNER`. Se falharem, o deploy para.
  3. Entra na AWS com `aws-actions/configure-aws-credentials`, por OIDC, usando a variável `AWS_DEPLOY_ROLE_ARN` (permissão `id-token: write` no job).
  4. Roda `cdk deploy --require-approval never` e imprime a Function URL no resumo do job.
- Remover pacotes de deploy antigos do bucket do CDK, mantendo os mais recentes, para o armazenamento no S3 não crescer (`docs/ideacao/custos.md`).
- Testes do CDK (assertions) para memória, arquitetura, retenção de logs e o escopo da permissão do Parameter Store.
- Documentar em `docs/operacao/deploy.md` como o deploy funciona e como voltar para a versão anterior.
- Criar `docs/operacao/variaveis.md` com cada variável e parâmetro: onde é usado e onde fica cadastrado (variável ou segredo do GitHub, Parameter Store, Cloudflare Pages ou `.env` local), sem os valores.

**O que o humano faz:** anotar a Function URL que aparece no resumo do primeiro deploy (tutorial, seção "Depois").

**Critérios de aceite:**

- Um push na branch `main` aplica as migrations e publica a API; `GET <Function URL>/health` responde 403 sem o cabeçalho do proxy e `ok` com ele.
- Nenhuma chave da AWS existe no repositório nem nos segredos do GitHub.
- Os logs da função aparecem no CloudWatch, em JSON, com `requestId`.

#### DEV-012 · Deploy do frontend e do proxy `/api` no Cloudflare Pages

- [ ] Concluída

**Responsável:** IA + Humano · **Prioridade:** Essencial · **Depende de:** DEV-009, DEV-011 · **Referências:** ADR-004, ADR-016, RNF-03

**O que fazer (IA):**

- Pages Function em `apps/web/functions/api/[[path]].ts` que encaminha qualquer método de `/api/*` para a variável `API_URL`, removendo o `/api`, repassando corpo, cabeçalhos e cookies, e acrescentando `x-arara-proxy` (variável `SEGREDO_PROXY`) e `x-arara-ip` (valor de `CF-Connecting-IP`). Qualquer `x-arara-*` vindo do navegador é descartado antes.
- Regra de SPA para que qualquer rota fora de `/api` devolva o `index.html`.
- Cookie de sessão `HttpOnly`, `Secure`, `SameSite=Lax`, sem domínio fixo, porque site e API ficam no mesmo endereço.
- Instruções exatas para o humano: diretório raiz, comando de build e pasta de saída do projeto no Pages.

**O que o humano faz:** criar o projeto no Cloudflare Pages, cadastrar `API_URL` e `SEGREDO_PROXY`, desativar as prévias e acrescentar o endereço do site ao CORS do R2 (tutorial, seção "Depois", DEV-012).

**Critérios de aceite:**

- O endereço `*.pages.dev` abre a página inicial, que mostra `ok` vindo de `/api/health`.
- Um teste da Pages Function confirma que cabeçalhos `x-arara-*` enviados pelo navegador não chegam à API.

#### DEV-013 · Sentry e compressão de respostas

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-011, DEV-012 · **Referências:** RNF-26, RNF-27, `docs/ideacao/custos.md`

**O que fazer:**

- Sentry no frontend e no backend, com ambiente (`local` ou `producao`) e versão do deploy; sem enviar senha, e-mail ou corpo de requisição.
- No Lambda, enviar os eventos do Sentry antes de a invocação terminar (a função congela depois da resposta).
- Respostas da API comprimidas (gzip ou brotli) até o navegador, na API ou no Cloudflare.

**Critérios de aceite:**

- Um erro forçado em produção aparece no Sentry com o `requestId`.
- Respostas JSON acima de 1 KB chegam comprimidas ao navegador, medido no endereço do Pages.

#### DEV-014 · Backup diário e restauração

- [ ] Concluída

**Responsável:** IA + Humano · **Prioridade:** Essencial · **Depende de:** DEV-009, DEV-011 · **Referências:** RNF-17, RNF-18, ADR-015

**O que fazer:**

- Workflow `backup.yml` agendado para todo dia às 03:00 (horário de São Paulo, 06:00 UTC): `pg_dump` do Neon com o segredo `DATABASE_URL_OWNER`, usando o cliente do Postgres na mesma versão principal do Neon, compressão e envio ao bucket `arara-backups` do R2 com as chaves `R2_BACKUPS_*`, com a data no nome do arquivo.
- Script Node `pnpm backup:restaurar` que baixa um backup escolhido e o restaura no banco local, usando o `pg_restore` do container do Postgres local. O script recusa qualquer destino que não seja o banco local.
- Documentar o procedimento de restauração em `docs/operacao/backup.md`.

**Critérios de aceite:**

- Existe ao menos um backup no R2 e ele foi restaurado com sucesso num banco local (registrar a data do teste no documento).

### Fase 3 — Banco de dados

#### DEV-015 · Migrations das tabelas de acesso

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-006 · **Referências:** `docs/ideacao/modelo-de-dados.md` (seção 3), ADR-010, ADR-012, ADR-014

**O que fazer:**

- Tabelas `tenants`, `modulos`, `tenant_modulos`, `perfis` e `usuarios`, com todos os campos, `CHECK`, índices únicos (incluindo `lower(email)`) e chaves estrangeiras `RESTRICT`.
- Trigger que mantém `atualizado_em` (reutilizado por todas as tabelas).
- Seeds por migration: `perfis` com `admin` e `atendente`; `modulos` com `catalogo`, `reservas` e `financeiro`.

**Critérios de aceite:**

- Migration aplica e reverte num banco vazio.
- Teste de integração confirma: e-mail duplicado com outra caixa é recusado; `situacao` inválida é recusada.

#### DEV-016 · Migrations das tabelas de configuração

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-015 · **Referências:** `docs/ideacao/modelo-de-dados.md` (seção 4), ADR-013

**O que fazer:**

- Tabelas `tipos_item`, `tamanhos_peca`, `categorias` e `etiquetas`.
- Índice único `(tenant_id, id)` nas tabelas referenciadas, para as chaves estrangeiras compostas.
- Únicos: `(tenant_id, nome)` e `(tenant_id, prefixo_codigo)` em tipos; `(tipo_item_id, rotulo)` e `(tipo_item_id, ordem)` em tamanhos; `(tenant_id, nome)` em categorias; `(tenant_id, nome_normalizado)` em etiquetas.

**Critérios de aceite:**

- Teste confirma que duplicatas são recusadas pelo banco.

#### DEV-017 · Migrations das tabelas do catálogo

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-016 · **Referências:** `docs/ideacao/modelo-de-dados.md` (seção 5), ADR-013

**O que fazer:**

- Tabelas `itens`, `item_categorias`, `item_etiquetas`, `fotos_item` e `pecas`, com chaves estrangeiras compostas `(tenant_id, x_id)`.
- `CHECK (preco_aluguel >= 0)`, `CHECK` de `situacao` da peça, único `(tenant_id, codigo)` em peças e único parcial de capa em `fotos_item`.

**Critérios de aceite:**

- Teste confirma que uma peça não pode apontar para um item de outra loja (a chave composta recusa).

#### DEV-018 · RLS, papéis do banco, função de login e busca

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-017 · **Referências:** ADR-001, RNF-01, `docs/ideacao/modelo-de-dados.md` (seções 6 e 7)

**O que fazer:**

- Papel `app_runtime` sem `BYPASSRLS`, usado pela aplicação; leitura apenas em `modulos` e `perfis`.
- RLS ativado e forçado (`FORCE ROW LEVEL SECURITY`) em toda tabela com `tenant_id`, com política `tenant_id = current_setting('app.tenant_id')::uuid` para leitura e escrita.
- Função `SECURITY DEFINER` `buscar_usuario_para_login(email)` que devolve só os campos necessários para validar a senha, a loja e a situação.
- Extensões `pg_trgm` e `unaccent`, função imutável de normalização e índices de trigrama em `itens.nome`, `itens.cor`, `itens.marca` e `etiquetas.nome_normalizado`.
- Demais índices da seção 7 do modelo de dados.

**Critérios de aceite:**

- Conectado como `app_runtime` sem `app.tenant_id`, nenhuma linha de loja é visível.
- A função de login encontra um usuário de qualquer loja pelo e-mail.

#### DEV-019 · Teste automatizado de isolamento entre lojas

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-018 · **Referências:** RNF-01, ADR-001

**O que fazer:**

- Suíte que cria duas lojas com dados em todas as tabelas e, com o contexto da loja A, tenta ler, alterar e apagar dados da loja B em cada tabela.
- A suíte roda no CI e deve ser estendida a cada tabela nova.

**Critérios de aceite:**

- Toda tentativa contra a loja B retorna zero linhas ou falha.

### Fase 4 — Núcleo do backend

#### DEV-020 · Contexto da loja em cada requisição

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-018 · **Referências:** ADR-001, RNF-27

**O que fazer:**

- Mecanismo (AsyncLocalStorage) que guarda `tenantId`, `usuarioId` e `perfil` da requisição.
- Helper de banco que abre a transação e executa `set_config('app.tenant_id', $1, true)` antes de qualquer consulta de dados da loja; não existe outro caminho para consultar tabelas da loja.
- `tenant_id` incluído automaticamente nos logs.

**Critérios de aceite:**

- Teste confirma que duas requisições simultâneas de lojas diferentes não misturam dados.

#### DEV-021 · Login, sessão e logout

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-020 · **Referências:** US-01, US-02, RF-01, RF-02, RNF-02, RNF-05, ADR-009, tela 01

**O que fazer:**

- Better Auth com login por e-mail e senha, mapeado para a tabela `usuarios`. Se a biblioteca exigir tabelas ou campos próprios (por exemplo, guardar a senha na tabela de contas dela), siga a biblioteca e registre a diferença num ADR novo, atualizando `docs/ideacao/modelo-de-dados.md`.
- Rotas `POST /v1/sessao` (entrar), `DELETE /v1/sessao` (sair) e `GET /v1/sessao` (usuário atual: nome, perfil, loja, `deveTrocarSenha`, módulos disponíveis).
- Cookie `HttpOnly`, `Secure`, `SameSite=Lax`; sessão expira após 24 horas sem acesso, renovando a cada uso.
- Login recusado com mensagem genérica "E-mail ou senha incorretos."; usuário inativo ou loja suspensa recebe mensagem própria.
- Atualizar `ultimo_acesso_em` a cada login.

**Critérios de aceite:**

- Testes: login correto, senha errada, usuário inativo, loja suspensa, sessão expirada, logout invalida a sessão no servidor.
- A senha nunca aparece em log, resposta ou Sentry.

#### DEV-022 · Limite de tentativas de login

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-021 · **Referências:** RNF-04

**O que fazer:**

- Bloquear o login após 5 erros em 15 minutos para o mesmo e-mail e para o mesmo IP.
- Contagem guardada no Postgres, porque o Lambda pode ter várias instâncias ao mesmo tempo.
- O IP vem do cabeçalho `x-arara-ip`, enviado pelo proxy (seção 4). Localmente, usar o IP da conexão.

**Critérios de aceite:**

- A sexta tentativa errada em 15 minutos retorna 429 com mensagem clara; após o período, o login volta a funcionar.

#### DEV-023 · Troca de senha obrigatória no primeiro acesso

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-021 · **Referências:** US-03, RF-07, RF-08, ADR-011

**O que fazer:**

- Rota `POST /v1/sessao/senha` que recebe a nova senha (mínimo de 8 caracteres) e só funciona quando `deve_trocar_senha = true`.
- Enquanto `deve_trocar_senha = true`, todas as outras rotas autenticadas respondem 403 com o código `TROCA_DE_SENHA_OBRIGATORIA`.
- Após a troca, `deve_trocar_senha = false`.
- Não existe outra rota para o usuário alterar a própria senha ou o próprio nome.

**Critérios de aceite:**

- Testes: rota bloqueada antes da troca; liberada depois; troca recusada quando `deve_trocar_senha = false`; senha curta recusada.

#### DEV-024 · Guardas de perfil e de módulo

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-021 · **Referências:** RF-03, RNF-06, ADR-010, ADR-012, seção 5

**O que fazer:**

- Decorator `@Perfis('admin')` e guarda que aplica a matriz da seção 5; rotas sem decorator exigem apenas sessão.
- Decorator `@Modulo('catalogo')` e guarda que libera a rota só quando `modulos.ativo`, `tenant_modulos.ativo` e os dois `expira_em` (vazios ou no futuro) permitem.
- Respostas: 403 `PERFIL_SEM_PERMISSAO` e 403 `MODULO_INDISPONIVEL`.

**Critérios de aceite:**

- Testes cobrindo cada condição de módulo, incluindo `expira_em` no passado (desativação agendada) sem nenhuma tarefa programada.
- Teste que percorre todas as rotas de escrita e confirma 403 para o atendente.

#### DEV-025 · CLI da plataforma: criar loja e redefinir senha

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-021 · **Referências:** US-08, US-11, RF-10, RF-11, R-12, ADR-011

**O que fazer:**

- CLI em `scripts/plataforma` (executada com `pnpm plataforma <comando>`), usando a conexão de dono do banco.
- `criar-loja --nome --slug --admin-nome --admin-email`: numa transação, cria o tenant, liga o módulo `catalogo` e cria o primeiro usuário com perfil `admin`, senha aleatória e `deve_trocar_senha = true`. Mostra a senha uma única vez no terminal.
- `redefinir-senha --email`: gera nova senha aleatória, marca `deve_trocar_senha = true`, encerra as sessões e mostra a senha uma vez.
- Senhas aleatórias com pelo menos 12 caracteres, geradas com gerador criptográfico.
- A conexão do banco vem da variável `DATABASE_URL_OWNER` do terminal. Em produção, quem executa é só o humano, informando a conexão apenas na sessão do terminal, sem gravá-la no `.env`. A IA nunca executa a CLI contra produção (CLAUDE.md).

**Critérios de aceite:**

- Slug duplicado é recusado sem criar nada.
- Com a loja criada pela CLI, é possível entrar e trocar a senha pela API.

### Fase 5 — Núcleo do frontend

#### DEV-026 · Cliente da API, sessão e rotas protegidas

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-021 · **Referências:** RNF-06, RNF-15

**O que fazer:**

- Cliente HTTP com `credentials: "include"`, tratamento do formato de erro padrão e conversão de 401 em redirecionamento para o login.
- Contexto de sessão com `GET /v1/sessao`; rotas protegidas por perfil; redirecionamento para a tela 02 quando `deveTrocarSenha = true`.
- Formatação de R$, datas em dd/mm/aaaa e fuso de São Paulo.

**Critérios de aceite:**

- Acessar uma rota de admin com sessão de atendente redireciona para o catálogo.

#### DEV-027 · Tela 01 · Entrar

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-026 · **Referências:** US-01, tela 01

**O que fazer:** formulário de e-mail e senha, mensagens de erro da API, estado de carregamento, texto "Esqueceu a senha? Fale com o administrador da sua loja."

**Critérios de aceite:** critérios da US-01 atendidos na interface; teclado do celular mostra o tipo certo para e-mail.

#### DEV-028 · Tela 02 · Definir senha no primeiro acesso

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-023, DEV-027 · **Referências:** US-03, tela 02

**O que fazer:** nova senha e confirmação, validação de 8 caracteres e de igualdade no próprio formulário, envio para `POST /v1/sessao/senha` e redirecionamento ao catálogo.

**Critérios de aceite:** não é possível navegar para outra tela antes de trocar a senha.

#### DEV-029 · Estrutura do app, menu e componentes base

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-024, DEV-027 · **Referências:** tela 07, RNF-13, RNF-16

**O que fazer:**

- Barra superior com título e ações; menu lateral (tela 07) com os itens de acordo com o perfil e com os módulos disponíveis; opção Sair.
- Componentes: campo de texto, seleção, botão, chip, lista, seletor segmentado, interruptor, painel inferior (bottom sheet), diálogo de confirmação, estados de carregamento, vazio e erro.
- Foco visível e navegação por teclado nos componentes.

**Critérios de aceite:** o atendente vê no menu só Catálogo, Buscar por código e Sair; componentes funcionam em 360 px.

### Fase 6 — Configuração da loja

#### DEV-030 · Tipos de item: API e tela 14

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-024, DEV-029 · **Referências:** US-12, RF-16, RF-18, telas 14 e 15

**O que fazer:**

- API: listar (com quantidade de peças e resumo da grade), criar, editar, desativar e reativar tipos.
- Bloquear a alteração de `prefixo_codigo` e `usa_tamanho` quando o tipo tem peças (erro `TIPO_TRAVADO`).
- Prefixo em maiúsculas, de 1 a 3 letras.
- Tela 14 (lista) e a parte de dados do tipo na tela 15.

**Critérios de aceite:** critérios da US-12; testes da trava.

#### DEV-031 · Grade de tamanhos: API e tela 15

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-030 · **Referências:** US-13, RF-17, tela 15

**O que fazer:**

- API: listar a grade de um tipo, incluir tamanho (a `ordem` vai para o fim), reordenar (recebe a lista de ids na nova ordem e grava numa transação), desativar e reativar.
- Tela 15 com a lista arrastável e o campo para novo tamanho; a grade só aparece quando o tipo usa tamanho.

**Critérios de aceite:** critérios da US-13; teste de reordenação sem violar o único de `(tipo_item_id, ordem)`.

#### DEV-032 · Categorias: API e tela 16

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-029 · **Referências:** US-14, RF-19, tela 16

**O que fazer:** API e tela para listar, criar, renomear, desativar e reativar categorias.

**Critérios de aceite:** critérios da US-14.

#### DEV-033 · Etiquetas: API e tela 17

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-029 · **Referências:** US-15, RF-20, tela 17

**O que fazer:**

- API: listar com quantidade de itens, buscar, criar, renomear e excluir. `nome_normalizado` gerado com `normalizarTexto`.
- Exclusão recusada quando a etiqueta está em uso (erro `ETIQUETA_EM_USO`, com a quantidade de itens).
- Tela 17.

**Critérios de aceite:** critérios da US-15; "Longo" e "longo" são recusados como duplicata.

### Fase 7 — Catálogo

#### DEV-034 · API de itens

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-031, DEV-032, DEV-033 · **Referências:** US-16, US-17, US-18, RF-21 a RF-24, ADR-013

**O que fazer:**

- Criar, editar, desativar e reativar itens, com categorias e etiquetas ligadas na mesma transação.
- Tipo obrigatório e ativo; nome obrigatório; preço em centavos maior ou igual a zero.
- Bloquear a troca de `tipo_item_id` quando o item tem peças (erro `ITEM_TIPO_TRAVADO`).
- Preencher `criado_por`.

**Critérios de aceite:** critérios de aceite das US-16, US-17 e US-18 cobertos por testes.

#### DEV-035 · Tela 08 · Cadastrar e editar item

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-034 · **Referências:** US-16, US-17, US-18, tela 08

**O que fazer:** formulário da tela 08, campo de preço em reais, seleção de categorias por chips, seleção de etiquetas com busca; ao salvar um item novo, abrir a ficha; na edição, tipo desabilitado quando há peças.

**Critérios de aceite:** critérios das histórias citadas, conferidos em 360 px.

#### DEV-036 · API de fotos com R2

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-034 · **Referências:** US-19, RF-25, RF-26, RNF-07, ADR-007

**O que fazer:**

- `POST /v1/itens/:id/fotos/envio`: devolve uma URL assinada de envio (válida por 10 minutos) para a chave `tenants/{tenant_id}/itens/{item_id}/{id}.webp`, aceitando só `image/webp` até 1 MB.
- `POST /v1/itens/:id/fotos`: confirma o envio, confere que o arquivo existe e cria o registro; a primeira foto do item vira capa.
- Listagem com URLs assinadas de leitura válidas por 1 hora.
- Definir capa, reordenar e excluir (removendo o arquivo do R2).

**Critérios de aceite:** testes com o R2 simulado; nenhuma foto acessível sem URL assinada.

#### DEV-037 · Tela 09 · Fotos do item

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-036 · **Referências:** US-19, RNF-12, tela 09

**O que fazer:**

- Botões "Tirar foto" (câmera) e "Da galeria", com várias fotos de uma vez.
- Redução no navegador para WebP, até 1.600 px no maior lado, antes do envio; envio direto para o R2 pela URL assinada, com progresso.
- Grade com marca de capa, arrastar para reordenar e painel inferior com "Definir como capa" e "Excluir foto" (com confirmação).

**Critérios de aceite:** critérios da US-19; uma foto de 12 MP chega ao R2 com menos de 500 KB.

#### DEV-038 · API de peças

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-034 · **Referências:** US-20, US-21, RF-27 a RF-30, ADR-013

**O que fazer:**

- Criar uma ou várias peças de um item (uma por tamanho informado) numa transação: reservar os números com `UPDATE tipos_item SET proximo_numero = proximo_numero + n RETURNING` e gerar os códigos no formato `{prefixo}-{número com 4 dígitos}`.
- Tamanho obrigatório e da grade do tipo quando o tipo usa tamanho; proibido quando não usa.
- Editar tamanho, situação, anotações de ajuste e observações; desativar e reativar.

**Critérios de aceite:** teste de concorrência (duas criações simultâneas não repetem código); testes das regras de tamanho.

#### DEV-039 · Telas 10 e 11 · Adicionar e editar peças

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-038 · **Referências:** US-20, US-21, telas 10 e 11

**O que fazer:** tela 10 com a grade do tipo em botões marcáveis, situação inicial e prévia dos códigos; tela 11 de edição com "Desativar peça" e confirmação.

**Critérios de aceite:** critérios das US-20 e US-21 na interface.

#### DEV-040 · Tela 05 · Ficha do item

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-035, DEV-037, DEV-039 · **Referências:** US-22, RF-31, tela 05

**O que fazer:**

- `GET /v1/itens/:id` com dados, categorias, etiquetas, fotos (URLs assinadas) e peças agrupadas por tamanho na ordem da grade.
- Tela 05 com galeria, dados, chips e lista de peças. Botões "Editar", "Fotos" e "+ Adicionar" só para o admin.

**Critérios de aceite:** critérios da US-22; o atendente não vê nenhum botão de alteração.

### Fase 8 — Busca

#### DEV-041 · API de busca e filtros

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-038 · **Referências:** US-24, RF-34, RF-35, RF-37, RNF-10

**O que fazer:**

- `GET /v1/itens` com texto (nome, cor, marca e etiquetas, sem diferenciar acento e maiúscula), filtros de tipo, categorias, etiquetas (o item precisa ter todas as selecionadas), situação da peça, tamanho exato ou faixa (pela `ordem` da grade), paginação e ordenação por nome ou data de cadastro.
- Itens e peças inativos só aparecem para o admin com `inativos=true`.
- Cada resultado traz a URL assinada da capa e a quantidade de peças ativas.
- Script de carga com 5.000 peças para medir o tempo.

**Critérios de aceite:** testes de cada filtro e da combinação deles; 95% das buscas em até 1 segundo com a carga de teste.

#### DEV-042 · Telas 03 e 04 · Catálogo e filtros

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-041, DEV-040 · **Referências:** US-24, telas 03 e 04

**O que fazer:** tela 03 como tela inicial, com busca (aguardar 300 ms após a digitação), chips dos filtros ativos, contagem, ordenação, grade de cartões e paginação; tela 04 com os filtros e "Ver N itens"; botão "+ Novo item" só para o admin; filtros preservados ao voltar da ficha.

**Critérios de aceite:** critérios da US-24 na interface; o exemplo "azul longo para madrinha, tamanho 40" encontra o item certo com os dados de teste.

#### DEV-043 · Tela 06 · Buscar peça pelo código

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-040 · **Referências:** US-25, RF-36, tela 06

**O que fazer:** `GET /v1/pecas/codigo/:codigo` sem diferenciar maiúscula; tela 06 que abre a ficha com a peça destacada ou mostra "Peça não encontrada."

**Critérios de aceite:** critérios da US-25.

### Fase 9 — Importação por planilha

#### DEV-044 · Modelo da planilha

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-038 · **Referências:** US-23, RF-32

**O que fazer:**

- Definir as colunas, uma linha por peça: `item_nome`, `tipo`, `cor`, `marca`, `descricao`, `preco_aluguel` (em reais), `categorias` (separadas por `;`), `etiquetas` (separadas por `;`), `tamanho`, `situacao`, `anotacoes_ajuste`, `observacoes`. Linhas com o mesmo `item_nome` e `tipo` formam o mesmo item.
- `GET /v1/importacao/modelo` gera o `.xlsx` com cabeçalho, uma aba de instruções e duas linhas de exemplo.
- Documentar as colunas em `docs/operacao/importacao.md`.

**Critérios de aceite:** o arquivo baixado abre no Excel e no Google Planilhas.

#### DEV-045 · API de importação

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-044 · **Referências:** US-23, RF-32, RF-33

**O que fazer:**

- `POST /v1/importacao/validar`: lê o `.xlsx` (até 5 MB e 5.000 linhas), valida todas as linhas e devolve a lista de erros por linha e coluna, sem gravar nada.
- Regras: tipo, tamanho e categoria precisam existir; etiquetas inexistentes são criadas; preço válido; tamanho obrigatório conforme o tipo; item com dados diferentes entre linhas é erro.
- `POST /v1/importacao/confirmar`: revalida e grava tudo numa única transação; se qualquer linha falhar, nada é gravado. Devolve quantos itens e peças foram criados.

**Critérios de aceite:** testes com planilha válida, com erros variados e com falha no meio da gravação (nada persiste).

#### DEV-046 · Telas 18, 19 e 20 · Importação

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-045 · **Referências:** US-23, telas 18, 19 e 20

**O que fazer:** os três passos da tela 18, a lista de erros da tela 19 e o resumo da tela 20 com o botão "Ver catálogo".

**Critérios de aceite:** critérios da US-23 na interface.

### Fase 10 — Usuários da loja

#### DEV-047 · API de usuários da loja

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Importante · **Depende de:** DEV-024 · **Referências:** US-05, US-06, US-07, RF-04 a RF-07, ADR-010, ADR-011

**O que fazer:**

- Listar usuários da loja (com indicação de "aguardando 1º acesso" e de inativo).
- Criar usuário com nome, e-mail e perfil: o sistema gera a senha aleatória, marca `deve_trocar_senha = true` e devolve a senha **uma única vez** na resposta.
- Editar nome e perfil; desativar e reativar (desativar encerra as sessões).
- Redefinir senha: nova senha aleatória, `deve_trocar_senha = true`, sessões encerradas, senha devolvida uma vez.
- Bloquear desativar ou rebaixar o último admin ativo (erro `ULTIMO_ADMIN`).

**Critérios de aceite:** critérios das US-05, US-06 e US-07 cobertos por testes; a senha nunca é gravada em log.

#### DEV-048 · Telas 12 e 13 · Usuários

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Importante · **Depende de:** DEV-047, DEV-029 · **Referências:** US-05, US-06, US-07, telas 12 e 13

**O que fazer:** lista da tela 12; formulário da tela 13 com o quadro da senha provisória e o botão "Copiar"; na edição, "Redefinir senha" e "Desativar" com confirmação.

**Critérios de aceite:** a senha provisória some da tela ao sair dela e não pode ser consultada de novo.

### Fase 11 — Administração da plataforma

#### DEV-049 · CLI: suspender lojas e gerenciar módulos

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Importante · **Depende de:** DEV-025 · **Referências:** US-09, US-10, RF-12 a RF-15, ADR-012

**O que fazer:** novos comandos na CLI:

- `suspender-loja --slug` (encerra as sessões da loja) e `reativar-loja --slug`.
- `ligar-modulo` e `desligar-modulo --slug --modulo`; o `catalogo` não pode ser desligado para uma loja.
- `agendar-desativacao --modulo --em <data e hora> [--slug]`: sem `--slug`, grava em `modulos.expira_em`; com `--slug`, em `tenant_modulos.expira_em`.
- `desligar-modulo-global --modulo` e `listar-lojas`.

**Critérios de aceite:** testes de cada comando; a desativação agendada passa a valer na hora marcada, sem processo rodando.

#### DEV-050 · Painel web da plataforma (telas 21 e 22)

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Desejável · **Depende de:** DEV-049 · **Referências:** US-08 a US-11, telas 21 e 22, R-12

**O que fazer:** só depois de todas as tarefas essenciais. Interface web com as funções da CLI, protegida por um acesso de operador da plataforma separado dos usuários das lojas (definir em ADR antes de começar).

**Critérios de aceite:** as funções das telas 21 e 22 funcionam e nenhum usuário de loja consegue acessá-las.

### Fase 12 — Desejáveis

#### DEV-051 · Compartilhar fotos pelo celular

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Desejável · **Depende de:** DEV-040 · **Referências:** US-26, RF-38

**O que fazer:** na ficha, selecionar fotos e "Compartilhar fotos" com a Web Share API enviando arquivos de imagem; quando o navegador não suportar, oferecer o download das fotos. Disponível para admin e atendente.

**Critérios de aceite:** no Android e no iPhone, as fotos chegam ao WhatsApp como imagens.

#### DEV-052 · Confirmação de e-mail

- [ ] Concluída

**Responsável:** IA + Humano · **Prioridade:** Desejável · **Depende de:** DEV-047 · **Referências:** US-04, RF-09

**Pré-requisito:** domínio próprio registrado e verificado no Resend, com a chave em `/arara/producao/RESEND_API_KEY` (tutorial, seção "Depois").

**O que fazer:** e-mail pelo Resend com link de uso único (válido por 48 horas) ao cadastrar o usuário; rota que confirma e preenche `email_verificado_em`; indicação na tela 12.

**Critérios de aceite:** critérios da US-04.

### Fase 13 — Qualidade, LGPD e lançamento

#### DEV-053 · Testes de ponta a ponta

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-046, DEV-048 · **Referências:** RNF-23

**O que fazer:** testes Playwright em viewport de 360 px para:

- Admin novo: entrar com a senha aleatória, definir a própria senha, cadastrar tipo e grade, categoria, etiqueta, item, foto e peças, e encontrar o item na busca.
- Atendente: entrar, buscar, abrir a ficha e confirmar que não há botões de alteração.
- Importação de uma planilha com erros e depois corrigida.

**Critérios de aceite:** os testes rodam no CI contra o ambiente local.

#### DEV-054 · Revisão de usabilidade no celular e acessibilidade

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-053 · **Referências:** RNF-13, RNF-14, RNF-16

**O que fazer:** revisar todas as telas em 360 px; medir o tempo para cadastrar um item com uma peça e uma foto; rodar verificação automática de acessibilidade (axe) e corrigir problemas de contraste, rótulos e foco.

**Critérios de aceite:** nenhuma tela com rolagem horizontal; cadastro em até 1 minuto; nenhum erro grave de acessibilidade.

#### DEV-055 · Desempenho e consumo dos limites gratuitos

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-053 · **Referências:** RNF-10, RNF-11, `docs/ideacao/custos.md`

**O que fazer:** medir em produção o tempo da busca, o tempo da primeira requisição após inatividade e o consumo de CU-horas no Neon, requisições e GB-s no Lambda (incluindo a duração das inicializações a frio), requisições da Pages Function e armazenamento no R2; revisar a memória da função com base nessas medidas; registrar em `docs/operacao/consumo.md` e comparar com as premissas de custo.

**Critérios de aceite:** busca em até 1 segundo; primeira requisição em até 10 segundos; consumo dentro dos limites gratuitos.

#### DEV-056 · LGPD: termos, privacidade, exportação e exclusão

- [ ] Concluída

**Responsável:** IA + Humano · **Prioridade:** Essencial · **Depende de:** DEV-049 · **Referências:** RNF-08, RNF-09, R-14

**O que fazer:**

- IA: comandos da CLI `exportar-loja --slug` (JSON com todos os dados e um arquivo com as fotos) e `excluir-loja --slug` (apaga dados e fotos, com confirmação dupla).
- IA: páginas públicas de termos de uso e política de privacidade no frontend, com o texto em arquivos Markdown.
- Humano: escrever ou revisar o texto dos termos e da política.

**Critérios de aceite:** exportação e exclusão testadas numa loja de teste; links para os termos e a política na tela de login.

#### DEV-057 · Documentação de operação

- [ ] Concluída

**Responsável:** IA · **Prioridade:** Essencial · **Depende de:** DEV-055, DEV-056 · **Referências:** ADR-015

**O que fazer:** `docs/operacao/` com: como rodar localmente, como fazer deploy, como criar e reverter migrations, como usar cada comando da CLI, como restaurar backup e o que fazer quando um limite gratuito estiver perto de estourar. Atualizar os documentos de requisitos, histórias, casos de uso e modelo de dados com tudo o que mudou durante o desenvolvimento.

**Critérios de aceite:** uma pessoa nova consegue subir o projeto e criar uma loja só lendo a documentação.

#### DEV-058 · Lançamento na loja piloto

- [ ] Concluída

**Responsável:** Humano + IA · **Prioridade:** Essencial · **Depende de:** DEV-057 · **Referências:** backlog de planejamento (fase 9)

**O que fazer:**

- Humano: se quiser, registrar o domínio próprio antes do lançamento (tutorial, seção "Depois").
- Humano: criar a loja em produção pela CLI e entregar o acesso à dona da loja.
- Humano, com a dona: cadastrar tipos, grades e categorias; passar o acervo do caderno para a planilha modelo e importar; fotografar as peças.
- Humano: treinar a dona e acompanhar a primeira semana de uso.
- IA: corrigir os problemas encontrados na primeira semana, um PR por problema, e registrar os pedidos de melhoria como itens do backlog da v2.

**Critérios de aceite:** o acervo da loja piloto está no sistema e a loja usa o catálogo no atendimento.
