# Arquitetura do Patrify

Este documento descreve como o front-end, a API e o banco se organizam, quais decisões sustentam a
implementação atual e onde evoluir com segurança.

## 1. Visão de contexto

```text
┌──────────────────┐        HTTPS / JSON        ┌──────────────────┐
│  Angular SPA     │ ─────────────────────────▶ │  Express API     │
│  (navegador)     │ ◀───────────────────────── │  (Node.js 20)    │
└──────────────────┘   Bearer JWT / rota QR     └────────┬─────────┘
         │                                               │
         │ assets estáticos                              │ Driver oficial mongodb
         ▼                                               ▼
   Nginx / CDN                                      MongoDB 7+
                                                         │
                         ┌───────────────┬───────────────┼────────────────┐
                         ▼               ▼               ▼                ▼
                    BrasilAPI      Google Places    SMTP          Vercel Blob
                  (dados CNPJ)   (pontos descarte) (reset senha)  (imagens)
```

O sistema é um monorepo com dois projetos independentes:

- `patrify-frontend`: SPA Angular 16 (TypeScript `~5.0.2`), sem renderização no servidor.
- `patrify-backend`: API REST stateless em Node.js 20, autenticada por JWT nas rotas privadas e
  com consulta pública restrita para verificação por QR Code.

## 2. Back-end

### 2.1 Composição

`src/app.js` monta o Express e concentra preocupações transversais:

1. `app.disable('x-powered-by')` e `app.set('trust proxy', 1)`.
2. `helmet({ crossOriginResourcePolicy: { policy: 'cross-origin' } })`.
3. CORS restrito a `env.corsOrigins` (em `NODE_ENV !== 'production'`, também libera
   `http://localhost:<porta>` e `http://127.0.0.1:<porta>`).
4. Parsers JSON/urlencoded com limite de 1 MB.
5. `pino-http` com `requestId` (aceita `x-request-id` do cliente).
6. `globalLimiter` (`300 req / 15 min`, cabeçalhos `draft-7`, cobrindo `/api` e `/uploads`).
7. Arquivos estáticos de `uploads/` (`maxAge: '7d'`, `index: false`).
8. Metadados em `/` e health check em `/api/health` com ping no banco.
9. Rotas de domínio em `/api`.
10. `notFound` e `errorHandler` centralizados.

`src/server.js` sobe o servidor e implementa shutdown gracioso (`SIGTERM`/`SIGINT`), com timeout
de 10 segundos e fechamento do pool. As variáveis de ambiente são validadas com Zod em
`src/config/env.js`.

### 2.2 Camadas por módulo

Cada módulo em `src/modules` segue o mesmo desenho:

| Arquivo           | Responsabilidade                                         |
| ----------------- | -------------------------------------------------------- |
| `*.routes.js`     | Rotas, middleware de auth, validação e upload            |
| `*.schemas.js`    | Contratos Zod de body, query e params                    |
| `*.controller.js` | Tradução HTTP (quando o módulo tem controller dedicado)  |
| `*.service.js`    | Regras de negócio, orquestração e erros de domínio       |
| `*.repository.js` | Operações no MongoDB e mapeamento documento → DTO        |

Módulos principais inspecionados:

- **auth**: registro com enriquecimento de CNPJ, login, `me`, recuperação e troca de senha.
- **users**: leitura e atualização do perfil corporativo.
- **patrimony**: CRUD com soft delete, serial único, cotas por plano (`basic`: 50, `pro`: 500,
  `enterprise`: ilimitado; `admin` isento), movimentações, cálculo de depreciação em leitura
  (`src/shared/utils/depreciation.js`), geração de QR Code (`qrcode`) com validação de `Origin`,
  consulta pública via allowlist/projeção, resumo analítico e upload de imagem.
- **discard**: busca de pontos no Google Places com cache em memória de 5 minutos.

O repositório também contém os módulos **maintenance**, **loans**, **insurances** e **admin** (a
serem detalhados aqui após revisão de seus arquivos internos).

### 2.3 Ciclo das requisições

