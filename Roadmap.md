# Development Roadmap

## ✅ v1.0 - Core Features (PRODUCTION READY)

### Completed Features
- [x] Multi-Account Management (Giro, Sparkonto, Kreditkarte, Bargeld)
- [x] Transaction CRUD mit REST API
- [x] Receipt Upload & Storage
- [x] PostgreSQL Database mit SQLAlchemy
- [x] Docker Compose Setup
- [x] GitHub Actions CI/CD

### Bank Integration
- [x] CSV Import mit Auto-Matching
- [x] 5 Schweizer Banken (PostFinance, UBS, Raiffeisen, ZKB, CS)
- [x] IBAN-based Matching
- [x] Duplicate Detection

### Telegram & Federation
- [x] Telegram Bot mit OCR
- [x] 🔴 Automatische Einträge rot markiert
- [x] RSA Public/Private Key Encryption
- [x] Cross-Instance Shared Accounts
- [x] Split Transactions & Settlement

### Multi-Currency & Frontend
- [x] 15+ Währungen mit korrekter Formatierung
- [x] React + TypeScript + Tailwind CSS
- [x] Responsive Navigation
- [x] Umfassende Settings Page (6 Tabs)

---

## 🔧 v1.1 - Security & Sync (Q1 2025)

### Passkey Authentication (WebAuthn)
- [ ] User Model mit WebAuthn Credentials
- [ ] `/auth/register-passkey` Endpoint
- [ ] Frontend Passkey Integration
- [ ] Fallback auf Email/Password

### Mirror Instances (Replication)
- [ ] Background Sync Job (APScheduler)
- [ ] Conflict Resolution Strategies
- [ ] Mirror Health Monitoring
- [ ] Sync Status Dashboard

### Enhanced Security
- [ ] Rate Limiting (SlowAPI)
- [ ] Replay Protection (Timestamp + Nonce)
- [ ] Audit Logging für alle Änderungen

---

## 🔮 v2.0 - Mobile & Analytics (Q2 2025)

### Progressive Web App (PWA)
- [ ] Service Worker für Offline-Funktionalität
- [ ] Push Notifications
- [ ] App-ähnliches UI auf Mobile
- [ ] Kamera-Integration für Receipt Scan

### Analytics & Visualisierung
- [ ] Ausgaben-Charts (Chart.js)
- [ ] Budget Tracking & Alerts
- [ ] Cashflow Vorhersage
- [ ] Custom Reports

### Advanced Features
- [ ] Recurring Transactions (Subscription Tracking)
- [ ] Invoice Generation & Sending
- [ ] Multi-User Support (Haushalt)
- [ ] Export Formats (PDF, Excel)

---

## 🚀 v3.0 - Ecosystem (Q3/Q4 2025)

### API Ecosystem
- [ ] Public API mit OAuth2
- [ ] Zapier Integration
- [ ] IFTTT Integration
- [ ] Open Banking API (PSD2)

### Community Features
- [ ] Plugin System
- [ ] Template Marketplace
- [ ] Shared Budget Templates
- [ ] Community Bank Parsers

---

## Contributing

Siehe [Contributing Guide](https://github.com/stefan-ffr/money-manager/blob/main/CONTRIBUTING.md) für Details wie du beitragen kannst.

## Feedback

Hast du Feature-Wünsche? Öffne ein [GitHub Issue](https://github.com/stefan-ffr/money-manager/issues) oder starte eine [Discussion](https://github.com/stefan-ffr/money-manager/discussions)!
