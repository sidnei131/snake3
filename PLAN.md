# 🐍 Snake3 — Plano de Desenvolvimento

## Visão Geral

Transformar o jogo Snake atual (arquivo único HTML) em um jogo web real, escalável e monetizável com backend completo, banco de dados, sistema de ranking, loja virtual e pagamentos.

---

## Stack Tecnológica

| Camada | Tecnologia | Justificativa |
|---|---|---|
| Backend | NestJS (TypeScript) | Framework modular, ideal para APIs REST, escalável |
| ORM | Prisma | Schema-first, type-safe, migrations simples |
| Banco de dados | PostgreSQL | Relacional, robusto, ideal para rankings com RANK() |
| Cache | Redis | Leaderboard em tempo real (sorted sets), sessões |
| Auth | JWT (access + refresh) | Stateless, seguro, suporta PWA |
| Pagamentos | Stripe Checkout | Mais simples para MVP, suporta cartões e wallets |
| Ads | Unity Ads Web SDK | Focado em games, suporta web/PWA |
| Frontend | PWA (HTML/CSS/JS) | Zero framework para MVP, migrar depois se necessário |
| Proxy | Nginx | Reverse proxy + serve frontend estático |
| Containers | Docker + Docker Compose | Ambiente consistente, deploy reproduzível |
| Monorepo | npm workspaces | Simples, sem dependência de ferramentas externas |

---

## Arquitetura Docker

### Containers

```
┌─────────────────────────────────────────────────────┐
│                   Docker Compose                     │
│                                                      │
│  ┌───────────┐   ┌───────────┐   ┌───────────┐      │
│  │   nginx   │───│    api    │───│    db     │      │
│  │   :80     │   │  (NestJS) │   │ (Postgres)│      │
│  │   :443    │   │   :3000   │   │   :5432   │      │
│  └───────────┘   └───────────┘   └───────────┘      │
│       │                │                              │
│       │         ┌───────────┐                        │
│       └─────────│   redis   │                        │
│                 │   :6379   │                        │
│                 └───────────┘                        │
└─────────────────────────────────────────────────────┘
```

| Container | Imagem | Porta Externa | Porta Interna | Função |
|---|---|---|---|---|
| `nginx` | nginx:alpine | 80, 443 | 80 | Reverse proxy + static files |
| `api` | node:20-alpine (custom) | — | 3000 | NestJS API + Prisma |
| `db` | postgres:16-alpine | — | 5432 | PostgreSQL |
| `redis` | redis:7-alpine | — | 6379 | Cache leaderboard |

### Fluxo de Requests

```
Browser → :80 nginx
  ├── /                   → serve frontend (index.html)
  ├── /css/*, /js/*       → serve static (cache 1 ano)
  ├── /api/auth/*         → proxy → api:3000
  ├── /api/scores/*       → proxy → api:3000
  ├── /api/shop/*         → proxy → api:3000
  ├── /api/payments/*     → proxy → api:3000
  └── /api/payments/webhook → proxy (raw body) → api:3000
```

### Comandos Docker

```bash
# Desenvolvimento (hot reload)
docker compose -f docker-compose.yml -f docker-compose.dev.yml up

# Produção
docker compose up -d --build

# Logs
docker compose logs -f api

# Prisma migrations
docker compose exec api npx prisma migrate dev

# Reset banco
docker compose down -v && docker compose up -d --build

# Acessar psql
docker compose exec db psql -U postgres snake3
```

---

## Estrutura do Monorepo