**Rota autenticada:**

```text
Request
  → Helmet / CORS
  → pino-http (requestId)
  → globalLimiter
  → authenticate (Bearer JWT → req.user)
  → validate (Zod: body/query/params)
  → asyncHandler → service → repository → MongoDB
  → res.json({ data, meta? })
  → errorHandler (se algo falhar)
```

`authenticate` valida assinatura, issuer, audience e expiração. Nas rotas privadas de patrimônio,
`userId` vem sempre de `req.user.id`, garantindo isolamento entre empresas (tenants).

**Rota pública de QR Code (`GET /api/public/patrimonies/:serial`):**

```text
Request (sem Bearer token)
  → Helmet / CORS / pino-http / globalLimiter
  → validate (params: serial)
  → findBySerialPublic (projection explícita → mapPublicRow)
  → buildVerificationUrl (valida Origin contra FRONTEND_URL e CORS_ORIGINS)
  → QRCode.toDataURL
  → res.json({ data: { patrimony, company, verificationUrl, qrCodeDataUrl, verifiedAt } })
```

### 2.4 Contrato de resposta

Sucesso:

```json
{ "data": {}, "meta": {} }
```

Erro:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Dados inválidos na requisição.",
    "details": [{ "field": "cnpj", "message": "CNPJ inválido." }]
  },
  "requestId": "6f1c..."
}
```

O `errorHandler` normaliza:

- `ZodError` → 422 com `details` por campo.
- `MulterError` → 400 (`FILE_TOO_LARGE` etc.).
- JSON inválido → 400 `INVALID_JSON`.
- `11000` (MongoDB duplicate key) → 409 `DUPLICATE_RESOURCE`.
- `BSONError` / `BSONTypeError` → 400 `INVALID_INPUT_SYNTAX`.
- Erro inesperado → 500 `INTERNAL_ERROR` (stack só fora de produção).

## 3. Autenticação e sessão

1. O usuário informa CNPJ e senha no front-end.
2. A API normaliza o CNPJ, busca o usuário e compara a senha com bcrypt.
3. Se o CNPJ não existe, um hash descartável é comparado para equalizar o tempo de resposta.
4. A API devolve `{ user, token }`; o front-end guarda o token em `localStorage`
   (`patrify.token`) e o usuário em um `BehaviorSubject`.
5. O `AuthInterceptor` adiciona `Authorization: Bearer <token>` em todas as chamadas.
6. O `AuthGuard` valida expiração localmente e, se necessário, chama `GET /auth/me`.
7. O `ErrorInterceptor` trata 401 fora das rotas de auth: limpa a sessão, avisa e redireciona.

Recuperação de senha:

- `POST /auth/forgot-password` responde de forma genérica para evitar enumeração.
- O token tem `purpose=password_reset`, validade curta e link em `${FRONTEND_URL}/recsenha?token=...`.
- A troca grava `passwordChangedAt`; tokens emitidos antes dessa data são rejeitados, garantindo
  uso único.
- Sem SMTP configurado, o link é registrado no log para desenvolvimento.

## 4. Modelo de dados (MongoDB)

### Coleção `users`

| Campo              | Uso                                                   |
| ------------------ | ----------------------------------------------------- |
| `_id`              | `ObjectId` único do documento                         |
| `cnpj`             | CNPJ apenas dígitos, índice único                     |
| `email`            | e-mail normalizado em minúsculas, índice único        |
| `passwordHash`     | hash bcrypt (excluído em projeções públicas)          |
| `name`             | nome fantasia / nome do contato                       |
| `legalName`        | razão social vinda da Receita                         |
| `address`          | endereço montado a partir do CNPJ                     |
| `economicActivity` | CNAE descritivo                                       |
| `branchType`       | matriz/filial                                         |
| `companySize`      | porte da empresa                                      |
| `role`             | papel (`admin` ou `company`)                          |
| `plan`             | plano (`basic`, `pro` ou `enterprise`)                |
| `active`           | indica se a conta está ativa                          |
| `lastLoginAt`      | último acesso                                         |
| `passwordChangedAt`| invalidação de tokens de reset                        |
| `createdAt`        | data de criação                                       |
| `updatedAt`        | data da última atualização                            |

### Coleção `patrimonies`

| Campo           | Uso                                                                     |
| --------------- | ----------------------------------------------------------------------- |
| `_id`           | `ObjectId` único do documento                                           |
| `userId`        | `ObjectId` de referência para `users._id`                               |
| `name`          | nome do bem                                                             |
| `value`         | valor unitário numérico                                                 |
| `purchaseDate`  | data de aquisição (`YYYY-MM-DD`)                                        |
| `location`      | localização física                                                      |
| `status`        | `Ativo` ou `Não ativo`                                                  |
| `condition`     | condição de conservação                                                 |
| `category`      | categoria                                                               |
| `serialNumber`  | serial único gerado pela API                                            |
| `quantity`      | quantidade                                                              |
| `responsible`   | responsável / setor alocado (opcional)                                  |
| `invoiceNumber` | número da nota fiscal (opcional)                                        |
| `warrantyUntil` | fim da garantia (`YYYY-MM-DD`, opcional)                                |
| `notes`         | observações internas (opcional; nunca exposto na rota pública)          |
| `movements`     | histórico embarcado (`id`, `type`, `description`, `location`, `responsible`, `status`, `condition`, `createdAt`) |
| `imageUrl`      | URL absoluta (`BASE_URL/uploads/...`) ou Vercel Blob                    |
| `deletedAt`     | soft delete (`null` quando ativo)                                       |
| `createdAt`     | data de criação                                                         |
| `updatedAt`     | data da última atualização                                              |

*O objeto `depreciation` não é persistido no banco: ele é calculado dinamicamente na leitura por
`calculateDepreciation(doc)` em `src/shared/utils/depreciation.js`.*

Índices configurados automaticamente em `ensureIndexes()`: `cnpj` (único), `email` (único),
`serialNumber` (único), `(userId, deletedAt)`, `(userId, status)`, `(userId, category)`,
`purchaseDate` e `name`.

Outras coleções populadas pelo `seed.js`: `maintenances`, `loans` e `insurances`.

## 5. Front-end

### 5.1 Organização

```text
src/app/
├── core/
│   ├── models/          # contratos tipados (inclui PublicPatrimony*)
│   ├── services/        # ApiService, AuthService, domínio, preferências
│   ├── guards/          # AuthGuard
│   ├── interceptors/    # auth, loading, erros
│   └── page-title.strategy.ts
├── pages/
│   ├── landingpage/     # página pública de apresentação
│   ├── login/           # login, registro e recuperação
│   ├── home/            # dashboard e gráficos
│   ├── inventario/      # CRUD, filtros, CSV e upload
│   ├── auditoria/       # conferência física, termo de cautela e laudo contábil
│   ├── verificar/       # consulta pública por QR Code e impressão de etiqueta
│   ├── descarte/        # geolocalização e busca de pontos
│   ├── manutencoes/     # ordens de manutenção
│   ├── emprestimos/     # empréstimos de bens
│   ├── admin/           # administração multi-empresa
│   ├── userpage/        # perfil e segurança
│   ├── config/          # preferências e sessão
│   └── global/          # sidebar e header
└── shared/
    ├── layout/          # shell autenticado
    ├── components/      # confirm-dialog
    ├── directives/      # máscara de CNPJ
    └── utils/           # validação/formatação de CNPJ
