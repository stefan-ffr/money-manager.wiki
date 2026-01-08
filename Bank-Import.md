# Bank Import

Automatische Konto-Zuordnung beim CSV-Import!

## Problem gelöst

**Das Problem:**
- Du hast 5 Konten bei verschiedenen Banken
- Jeden Monat 5 CSV Files zum Importieren
- Jedes Mal: "Welches Konto war das nochmal?"

**Die Lösung:**
Markiere deine Konten mit IBAN/Account Number → System findet automatisch das richtige Konto!

## Unterstützte Banken

### Schweizer Banken (v1.0)

| Bank | Format | Erkennungs-Feature | Status |
|------|--------|-------------------|---------|
| **PostFinance** | CSV (;) | "Buchungsdatum", "Valuta" | ✅ |
| **UBS** | CSV (,) | "Trade Date" | ✅ |
| **Raiffeisen** | CSV (;) | "Avisierungstext" | ✅ |
| **ZKB** | CSV (;) | "Wertstellung", "Belastung" | ✅ |
| **Credit Suisse** | CSV (,) | "Booking Date" | ✅ |

### Geplant (v1.2)

- Migros Bank
- Cantonal Banks
- Neobanks (Neon, Yuh, etc.)
- **ISO 20022 camt.053** (Universal!)

## Setup: Konto für Auto-Import konfigurieren

### Schritt 1: Bank Identifier setzen

```bash
curl -X POST http://localhost:8000/api/v1/import/bank/setup \
  -H "Content-Type: application/json" \
  -d '{
    "account_id": 1,
    "bank_name": "PostFinance",
    "bank_identifier": "CH9300762011623852957",
    "enable_auto_import": true
  }'
```

**Response:**
```json
{
  "message": "Bank account configured",
  "account": {
    "id": 1,
    "name": "Girokonto PostFinance",
    "bank_name": "PostFinance",
    "bank_identifier": "CH9300762011623852957",
    "auto_import_enabled": true
  }
}
```

### Schritt 2: CSV hochladen

```bash
# System findet automatisch das richtige Konto!
curl -X POST http://localhost:8000/api/v1/import/bank/import \
  -F "file=@postfinance_export.csv" \
  -F "auto_match=true"
```

**Response:**
```json
{
  "success": true,
  "bank": "postfinance",
  "account_id": 1,
  "account_name": "Girokonto PostFinance",
  "transactions_created": 45,
  "duplicates_skipped": 3,
  "total_parsed": 48
}
```

**Das war's!** 🎉

## Wie funktioniert Auto-Matching?

### 1. Bank Format erkennen

```python
# System liest CSV Header
header = "Buchungsdatum;Valuta;Avisierungstext;Gutschrift;Lastschrift;Saldo"

# Erkennt: PostFinance!
bank = detect_bank_format(header)
# -> "postfinance"
```

### 2. IBAN extrahieren

```python
# System sucht nach IBAN im CSV (erste 10 Zeilen)
iban_found = "CH9300762011623852957"
```

### 3. Account finden

```python
# Query Database
account = db.query(Account).filter(
    Account.bank_identifier == "CH9300762011623852957"
).first()

# Gefunden! → account_id = 1
```

### 4. Transaktionen importieren

```python
# Parse CSV mit bank-spezifischem Parser
transactions = parse_postfinance(csv_content)

# Create Transactions
for tx in transactions:
    create_transaction(
        account_id=1,
        date=tx.date,
        amount=tx.amount,
        description=tx.description,
        source="csv_import",
        requires_confirmation=True  # Rot markiert!
    )
```

### 5. Duplicate Detection

```python
# Check: Existiert schon?
existing = db.query(Transaction).filter(
    Transaction.account_id == account_id,
    Transaction.date == tx.date,
    Transaction.amount == tx.amount,
    Transaction.description == tx.description
).first()

if existing:
    skip()  # Duplicate!
else:
    create()  # Neu!
```

## Bank-Spezifische Formate

### PostFinance CSV

**Format:**
```csv
Buchungsdatum;Valuta;Avisierungstext;Gutschrift;Lastschrift;Saldo
01.12.2024;01.12.2024;MIGROS BASEL;45.50;;5'432.10
05.12.2024;05.12.2024;LOHN DEZEMBER;;5'000.00;10'432.10
```

**Eigenschaften:**
- Delimiter: `;` (Semicolon)
- Date Format: `DD.MM.YYYY`
- Decimal: `.` (Point)
- Thousands: `'` (Apostrophe)
- Encoding: UTF-8

