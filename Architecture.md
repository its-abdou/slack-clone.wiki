## Stack Technique

| Catégorie | Technologie | Version |
|-----------|-------------|---------|
| **Frontend** | React | 19.1.1 |
| **Build Tool** | Vite | 7.1.7 |
| **Styling** | TailwindCSS | 4.1.16 |
| **Backend** | Express | 5.1.0 |
| **Runtime** | Node.js | 18.x |
| **Database** | MongoDB (Mongoose) | 8.16.5 |
| **Auth** | Clerk | 5.37.0 / 1.7.4 |
| **Chat** | Stream Chat | 9.14.0 / 8.60.0 |
| **Video** | Stream Video SDK | 1.19.2 |
| **Monitoring** | Sentry | 10.1.0 |
| **Jobs** | Inngest | 3.40.1 |
| **Container** | Docker | Latest |
| **CI/CD** | GitHub Actions | - |
| **Cloud** | Google Cloud Run | - |

## Structure du Projet
---

```
slack-clone/
├── backend/
│   ├── src/
│   │   ├── config/          # Configuration (DB, Stream, Inngest)
│   │   ├── controllers/     # Logique métier
│   │   ├── middleware/      # Auth middleware
│   │   ├── models/          # Schémas MongoDB
│   │   ├── routes/          # Routes API
│   │   └── server.js        # Point d'entrée
│   ├── tests/               # Tests Jest
│   └── Dockerfile
│
├── frontend/
│   ├── src/
│   │   ├── components/      # Composants React
│   │   ├── pages/           # Pages (Auth, Home, Call)
│   │   ├── providers/       # Context providers
│   │   ├── hooks/           # Custom hooks
│   │   └── lib/             # Utilitaires
│   └── Dockerfile
│
├── .github/workflows/       # CI/CD
└── docker-compose.yml

```

---

## 🔄 Flux de Données Temps Réel

### 1. Authentification Flow

```
User (Browser)
    │
    ├──> [Clerk Sign-In Widget]
    │         │
    │         ├──> POST /api/auth/sign-in (Clerk)
    │         │
    │         └──> JWT Token Generated
    │                   │
    │                   └──> Stored in Cookies/LocalStorage
    │
    └──> Frontend receives userId & session
              │
              ├──> GET /api/chat/token (Backend)
              │         │
              │         └──> Stream Token Generated (JWT)
              │
              └──> Stream Chat Client Initialized
```

### 2. Messagerie Temps Réel

```
User A                          Backend                      Stream API
  │                               │                              │
  ├─> Send Message ───────────────┤                              │
  │   (via Stream SDK)             │                              │
  │                                │─────> Webhook Event ────────>│
  │                                │       (message.new)          │
  │                                │                              │
  │                                │<───── Store in Stream DB ────┤
  │                                │                              │
  │<─── WebSocket Broadcast ───────────────────────────────────────┤
  │    (to all channel members)    │                              │
  │                                │                              │
User B receives notification       │                              │
  │                                │                              │
  └─> UI Updates (React State)    │                              │
```

### 3. Appels Vidéo

```
User A (Initiates Call)
    │
    ├──> Navigate to /call/:callId
    │         │
    │         ├──> Fetch Stream Token (GET /api/chat/token)
    │         │
    │         └──> Initialize StreamVideoClient
    │                   │
    │                   ├──> Create/Join Call (Stream API)
    │                   │
    │                   └──> WebRTC Connection Established
    │
User B (Receives Call)
    │
    ├──> Notification via Stream
    │         │
    │         └──> Navigate to /call/:callId
    │                   │
    │                   └──> Join Call (WebRTC P2P)
    │
Both Users Connected
    │
    ├──> Audio/Video Streams
    ├──> Screen Sharing
    ├──> Real-time Reactions
    └──> Call Recording (optional)
```

### 4. Background Jobs (Inngest)

```
Event Trigger                    Inngest Server              Function Handler
     │                                 │                           │
     ├──> User Created ───────────────>│                           │
     │    (Clerk Webhook)               │                           │
     │                                  │───> Queue Job ───────────>│
     │                                  │    (user.created)         │
     │                                  │                           │
     │                                  │                  ┌────────┴────────┐
     │                                  │                  │ • Upsert Stream │
     │                                  │                  │ • Add to Public │
     │                                  │                  │   Channels      │
     │                                  │                  └────────┬────────┘
     │                                  │<──── Job Complete ────────┤
     │<──── User Ready ─────────────────┤                           │
```

---

## 🔐 Sécurité

### Mesures Implémentées

1. **Authentification**
   - Clerk JWT tokens
   - Middleware `protectRoute` sur toutes les routes sensibles
   - Validation côté serveur

2. **CORS**
   - Whitelist des origines autorisées
   - Credentials: true pour cookies sécurisés

3. **Variables d'environnement**
   - Secrets stockés dans GitHub Secrets
   - Pas de hardcoding de credentials
   - Validation via `env.js`

4. **Error Monitoring**
   - Sentry pour tracking d'erreurs
   - PII (Personally Identifiable Information) excludedde logs

5. **Rate Limiting**
   - Stream API rate limits
   - Cloud Run auto-scaling

---

## 📊 Performance & Scalabilité

- **Horizontal Scaling** : Cloud Run auto-scale selon le trafic
- **CDN** : Assets statiques servis via Nginx
- **Lazy Loading** : Code splitting avec Vite
- **WebSocket** : Connexions persistantes pour temps réel
- **Database Indexing** : MongoDB indexes sur userId, channelId
- **Caching** : React Query cache côté client

---
> Retour à [Home](Home) | Précédent : [Présentation](Présentation) | Suivant : [Veille Technologique](Veille-Technologique)