```

### 5.2 Serviços, estado e contratos públicos

- `ApiService` centraliza URL base, envelope `{ data }`, parâmetros e upload multipart.
- `AuthService` mantém `user$`, token, expiração e operações de sessão.
- Serviços de domínio (`PatrimonyService`, `UserService`, `DiscardService` etc.) expõem métodos
  tipados.
- A verificação pública usa os contratos restritos `PublicPatrimony`, `PublicPatrimonyCompany` e
  `PublicPatrimonyVerification`, garantindo em tempo de compilação que a tela `/verificar` não
  dependa de campos privados.
- `PreferencesService` persiste preferências simples em `localStorage`; a aba `auditoria` mantém a
  sessão local de conferidos em `patrify.audit.verifiedIds` (e consulta `page: 1, pageSize: 100`).

### 5.3 Segurança e resiliência na interface

- **Popups de impressão protegidos contra XSS:** `verificar.component.ts` (etiqueta QR) e
  `auditoria.component.ts` (termo de responsabilidade e laudo contábil) sanitizam todos os dados
  com `escapeHtml()`, validam o prefixo `data:image/` no QR Code e definem `popup.opener = null`.
- Formulários reativos com validação local, estados explícitos de carregamento/vazio/erro e toasts
  globais via `ErrorInterceptor`.
- Layout responsivo e acessibilidade básica (labels, `aria-label`, foco visível e contraste).

## 6. Configuração e ambientes

- **Desenvolvimento local:** `patrify-frontend` sobe em `http://localhost:4300` (`ng serve --port
  4300`), apontando para `http://localhost:3000/api`. O `env.js` define `http://localhost:4300`
  como padrão para `FRONTEND_URL` e `CORS_ORIGINS`.
