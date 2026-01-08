# Cross-Instance Shared Accounts

Federation für WG & Teams - Shared Accounts über mehrere Instanzen!

## Konzept

**Das Problem:**
- Stefan nutzt `money.babsyit.ch`
- Anna nutzt `money.example.com`
- Tom nutzt `money.other.ch`
- Alle drei wohnen in einer WG

**Die Lösung:**
Ein **Shared Account** der über alle drei Instanzen synchronisiert!

```
┌────────────────────────────────────────────────┐
│         WG Haushalt (Shared Account)           │
└────────────────────────────────────────────────┘
            │
    ┌───────┼───────┐
    │       │       │
    ▼       ▼       ▼
┌────────┐ ┌────────┐ ┌────────┐
│ Stefan │ │  Anna  │ │  Tom   │
│ @babsyit│ @example│ @other │
└────────┘ └────────┘ └────────┘
```

## Ja, das funktioniert!

### Wie es funktioniert:

1. **Stefan erstellt Shared Account** auf seiner Instanz
2. **Stefan fügt Anna & Tom hinzu** mit ihren Federation-IDs:
   - `anna@money.example.com`
   - `tom@money.other.ch`
3. **System sendet Federation Request** an beide Instanzen
4. **Anna & Tom sehen Request** und akzeptieren
5. **Alle drei können:**
   - Ausgaben erfassen (Split Transactions)
   - Balance sehen (wer schuldet wem?)
   - Settlements durchführen

## Setup: Cross-Instance Shared Account

### Schritt 1: Shared Account erstellen

```bash
# Stefan auf money.babsyit.ch
curl -X POST https://money.babsyit.ch/api/v1/shared-accounts \
  -H "Content-Type: application/json" \
  -d '{
    "name": "WG Binningen Haushalt",
    "description": "Gemeinsame Ausgaben",
    "currency": "CHF"
  }'
```

**Response:**
```json
{
  "id": 1,
  "name": "WG Binningen Haushalt",
  "currency": "CHF",
  "owner": "stefan@money.babsyit.ch"
}
```

### Schritt 2: Members hinzufügen (Cross-Instance!)

```bash
# Anna hinzufügen (andere Instanz!)
curl -X POST https://money.babsyit.ch/api/v1/shared-accounts/1/members \
  -H "Content-Type: application/json" \
  -d '{
    "user_identifier": "anna@money.example.com",
    "instance_url": "https://money.example.com",
    "role": "member"
  }'

# Tom hinzufügen
curl -X POST https://money.babsyit.ch/api/v1/shared-accounts/1/members \
  -H "Content-Type: application/json" \
  -d '{
    "user_identifier": "tom@money.other.ch",
    "instance_url": "https://money.other.ch",
    "role": "member"
  }'
```

**Was passiert intern:**
1. Stefan's Instanz sendet Federation Request an Anna's Instanz
2. Anna's Instanz verifiziert Signature
3. Anna bekommt Notification
4. Anna akzeptiert → wird als Member hinzugefügt

### Schritt 3: Split Transaction erstellen

```bash
# Stefan bezahlt Miete CHF 1800
curl -X POST https://money.babsyit.ch/api/v1/shared-accounts/1/split-transaction \
  -H "Content-Type: application/json" \
  -d '{
    "paid_by": "stefan@money.babsyit.ch",
    "total_amount": 1800.00,
    "date": "2024-12-01",
    "description": "Miete Dezember",
    "category": "Rent",
    "split_type": "equal"
  }'
```

**Was passiert:**
1. System teilt CHF 1800 durch 3 = CHF 600 pro Person
2. Federation Messages an Anna & Tom
3. Anna & Tom sehen rote Markierung (pending confirmation)
4. Anna & Tom bestätigen ihre Anteile
5. Balance wird aktualisiert auf allen drei Instanzen

### Schritt 4: Balance abfragen

```bash
# Jeder auf seiner Instanz
curl https://money.babsyit.ch/api/v1/shared-accounts/1/balance  # Stefan
curl https://money.example.com/api/v1/shared-accounts/1/balance # Anna
curl https://money.other.ch/api/v1/shared-accounts/1/balance    # Tom
```

**Response (für alle gleich!):**
```json
[
  {
    "user": "stefan@money.babsyit.ch",
    "amount": 1200.00,
    "status": "owed"
  },
  {
    "user": "anna@money.example.com",
    "amount": -600.00,
    "status": "owes"
  },
  {
    "user": "tom@money.other.ch",
    "amount": -600.00,
    "status": "owes"
  }
]
```

**Interpretation:**
- Stefan hat CHF 1200 zu viel bezahlt (owed = ihm wird geschuldet)
- Anna schuldet CHF 600
- Tom schuldet CHF 600

### Schritt 5: Settlement

```bash
curl -X POST https://money.babsyit.ch/api/v1/shared-accounts/1/settle
```

**Response:**
```json
[
  {
    "from": "anna@money.example.com",
    "to": "stefan@money.babsyit.ch",
    "amount": 600.00
  },
  {
    "from": "tom@money.other.ch",
    "to": "stefan@money.babsyit.ch",
    "amount": 600.00
  }
]
```

## Sicherheit bei Cross-Instance

### RSA Signierung

Alle Federation Messages sind signiert:

