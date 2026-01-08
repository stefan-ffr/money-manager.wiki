# Troubleshooting

Lösungen für häufige Probleme und Fehler.

## Installation & Setup

### Port bereits belegt

**Problem:** `Error: Port 3000 already in use`

**Lösung:**
```bash
# Ändere Ports in docker-compose.yml
ports:
  - 3001:3000  # Frontend
  - 8001:8000  # Backend
```

### Database Migration Fehler

**Problem:** `alembic.util.exc.CommandError: Can't locate revision`

**Lösung:**
```bash
docker compose exec backend alembic upgrade head
```

### Docker Container startet nicht

**Problem:** Container beendet sich sofort

**Lösung:**
```bash
# Logs prüfen
docker compose logs backend
docker compose logs frontend
docker compose logs db

# Alle Container neu bauen
docker compose down
docker compose build --no-cache
docker compose up -d
```

## Telegram Bot

### Bot antwortet nicht

**Problem:** Bot sendet keine Nachrichten

**Checkliste:**
- [ ] Token korrekt in `.env`?
- [ ] User ID in `TELEGRAM_ALLOWED_USERS`?
- [ ] Bot Container läuft? `docker compose ps telegram-bot`
- [ ] Logs prüfen: `docker compose logs telegram-bot`

**Lösung:**
```bash
# User ID prüfen
docker compose exec backend python -c "
from app.core.config import settings
print(settings.get_allowed_telegram_users())
"

# Bot neu starten
docker compose restart telegram-bot

# Logs live anschauen
docker compose logs -f telegram-bot
```

### OCR funktioniert nicht

**Problem:** Tesseract erkennt keinen Text

**Lösung:**
1. Prüfe ob Tesseract installiert ist:
   ```bash
   docker compose exec telegram-bot which tesseract
   ```

2. Falls nicht installiert, füge zu `Dockerfile` hinzu:
   ```dockerfile
   RUN apt-get update && apt-get install -y tesseract-ocr
   ```

3. Container neu bauen:
   ```bash
   docker compose build telegram-bot
   docker compose up -d telegram-bot
   ```

### Receipt Upload schlägt fehl

**Problem:** File upload error

**Lösung:**
```bash
# Prüfe ob receipts/ Verzeichnis existiert
docker compose exec backend ls -la /app/receipts

# Erstelle falls nicht vorhanden
docker compose exec backend mkdir -p /app/receipts

# Setze Permissions
docker compose exec backend chmod 777 /app/receipts
```

## Federation

### Federation Test schlägt fehl

**Problem:** Kann andere Instanz nicht erreichen

