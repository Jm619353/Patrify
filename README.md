# Patrify · Gestão patrimonial inteligente

Plataforma web para controlar o ciclo de vida dos bens de uma empresa: cadastro, inventário,
indicadores, depreciação contábil, auditoria, verificação pública por QR Code, descarte responsável
e segurança da conta. O projeto nasceu como TCC em Análise e Desenvolvimento de Sistemas (Etec) e
evoluiu para uma arquitetura modular, tipada e preparada para implantação.

---

## Principais recursos

- **Dashboard executivo** com total de bens, valor ativo, valor ocioso, descartados, valor
  depreciado, evolução mensal e distribuição por categoria e condição.
- **Inventário completo** com busca, filtros (categoria, status, conservação, faixa de valor e
  data), ordenação, paginação configurável, exportação CSV, upload de imagem e linha do tempo de
  movimentações (`Cadastro`, `Transferência`, `Manutenção`, `Auditoria`, `Alteração de status` e
  `Observação`).
- **Depreciação contábil automática** calculada no back-end e exibida nos indicadores do resumo, em
  cada bem e no laudo contábil.
- **Auditoria, termos e laudos (`/auditoria`)** em três abas integradas à API:
  - *Conferência física:* busca/leitura por número de série e registro de movimentação do tipo
    `Auditoria`.
  - *Termo de Responsabilidade (Cautela):* emissão imprimível com cláusulas, CNPJ da empresa e
    campos de assinatura.
  - *Balanço e Laudo de Depreciação:* resumo executivo imprimível com valor bruto, depreciação
    acumulada e valor contábil líquido.
- **Verificação pública por QR Code (`/verificar/:serial`)** acessível sem login, retornando apenas
  dados públicos de autenticidade do bem e da empresa proprietária, com impressão de etiqueta e
  download do QR Code em PNG.
- **Ciclo operacional estendido** com módulos de manutenções, empréstimos, apólices de seguro e
  painel administrativo multi-empresa com cotas de patrimônios por plano (`basic`: 50, `pro`: 500,
  `enterprise`: ilimitado; contas `admin` sem limite).
- **Cadastro automático de empresa** a partir do CNPJ via BrasilAPI, com razão social, endereço,
  telefone e atividade econômica preenchidos no servidor.
- **Descarte inteligente** com geolocalização do navegador, coordenadas manuais, raio de busca e
  pontos de coleta retornados pelo Google Places.
- **Conta e segurança:** login por CNPJ, JWT, troca de senha, recuperação por token de uso único,
  perfil editável e sessão com expiração.
- **Experiência consistente:** layout responsivo, estados de carregamento/vazio/erro, toasts,
  diálogo de confirmação e acessibilidade básica.

## Stack

| Camada    | Tecnologias                                                                           |
| --------- | ------------------------------------------------------------------------------------- |
| Front-end | Angular 16, TypeScript 5.0, RxJS, Reactive Forms, Tailwind CSS, Chart.js, ngx-toastr  |
| Back-end  | Node.js 20, Express, Zod, JWT, bcryptjs, Pino, Helmet, express-rate-limit, qrcode     |
| Banco     | MongoDB (`mongo:7` no Docker; compatível com 6+), índices automáticos e seed seguro   |
| Infra     | Docker, Docker Compose, Nginx, Vercel                                                 |
| Qualidade | Mocha + Chai + Supertest, Karma + Jasmine, ESLint, Prettier, build de produção Angular|

## Arquitetura

```text
patrify-frontend (Angular)
        │  HTTP /api  (JWT Bearer em rotas privadas; consulta pública por serial)
        ▼
patrify-backend (Express)
  ├── middleware   auth, validação Zod, rate limit, erros, upload
  ├── modules      auth · users · patrimony · discard · maintenance · loans · insurances · admin
  ├── shared       tokens, senhas, paginação, CNPJ, dinheiro, serial, depreciação
  └── database     cliente MongoDB, índices, seed
        │
        ▼
     MongoDB
```

Detalhes de decisões, fluxo de requisição e modelo de dados em
[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md). Contrato completo da API em
[`docs/API.md`](docs/API.md).

## Estrutura do repositório