```
snake3/
├── apps/
│   ├── api/                          # NestJS backend
│   │   ├── src/
│   │   │   ├── auth/                 # Registro, login, JWT
│   │   │   │   ├── auth.module.ts
│   │   │   │   ├── auth.controller.ts
│   │   │   │   ├── auth.service.ts
│   │   │   │   ├── dto/
│   │   │   │   ├── guards/
│   │   │   │   └── strategies/
│   │   │   ├── users/                # Perfil, stats
│   │   │   │   ├── users.module.ts
│   │   │   │   ├── users.controller.ts
│   │   │   │   ├── users.service.ts
│   │   │   │   └── dto/
│   │   │   ├── scores/               # Scores + leaderboard
│   │   │   │   ├── scores.module.ts
│   │   │   │   ├── scores.controller.ts
│   │   │   │   ├── scores.service.ts
│   │   │   │   └── dto/
│   │   │   ├── leaderboard/          # Rankings, temporadas
│   │   │   │   ├── leaderboard.module.ts
│   │   │   │   ├── leaderboard.controller.ts
│   │   │   │   └── leaderboard.service.ts
│   │   │   ├── shop/                 # Loja de itens
│   │   │   │   ├── shop.module.ts
│   │   │   │   ├── shop.controller.ts
│   │   │   │   ├── shop.service.ts
│   │   │   │   └── dto/
│   │   │   ├── payments/             # Stripe integration
│   │   │   │   ├── payments.module.ts
│   │   │   │   ├── payments.controller.ts
│   │   │   │   └── payments.service.ts
│   │   │   ├── ads/                  # Rewarded ads verification
│   │   │   │   ├── ads.module.ts
│   │   │   │   ├── ads.controller.ts
│   │   │   │   └── ads.service.ts
│   │   │   ├── common/               # Guards, interceptors, pipes
│   │   │   │   ├── decorators/
│   │   │   │   ├── filters/
│   │   │   │   ├── guards/
│   │   │   │   └── interceptors/
│   │   │   ├── config/               # Environment config
│   │   │   ├── prisma/               # PrismaService global
│   │   │   │   ├── prisma.module.ts
│   │   │   │   └── prisma.service.ts
│   │   │   ├── app.module.ts
│   │   │   └── main.ts
│   │   ├── prisma/
│   │   │   ├── schema.prisma
│   │   │   └── seed.ts               # Dados iniciais (shop items)
│   │   ├── test/
│   │   ├── Dockerfile
│   │   ├── .dockerignore
│   │   ├── nest-cli.json
│   │   ├── tsconfig.json
│   │   ├── tsconfig.build.json
│   │   └── package.json
│   │
│   └── web/                          # Frontend PWA
│       ├── index.html
│       ├── css/
│       │   ├── game.css
│       │   ├── ui.css
│       │   └── themes.css
│       ├── js/
│       │   ├── game/                 # Engine do jogo
│       │   │   ├── engine.js
│       │   │   ├── snake.js
│       │   │   ├── food.js
│       │   │   ├── renderer.js
│       │   │   ├── audio.js
│       │   │   └── input.js
│       │   ├── api/                  # Chamadas ao backend
│       │   │   ├── client.js
│       │   │   ├── auth.js
│       │   │   ├── scores.js
│       │   │   └── shop.js
│       │   ├── ui/                   # Telas e overlays
│       │   │   ├── login.js
│       │   │   ├── register.js
│       │   │   ├── leaderboard.js
│       │   │   ├── shop.js
│       │   │   ├── profile.js
│       │   │   └── settings.js
│       │   └── app.js                # Entry point
│       ├── assets/
│       │   ├── icons/                # Ícones PWA (192, 512)
│       │   └── sounds/
│       ├── manifest.json
│       ├── sw.js                     # Service Worker
│       └── package.json
│
├── docker/
│   └── nginx/
│       ├── Dockerfile
│       └── nginx.conf
│
├── docker-compose.yml                # Produção
├── docker-compose.dev.yml            # Desenvolvimento (override)
├── .env.example
├── .gitignore
├── package.json                      # Root (workspaces)
└── README.md
```

---

## Schema do Banco de Dados (Prisma)

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id            String         @id @default(uuid())
  username      String         @unique
  email         String         @unique
  passwordHash  String
  apples        Int            @default(0)
  level         Int            @default(1)
  xp            Int            @default(0)
  avatarUrl     String?
  createdAt     DateTime       @default(now())
  updatedAt     DateTime       @updatedAt

  scores        Score[]
  purchases     Purchase[]
  refreshTokens RefreshToken[]
  inventory     Inventory[]
  dailyLogins   DailyLogin[]
}

