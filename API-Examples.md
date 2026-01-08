# API Examples

Praktische Beispiele wie du die Money Manager API nutzen kannst.

## Quick Start

```bash
# API Base URL
API_URL="http://localhost:8000"

# Mit Bearer Token (v1.1)
TOKEN="your_api_token_here"
```

## Accounts

### Liste alle Konten

```bash
curl ${API_URL}/api/v1/accounts
```

**Response:**
```json
[
  {
    "id": 1,
    "name": "Girokonto",
    "type": "checking",
    "iban": "CH1234567890",
    "balance": 5432.10,
    "currency": "CHF"
  },
  {
    "id": 2,
    "name": "Thailand Savings",
    "type": "savings",
    "balance": 50000.00,
    "currency": "THB"
  }
]
```

### Erstelle neues Konto

```bash
curl -X POST ${API_URL}/api/v1/accounts \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Thailand Savings",
    "type": "savings",
    "currency": "THB",
    "balance": 50000.00
  }'
```

## Transactions

### Liste Transaktionen mit Filter

```bash
# Alle Transaktionen
curl ${API_URL}/api/v1/transactions

# Filter nach Account
curl "${API_URL}/api/v1/transactions?account_id=1"

# Filter nach Status
curl "${API_URL}/api/v1/transactions?status=pending"

# Kombiniert mit Pagination
curl "${API_URL}/api/v1/transactions?account_id=1&limit=10&skip=0"
```

### Erstelle Transaktion

```bash
curl -X POST ${API_URL}/api/v1/transactions \
  -H "Content-Type: application/json" \
  -d '{
    "account_id": 1,
    "date": "2024-12-07",
    "amount": -150.50,
    "category": "Food",
    "description": "Grocery shopping at Migros",
    "source": "manual",
    "requires_confirmation": false
  }'
```

### Upload Receipt

```bash
curl -X POST ${API_URL}/api/v1/transactions/1/receipt \
  -F "file=@receipt.pdf"
```

## Categories & EasyTax

### Liste Kategorien

```bash
curl ${API_URL}/api/v1/categories
```

### EasyTax Export

```bash
# Export für 2024
curl "${API_URL}/api/v1/categories/easytax-export?year=2024" \
  --output easytax_2024.csv
```

## Shared Accounts

### Erstelle WG Konto

```bash
curl -X POST ${API_URL}/api/v1/shared-accounts \
  -H "Content-Type: application/json" \
  -d '{
    "name": "WG Haushalt",
    "description": "Gemeinsame Ausgaben",
    "currency": "CHF"
  }'
```

### Füge Member hinzu

```bash
curl -X POST ${API_URL}/api/v1/shared-accounts/1/members \
  -H "Content-Type: application/json" \
  -d '{
    "user_identifier": "anna@money.example.com",
    "instance_url": "https://money.example.com",
    "role": "member"
  }'
```

### Split Transaktion erstellen

```bash
# Stefan bezahlt Miete CHF 1800, aufteilen auf 3 Personen
curl -X POST ${API_URL}/api/v1/shared-accounts/1/split-transaction \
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

### Balance abfragen

```bash
curl ${API_URL}/api/v1/shared-accounts/1/balance
```

**Response:**
```json
[
  {
    "user": "stefan@money.babsyit.ch",
    "amount": 500.00,
    "status": "owed"
  },
  {
    "user": "anna@money.example.com",
    "amount": -250.00,
    "status": "owes"
  }
]
```

## Federation

### Test Verbindung zu anderer Instanz

```bash
curl -X POST "${API_URL}/api/v1/settings/test-federation?instance_url=https://money.example.com"
```

### Sende Rechnung an andere Instanz

```bash
curl -X POST ${API_URL}/api/v1/federation/invoice/send \
  -H "Content-Type: application/json" \
  -d '{
    "from_user": "stefan@money.babsyit.ch",
    "to_user": "anna@money.example.com",
    "amount": 150.00,
    "currency": "CHF",
    "description": "Miete Anteil",
    "date": "2024-12-01"
  }'
```

### Public Key abrufen

```bash
curl ${API_URL}/.well-known/money-instance
```

## Authentication (v1.1)

### Login mit Credentials

```bash
curl -X POST ${API_URL}/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "stefan",
    "password": "your_password"
  }'
```

**Response:**
```json
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJhbGc...",
  "token_type": "bearer",
  "expires_in": 3600
}
```

### Nutze API mit Token

```bash
# Speichere Token
TOKEN="eyJ0eXAiOiJKV1QiLCJhbGc..."

# Nutze in Requests
curl -H "Authorization: Bearer ${TOKEN}" \
  ${API_URL}/api/v1/accounts
```

## Python Script Beispiel

```python
#!/usr/bin/env python3
import requests
from datetime import date

API_URL = "http://localhost:8000"

def create_account(name, type, currency="CHF"):
    response = requests.post(
        f"{API_URL}/api/v1/accounts",
        json={
            "name": name,
            "type": type,
            "currency": currency,
            "balance": 0.00
        }
    )
    return response.json()

def create_transaction(account_id, amount, description):
    response = requests.post(
        f"{API_URL}/api/v1/transactions",
        json={
            "account_id": account_id,
            "date": str(date.today()),
            "amount": amount,
            "description": description,
            "source": "api"
        }
    )
    return response.json()

def export_easytax(year):
    response = requests.get(
        f"{API_URL}/api/v1/categories/easytax-export",
        params={"year": year}
    )
    with open(f"easytax_{year}.csv", "wb") as f:
        f.write(response.content)

if __name__ == "__main__":
    # Erstelle Thailand Account
    account = create_account("Thailand Savings", "savings", "THB")
    print(f"Created account: {account['id']}")

    # Erstelle Transaktionen
    tx1 = create_transaction(account['id'], -1500.00, "Dinner in Bangkok")
    tx2 = create_transaction(account['id'], -500.00, "Shopping at MBK")

    # Export für Steuern
    export_easytax(2024)
```

## Best Practices

### 1. Error Handling

```bash
# Nutze -f für fail on error
curl -fsSL ${API_URL}/api/v1/accounts || echo "Request failed"
```

### 2. Response Formatting

```bash
# Mit jq für pretty JSON
curl ${API_URL}/api/v1/accounts | jq '.'

# Nur bestimmte Felder
curl ${API_URL}/api/v1/accounts | jq '.[].name'

# Filter
curl ${API_URL}/api/v1/accounts | jq '.[] | select(.currency == "THB")'
```

### 3. Debugging

```bash
# Verbose mode
curl -v ${API_URL}/api/v1/accounts

# Trace mode
curl --trace-ascii - ${API_URL}/api/v1/accounts
```

## Weitere Ressourcen

- **Interactive API Docs:** http://localhost:8000/docs
- **ReDoc:** http://localhost:8000/redoc
- **OpenAPI Spec:** http://localhost:8000/openapi.json
- [Architecture](Architecture) - API-Architektur
- [Bank Import](Bank-Import) - CSV Import Guide