### UBS CSV

**Format:**
```csv
Date,Description,Amount,Balance
2024-12-01,Grocery Store,-45.50,5432.10
2024-12-05,Salary,5000.00,10432.10
```

**Eigenschaften:**
- Delimiter: `,` (Comma)
- Date Format: `YYYY-MM-DD`
- Decimal: `.` (Point)
- Encoding: UTF-8

### Raiffeisen CSV

**Format:**
```csv
Buchung;Avisierungstext;Soll;Haben
01.12.2024;MIGROS BASEL;45.50;
05.12.2024;LOHN;;5'000.00
```

**Eigenschaften:**
- Delimiter: `;` (Semicolon)
- Separate "Soll" (debit) / "Haben" (credit) columns

## Use Cases

### Use Case 1: Monatlicher Import

```bash
# 1. Download CSVs von all deinen Banken
postfinance.csv
ubs.csv
raiffeisen.csv

# 2. Upload alle (System matcht automatisch)
for csv in *.csv; do
  curl -X POST http://localhost:8000/api/v1/import/bank/import \
    -F "file=@$csv" \
    -F "auto_match=true"
done

# 3. Fertig! Alle Transaktionen importiert ✅
```

### Use Case 2: Multi-Bank Setup

```bash
# Setup für alle deine Konten
accounts=(
  "1:PostFinance:CH9300762011623852957"
  "2:UBS:CH1234567890"
  "3:Raiffeisen:CH9876543210"
)

for account in "${accounts[@]}"; do
  IFS=: read -r id bank iban <<< "$account"

  curl -X POST http://localhost:8000/api/v1/import/bank/setup \
    -d "{
      \"account_id\": $id,
      \"bank_name\": \"$bank\",
      \"bank_identifier\": \"$iban\",
      \"enable_auto_import\": true
    }"
done
```

## Wichtige Hinweise

### Duplicate Detection

**System prüft:**
- Gleiche Account ID
- Gleiches Datum
- Gleicher Betrag
- Gleiche Beschreibung

**→ Wenn alle 4 gleich = Duplicate (skip)**

### Bestätigungspflicht

**Alle CSV Imports sind rot markiert!**
```python
source = "csv_import"
requires_confirmation = True
```

**Warum?**
- Sicherheit: Review vor Finalisierung
- Kategorisierung: Chance zum Anpassen
- Fehlerkorrektur: Falsche Einträge löschen

**Workflow:**
1. Import → Einträge sind rot
2. Review in UI
3. Bestätigen → Einträge werden grün
4. Oder: Löschen wenn falsch

## Troubleshooting

### Problem: "Unknown bank format"

**Lösung:**
```bash
# Check CSV Header
head -1 your_file.csv
```

### Problem: "No matching account found"

**Lösung:**
```bash
# Setup Bank Identifier
POST /api/v1/import/bank/setup
{
  "account_id": 1,
  "bank_identifier": "YOUR_IBAN"
}
```

### Problem: "Encoding Error"

**Lösung:**
```bash
# Convert to UTF-8
iconv -f ISO-8859-1 -t UTF-8 input.csv > output.csv
```

## Roadmap

### v1.1 - Enhanced Import
- [ ] UI für CSV Upload (Drag & Drop)
- [ ] Import History
- [ ] Batch Import
- [ ] Preview vor Import

### v1.2 - ISO 20022
- [ ] camt.053 Parser (Universal XML Format)
- [ ] camt.054 Support
- [ ] Auto-Download direkt von Bank (Open Banking API)

### v2.0 - Smart Features
- [ ] ML-based Category Prediction
- [ ] Automatic Merchant Recognition
- [ ] Recurring Transaction Detection

## Pro Tips

**1. IBAN als Identifier nutzen**
```
✅ bank_identifier = "CH9300762011623852957"
❌ bank_identifier = "Girokonto"
```

**2. Monatlicher Import Workflow**
```bash
#!/bin/bash
for csv in downloads/*.csv; do
  curl -X POST http://localhost:8000/api/v1/import/bank/import \
    -F "file=@$csv" \
    -F "auto_match=true"
done
```

**3. Backup vor Import**
```bash
curl http://localhost:8000/api/v1/settings/export-data \
  > backup_before_import.json
```

## Weitere Informationen

- [API Examples](API-Examples) - API Usage
- [Features](Features) - Feature Overview
- [Roadmap](Roadmap) - Future Plans