model Score {
  id        String   @id @default(uuid())
  value     Int
  duration  Int                    // Duração da partida em ms
  moves     Int                    // Número de movimentos
  mode      String   @default("classic")  // classic, timed, endless, zen
  season    Int      @default(1)
  verified  Boolean  @default(false)       // Anti-cheat verification
  createdAt DateTime @default(now())

  user   User   @relation(fields: [userId], references: [id])
  userId String

  @@index([season, value(sort: Desc)])
  @@index([userId, season])
  @@index([createdAt])
}

model ShopItem {
  id          String  @id @default(uuid())
  name        String
  description String
  type        String                    // theme, skin, trail, effect, powerup
  price       Int                       // Em Maçãs
  rarity      String  @default("common") // common, rare, epic, legendary
  data        Json                      // Configurações visuais do item
  active      Boolean @default(true)
  createdAt   DateTime @default(now())

  purchases Purchase[]
  inventory Inventory[]
}

model Purchase {
  id          String   @id @default(uuid())
  applesSpent Int
  createdAt   DateTime @default(now())

  user           User     @relation(fields: [userId], references: [id])
  userId         String
  item           ShopItem @relation(fields: [itemId], references: [id])
  itemId         String
  stripePaymentId String?                // Se comprado com dinheiro real

  @@index([userId])
}

model Inventory {
  id         String   @id @default(uuid())
  equipped   Boolean  @default(false)
  acquiredAt DateTime @default(now())

  user   User     @relation(fields: [userId], references: [id])
  userId String
  item   ShopItem @relation(fields: [itemId], references: [id])
  itemId String

  @@unique([userId, itemId])
}

model RefreshToken {
  id        String   @id @default(uuid())
  token     String   @unique             // Hashed com bcrypt
  expiresAt DateTime
  createdAt DateTime @default(now())

  user   User   @relation(fields: [userId], references: [id], onDelete: Cascade)
  userId String

  @@index([userId])
}

model Season {
  id        Int      @id @default(autoincrement())
  name      String
  startDate DateTime
  endDate   DateTime
  isActive  Boolean  @default(true)
  createdAt DateTime @default(now())

  @@index([isActive])
}