```text
Patrify/
├── patrify-backend/
│   ├── scripts/
│   │   └── local-db.js      # gerencia MongoDB local (init, start, stop, status)
│   ├── src/
│   │   ├── config/          # env (Zod), logger, cliente do MongoDB
│   │   ├── database/        # migrate.js (índices), seed.js (dados demo idempotentes)
│   │   ├── middleware/      # auth, validate, rateLimit, upload, errorHandler
│   │   ├── modules/         # admin, auth, discard, insurances, loans, maintenance, patrimony, users
│   │   ├── shared/          # erros, tokens, utils (inclui depreciação), mailer
│   │   ├── app.js           # composição do Express
│   │   ├── routes.js        # registro central de rotas (inclui /public/patrimonies)
│   │   └── server.js        # bootstrap e shutdown gracioso
│   ├── tests/               # testes unitários e de integração HTTP
│   ├── .env.example
│   ├── .eslintrc.cjs
│   ├── .prettierrc.json
│   └── Dockerfile
├── patrify-frontend/
│   ├── src/app/core/        # models, services, guards, interceptors
│   ├── src/app/pages/       # landingpage, login, home, inventario, auditoria, verificar,
│   │                        # descarte, manutencoes, emprestimos, admin, config, global, etc.
│   ├── src/app/shared/      # layout, diretivas, diálogo, utilitários
│   ├── nginx/               # configuração de produção
│   └── Dockerfile
├── docs/
├── docker-compose.yml
└── README.md
```

## Rodando localmente

### Pré-requisitos

- **Node.js 20 LTS** (use NVM caso possua versões mais recentes instaladas, evitando quebras em
  dependências transitivas do back-end).
- **MongoDB 6+** local (ou Docker, que sobe `mongo:7`).
- Angular CLI 16 (opcional; os scripts usam o CLI local).

### 1. Banco de dados e variáveis de ambiente

Configure o `.env` do back-end, crie os índices e (opcionalmente) popule os dados de demonstração:

```bash
cd patrify-backend
npm install
cp .env.example .env
# No Windows PowerShell: Copy-Item .env.example .env
# Edite MONGODB_URI e JWT_SECRET (mínimo de 32 caracteres)
npm run db:migrate
npm run db:seed
```

Para gerar um `JWT_SECRET` forte:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

### 2. Back-end

```bash
cd patrify-backend
npm run dev
```

API disponível em `http://localhost:3000/api`. Verifique `GET /api/health`.

> Se a porta 3000 já estiver em uso, altere `PORT` no `.env` e o `apiUrl` em
> `patrify-frontend/src/environments/environment.ts` para a mesma porta.

### 3. Front-end

```bash
cd patrify-frontend
npm install
npm start
```

Aplicação disponível em `http://localhost:4300`.

### Credenciais de demonstração

As contas criadas pelo `npm run db:seed` compartilham a senha inicial **`Patrify@2024`** (definida
em `DEMO_USER.password` no `seed.js`).

| Perfil / Plano      | Empresa               | CNPJ                 | E-mail                       |
| ------------------- | --------------------- | -------------------- | ---------------------------- |
| `admin` / `enterprise` | Empresa Demonstração | `11.222.333/0001-81` | `demo@patrify.app`           |
| `company` / `pro`   | Horizonte Logística   | `33.000.167/0001-01` | `contato@horizontelog.com.br`|
| `company` / `basic` | BioMed Diagnósticos   | `06.990.590/0001-23` | `gestao@biomedlab.com.br`    |

> O seed é idempotente e usa `$setOnInsert` para **não sobrescrever** senhas, planos ou status já
> alterados em bancos existentes. Em `NODE_ENV=production`, ele é ignorado automaticamente, a menos
> que `ALLOW_DEMO_SEED=true` seja definido explicitamente.

## Variáveis de ambiente

As variáveis do back-end são validadas com Zod em `patrify-backend/src/config/env.js` e estão
listadas em [`patrify-backend/.env.example`](patrify-backend/.env.example).

| Variável                | Obrigatória | Padrão / Descrição                                                             |
| ----------------------- | ----------- | ------------------------------------------------------------------------------ |
| `NODE_ENV`              | não         | `development` (`development`, `test` ou `production`)                          |
| `PORT`                  | não         | `3000`                                                                         |
| `LOG_LEVEL`             | não         | `info`                                                                         |
| `MONGODB_URI`           | sim*        | String de conexão do MongoDB (`DATABASE_URL` também é aceita)                  |
| `MONGODB_DB_NAME`       | não         | Nome do banco (inferido da URI; fallback `patrify`)                            |
| `DB_POOL_MAX`           | não         | `10`                                                                           |
| `JWT_SECRET`            | sim*        | Segredo com no mínimo 32 caracteres                                            |
| `JWT_EXPIRES_IN`        | não         | `2h`                                                                           |
| `JWT_ISSUER`            | não         | `patrify-api`                                                                  |
| `JWT_AUDIENCE`          | não         | `patrify-app`                                                                  |
| `BASE_URL`              | não         | `http://localhost:3000`                                                        |
| `FRONTEND_URL`          | não         | `http://localhost:4300` (Docker: `http://localhost:8080`). Base de links de reset e QR Code |
| `CORS_ORIGINS`          | não         | `http://localhost:4300` (Docker: `http://localhost:8080,http://localhost:4300`). Origens permitidas no CORS e na validação de `Origin` do QR Code |
| `ALLOW_DEMO_SEED`       | não         | `false` em produção/Docker; use `true` apenas em ambiente de demo controlado   |
| `SMTP_*` / `EMAIL_FROM` | não         | Envio de recuperação de senha (aliases legados: `EMAIL_USER`, `EMAIL_PASS`)    |
| `GOOGLE_MAPS_API_KEY`   | não         | Habilita busca de pontos de descarte (alias legado: `GOOGLE_API`)              |
| `BRASIL_API_URL`        | não         | `https://brasilapi.com.br/api/cnpj/v1`                                         |
| `BLOB_READ_WRITE_TOKEN` | não         | Usa Vercel Blob no upload; sem token grava localmente em `UPLOAD_DIR`          |
| `UPLOAD_DIR`            | não         | `uploads` (Docker: `/app/uploads`)                                             |
| `MAX_UPLOAD_MB`         | não         | `5`                                                                            |

