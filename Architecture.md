# Architecture

Money Manager folgt einer **vollständig API-basierten Architektur** - genau wie Cloudflare, Stripe, oder Twilio.

## Prinzip: Everything is an API

```
┌─────────────────────────────────────────────────┐
│                   API Layer                      │
│              FastAPI REST API                    │
│         /api/v1/* - All Endpoints               │
└─────────────────────────────────────────────────┘
                        │
        ┌───────────────┼───────────────┐
        │               │               │
        ▼               ▼               ▼
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│   Web UI    │  │  Mobile App │  │  CLI Tool   │
│  (React)    │  │   (Future)  │  │   (curl)    │
└─────────────┘  └─────────────┘  └─────────────┘
```

**Kernprinzip:** Das Frontend ist nur **ein Consumer** von vielen!

## API-First Benefits

### 1. Flexibilität
- Web Interface (React)
- Mobile Apps (iOS/Android)
- CLI Tools (curl, Python scripts)
- Third-Party Integrations
- Automation (n8n, Zapier)

### 2. Unabhängigkeit
- Backend kann ohne Frontend deployt werden
- Frontend kann gegen verschiedene APIs laufen
- Einfaches Testing mit Postman/Insomnia
- Mock-Daten für Frontend-Development

### 3. Skalierbarkeit
- Backend kann horizontal skalieren
- Frontend ist statisch (CDN)
- API kann LoadBalancer vorgeschaltet werden
- Microservices-ready

## Tech Stack

```
Backend:  FastAPI + SQLAlchemy + PostgreSQL 16
Frontend: React 18 + TypeScript + Tailwind CSS
Bot:      Python Telegram Bot 21.10
Deploy:   Docker Compose + Traefik
Docs:     OpenAPI/Swagger (auto-generated)
```

## Projekt-Struktur

```
money-manager/
├── backend/
│   ├── app/
│   │   ├── api/          # API Endpoints (FastAPI Routers)
│   │   │   ├── accounts.py
│   │   │   ├── transactions.py
│   │   │   ├── categories.py
│   │   │   ├── shared_accounts.py
│   │   │   ├── federation.py
│   │   │   └── settings_api.py
│   │   ├── core/         # Config & Database
│   │   │   ├── config.py
│   │   │   └── database.py
│   │   ├── models/       # SQLAlchemy Models
│   │   │   ├── account.py
│   │   │   ├── transaction.py
│   │   │   ├── category.py
│   │   │   └── shared_account.py
│   │   ├── services/     # Business Logic
│   │   │   ├── split_service.py
│   │   │   └── federation_service.py
│   │   ├── federation/   # Cryptography
│   │   │   └── crypto.py
│   │   └── main.py
│   ├── alembic/          # Database Migrations
│   ├── telegram_bot.py
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── App.tsx
│   ├── Dockerfile
│   └── nginx.conf
└── docker-compose.yml
```

## API Endpoints Overview

### Core Resources

**Accounts:**
```
GET    /api/v1/accounts
GET    /api/v1/accounts/{id}
POST   /api/v1/accounts
PUT    /api/v1/accounts/{id}
DELETE /api/v1/accounts/{id}
```

**Transactions:**
```
GET    /api/v1/transactions
POST   /api/v1/transactions
PUT    /api/v1/transactions/{id}
POST   /api/v1/transactions/{id}/receipt
GET    /api/v1/transactions/{id}/receipt
```

**Categories:**
```
GET    /api/v1/categories
POST   /api/v1/categories
GET    /api/v1/categories/easytax-export?year=2024
```

**Shared Accounts:**
```
GET    /api/v1/shared-accounts
POST   /api/v1/shared-accounts
POST   /api/v1/shared-accounts/{id}/members
POST   /api/v1/shared-accounts/{id}/split-transaction
GET    /api/v1/shared-accounts/{id}/balance
POST   /api/v1/shared-accounts/{id}/settle
```

**Federation:**
```
POST   /api/v1/federation/invoice/send
POST   /api/v1/federation/invoice/receive
GET    /.well-known/money-instance
```

Vollständige API-Dokumentation: http://localhost:8000/docs

## Database Schema

### Accounts
```sql
CREATE TABLE accounts (
    id SERIAL PRIMARY KEY,
    name VARCHAR NOT NULL,
    type VARCHAR NOT NULL,
    iban VARCHAR,
    balance NUMERIC(12, 2),
    currency VARCHAR(3) DEFAULT 'CHF'
);
```

### Transactions
```sql
CREATE TABLE transactions (
    id SERIAL PRIMARY KEY,
    account_id INTEGER REFERENCES accounts(id),
    date DATE NOT NULL,
    amount NUMERIC(12, 2) NOT NULL,
    category VARCHAR,
    description TEXT,
    status VARCHAR DEFAULT 'pending',
    receipt_path VARCHAR,
    requires_confirmation BOOLEAN DEFAULT FALSE
);
```