model DailyLogin {
  id        String   @id @default(uuid())
  date      DateTime @unique
  applesEarned Int
  createdAt DateTime @default(now())

  user   User   @relation(fields: [userId], references: [id])
  userId String

  @@unique([userId, date])
}
```

---

## Endpoints da API

### Auth (`/api/auth`)

| Método | Rota | Descrição | Auth |
|---|---|---|---|
| POST | `/auth/register` | Cadastro (username, email, password) | Público |
| POST | `/auth/login` | Login → access token (15min) + refresh token (7d) | Público |
| POST | `/auth/refresh` | Renovar access token | Refresh token |
| POST | `/auth/logout` | Invalidar refresh token | Autenticado |
| GET | `/auth/me` | Dados do usuário logado | Autenticado |

### Users (`/api/users`)

| Método | Rota | Descrição | Auth |
|---|---|---|---|
| GET | `/users/:id` | Perfil público de um jogador | Público |
| PATCH | `/users/me` | Atualizar username, avatar | Autenticado |
| GET | `/users/me/stats` | Estatísticas detalhadas | Autenticado |

### Scores (`/api/scores`)

| Método | Rota | Descrição | Auth |
|---|---|---|---|
| POST | `/scores` | Submeter score (com anti-cheat validation) | Autenticado |
| GET | `/scores/leaderboard` | Top 100 global (?season=N&mode=classic) | Público |
| GET | `/scores/my` | Meus scores por temporada | Autenticado |
| GET | `/scores/my/best` | Meu melhor score por modo | Autenticado |

### Leaderboard (`/api/leaderboard`)

| Método | Rota | Descrição | Auth |
|---|---|---|---|
| GET | `/leaderboard` | Ranking atual (top 100 + posição do jogador) | Público |
| GET | `/leaderboard/season/:id` | Ranking de uma temporada específica | Público |
| GET | `/leaderboard/seasons` | Lista de temporadas | Público |

### Shop (`/api/shop`)

| Método | Rota | Descrição | Auth |
|---|---|---|---|
| GET | `/shop/items` | Listar itens (?type=theme&rarity=rare) | Público |
| GET | `/shop/items/:id` | Detalhes de um item | Público |
| POST | `/shop/buy` | Comprar item com Maçãs | Autenticado |
| GET | `/shop/daily` | Item do dia (desconto) | Público |

### Inventory (`/api/inventory`)

| Método | Rota | Descrição | Auth |
|---|---|---|---|
| GET | `/inventory` | Meu inventário | Autenticado |
| PATCH | `/inventory/:id/equip` | Equipar item | Autenticado |
| PATCH | `/inventory/:id/unequip` | Desequipar item | Autenticado |

### Payments (`/api/payments`)

| Método | Rota | Descrição | Auth |
|---|---|---|---|
| GET | `/payments/packages` | Pacotes de Maçãs disponíveis | Público |
| POST | `/payments/checkout` | Criar sessão Stripe Checkout | Autenticado |
| POST | `/payments/webhook` | Webhook Stripe (confirma pagamento) | Stripe signature |

### Ads (`/api/ads`)

| Método | Rota | Descrição | Auth |
|---|---|---|---|
| POST | `/ads/reward` | Verificar recompensa de ad assistido | Autenticado |
| GET | `/ads/daily-limit` | Quantos ads restantes hoje | Autenticado |

---

## Game Design — Economia e Viciabilidade

### Moeda: Maçãs 🍎

**Como ganhar (gratuito):**

| Fonte | Quantidade | Frequência |
|---|---|---|
| Jogar (baseado em score) | 1 Maçã por 10 pontos | A cada partida |
| Daily login | 10-50 Maçãs (crescente com streak) | 1x/dia |
| Daily challenge | 30-100 Maçãs | 1x/dia |
| Achievements | 50-500 Maçãs | Único |
| Season rewards (top 100) | 100-5000 Maçãs | Semanal |
| Rewarded ad | 50 Maçãs | 5x/dia |

**Como gastar:**

| Item | Preço (Maçãs) | Tipo |
|---|---|---|
| Tema de cor | 200-1000 | Cosmético |
| Skin da cobrinha | 300-800 | Cosmético |
| Trail effect | 500-1500 | Cosmético |
| Efeito de morte | 400-1200 | Cosmético |
| Power-up (uso único) | 50-200 | Gameplay |

**Pacotes premium (Stripe):**

| Pacote | Preço (BRL) | Maçãs | Bônus |
|---|---|---|---|
| Pote Pequeno | R$ 4,90 | 100 | — |
| Pote Médio | R$ 19,90 | 500 | +10% |
| Pote Grande | R$ 39,90 | 1200 | +20% |
| Cesto de Maçãs | R$ 79,90 | 2800 | +30% |

### Loops de Engajamento

```
Core Loop:  Jogar → Ganhar Maçãs → Comprar cosméticos → Personalizar → Jogar mais

Daily Loop: Login → Streak bonus → Daily challenge → Rewarded ads → Maçãs

