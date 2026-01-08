# Security

Money Manager implementiert mehrere Sicherheitsebenen:

1. **Federation Security** - RSA Public/Private Key Verschlüsselung
2. **User Authentication** - Passkey (WebAuthn) + OAuth2/OIDC Support
3. **Instance Replication** - Gespiegelte Instanzen mit Sync

## 1. Federation Security - RSA Public/Private Key

### Ja, die Federation ist wie SSH abgesichert!

Jede Instanz hat ein RSA Key-Pair (2048-bit):

```python
# app/federation/crypto.py
from cryptography.hazmat.primitives.asymmetric import rsa, padding
from cryptography.hazmat.primitives import hashes

# Jede Instanz hat ein RSA Key-Pair (2048-bit)
private_key = rsa.generate_private_key(
    public_exponent=65537,
    key_size=2048
)

# Signatur erstellen (wie SSH)
signature = private_key.sign(
    data.encode(),
    padding.PSS(
        mgf=padding.MGF1(hashes.SHA256()),
        salt_length=padding.PSS.MAX_LENGTH
    ),
    hashes.SHA256()
)

# Signatur verifizieren
public_key.verify(signature, data, ...)
```

### Wie funktioniert's?

**1. Instanz Setup:**
```bash
# Beim ersten Start wird Key-Pair generiert
docker compose exec backend python -c "
from app.federation.crypto import generate_key_pair
generate_key_pair()
"

# Private Key: /app/secrets/instance_key.pem (NIE teilen!)
# Public Key: Über /.well-known/money-instance verfügbar
```

**2. Discovery:**
```bash
curl https://money.babsyit.ch/.well-known/money-instance
{
  "instance_id": "money.babsyit.ch",
  "public_key": "-----BEGIN PUBLIC KEY-----\n...",
  "api_endpoint": "https://money.babsyit.ch/api/v1",
  "federation_enabled": true
}
```

**3. Signierter Request:**
```python
# Sender (Instance A)
invoice_json = invoice.model_dump_json()
signature = sign_data(invoice_json)

# Senden mit Signatur
response = await client.post(
    "https://instance-b.ch/api/v1/federation/invoice/receive",
    json=invoice.model_dump(),
    headers={
        "X-Signature": signature,
        "X-Instance": "instance-a.ch"
    }
)

# Empfänger (Instance B)
# 1. Holt Public Key von Instance A
# 2. Verifiziert Signatur
# 3. Akzeptiert nur bei gültiger Signatur
if not verify_signature(invoice_json, signature, public_key):
    raise HTTPException(401, "Invalid signature")
```

### Sicherheitsmerkmale

✅ **Man-in-the-Middle Schutz** - Signatur kann nicht gefälscht werden
✅ **Replay-Schutz** - Timestamps in Payloads
✅ **Identity Verification** - Jede Instanz hat eindeutigen Public Key
✅ **No Shared Secrets** - Nur Public Keys werden geteilt

## 2. Passkey Authentication (WebAuthn)

### Status: Vollständig implementiert (v1.1)

**Warum Passkeys?**
- Biometrisch (Face ID, Touch ID, Fingerprint)
- Hardware-basiert (YubiKey)
- Phishing-resistent
- Keine Passwörter!

### Implementation

**Backend Models:**
```python
# backend/app/models/user.py
from sqlalchemy import Column, Integer, String, Boolean, LargeBinary

class User(Base):
    __tablename__ = "users"

    id = Column(Integer, primary_key=True)
    email = Column(String, unique=True, index=True, nullable=False)
    username = Column(String, unique=True, index=True, nullable=False)
    is_active = Column(Boolean, default=True)

class WebAuthnCredential(Base):
    __tablename__ = "webauthn_credentials"

    id = Column(Integer, primary_key=True)
    user_id = Column(Integer, ForeignKey("users.id"))
    credential_id = Column(LargeBinary, unique=True)
    public_key = Column(LargeBinary)
    sign_count = Column(Integer, default=0)
    device_name = Column(String, nullable=True)  # z.B. "iPhone 15 Pro"
```

**Backend Endpoints:**
```python
@router.post("/auth/register/begin")
async def begin_registration(email: str, username: str, db: Session):
    """Start Passkey Registration"""
    user = User(email=email, username=username)
    db.add(user)
    db.commit()

    options = generate_registration_options(
        rp_id=settings.INSTANCE_DOMAIN,
        rp_name="Money Manager",
        user_id=str(user.id),
        user_name=username,
        attestation="direct"
    )

    cache.set(f"challenge_{user.id}", options.challenge, timeout=300)
    return options

@router.post("/auth/login/begin")
async def begin_authentication(username: str, db: Session):
    """Start Passkey Login"""
    user = db.query(User).filter(User.username == username).first()
    credentials = db.query(WebAuthnCredential).filter(
        WebAuthnCredential.user_id == user.id
    ).all()

    options = generate_authentication_options(
        rp_id=settings.INSTANCE_DOMAIN,
        allow_credentials=[
            PublicKeyCredentialDescriptor(id=c.credential_id)
            for c in credentials
        ]
    )

    cache.set(f"auth_challenge_{user.id}", options.challenge, timeout=300)
    return options
```