*\* Obrigatórias fora de `NODE_ENV=test`.*

O front-end usa `src/environments/environment.ts` em desenvolvimento e `environment.prod.ts` no
build de produção. Por padrão, produção chama `/api` e depende de um proxy reverso (Nginx no Docker
ou `vercel.json` na Vercel).

## Docker

Antes de subir os containers, crie um arquivo `.env` na **raiz do repositório** (fora do Git) com
ao menos `JWT_SECRET` (32+ caracteres). O `docker-compose.yml` exige essa variável e não possui
fallback inseguro.

```env
JWT_SECRET=cole-aqui-um-segredo-com-no-minimo-32-caracteres
ALLOW_DEMO_SEED=false
# Defina true somente na primeira subida de um ambiente de demonstração controlado.
```

Suba banco, API e interface com:

```bash
docker compose up --build
```

| Serviço   | URL / Bind                 |
| --------- | -------------------------- |
| Front-end | `http://localhost:8080`    |
| API       | `http://localhost:3000`    |
| MongoDB   | `127.0.0.1:27017` (local)  |

O container do back-end executa as migrações de índices, roda o seed apenas se
`ALLOW_DEMO_SEED=true` e inicia o servidor. O front-end só sobe após o healthcheck da API ficar
saudável.

## Scripts

### Back-end

| Comando              | Função                                                     |
| -------------------- | ---------------------------------------------------------- |
| `npm run dev`        | Servidor com nodemon                                       |
| `npm start`          | Servidor de produção                                       |
| `npm test`           | Testes unitários e de integração (Mocha + Chai + Supertest)|
| `npm run lint`       | ESLint em `src` e `tests`                                  |
| `npm run format`     | Prettier                                                   |
| `npm run db:migrate` | Configura coleções e índices do MongoDB                    |
| `npm run db:seed`    | Insere dados demo de forma idempotente (com trava em prod) |

### Front-end

| Comando           | Função                             |
| ----------------- | ---------------------------------- |
| `npm start`       | Dev server em `localhost:4300`     |
| `npm run build`   | Build de produção em `dist/`       |
| `npm test`        | Testes unitários (Karma + Jasmine) |
| `npm run test:ci` | Testes em ChromeHeadless sem watch |

## Segurança

- **Senhas e tokens:** `bcryptjs` (12 rounds), política mínima de 8 caracteres com letras e
  números, JWT assinado com `issuer`/`audience`, expiração e verificação de propósito para reset.
- **Proteção contra enumeração e força bruta:** login com tempo de resposta equalizado, recuperação
  de senha com resposta genérica/token de uso único e `express-rate-limit` (`globalLimiter`: 300
  req/15 min; `loginLimiter`: 10 req/15 min; `recoveryLimiter`: 5 req/60 min).
- **Cabeçalhos, CORS e validação:** Helmet (`crossOriginResourcePolicy: 'cross-origin'`),
  `x-powered-by` desabilitado, CORS restrito por `CORS_ORIGINS` (liberando `localhost`/`127.0.0.1`
  apenas fora de produção), limite de payload JSON/urlencoded em `1mb` e validação Zod.
- **Allowlist pública do QR Code:** `GET /api/public/patrimonies/:serial` utiliza projeção explícita
  no MongoDB e retorna apenas `name`, `category`, `serialNumber`, `status`, `condition`, `location`
  e `imageUrl`, além de `name`, `legalName` e `cnpj` da empresa. Campos financeiros, fiscais,
  responsáveis, observações, histórico interno, e-mail, telefone, endereço e `passwordHash` não são
  expostos.