### Shared Accounts
```sql
CREATE TABLE shared_accounts (
    id SERIAL PRIMARY KEY,
    name VARCHAR NOT NULL,
    description TEXT,
    currency VARCHAR(3) DEFAULT 'CHF'
);

CREATE TABLE shared_account_members (
    id SERIAL PRIMARY KEY,
    shared_account_id INTEGER REFERENCES shared_accounts(id),
    user_identifier VARCHAR NOT NULL,
    instance_url VARCHAR,
    role VARCHAR DEFAULT 'member'
);
```

## Datenfluss

### Normaler Workflow
```
User → Frontend → Backend API → PostgreSQL
                      ↓
                  Receipts Storage
```

### Telegram Workflow
```
User → Telegram Bot → Backend API → PostgreSQL
                         ↓
                    OCR Processing
                         ↓
                   Receipts Storage
```

### Federation Workflow
```
Instance A → Sign Request → Instance B
    ↓                           ↓
Verify Response ← Sign Response ←
    ↓
Store Transaction
```

## Frontend Architecture

### React Query Pattern

```typescript
// frontend/src/services/api.ts
import axios from 'axios'

const API_URL = import.meta.env.VITE_API_URL

export const api = axios.create({
  baseURL: API_URL,
  headers: {
    'Content-Type': 'application/json'
  }
})

// Interceptor for auth
api.interceptors.request.use((config) => {
  const token = localStorage.getItem('token')
  if (token) {
    config.headers.Authorization = `Bearer ${token}`
  }
  return config
})

// Services
export const accountsApi = {
  list: () => api.get('/api/v1/accounts'),
  get: (id: number) => api.get(`/api/v1/accounts/${id}`),
  create: (data: AccountCreate) => api.post('/api/v1/accounts', data)
}
```

### Component Usage

```typescript
import { useQuery, useMutation } from '@tanstack/react-query'
import { accountsApi } from '../services/api'

function AccountList() {
  const { data, isLoading } = useQuery({
    queryKey: ['accounts'],
    queryFn: accountsApi.list
  })

  const createAccount = useMutation({
    mutationFn: accountsApi.create,
    onSuccess: () => {
      queryClient.invalidateQueries(['accounts'])
    }
  })

  return (
    <div>
      {data?.data.map(account => (
        <div key={account.id}>{account.name}</div>
      ))}
    </div>
  )
}
```

## CORS Configuration

```python
# backend/app/main.py
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "http://localhost:3000",      # Local dev
        "https://money.babsyit.ch",   # Production
    ],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

## API Versioning

### Current: v1
```
/api/v1/accounts
/api/v1/transactions
```

### Future: v2 (Breaking Changes)
```
/api/v2/accounts
/api/v2/transactions
```

## Deployment Architecture

### Development
```
localhost:3000 → Frontend Dev Server
localhost:8000 → Backend API
localhost:5432 → PostgreSQL
```

### Production mit Traefik
```
Internet → Traefik (443) → Backend Container (8000)
                         → Frontend Container (80)
                         → PostgreSQL Container (5432)
```

### High Availability Setup
```
Traefik Load Balancer
    ├─ Backend Instance 1
    ├─ Backend Instance 2
    └─ Backend Instance 3
         ↓
PostgreSQL Primary/Replica
```

## Multi-Currency Support

```python
# backend/app/core/currencies.py
SUPPORTED_CURRENCIES = {
    "CHF": {"name": "Schweizer Franken", "symbol": "CHF", "decimal_places": 2},
    "EUR": {"name": "Euro", "symbol": "€", "decimal_places": 2},
    "USD": {"name": "US Dollar", "symbol": "$", "decimal_places": 2},
    "THB": {"name": "Thai Baht", "symbol": "฿", "decimal_places": 2},
    "BTC": {"name": "Bitcoin", "symbol": "₿", "decimal_places": 8},
}
```

## API Response Format

### Success Response
```json
{
  "data": {
    "id": 123,
    "name": "Girokonto",
    "balance": 5432.10
  },
  "meta": {
    "timestamp": "2024-12-07T12:34:56Z",
    "version": "v1"
  }
}
```

### Error Response
```json
{
  "error": {
    "code": "INVALID_ACCOUNT",
    "message": "Account with ID 999 not found",
    "details": {
      "account_id": 999
    }
  },
  "meta": {
    "timestamp": "2024-12-07T12:34:56Z",
    "request_id": "req_abc123"
  }
}
```

## Performance Considerations

1. **Database**: Indizes auf oft genutzte Filter
2. **API**: Caching für häufige Queries
3. **Frontend**: Code Splitting, Lazy Loading
4. **Federation**: Rate Limiting, Request Queuing
5. **Files**: CDN für Receipts (optional)

## Security Architecture

- RSA Public/Private Keys für Federation
- JWT Tokens für Authentication
- HTTPS Required (Traefik + Let's Encrypt)
- Input Validation mit Pydantic
- SQL Injection Protection via SQLAlchemy

Siehe [Security](Security) für Details.

## Weitere Informationen

- [API Examples](API-Examples) - Praktische Beispiele
- [Security](Security) - Sicherheitskonzept
- [Configuration](Configuration) - Settings Guide
- API Docs: http://localhost:8000/docs
