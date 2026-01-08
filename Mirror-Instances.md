# Mirror Instances (Replication)

Gespiegelte Instanzen für automatisches Backup und High Availability.

## Was sind Mirror Instances?

Mirror Instances ermöglichen automatische Synchronisierung auf mehrere Instanzen:

- 🔄 **Automatisches Backup** - Daten werden kontinuierlich gespiegelt
- ⚡ **High Availability** - Bei Ausfall ist die andere Instanz noch da
- 🌍 **Geografische Redundanz** - Instanzen in verschiedenen Rechenzentren
- 🔐 **Verschlüsselt** - Alle Sync-Operationen sind RSA-signiert
- ⚠️ **Konfliktauflösung** - Automatisch oder manuell

## Architektur

```
┌─────────────────────┐         ┌─────────────────────┐
│ Primary Instance    │◄───────►│ Mirror Instance 1   │
│ money.example.com   │   Sync  │ mirror1.example.com │
└─────────────────────┘         └─────────────────────┘
         │                               │
         │ Bidirektional                 │
         │                               │
         ▼                               ▼
┌─────────────────────┐         ┌─────────────────────┐
│ Mirror Instance 2   │◄────────┤ Mirror Instance 3   │
│ mirror2.example.com │   Sync  │ mirror3.example.com │
└─────────────────────┘         └─────────────────────┘
```

## Sync-Richtungen

### 1. Bidirektional (↔️)
- Änderungen in **beide Richtungen**
- Standard-Einstellung
- Empfohlen für aktive Mirrors

```
Primary  ◄──────► Mirror
   ↓                ↓
 Create TX      Create TX
   │                │
   └────────────────┘
     Beide Sync
```

### 2. Push Only (→)
- Nur **lokale Änderungen** zum Mirror
- Mirror wird nicht aktiv genutzt
- Gut für reines Backup

```
Primary  ───────► Mirror
   ↓              (read-only)
 Create TX
   │
   └──────────► Backup
```

### 3. Pull Only (←)
- Nur **Änderungen vom Mirror**
- Lokale Instanz ist read-only
- Gut für Monitoring

```
Primary  ◄─────── Mirror
(read-only)          ↓
                 Create TX
```

## Setup Guide

### Schritt 1: Instanzen vorbereiten

Beide Instanzen müssen laufen:

```bash
# Instanz 1 (Primary)
INSTANCE_DOMAIN=money.example.com
FEDERATION_ENABLED=true
REPLICATION_ENABLED=true

# Instanz 2 (Mirror)
INSTANCE_DOMAIN=mirror.example.com
FEDERATION_ENABLED=true
REPLICATION_ENABLED=true
```

### Schritt 2: Public Keys austauschen

```bash
curl https://money.example.com/.well-known/money-instance
```

Response:
```json
{
  "instance_id": "money.example.com",
  "public_key": "-----BEGIN PUBLIC KEY-----\n...",
  "api_endpoint": "https://money.example.com/api/v1",
  "federation_enabled": true
}
```

### Schritt 3: Mirror Instance konfigurieren

#### Option A: Über Web UI (empfohlen)

1. Gehe zu **Settings** → **Mirror Instanzen**
2. Klicke **+ Mirror hinzufügen**
3. Fülle Formular aus:
   - **Instance URL**: `https://mirror.example.com`
   - **Instance ID**: `mirror.example.com`
   - **Public Key**: *(von Schritt 2)*
   - **Priorität**: `2` (Secondary)
   - **Sync Richtung**: `Bidirektional`
4. Klicke **Hinzufügen**

#### Option B: Über API

```bash
curl -X POST http://localhost:8000/api/v1/replication/mirrors \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d '{
    "instance_url": "https://mirror.example.com",
    "instance_id": "mirror.example.com",
    "public_key": "-----BEGIN PUBLIC KEY-----\n...",
    "sync_direction": "bidirectional",
    "priority": 2,
    "sync_enabled": true
  }'
```

### Schritt 4: Sync testen

**Manueller Sync:**
```bash
curl -X POST http://localhost:8000/api/v1/replication/mirrors/1/sync \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

**Alle Mirrors synchronisieren:**
```bash
curl -X POST http://localhost:8000/api/v1/replication/sync-all \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

**Sync-Logs anschauen:**
```bash
curl http://localhost:8000/api/v1/replication/mirrors/1/logs \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

## Konfliktauflösung

### Strategien

#### 1. Last Write Wins (Standard)
- Die **neueste Änderung** gewinnt
- Basiert auf `updated_at` Timestamp
- Einfach, aber kann zu Datenverlust führen

```python
REPLICATION_CONFLICT_STRATEGY=last_write_wins
```

#### 2. Primary Wins
- Die **Primary Instance** (Priorität 1) gewinnt immer
- Gut für Master-Slave Setup

```python
REPLICATION_CONFLICT_STRATEGY=primary_wins
```

#### 3. Manual
- Konflikte werden **gespeichert**
- Admin muss manuell entscheiden
- Sicherste Option

```python
REPLICATION_CONFLICT_STRATEGY=manual
```

### Konflikte anschauen

```bash
curl http://localhost:8000/api/v1/replication/logs/conflicts \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