- **Validação de origem no QR Code:** `buildVerificationUrl` aceita apenas cabeçalhos `Origin`
  (`http:`/`https:`) listados em `FRONTEND_URL` ou `CORS_ORIGINS` (ignorando `*`), evitando geração
  de etiquetas apontando para domínios externos.
- **Proteção contra XSS na impressão:** janelas geradas em `verificar` (etiqueta QR) e `auditoria`
  (termo de responsabilidade e laudo contábil) aplicam `escapeHtml()`, validam `data:image/` no QR
  Code e definem `popup.opener = null`.
- **Banco e arquivos:** consultas com `escapeRegex`, soft delete em patrimônios, isolamento por
  `userId` nas rotas autenticadas e upload restrito a JPEG/PNG/WEBP com limite de tamanho e nome
  aleatório.
- **Seed e Docker seguros:** MongoDB vinculado a `127.0.0.1`, `JWT_SECRET` sem valor padrão inseguro
  e `seed.js` bloqueado em produção sem `ALLOW_DEMO_SEED=true` (sem exibir senha nos logs).

## Testes e qualidade

```bash
# back-end
cd patrify-backend
npm test
npm run lint

# front-end
cd patrify-frontend
npm run build
npm run test:ci
```

- **Back-end:** 24 testes passando cobrindo health check, autenticação, ciclo completo de
  patrimônios (incluindo consulta pública) e utilitários (`cnpj`, `pagination`, `money`, `password`,
  `serial`), além de ESLint sem avisos.
- **Front-end:** build de produção Angular validado com contratos tipados para a consulta pública
  (`PublicPatrimonyVerification`) e testes unitários de utilitários disponíveis via `test:ci`.

## Limitações conhecidas e próximos passos

- **Sessão da aba Auditoria:** o controle de bens conferidos (`patrify.audit.verifiedIds`) fica no
  `localStorage` do navegador. Reiniciar a sessão limpa apenas o estado local; ao recarregar, bens
  com movimentação do tipo `Auditoria` voltam a constar como conferidos. Evolução prevista: criar
  coleção/campanha de auditoria dedicada no back-end.
- **Paginação fixa na Auditoria:** a tela carrega `page: 1, pageSize: 100`. Contas `pro` (até 500
  bens) ou `enterprise` com mais de 100 patrimônios terão a conferência e o laudo limitados à
  primeira página até o carregamento paginado completo ser implementado.
- **Consulta pública por `_id`:** `findBySerialPublic` ainda mantém fallback por `ObjectId` para
  compatibilidade com links antigos; recomenda-se aceitar apenas `serialNumber` após a migração
  definitiva das etiquetas.
- **Rate limit dedicado e escala de resumo:** a rota pública compartilha o `globalLimiter` (300
  req/15 min) e `getSummary()` calcula totais e depreciação em memória por conta — adequado aos
  planos `basic`/`pro`, mas um ponto de melhoria para contas `enterprise` muito grandes.
- **Autenticação do MongoDB em servidor:** em VPS/produção, habilite autenticação no MongoDB (ou
  utilize um cluster gerenciado como o MongoDB Atlas) e configure HTTPS no proxy reverso.

## Deploy

### Vercel

- **Back-end:** projeto com root em `patrify-backend`, usando `vercel.json` e as variáveis de
  ambiente documentadas (configure um cluster gerenciado, ex.: MongoDB Atlas).
- **Front-end:** projeto com root em `patrify-frontend`. O `vercel.json` encaminha `/api/*` para a
  API; ajuste o destino caso o domínio do back-end seja diferente.

### Docker / VPS

Use o `docker-compose.yml` como base, mantenha `ALLOW_DEMO_SEED=false`, defina um `JWT_SECRET`
exclusivo e forte, ajuste `BASE_URL`/`FRONTEND_URL`/`CORS_ORIGINS` para o domínio real com HTTPS no
proxy, restrinja a porta `3000` se o proxy já encaminhar `/api` e preserve os volumes
`patrify_mongodata` e `patrify_uploads`.

## Documentação

- [`docs/API.md`](docs/API.md) — endpoints, payloads, códigos de erro e paginação.
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — camadas, fluxos, modelo de dados e decisões.

## Equipe

- **Evertom Anderson Santos Godoy** — Analista de Requisitos
- **Guilherme Ferraz Macedo** — QA / Dev Back-end
- **João Miguel Freitas da Silva Santos** — Banco de Dados / Dev Back-end
- **Kevin Willians Monteiro Silva** — Integração de API / Dev Full Stack
- **Maylon Fernandes da Silva** — Designer de Interface / Dev Front-end

---

© Patrify — todos os direitos reservados.