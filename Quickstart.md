# Quick Start Guide

## 1. Lokale Entwicklung starten

```bash
# 1. Repository klonen
git clone https://github.com/stefan-ffr/money-manager.git
cd money-manager

# 2. Environment Variables setzen
cp .env.example .env
nano .env  # Bearbeite mit deinen Werten

# 3. Docker Compose starten
docker compose up -d

# 4. URLs:
# Frontend: http://localhost:3000
# Backend API: http://localhost:8000
# API Docs: http://localhost:8000/docs
```

## 2. Telegram Bot einrichten

```bash
# 1. Bot erstellen bei @BotFather auf Telegram
# 2. Token kopieren in .env
TELEGRAM_BOT_TOKEN=dein_token_hier

# 3. Deine User ID herausfinden
# Sende eine Nachricht an @userinfobot
TELEGRAM_ALLOWED_USERS=deine_user_id_hier

# 4. Bot neu starten
docker compose restart telegram-bot
```

## 3. Erste Schritte

### Konto erstellen

```bash
curl -X POST http://localhost:8000/api/v1/accounts \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Girokonto",
    "type": "checking",
    "balance": 1000.00
  }'
```

### Transaktion erstellen

```bash
curl -X POST http://localhost:8000/api/v1/transactions \
  -H "Content-Type: application/json" \
  -d '{
    "account_id": 1,
    "date": "2024-12-01",
    "amount": -45.50,
    "description": "Einkauf"
  }'
```

### Rechnung per Telegram senden

- Sende PDF/Foto an deinen Bot
- Bot erstellt provisorische Buchung
- Bestätige mit Button

## 4. Bank CSV Import

```bash
# 1. Konto für Auto-Import konfigurieren
curl -X POST http://localhost:8000/api/v1/import/bank/setup \
  -H "Content-Type: application/json" \
  -d '{
    "account_id": 1,
    "bank_name": "PostFinance",
    "bank_identifier": "CH9300762011623852957",
    "enable_auto_import": true
  }'

# 2. CSV importieren (automatisches Matching!)
curl -X POST http://localhost:8000/api/v1/import/bank/import \
  -F "file=@postfinance_export.csv" \
  -F "auto_match=true"
```

**Unterstützte Banken:** PostFinance, UBS, Raiffeisen, ZKB, Credit Suisse

## 5. Production Deployment

### Docker Compose auf Server

```bash
# Auf deinem Server
git clone https://github.com/stefan-ffr/money-manager.git
cd money-manager

# Environment setzen
cp .env.example .env
nano .env

# Production starten
docker compose up -d
```

### Mit Traefik für HTTPS

Kommentiere den Traefik Service in [docker-compose.yml](../docker-compose.yml) ein und konfiguriere:

```yaml
environment:
  ACME_EMAIL: deine-email@example.com
```

## 6. Federation Setup (Optional)

```bash
# 1. Keypair generieren
docker compose exec backend python -c "
from app.federation.crypto import generate_key_pair
generate_key_pair()
"

# 2. Domain in .env setzen
INSTANCE_DOMAIN=money.example.com
FEDERATION_ENABLED=true
```

## Troubleshooting

### Port bereits belegt?

Ändere Ports in `docker-compose.yml`:

```yaml
ports:
  - 3001:3000  # Frontend
  - 8001:8000  # Backend
```

### Database Migration Fehler?

```bash
docker compose exec backend alembic upgrade head
```

### Telegram Bot antwortet nicht?

```bash
# Logs prüfen
docker compose logs telegram-bot

# User ID korrekt?
docker compose exec backend python -c "
from app.core.config import settings
print(settings.get_allowed_telegram_users())
"
```

## Nächste Schritte

- Lese die vollständigen [Features](Features)
- Verstehe die [Architecture](Architecture)
- Konfiguriere [Security](Security)
- Checke die [Roadmap](Roadmap)
