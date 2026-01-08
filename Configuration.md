# Configuration

Die Settings Page ist das zentrale Control Panel für alle Konfigurationen.

## Settings Page Übersicht

Die Settings Page ist in **6 Tabs** unterteilt:

```
┌─────────────────────────────────────────────────┐
│ Allgemein | Federation | Mirrors | Telegram | Kategorien | Sicherheit │
└─────────────────────────────────────────────────┘
```

Zugriff: `http://localhost:3000/settings`

## Tab 1: Allgemeine Einstellungen

### Standardwährung
- **CHF** - Schweizer Franken (Standard)
- **EUR** - Euro
- **USD** - US Dollar
- **THB** - Thai Baht
- **BTC** - Bitcoin
- *15+ weitere Währungen*

### Datumsformat
- **DD.MM.YYYY** - 07.12.2024 (Schweizer Standard)
- **MM/DD/YYYY** - 12/07/2024 (US Format)
- **YYYY-MM-DD** - 2024-12-07 (ISO Standard)

### Sprache
- Deutsch (Standard)
- English
- Français
- Italiano

### Theme
- **Hell** - Light Mode
- **Dunkel** - Dark Mode
- **System** - Folgt OS Einstellung

### Email-Benachrichtigungen
- ☑️ Aktiviert: Erhalte Emails für wichtige Events
- ☐ Deaktiviert: Keine Email-Benachrichtigungen

## Tab 2: Federation Einstellungen

### Deine Instanz

```
Domain: money.babsyit.ch
Status: ✅ Aktiviert
```

Deine Instanz-Adresse: `stefan@money.babsyit.ch`

### RSA Key-Pair

**Was ist das?**
- Wie SSH: Public/Private Key für sichere Kommunikation
- Public Key wird veröffentlicht
- Private Key bleibt geheim

**"Neue Keys generieren" Button:**
- Generiert neues Key-Pair
- ⚠️ Achtung: Alte Signaturen werden ungültig!
- Nur bei Kompromittierung nötig

### Verbindung testen

```
Input: https://money.example.com
Button: [Testen]

Ergebnis:
✅ Verbindung erfolgreich!
   Instanz ID: money.example.com

ODER

❌ Verbindung fehlgeschlagen
   Error: Connection timeout
```

### Vertrauenswürdige Instanzen

Liste von Instanzen die automatisch akzeptiert werden:
- Rechnungen werden NICHT rot markiert
- Direkt als "confirmed" gespeichert
- Nutzen für: Familie, enge Freunde, Team

## Tab 3: Mirror Instanzen

**Mirror Instanzen = Gespiegelte Kopien deiner Daten**

### Warum Mirror Instances?
1. **Backup** - Automatische Datensicherung
2. **High Availability** - Bei Ausfall zu Mirror wechseln
3. **Geo-Distribution** - Schnellerer Zugriff weltweit

### Mirror hinzufügen

**Form:**
```
URL: https://mirror.example.com

Priorität: 2
   ℹ️ 1 = Primary, 2+ = Secondary

Sync Richtung:
   ↔️ Bidirektional  (beide Richtungen)
   → Push Only      (nur zu Mirror)
   ← Pull Only      (nur von Mirror)

[Hinzufügen Button]
```

### Wie funktioniert Sync?

**Automatisch:**
- Alle 5 Minuten Background Sync
- Nur Änderungen seit letztem Sync
- Konflikt-Resolution automatisch

**Conflict Resolution:**
- **Last Write Wins** - Neuester Timestamp gewinnt
- **Primary Wins** - Primary Instance ist Quelle
- **Manual** - Du entscheidest manuell

Siehe [Mirror Instances](Mirror-Instances) für Details.

## Tab 4: Telegram Bot Einstellungen

**Telegram Bot = Rechnungen per Telegram schicken**

### Bot Token

```
Token: ***************
   ℹ️ Token wird in Environment Variables gespeichert
```