**Mögliche Ursachen:**
- ❌ URL falsch (muss https:// haben)
- ❌ Instanz ist offline
- ❌ Firewall blockiert
- ❌ Falsche Domain/Port

**Debug:**
```bash
# Von Server testen
curl https://other-instance.com/.well-known/money-instance

# Sollte JSON zurückgeben
```

**Lösung:**
1. Prüfe INSTANCE_DOMAIN in `.env`
2. Prüfe Federation aktiviert: `FEDERATION_ENABLED=true`
3. Prüfe Firewall öffnet Port 443
4. Teste DNS-Auflösung: `nslookup other-instance.com`

### Public Key Fehler

**Problem:** `Invalid signature from mirror`

**Lösung:**
1. Public Key neu abrufen:
   ```bash
   curl https://mirror.example.com/.well-known/money-instance
   ```

2. Mirror Instance updaten mit neuem Public Key

3. Keys neu generieren (falls nötig):
   ```bash
   docker compose exec backend python -c "
   from app.federation.crypto import generate_key_pair
   generate_key_pair()
   "
   ```

### Cross-Instance Rechnung kommt nicht an

**Problem:** Andere Instanz empfängt keine Rechnungen

**Debug:**
```bash
# Backend Logs prüfen
docker compose logs backend | grep federation

# Network connectivity testen
docker compose exec backend curl https://other-instance.com/health
```

**Lösung:**
1. Prüfe ob beide Instanzen online sind
2. Prüfe Public Keys sind korrekt eingetragen
3. Prüfe Firewall Rules
4. Retry manuell über API

## Bank Import

### "Unknown bank format"

**Problem:** CSV Header nicht erkannt

**Lösung:**
```bash
# Check CSV Header
head -1 your_file.csv

# Manuell Bank angeben (future feature)
curl -F "file=@file.csv" -F "bank=postfinance"
```

### "No matching account found"

**Problem:** Account hat keinen bank_identifier gesetzt

**Lösung:**
```bash
# Setup Bank Identifier
curl -X POST http://localhost:8000/api/v1/import/bank/setup \
  -H "Content-Type: application/json" \
  -d '{
    "account_id": 1,
    "bank_identifier": "CH9300762011623852957",
    "enable_auto_import": true
  }'
```

### Encoding Error

**Problem:** `UnicodeDecodeError: 'utf-8' codec can't decode`

**Lösung:**
```bash
# Convert to UTF-8
iconv -f ISO-8859-1 -t UTF-8 input.csv > output.csv

# Dann import
curl -F "file=@output.csv" http://localhost:8000/api/v1/import/bank/import
```

### Zu viele Duplicates

**Problem:** Fast alle Transaktionen werden als Duplicate übersprungen

**Ursache:** CSV enthält alte Transaktionen

**Lösung:**
- Normal! System überspringt Duplikate automatisch
- Check: `duplicates_skipped` in Response
- Tipp: Bank CSVs ab letztem Import-Datum exportieren

## Mirror Instances

### Sync läuft nicht

**Problem:** Letzter Sync vor Stunden

**Debug:**
```bash
# Backend Logs
docker compose logs backend | grep "Replication Sync"

# Scheduler läuft?
docker compose logs backend | grep "Background sync scheduler"
```

**Lösung:**
1. Prüfe `REPLICATION_ENABLED=true` in `.env`
2. Prüfe Mirror erreichbar: Test-Button in UI nutzen
3. Manuell Sync auslösen:
   ```bash
   curl -X POST http://localhost:8000/api/v1/replication/sync-all
   ```

### Konflikte häufen sich

**Problem:** Zu viele Konflikte

**Lösung:**
1. Wechsel zu `primary_wins` Strategie
2. Reduziere Sync-Intervall (z.B. auf 1 Minute)
3. Nutze nur eine Instanz aktiv (andere als read-only)

### Performance-Probleme

**Problem:** Sync dauert zu lange

**Lösung:**
1. Erhöhe Sync-Intervall
2. Optimiere Datenbank-Indizes
3. Nutze `push` oder `pull` statt `bidirectional`

## API & Backend

### 401 Unauthorized

**Problem:** API Request wird abgelehnt

**Lösung:**
```bash
# Check Token
curl -X POST http://localhost:8000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": "user", "password": "pass"}'

# Nutze Token in Requests
TOKEN="eyJ0..."
curl -H "Authorization: Bearer ${TOKEN}" \
  http://localhost:8000/api/v1/accounts
```

### CORS Error

**Problem:** `Access-Control-Allow-Origin` error im Browser

**Lösung:**
```python
# backend/app/main.py - CORS Origins prüfen
app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "http://localhost:3000",
        "https://money.example.com",  # Deine Domain hinzufügen
    ],
)
```

### 500 Internal Server Error

**Problem:** API gibt 500 zurück

**Debug:**
```bash
# Backend Logs
docker compose logs -f backend

# Database Connection testen
docker compose exec backend python -c "
from app.core.database import engine
with engine.connect() as conn:
    print('DB Connection OK')
"
```

## Frontend

### Weiße Seite / Build Error

**Problem:** Frontend zeigt nur weiße Seite

**Lösung:**
```bash
# Logs prüfen
docker compose logs frontend

# Node modules neu installieren
docker compose exec frontend rm -rf node_modules
docker compose exec frontend npm install

# Container neu bauen
docker compose build frontend
docker compose up -d frontend
```

### API Calls funktionieren nicht

**Problem:** `Failed to fetch` Error

**Debug:**
1. Prüfe `VITE_API_URL` in `.env`
2. Prüfe Backend läuft: `curl http://localhost:8000/health`
3. Browser DevTools → Network Tab → Requests anschauen

**Lösung:**
```bash
# .env prüfen
VITE_API_URL=http://localhost:8000

# Frontend neu starten
docker compose restart frontend
```

## Database

### Connection refused

**Problem:** `could not connect to server: Connection refused`

**Lösung:**
```bash
# Prüfe ob PostgreSQL läuft
docker compose ps db

# Database Container logs
docker compose logs db

# Database neu starten
docker compose restart db
```

### Migration Fehler

**Problem:** `Target database is not up to date`

**Lösung:**
```bash
# Alembic upgrade
docker compose exec backend alembic upgrade head

# Falls Fehler, check migration files
docker compose exec backend alembic history

# Reset database (⚠️ löscht alle Daten!)
docker compose down -v
docker compose up -d
```

## Production

### Let's Encrypt Certificate Error

**Problem:** `acme: error: 403`

**Lösung:**
1. Prüfe Domain zeigt auf Server IP
2. Prüfe Port 80 ist offen (für Challenge)
3. Prüfe Email in `.env` gesetzt: `ACME_EMAIL=your@email.com`

### HTTPS Redirect Loop

**Problem:** Endlose Redirects

**Lösung:**
```nginx
# nginx.conf - X-Forwarded-Proto prüfen
proxy_set_header X-Forwarded-Proto $scheme;
```

### Performance Issues

**Problem:** API antwortet langsam

**Debug:**
1. Database Queries optimieren
2. Indizes hinzufügen
3. Connection Pooling prüfen

**Lösung:**
```bash
# More workers
command: uvicorn app.main:app --host 0.0.0.0 --workers 4

# Database connection pool erhöhen
pool_size=20
max_overflow=10
```

## Logs & Debugging

### Alle Logs anschauen

```bash
# Alle Services
docker compose logs -f

# Nur Backend
docker compose logs -f backend

# Nur letzte 100 Zeilen
docker compose logs --tail=100 backend

# Mit Timestamps
docker compose logs -f -t backend
```

### Container Status prüfen

```bash
# Status aller Container
docker compose ps

# Detailed info
docker compose ps -a

# Resource usage
docker stats
```

### Database Backup

```bash
# Backup erstellen
docker compose exec db pg_dump -U money money > backup.sql

# Backup wiederherstellen
cat backup.sql | docker compose exec -T db psql -U money money
```

## Getting Help

Wenn nichts hilft:

1. **GitHub Issues:** https://github.com/stefan-ffr/money-manager/issues
2. **Discussions:** https://github.com/stefan-ffr/money-manager/discussions
3. **Logs sammeln:**
   ```bash
   docker compose logs > all-logs.txt
   docker compose ps > container-status.txt
   ```
4. Issue erstellen mit:
   - Fehlerbeschreibung
   - Logs
   - Docker Version
   - OS Info

## Weitere Informationen

- [Quickstart](Quickstart) - Setup Guide
- [Configuration](Configuration) - Settings
- [Security](Security) - Security Features
- [Architecture](Architecture) - Technical Details