```python
# Stefan's Instanz signiert Message
message = {
    "type": "split_transaction",
    "shared_account_id": 1,
    "amount": 600.00,
    "for_user": "anna@money.example.com"
}

signature = sign_with_private_key(message, stefan_private_key)

# Anna's Instanz verifiziert
stefan_public_key = get_public_key("money.babsyit.ch")
if verify_signature(message, signature, stefan_public_key):
    create_pending_transaction(message)
else:
    raise SecurityError("Invalid signature")
```

### Trust Model

**Option 1: Manual Approval (Default)**
- Jede Split Transaction muss bestätigt werden
- Rot markiert bis Bestätigung
- Sicher aber mehr Klicks

**Option 2: Trusted Instances**
```bash
# Anna markiert Stefan's Instanz als trusted
curl -X POST https://money.example.com/api/v1/settings/federation \
  -d '{
    "trusted_instances": ["money.babsyit.ch"]
  }'

# Jetzt: Keine rote Markierung mehr
```

## Use Cases

### 1. WG (Wohngemeinschaft)

```
Members: 3-5 Personen, verschiedene Instanzen
Expenses: Miete, Strom, Internet, Putzmittel
Split: Meist equal, manchmal custom (Zimmer-Größe)
Settlement: Monatlich
```

**Beispiel:**
```bash
# Miete (equal split)
POST /split-transaction
{
  "amount": 1800.00,
  "split_type": "equal"
}

# Strom (Tom hat größeres Zimmer)
POST /split-transaction
{
  "amount": 150.00,
  "split_type": "custom",
  "shares": {
    "stefan": 30,
    "anna": 30,
    "tom": 40
  }
}
```

### 2. Vereinskasse

```
Members: 10-20 Personen
Expenses: Vereinsanlässe, Material
Split: Equal oder nach Teilnahme
Settlement: Jährlich
```

### 3. Familien-Budget

```
Members: 2-4 Personen (Eltern, Kinder)
Expenses: Haushalt, Ferien, Versicherungen
Split: Custom (Eltern 50/50, Kinder anteilsmäßig)
Settlement: Kontinuierlich
```

## Synchronisation

### Wie bleibt alles sync?

**Current v1.0:**
```
Stefan erstellt Split
    ↓
Anna & Tom müssen manuell refreshen
    ↓
Nächster API Call zeigt neue Balance
```

**Future v1.2 (WebSocket):**
```
Stefan erstellt Split
    ↓
Federation Messages zu Anna & Tom
    ↓
WebSocket Update zu Clients
    ↓
UI updated automatisch
```

## Administration

### Shared Account Owner Rechte

**Owner kann:**
- Members hinzufügen/entfernen
- Settings ändern
- Alle Splits sehen und editieren
- Account löschen

**Members können:**
- Eigene Splits erstellen
- Eigene Splits bestätigen/ablehnen
- Balance sehen

### Member entfernen

```bash
DELETE /api/v1/shared-accounts/1/members/anna@money.example.com
```

**Was passiert:**
1. Balance wird final berechnet
2. Settlement Message wenn Member Schulden hat
3. Member wird entfernt
4. Federation Message an Member's Instanz

## Edge Cases

### 1. Member's Instanz ist offline

**Problem:** Tom's Instanz ist down

**Lösung:**
- Split wird trotzdem erstellt
- Tom's Anteil als "pending_federation" markiert
- Retry Logic sendet Message später nochmal
- Nach 7 Tagen: Manual Notification an Owner

### 2. Member wechselt Instanz

**Problem:** Anna wechselt von `money.example.com` zu `money.newhost.com`

**Lösung:**
```bash
PUT /api/v1/shared-accounts/1/members/anna@money.example.com
{
  "new_identifier": "anna@money.newhost.com",
  "new_instance_url": "https://money.newhost.com"
}
```

### 3. Unterschiedliche Währungen

**Current v1.0:**
- Shared Account hat **eine** Währung
- Alle Splits in dieser Währung
- Conversion muss manuell erfolgen

**Future v1.2:**
- Multi-Currency Shared Accounts
- Automatic Conversion
- Settlement in preferred Currency

## Best Practices

### 1. Start Small
- Beginne mit 2-3 Members
- Teste mit kleinen Beträgen
- Aktiviere Trust erst nach Test

### 2. Clear Naming
```
✅ "WG Binningen - Haushalt"
✅ "Familie Müller - Ferien"
✅ "Feuerwehrverein - Kasse"

❌ "Shared1"
❌ "Test"
```

### 3. Regular Settlement
- WG: Monatlich
- Verein: Quartalsweise
- Familie: Kontinuierlich

### 4. Documentation
- Description Field nutzen
- Categories setzen
- Receipts hochladen

## FAQ

**Q: Kann ich in mehreren Shared Accounts sein?**
A: Ja, unbegrenzt!

**Q: Muss ich der anderen Instanz vertrauen?**
A: Nein, alle Messages sind RSA-signiert.

**Q: Was wenn jemand nicht zahlt?**
A: Settlement zeigt who owes what. Enforcement ist social, nicht technical.

**Q: Kann ich Member ohne Zustimmung hinzufügen?**
A: Nein, Member müssen Federation Request akzeptieren.

**Q: Kosten Shared Accounts extra?**
A: Nein, komplett gratis.

## Weitere Informationen

- [Security](Security) - Security Konzept
- [API Examples](API-Examples) - API Usage
- [Features](Features) - Feature Overview