**Wo finde ich meinen Token?**
1. Gehe zu [@BotFather](https://t.me/botfather)
2. Sende `/newbot`
3. Folge Anleitung
4. Kopiere Token in `.env` File

### Erlaubte User IDs

**Liste von User IDs die den Bot nutzen dürfen:**
```
123456789    [Entfernen]
987654321    [Entfernen]
```

**Deine User ID finden:**
1. Gehe zu [@userinfobot](https://t.me/userinfobot)
2. Sende `/start`
3. Bot zeigt deine User ID

### Features

**☑️ OCR für Rechnungen aktivieren (Tesseract)**
- Automatische Text-Extraktion aus Fotos
- Erkennt Betrag, Datum, Beschreibung

**☐ Automatische Bestätigung**
- Wenn aktiviert: Keine rote Markierung
- Direkt als "confirmed" gespeichert
- ⚠️ Nicht empfohlen!

### Setup Anleitung

1. Erstelle Bot bei @BotFather
2. Token in `.env` File
3. User ID holen von @userinfobot
4. User ID in `.env` File
5. Bot Container restart: `docker compose restart telegram-bot`

## Tab 5: Kategorie EasyTax Mapping

**Kategorien = Ordnung in deinen Transaktionen**
**EasyTax = Schweizer Steuersoftware**

### EasyTax Export

**Button:** `📊 CSV Exportieren`
- Lädt CSV-File herunter
- Kann direkt in EasyTax importiert werden

### Kategorie-Tabelle

```
┌─────────────────────────────────────────────┐
│ Kategorie        │ EasyTax Code │ Aktionen │
├─────────────────────────────────────────────┤
│ Miete           │ 3100         │ ✏️ 🗑️   │
│ Versicherungen  │ 3200         │ ✏️ 🗑️   │
│ Verpflegung     │ 3300         │ ✏️ 🗑️   │
│ Transport       │ 3400         │ ✏️ 🗑️   │
└─────────────────────────────────────────────┘
```

**Aktionen:**
- ✏️ **Bearbeiten** - EasyTax Code ändern
- 🗑️ **Löschen** - Kategorie entfernen

### Kategorie hinzufügen

**Form:**
```
Name: _________________
EasyTax Code: _________
Parent Kategorie: [Optional]

[Speichern]
```

### Standard Kategorien

Vorgefertigte Kategorien:
- Miete & Nebenkosten
- Versicherungen
- Verpflegung
- Transport & Mobilität
- Gesundheit
- Bildung & Weiterbildung

## Tab 6: Sicherheitseinstellungen

### Passkey Authentication (WebAuthn)

```
┌─────────────────────────────────────────┐
│ 🔐 Passkey Authentication (WebAuthn)   │
│                                         │
│ Sichere biometrische Anmeldung mit:   │
│ • Face ID                               │
│ • Touch ID                              │
│ • Fingerprint                           │
│ • Hardware Keys (YubiKey)              │
│                                         │
│ ☑️ Passkey Authentication aktivieren   │
│                                         │
│ [Passkey registrieren]                 │
└─────────────────────────────────────────┘
```

**Setup:**
1. Checkbox aktivieren
2. "Passkey registrieren" klicken
3. Face ID/Touch ID nutzen
4. Fertig!

### Bestätigung erforderlich für

**Welche Auto-Entries sollen rot markiert werden?**

```
☑️ 📲 Telegram Bot Einträge
☑️ 🌐 Federation Rechnungen
☑️ 📄 CSV Import Einträge
```

**Empfehlung:** Alle aktiviert für maximale Kontrolle!

### Session Timeout

```
Dropdown:
• 30 Minuten
• 1 Stunde ✓
• 4 Stunden
• 24 Stunden
```

**Sicherheit vs. Convenience:**
- Kurz = Sicherer (30min)
- Lang = Bequemer (24h)

### Sicherheitshinweise

**Checkliste für Production:**

```
☑️ Verwende HTTPS (Traefik + Let's Encrypt)
☑️ Sichere Private Keys in /app/secrets
☑️ Aktiviere Firewall (nur Port 80/443)
☑️ Regelmäßige Database Backups
☑️ Rate Limiting für API
```

## Environment Variables

Wichtigste Variablen in `.env`:

```bash
# Database
DATABASE_URL=postgresql://user:pass@db:5432/money

# Security
SECRET_KEY=your-secret-key

# Telegram
TELEGRAM_BOT_TOKEN=bot_token
TELEGRAM_ALLOWED_USERS=123456789

# OAuth2/OIDC (optional)
OAUTH_ENABLED=true
OAUTH_CLIENT_ID=money-manager
OAUTH_CLIENT_SECRET=your-secret
OAUTH_AUTHORIZATION_URL=https://auth.example.com/...
OAUTH_TOKEN_URL=https://auth.example.com/...
OAUTH_USERINFO_URL=https://auth.example.com/...

# Federation
INSTANCE_DOMAIN=money.example.com
FEDERATION_ENABLED=true

# Replication
REPLICATION_ENABLED=true
REPLICATION_SYNC_INTERVAL_MINUTES=5
REPLICATION_CONFLICT_STRATEGY=last_write_wins

# Frontend
VITE_API_URL=http://localhost:8000
```

## Best Practices

### 1. Regelmäßig Prüfen

**Wöchentlich:**
- Offene Telegram-Einträge bestätigen
- Mirror Sync Status checken

**Monatlich:**
- Kategorien aufräumen
- EasyTax Mapping updaten

**Jährlich:**
- Federation Keys rotieren
- Security Settings reviewen

### 2. Backup Strategy

**Minimum:**
```
Primary (Dein Server)
   ↓ push
Secondary (Hetzner Cloud)
```

**Recommended:**
```
Primary (Dein Server)
   ↕ bidirectional
Secondary (Hetzner Cloud)
   ↕ bidirectional
Tertiary (Home Server)
```

### 3. Security Hardening

**Stufe 1: Basic**
- ✅ Telegram User IDs begrenzen
- ✅ Confirmation für Auto-Entries
- ✅ HTTPS aktivieren

**Stufe 2: Recommended**
- ✅ Passkey Auth aktivieren
- ✅ Session Timeout auf 1h
- ✅ Firewall konfigurieren

**Stufe 3: Paranoid**
- ✅ 2FA zusätzlich zu Passkey
- ✅ Rate Limiting strikt
- ✅ Audit Logs aktivieren

## Settings API

```bash
# Get Preferences
curl http://localhost:8000/api/v1/settings/preferences

# Update Preferences
curl -X PUT http://localhost:8000/api/v1/settings/preferences \
  -H "Content-Type: application/json" \
  -d '{"default_currency": "EUR"}'

# Get Federation Settings
curl http://localhost:8000/api/v1/settings/federation

# List Currencies
curl http://localhost:8000/api/v1/settings/currencies
```

## Weitere Informationen

- [Security](Security) - Sicherheitskonzept
- [Mirror Instances](Mirror-Instances) - Replication Guide
- [Features](Features) - Feature Overview
- API Docs: http://localhost:8000/docs