**Frontend Integration:**
```typescript
import { startRegistration, startAuthentication } from '@simplewebauthn/browser'

export async function registerPasskey(email: string, username: string) {
  // 1. Get options from server
  const optionsResponse = await fetch('/api/v1/auth/register/begin', {
    method: 'POST',
    body: JSON.stringify({ email, username }),
  })
  const options = await optionsResponse.json()

  // 2. Trigger browser Passkey registration
  const credential = await startRegistration(options)

  // 3. Send credential to server
  const verificationResponse = await fetch('/api/v1/auth/register/complete', {
    method: 'POST',
    body: JSON.stringify({ user_id: options.user.id, credential }),
  })

  return verificationResponse.json()
}
```

### Vorteile

✅ **Keine Passwörter** - nichts zu merken, nichts zu hacken
✅ **Biometrisch** - Face ID, Touch ID, Fingerprint
✅ **Hardware Keys** - YubiKey Support
✅ **Multi-Device** - Sync über iCloud/Google
✅ **Phishing-Resistent** - Domain-gebunden

## 3. OAuth2/OIDC Integration (SSO)

### Status: Vollständig implementiert (v1.1)

**Use Cases:**
- Authentik Integration (Self-hosted SSO)
- Keycloak Integration
- Generic OIDC (Auth0, Okta, etc.)
- Zentrale User-Verwaltung

### Backend Configuration

```python
# backend/app/core/config.py
class Settings(BaseSettings):
    # OAuth2/OIDC Configuration
    OAUTH_ENABLED: bool = False
    OAUTH_CLIENT_ID: str = ""
    OAUTH_CLIENT_SECRET: str = ""
    OAUTH_AUTHORIZATION_URL: str = ""
    OAUTH_TOKEN_URL: str = ""
    OAUTH_USERINFO_URL: str = ""
    OAUTH_REDIRECT_URI: str = "http://localhost:3000/auth/callback"
    OAUTH_SCOPES: str = "openid email profile"
```

### OAuth Endpoints

```python
from authlib.integrations.starlette_client import OAuth

@router.get("/auth/oauth/config")
async def get_oauth_config():
    """Return OAuth configuration for frontend"""
    if not settings.OAUTH_ENABLED:
        return {"enabled": False}

    return {
        "enabled": True,
        "authorization_url": settings.OAUTH_AUTHORIZATION_URL,
        "client_id": settings.OAUTH_CLIENT_ID,
        "redirect_uri": settings.OAUTH_REDIRECT_URI,
        "scopes": settings.OAUTH_SCOPES.split(),
    }

@router.post("/auth/oauth/callback")
async def oauth_callback(code: str, state: str, db: Session):
    """Handle OAuth callback and create/login user"""
    # Exchange code for token
    token_response = await oauth.authorize_access_token(code=code)
    userinfo = await oauth.userinfo(token=token_response['access_token'])

    # Find or create user
    user = db.query(User).filter(User.email == userinfo['email']).first()
    if not user:
        user = User(
            email=userinfo['email'],
            username=userinfo.get('preferred_username', userinfo['email']),
            is_active=True
        )
        db.add(user)
        db.commit()

    # Create JWT token
    access_token = create_access_token({"sub": str(user.id)})
    return {"access_token": access_token, "token_type": "bearer"}
```

### Authentik Setup Beispiel

```yaml
# 1. Authentik Provider erstellen
Provider Type: OAuth2/OpenID Provider
Name: Money Manager
Client ID: money-manager
Client Secret: <generate>
Redirect URIs: http://localhost:3000/auth/callback

# 2. .env konfigurieren
OAUTH_ENABLED=true
OAUTH_CLIENT_ID=money-manager
OAUTH_CLIENT_SECRET=<from-step-1>
OAUTH_AUTHORIZATION_URL=https://auth.example.com/application/o/authorize/
OAUTH_TOKEN_URL=https://auth.example.com/application/o/token/
OAUTH_USERINFO_URL=https://auth.example.com/application/o/userinfo/
```

### Security Features

✅ **State Parameter** - CSRF Protection
✅ **PKCE Support** - Enhanced security
✅ **Automatic User Creation**
✅ **Multiple Providers**
✅ **Role Mapping** (TODO)