Season Loop: 7 dias → Subir ranking → Rewards de temporada → Reset → Recomeçar
```

### Modos de Jogo

| Modo | Descrição | Desbloqueio |
|---|---|---|
| Classic | Clássico com paredes e obstáculos | Livre |
| Timed | 60 segundos, máximo de pontos | Nível 3 |
| Endless | Sem paredes, velocidade cresce infinitamente | Nível 5 |
| Zen | Sem morte, sem pontuação, só relaxar | Nível 1 |

### Sistema de Temporadas

- **Duração:** 7 dias (segunda a domingo)
- **Reset:** Scores zerados a cada temporada
- **Rewards:** Top 100 ganham Maçãs + badge exclusiva
- **Tiers:** Bronze (top 100%), Silver (top 50%), Gold (top 20%), Platinum (top 5%), Diamond (top 1%)
- **Badges:** Aparecem no perfil e no leaderboard

### Achievements (30+ exemplos)

| Conquista | Condição | Recompensa |
|---|---|---|
| Primeira Mordida | Comer 1 comida | 10 Maçãs |
| Gula | Comer 50 comidas em 1 partida | 50 Maçãs |
| Sobrevivente | Alcançar score 100 | 100 Maçãs |
| Lenda | Alcançar score 500 | 500 Maçãs |
| Semanal | Jogar 7 dias seguidos | 200 Maçãs |
| Colecionador | Comprar 10 itens na loja | 300 Maçãs |
| Speed Demon | Completar modo Timed com 50+ pts | 150 Maçãs |
| Perfeccionista | Não bater em nada por 2 min | 100 Maçãs |

---

## Anti-Cheat System

### Validação Server-Side (obrigatória)

```typescript
// Regras de validação
const ANTI_CHEAT = {
  maxScorePerSecond: 15,        // Máximo de pontos por segundo
  minGameDuration: 5000,        // Duração mínima: 5 segundos
  maxGameDuration: 600000,      // Duração máxima: 10 minutos
  maxMovesPerSecond: 20,        // Máximo de inputs por segundo
  scoreSubmissionCooldown: 10,  // 10 segundos entre submissões
  maxDailySubmissions: 100,     // Máximo de scores por dia
};
```

### Camadas de Proteção

1. **Rate limiting** — `@nestjs/throttler` global + per-user score limit
2. **Bounds check** — Score, duração e moves dentro de limites plausíveis
3. **HMAC signing** — Client envia game data + signature, server verifica
4. **Replay validation** — Armazena inputs, replay server-side (futuro)
5. **Statistical detection** — Flag scores > 3 desvios padrão da média
6. **Manual review** — Scores flagged ficam pendentes até aprovação

---

## PWA Configuration

### manifest.json

```json
{
  "name": "Snake3 - Classic Snake Game",
  "short_name": "Snake3",
  "description": "The classic snake game, reimagined",
  "start_url": "/",
  "display": "standalone",
  "orientation": "portrait",
  "background_color": "#0f380f",
  "theme_color": "#306230",
  "icons": [
    { "src": "/assets/icons/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/assets/icons/icon-512.png", "sizes": "512x512", "type": "image/png" }
  ]
}
```

### Service Worker Strategy

- **Cache First:** Assets estáticos (JS, CSS, imagens, fontes)
- **Network First:** API calls (leaderboard, auth) com fallback para cache
- **Offline:** Game funcional offline (modo local, scores salvos localmente e sincronizados quando online)

---

## Segurança

| Aspecto | Implementação |
|---|---|
| Passwords | bcrypt (12 rounds) |
| JWT access token | 15 min TTL, HS256 |
| JWT refresh token | 7 dias, hashed no DB, rotação automática |
| CORS | Restringir ao domínio do frontend |
| Rate limiting | Global (60 req/min) + score-specific (1/10s) |
| Input validation | DTOs com class-validator |
| SQL injection | Prisma (parameterized queries) |
| XSS | Sanitização de inputs, CSP headers |
| Stripe webhooks | Verificação de assinatura |
| Environment vars | .env nunca commitado |

---

## Fases de Desenvolvimento

### Fase 1 — Fundação (MVP) ~2-3 semanas

| # | Tarefa | Prioridade |
|---|---|---|
| 1.1 | Criar estrutura do monorepo (npm workspaces) | Alta |
| 1.2 | Configurar Docker (Dockerfiles, docker-compose.yml, docker-compose.dev.yml) | Alta |
| 1.3 | Configurar Nginx (Dockerfile, nginx.conf) | Alta |
| 1.4 | Scaffold NestJS API (módulos, PrismaService) | Alta |
| 1.5 | Schema Prisma + migrations | Alta |
| 1.6 | Auth module (register, login, JWT, refresh) | Alta |
| 1.7 | User module (perfil, stats) | Alta |
| 1.8 | Score module (submissão, anti-cheat, leaderboard) | Alta |
| 1.9 | Leaderboard module (top 100, temporadas) | Alta |
| 1.10 | PWA setup (manifest, service worker, ícones) | Média |
| 1.11 | Frontend: tela de login/cadastro | Alta |
| 1.12 | Frontend: tela de ranking/leaderboard | Alta |
| 1.13 | Frontend: integração com API (auth flow) | Alta |
| 1.14 | Seed data (shop items iniciais) | Média |
| 1.15 | Testar Docker deploy completo | Alta |
| 1.16 | Deploy em produção (Railway/Render) | Alta |

### Fase 2 — Monetização ~2 semanas

| # | Tarefa | Prioridade |
|---|---|---|
| 2.1 | Sistema de Maçãs (ganhar por score, daily, ads) | Alta |
| 2.2 | Shop module (listar, comprar itens) | Alta |
| 2.3 | Inventory module (equipar/desequipar) | Alta |
| 2.4 | Frontend: tela da loja | Alta |
| 2.5 | Frontend: inventário e personalização | Alta |
| 2.6 | Stripe integration (checkout, webhook) | Alta |
| 2.7 | Frontend: tela de compra de Maçãs | Alta |
| 2.8 | Rewarded ads (Unity Ads Web SDK) | Média |
| 2.9 | Item do dia (desconto rotativo) | Baixa |

### Fase 3 — Engajamento ~2 semanas

| # | Tarefa | Prioridade |
|---|---|---|
| 3.1 | Modo Timed (60 segundos) | Alta |
| 3.2 | Modo Endless (velocidade crescente) | Alta |
| 3.3 | Modo Zen (sem morte) | Média |
| 3.4 | Power-ups (Escudo, Slow-Mo, 2x Score, Magnet) | Alta |
| 3.5 | Daily challenges (desafios diários) | Alta |
| 3.6 | Achievements (30+ conquistas) | Alta |
| 3.7 | Streak system (login consecutivos) | Alta |
| 3.8 | XP & Level system | Média |
| 3.9 | Frontend: seleção de modo | Alta |
| 3.10 | Frontend: tela de achievements | Média |

### Fase 4 — Social & Retenção (futuro)

| # | Tarefa | Prioridade |
|---|---|---|
| 4.1 | Sistema de amigos | Alta |
| 4.2 | Clans/Times | Média |
| 4.3 | Torneios semanais | Média |
| 4.4 | Multiplayer real-time (WebSocket) | Alta |
| 4.5 | Push notifications | Média |
| 4.6 | Social share (WhatsApp, Twitter) | Baixa |

---

## Variáveis de Ambiente

```env
# Database
DATABASE_URL=postgresql://postgres:password@db:5432/snake3
DB_PASSWORD=your_secure_password

# JWT
JWT_SECRET=your_jwt_secret_min_32_chars
JWT_REFRESH_SECRET=your_jwt_refresh_secret_min_32_chars

# Stripe
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
STRIPE_PUBLISHABLE_KEY=pk_test_...

# Redis
REDIS_URL=redis://redis:6379

# App
NODE_ENV=production
APP_URL=https://snake3.app
CORS_ORIGIN=https://snake3.app
```

---

## Custos Estimados (MVP)

| Item | Custo Mensal |
|---|---|
| Railway (API + DB) | ~$5-10 (free tier disponível) |
| PostgreSQL (Railway) | Incluído acima |
| Redis (Upstash free) | $0 |
| Stripe | 2.9% + R$0.30 por transação |
| Domínio (.app) | ~R$100/ano |
| **Total fixo** | **~R$25-50/mês** |

---

## Próximos Passos

Após aprovação deste plano, a implementação começa pela **Fase 1**, seguindo a ordem das tarefas (1.1 → 1.16).