Response:
```json
[
  {
    "id": 123,
    "mirror_instance_id": 1,
    "entity_type": "transaction",
    "entity_id": 456,
    "status": "conflict",
    "conflict_data": {
      "local": { "amount": "100.00", "updated_at": "2025-01-07T10:00:00" },
      "remote": { "amount": "120.00", "updated_at": "2025-01-07T10:01:00" }
    }
  }
]
```

## Background Sync

### Konfiguration

```python
# Sync alle 5 Minuten (Standard)
REPLICATION_SYNC_INTERVAL_MINUTES=5

# Sync alle 30 Minuten
REPLICATION_SYNC_INTERVAL_MINUTES=30

# Sync jede Stunde
REPLICATION_SYNC_INTERVAL_MINUTES=60
```

### Monitoring

```bash
docker compose logs backend | grep "Replication Sync"
```

Output:
```
[Replication] Background sync scheduler started (interval: 5 minutes)
[Replication Sync] Synced: 10, Failed: 0
[Replication Sync Error] Connection timeout to mirror.example.com
```

## Best Practices

### 1. Prioritäten richtig setzen

```
Priority 1 (Primary):   Aktive Production Instance
Priority 2 (Secondary): Backup Instance im gleichen DC
Priority 3 (Tertiary):  Backup Instance in anderem DC
```

### 2. Geografische Redundanz

```
┌────────────────────┐
│ Europe (Primary)   │  Priority: 1
│ money.example.com  │
└────────────────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌────────┐  ┌────────┐
│ US East│  │ Asia   │
│ Pri: 2 │  │ Pri: 3 │
└────────┘  └────────┘
```

### 3. Monitoring einrichten

Überwache:
- ✅ Sync Success Rate
- ⏱️ Sync Latency
- ⚠️ Conflict Count
- 📊 Data Volume

### 4. Backup Strategy

```
Daily:   Full Database Backup
Hourly:  Mirror Sync Check
Live:    Replication Monitoring
```

## Troubleshooting

### Sync schlägt fehl

**Problem:** Mirror ist nicht erreichbar

**Lösung:**
1. Prüfe ob Mirror online ist: `curl https://mirror.example.com/health`
2. Prüfe Firewall-Regeln
3. Prüfe DNS-Auflösung

### Public Key Fehler

**Problem:** Signatur-Verifizierung fehlgeschlagen

**Lösung:**
1. Public Key neu abrufen
2. Mirror Instance updaten
3. Erneut versuchen

### Konflikte häufen sich

**Lösung:**
1. Wechsel zu `primary_wins` Strategie
2. Reduziere Sync-Intervall
3. Nutze nur eine Instanz aktiv

## Security

### RSA-Signatur

```python
# Sender
payload = {"transactions": [...], "timestamp": "2025-01-07T10:00:00"}
signature = sign_data(json.dumps(payload))
headers = {"X-Signature": signature, "X-Instance": "money.example.com"}

# Empfänger
verify_signature(json.dumps(payload), signature, public_key)
```

### Timestamp Validation

```python
# Nur Requests der letzten 5 Minuten
if abs(request_timestamp - now()) > 5 minutes:
    raise HTTPException(401, "Request expired")
```

### HTTPS Required

⚠️ **Wichtig:** Mirror Instances NUR über HTTPS!

```yaml
labels:
  - "traefik.http.routers.money.tls=true"
  - "traefik.http.routers.money.tls.certresolver=letsencrypt"
```

## API Reference

### Create Mirror Instance

```http
POST /api/v1/replication/mirrors
Authorization: Bearer <token>

{
  "instance_url": "https://mirror.example.com",
  "instance_id": "mirror.example.com",
  "public_key": "-----BEGIN PUBLIC KEY-----\n...",
  "sync_direction": "bidirectional",
  "priority": 2,
  "sync_enabled": true
}
```

### List Mirror Instances

```http
GET /api/v1/replication/mirrors
Authorization: Bearer <token>
```

### Get Sync Logs

```http
GET /api/v1/replication/mirrors/{mirror_id}/logs?limit=100
Authorization: Bearer <token>
```

## Examples

### Example 1: Primary + Single Backup

```yaml
# Primary Instance
INSTANCE_DOMAIN=money.example.com
REPLICATION_ENABLED=true
REPLICATION_CONFLICT_STRATEGY=primary_wins

# In UI: Add Mirror
- URL: https://backup.example.com
- Priority: 2
- Direction: bidirectional
```

### Example 2: Multi-DC Setup

```yaml
# EU Primary
INSTANCE_DOMAIN=eu.money.example.com
REPLICATION_CONFLICT_STRATEGY=last_write_wins

# Mirrors:
1. US East (Priority 2, bidirectional)
2. Asia (Priority 3, pull only)
```

## Limitations (v1.1)

- ❌ Keine automatische Failover-Logik
- ❌ Keine Circular Replication Detection
- ❌ Sync nur für Transactions & Accounts

## Future Features (v1.2+)

- ✅ Automatic Failover
- ✅ Circular Dependency Detection
- ✅ Receipt/Attachment Sync
- ✅ Real-time Sync (WebSocket)

## Weitere Informationen

- [Security](Security) - Security Architektur
- [Architecture](Architecture) - API Dokumentation
- [Roadmap](Roadmap) - Feature Roadmap