## 4. Mirror Instances (Replication)

### Status: Vollständig implementiert (v1.1)

**Features:**
- Bidirektionale Synchronisation
- Conflict Detection & Resolution
- Background Sync Scheduler
- RSA-signierte Sync-Requests
- Sync-Logs & Audit Trail

### Architecture

```
Primary Instance (Binningen)
    ↕ bidirectional sync
Secondary Instance (Hetzner Cloud)
    ↕ bidirectional sync
Tertiary Instance (Home Server)
```

### Implementation

```python
# backend/app/models/replication.py
class MirrorInstance(Base):
    """Gespiegelte Instanz Configuration"""
    __tablename__ = "mirror_instances"

    id = Column(Integer, primary_key=True)
    instance_url = Column(String, unique=True)
    instance_id = Column(String, unique=True)
    public_key = Column(String)  # RSA Public Key
    sync_enabled = Column(Boolean, default=True)
    sync_direction = Column(String, default="bidirectional")
    last_sync = Column(DateTime, nullable=True)
    priority = Column(Integer, default=1)

class SyncLog(Base):
    """Synchronization Audit Log"""
    __tablename__ = "sync_logs"

    id = Column(Integer, primary_key=True)
    mirror_instance_id = Column(Integer, ForeignKey("mirror_instances.id"))
    sync_type = Column(String)  # push, pull
    entity_type = Column(String)  # transaction, account
    operation = Column(String)  # create, update, delete
    status = Column(String)  # success, failed, conflict
    conflict_data = Column(JSON, nullable=True)
    synced_at = Column(DateTime, default=datetime.utcnow)
```

### Conflict Resolution Strategies

**1. Last Write Wins (Standard)**
- Die neueste Änderung gewinnt
- Basiert auf `updated_at` Timestamp

**2. Primary Wins**
- Die Primary Instance (Priorität 1) gewinnt immer
- Gut für Master-Slave Setup

**3. Manual**
- Konflikte werden gespeichert
- Admin muss manuell entscheiden

### Automatic Background Sync

```python
# backend/app/main.py
from apscheduler.schedulers.asyncio import AsyncIOScheduler

@app.on_event("startup")
async def start_sync_scheduler():
    """Start automatic sync every 5 minutes"""
    scheduler = AsyncIOScheduler()

    async def sync_job():
        db = SessionLocal()
        try:
            service = ReplicationService(db)
            await service.sync_all_mirrors()
        finally:
            db.close()

    scheduler.add_job(sync_job, 'interval', minutes=5)
    scheduler.start()
```

Siehe [Mirror Instances](Mirror-Instances) für Details.

## Zusammenfassung (Stand: v1.1)

### ✅ Federation Security
- RSA 2048-bit Public/Private Keys
- Wie SSH: Signierte Requests
- Man-in-the-Middle Schutz
- **Status: Vollständig implementiert**

### 🔐 Passkey Authentication
- WebAuthn 2.2.0 Standard
- Biometrisch (Face ID, Touch ID, Hardware Keys)
- Phishing-resistent
- **Status: ✅ Vollständig implementiert (v1.1)**

### 🔑 OAuth2/OIDC Integration
- SSO mit Authentik, Keycloak, generic OIDC
- Zentrales User Management
- CSRF-geschützt
- **Status: ✅ Vollständig implementiert (v1.1)**

### 🔄 Mirror Instances
- Bidirektionale Synchronisation
- Conflict Resolution
- Automatic Background Sync
- **Status: ✅ Vollständig implementiert (v1.1)**

### 📱 Progressive Web App
- Installierbar auf allen Plattformen
- Offline-Support
- **Status: ✅ Vollständig implementiert (v1.1)**

## Empfohlene Security Best Practices

1. **HTTPS Pflicht** - Traefik mit Let's Encrypt
2. **Firewall** - Nur 80/443 offen
3. **Rate Limiting** - API Request Limits
4. **Secrets Management** - Private Keys in Docker Secrets
5. **Audit Logs** - Alle Changes tracken
6. **Regular Backups** - Database + Receipts + Mirror Instances
7. **2FA für Telegram** - TELEGRAM_ALLOWED_USERS nutzen
8. **OAuth/Passkey Auth** - Sichere Anmeldung aktivieren
9. **Mirror Instances** - Mindestens eine Backup-Instanz
10. **Monitoring** - Sync-Logs und API-Errors überwachen

## Weitere Informationen

- [Mirror Instances](Mirror-Instances) - Detaillierte Anleitung
- [Roadmap](Roadmap) - Zukünftige Security Features
- [Architecture](Architecture) - Technische Details
