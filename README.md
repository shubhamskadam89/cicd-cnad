# 🛡️ LevelUp Identity Service

> A stateless, JWT-based identity and authentication service designed for reusable microservice architectures.

This service provides secure authentication, token issuance, key rotation, OAuth2 integration, and JWK-based public verification for downstream services.

---

## 📐 Architecture Overview

```mermaid
graph LR
  Client -->|Authenticates| ID[Identity Service]
  ID -->|Issues JWT RS256| Client
  ID -->|Exposes JWK| JWK[/.well-known/jwks.json]
  ID -->|Manages| RT[Refresh Tokens]
  ID -->|Handles| KR[Key Rotation]
  
  RS[Resource Services] -->|Validates JWT| JWK
  Client -->|Requests Resource| RS
```

### Core Principles
- **Stateless** access tokens
- **Persistent** RSA key storage
- **Multi-key** rotation support
- **Public key** distribution via JWK
- **Secure** refresh token lifecycle
- **Standardized** error responses

---

## 🔐 Security Model

### Access Tokens
- **RS256 signed**
- **Short-lived**
- Include **issuer** and **audience**
- **Role-based** claims

### Refresh Tokens
- Stored **server-side**
- **Rotated** on use
- **Revocable**

### Key Management
- RSA keys stored in **database**
- **Deterministic** `kid`
- **Multiple active keys** supported
- **Scheduled rotation** and **cleanup**

### Public Verification
- **JWK endpoint** exposed
- Resource services validate tokens **without a private key**

---

## ✨ Features

- 📧 **Local authentication** (email + password)
- 🌐 **Google OAuth2** login
- ✅ **Email verification** flow
- 🔑 **RS256 JWT** signing
- 🆔 **Deterministic** `kid`
- 💾 **Persistent key storage** (DB-backed)
- 🔄 **Scheduled key rotation**
- 🛡️ **JWK endpoint** (`/.well-known/jwks.json`)
- ♻️ **Refresh token** rotation & revocation
- 🎭 **Role-based** authorization
- 📜 **Structured logging**
- 🛑 **Standardized API error responses**

---

## 🌐 API Endpoints

### Authentication
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/auth/register` | Register a new user |
| `POST` | `/api/auth/login` | Login and receive tokens |
| `POST` | `/api/auth/refresh` | Refresh access token |
| `POST` | `/api/auth/logout` | Logout and revoke refresh token |
| `GET`  | `/api/auth/verify` | Verify email address |

### Key Management
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET`  | `/.well-known/jwks.json` | Get public keys for verification |
| `POST` | `/internal/rotate-key` | Force key rotation (Internal) |

### Protected Example
| Method | Endpoint | Required Header |
|--------|----------|-----------------|
| `GET`  | `/api/secure` | `Authorization: Bearer <access_token>` |

---

## 🧾 JWT Structure

**Example Claims:**
```json
{
  "sub": "user@example.com",
  "userId": "uuid",
  "roles": ["ROLE_USER"],
  "iss": "levelup-identity",
  "aud": "levelup-services",
  "iat": 1234567890,
  "exp": 1234569999
}
```
*Signed using RS256 with a deterministic `kid`.*

---

## ⚙️ Configuration

**`application.yml`**
```yaml
jwt:
  expiration: 3600000
  refresh-expiration: 2592000000
  issuer: levelup-identity
  audience: levelup-services
  rotation-days: 30
  cleanup-days: 40
```

### Required Infrastructure
- 🐘 **PostgreSQL** database
- 📨 **SMTP configuration** (for email verification)
- 🔑 **Google OAuth credentials** (optional)

---

## 🗄️ Database Requirements

**Main tables:**
- `users`
- `auth_providers`
- `refresh_tokens`
- `email_verification_tokens`
- `jwt_keys`

> JWT keys are stored as PEM strings with active status and creation timestamp.

---

## 🔁 Key Rotation Strategy

1. RSA keys are **persisted in the database**.
2. Only **one key** is marked as active at a time.
3. Old keys remain available for **token verification**.
4. **Scheduled rotation** generates a new key and deactivates the previous key.
5. **Scheduled cleanup** removes expired inactive keys after a configured retention window.

---

## 🚀 Running Locally

1. Start **PostgreSQL**.
2. Configure `application.yml`.
3. Run the application:
   ```bash
   ./mvnw spring-boot:run
   ```
4. Access the JWK endpoint:
   ```text
   http://localhost:8080/.well-known/jwks.json
   ```

---

## 🧪 Stability Guarantees

- Tokens remain valid across service restarts.
- Key rotation does not invalidate previously issued tokens.
- Expired tokens are rejected automatically.
- Revoked refresh tokens cannot be reused.
- Standardized error response format across all endpoints.

---

## 📦 Future Extensions

- [ ] 🐳 Dockerized deployment
- [ ] 🏗️ Dedicated resource server example
- [ ] 🚦 Rate limiting and brute-force protection
- [ ] 🔍 Token introspection endpoint
- [ ] 🌍 Multi-service federation

---

## 🏗️ Design Philosophy

This service is designed to act as a **reusable identity infrastructure component** across multiple services.

It separates:
1. Authentication
2. Token issuance
3. Key management
4. Public verification

> This separation allows independent scaling of resource services.

---

## 📄 License

Internal project for **LevelUp** ecosystem.# cicd-cnad
