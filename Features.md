# Features Overview

## Core Features ✅

### Multi-Account Management
- **Account Types**: Giro, Sparkonto, Kreditkarte, Bargeld
- **Multi-Currency**: CHF, EUR, USD, THB, GBP, JPY, CNY, AUD, CAD, SGD, INR, BRL, ZAR, BTC, ETH
- **Balance Tracking**: Automatische Saldo-Berechnung

### Transaction Management
- **CRUD Operations**: Create, Read, Update, Delete
- **Kategorien**: EasyTax-kompatible Kategorisierung
- **Status Tracking**: Pending, Confirmed, Reconciled
- **Receipt Upload**: Speichere Belege für jede Transaktion
- **🔴 Rote Markierung**: Automatische Einträge müssen bestätigt werden

### Telegram Bot 🤖
- **Receipt Upload**: Sende Foto oder PDF direkt per Chat
- **OCR Support**: Tesseract für automatische Text-Erkennung
- **Provisorische Buchungen**: Bot erstellt Entwurf zur Bestätigung
- **Inline Buttons**: Schnelle Aktionen direkt im Chat

### Bank Import 🏦
- **Unterstützte Banken**: PostFinance, UBS, Raiffeisen, ZKB, Credit Suisse
- **Auto-Matching**: System findet automatisch das richtige Konto (IBAN-basiert)
- **Duplicate Detection**: Keine doppelten Einträge
- **CSV Import**: Einfacher Upload über API oder UI

### Federation & Shared Accounts 🌐
- **Cross-Instance Communication**: Verbinde mehrere Money Manager Instanzen
- **RSA Encryption**: Public/Private Key wie SSH
- **Gemeinschaftskonten**: Teile Konten mit Freunden/Familie
- **Cross-Instance Members**: Teilnehmer können auf verschiedenen Instanzen sein
- **Split Transactions**: Verschiedene Modi (Equal, Custom, Percentage)
- **Settlement**: Automatische Ausgleichs-Berechnung

### EasyTax Integration 🇨🇭
- **Category Mapping**: Map Kategorien zu EasyTax Codes
- **CSV Export**: Exportiere im EasyTax Format
- **Steuer-Reports**: Vorbereitet für Schweizer Steuererklärung

## Technical Features

### API-First Architecture
- **REST API**: Vollständige FastAPI REST API
- **OpenAPI Docs**: Automatische Dokumentation unter `/docs`
- **Authentication**: JWT-basierte Auth (bereit für Passkeys)

### Security 🔒
- **Local Data**: Alle Daten bleiben auf deinem Server
- **RSA Encryption**: Für Federation Communication
- **Signature Verification**: Signierte Requests
- **Input Validation**: Pydantic Schemas

### Deployment
- **Docker Compose**: One-command deployment
- **GitHub Actions**: Automatisches Container-Building
- **Traefik Support**: Optional für HTTPS
- **Health Checks**: Monitoring für alle Services

## Status Indicators

| Feature | Status |
|---------|--------|
| Core Transaction Management | ✅ v1.0 |
| Telegram Bot | ✅ v1.0 |
| Bank Import | ✅ v1.0 |
| Federation | ✅ v1.0 |
| Multi-Currency | ✅ v1.0 |
| EasyTax Export | ✅ v1.0 |
| Passkey Auth | 🔧 v1.1 |
| Mirror Instances | 🔧 v1.1 |
| Mobile PWA | 🔮 v2.0 |

## Learn More

- [Quickstart Guide](Quickstart)
- [Architecture Details](Architecture)
- [Security Features](Security)
- [Development Roadmap](Roadmap)