- **Produção:** `environment.prod.ts` usa `/api`, resolvido por proxy reverso (Nginx no Docker ou
  `vercel.json` na Vercel).
- **Docker Compose:**
  - `db` (`mongo:7`) vinculado apenas ao loopback (`127.0.0.1:27017`).
  - `backend` exige `JWT_SECRET` (sem fallback inseguro), define `FRONTEND_URL` como
    `http://localhost:8080`, executa `migrate.js` e só roda `seed.js` se `ALLOW_DEMO_SEED=true`
    (padrão `false`).
  - `frontend` (`8080:80`) aguarda o `backend` atingir `service_healthy`; o Nginx encaminha `/api/`
    e `/uploads/`.
- **Segurança do seed:** `seed.js` é idempotente via `$setOnInsert` (não sobrescreve senhas, planos
  ou status existentes), é ignorado automaticamente em `NODE_ENV=production` sem
  `ALLOW_DEMO_SEED=true` e omite a senha dos logs.

## 7. Decisões e trade-offs

| Decisão                              | Motivo                                                                |
| ------------------------------------ | --------------------------------------------------------------------- |
| JWT stateless                        | Simplicidade de deploy e escala horizontal                            |
| Soft delete                          | Preserva histórico e evita perda acidental                            |
| Zod nos limites da API               | Contratos explícitos e mensagens consistentes                         |
| Allowlist pública + validação Origin | Evita vazamento de dados internos e phishing via etiqueta QR          |
| Driver nativo `mongodb`              | Pipelines de agregação e controle direto de índices                   |
| Depreciação calculada em leitura     | Mantém o valor atualizado sem jobs periódicos de regravação           |
| Cache em memória no descarte         | Reduz custo da Places API; suficiente para instância única            |
| Módulos Angular (não standalone)     | Compatibilidade com Angular 16 e estrutura existente                  |

## 8. Evoluções recomendadas

1. Refresh token e rotação de sessão (hoje o access token expira e exige novo login).
2. Campanhas de auditoria dedicadas no back-end (substituindo `localStorage` e removendo o corte de
   100 itens em `auditoria.component.ts`).
3. Registrar autoria (`updatedBy`) em cada movimentação embarcada e criar um helper compartilhado
   para `escapeHtml` no front-end.
4. Remover o fallback por `ObjectId` em `findBySerialPublic` após migração das etiquetas antigas e
   adicionar um rate limit dedicado para a rota pública de QR Code.
5. Mover o cálculo de depreciação do `getSummary()` para agregação no banco quando houver contas
   `enterprise` muito grandes.
6. Habilitar autenticação no MongoDB em VPS/produção, cache distribuído (Redis) e observabilidade
   (Prometheus/OpenTelemetry).
7. Testes E2E com Playwright e eventual migração para Angular standalone + signals.
