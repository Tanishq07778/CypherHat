<img width="1264" height="842" alt="Gemini_Generated_Image_9adfbj9adfbj9adf" src="https://github.com/user-attachments/assets/b588f51f-1916-45a5-a81a-d6971bc0a983" />

<div align="center">


### Secure Credential & Secrets Vault

*Serious Security × Unserious Cat*

<br/>

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![React Native](https://img.shields.io/badge/React_Native-Expo-000020?logo=expo&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15+-4169E1?logo=postgresql&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active_Development-orange)

</div>

---

## 🐱 About

**CypherHat** is a security-focused credential and secrets vault for storing passwords, API keys, recovery codes, secure notes, and other sensitive information. It brings these records together in one vault experience across **Web** and **Android**, backed by a shared FastAPI service and PostgreSQL database.

CypherHat follows a client-side encryption approach: vault data is encrypted and decrypted by the client, while the backend manages authentication, authorization, and storage of encrypted data envelopes. The backend validates and stores vault payloads; it is not designed to decrypt the contents.

The project also has a separate cryptographic research track exploring a hybrid post-quantum design based on **X-Wing (ML-KEM-768 + X25519)**.

> 🚧 CypherHat is under active development. Core web/backend vault flows and the Android client have been implemented and tested. The post-quantum research work is not yet integrated into the production product path, and the project has not undergone an independent security audit.

---

## ✨ Features

### 🔐 Vault & Account Management
- Account registration, login, and logout.
- JWT-authenticated API requests.
- User-owned vault creation, listing, selection, locking, and unlocking.
- Separate account password and vault master password.
- Server-side ownership and authorization checks.

### 🔑 Credential Management
- Store five item types: passwords, credentials, API keys, secure notes, and recovery codes.
- Create, view, edit, reveal/hide, copy, and delete vault items.
- Support structured fields such as usernames, email addresses, passwords, website URLs, notes, tags, and custom fields.
- Encrypted credential history with inspect and restore flows.

### 🗂 Organization & Productivity
- Nested folders and item organization.
- Favorites.
- Recently added items.
- Search and filtering over decrypted data in the client.
- Folder, type, and favorites filtering.

### 🛠 Password Tools
- Local password generator.
- Configurable length and character classes.
- Optional exclusion of ambiguous characters.
- Local heuristic password-strength feedback.

*The strength indicator is a project heuristic, not a certified or independently validated password-strength estimator.*

### 📦 Import & Export
- Generic CSV import.
- Supported password-manager CSV/JSON import formats.
- Import preview, validation, and malformed-row reporting.
- Encrypted backup export and corresponding import flow.
- Readable/plaintext export behind an explicit confirmation step.

Import/export format support varies by platform. Current Android flows use clipboard/paste for some file operations rather than a native file picker.

### 🛡 Security Design
- Client-side vault encryption and decryption.
- Argon2id-based key derivation.
- AES-256-GCM authenticated encryption.
- Versioned envelope-v2 payload format.
- Vault and item context binding through authenticated metadata (AAD).
- Backend structural validation and per-user/per-vault authorization.

### 📱 Platform Status
- **Web:** Core vault workflows implemented; automated tests and production build reported passing.
- **Android:** Core workflows implemented; Android emulator walkthrough completed on a Pixel 6 emulator.
- **iOS:** Code/architecture compatibility is not the same as device verification; iOS has not yet been device-tested.

---

## 🧰 Tech Stack

| Layer | Technologies |
| --- | --- |
| **Web** | React, TypeScript, Vite, Tailwind CSS |
| **Mobile** | React Native, Expo, TypeScript |
| **Backend** | Python, FastAPI, Pydantic |
| **Database** | PostgreSQL |
| **ORM & Migrations** | SQLAlchemy, Alembic |
| **Web API/Data** | Axios, TanStack Query |
| **Authentication** | JWT-based API authentication |
| **Cryptography** | Argon2id, AES-256-GCM, HKDF-SHA-256 (documented design/research use) |
| **Testing** | pytest, Vitest, TypeScript checks, Vite build, live API E2E |

### Architecture

CypherHat uses a **modular monolith** architecture rather than microservices.

```mermaid
flowchart TB
    subgraph Clients["Client Applications"]
        WEB["Web App<br/>React · TypeScript · Vite"]
        MOBILE["Android App<br/>React Native · Expo"]
    end

    subgraph API["FastAPI Backend"]
        AUTH["Authentication APIs"]
        VAULT["Vault and Item APIs"]
        DEVICE["Device and Sync APIs"]
        SERVICES["Application Services"]
        MODELS["SQLAlchemy Models"]
        AUTH --> SERVICES
        VAULT --> SERVICES
        DEVICE --> SERVICES
        SERVICES --> MODELS
    end

    DB[("PostgreSQL")]

    WEB -->|"Authenticated requests<br/>Encrypted envelopes"| AUTH
    WEB --> VAULT
    MOBILE -->|"Authenticated requests<br/>Encrypted envelopes"| AUTH
    MOBILE --> VAULT
    MODELS --> DB
```

### Client-Side Key Hierarchy

```mermaid
flowchart TD
    MP["Vault Master Password"] -->|"Argon2id"| KEK["Key Encryption Key (KEK)"]
    KEK -->|"Unwrap"| VK["Random Vault Key (VK)"]
    VK -->|"Unwrap per-item key"| DEK["Data Encryption Key (DEK)"]
    DEK -->|"AES-256-GCM"| PAYLOAD["Credential Payload"]
    PAYLOAD --> ENVELOPE["Versioned Encrypted Envelope"]
    ENVELOPE --> SERVER["Backend stores opaque envelope"]
```

- Argon2id derives a KEK from the vault master password and salt.
- The KEK unwraps a randomly generated Vault Key (VK).
- The VK unwraps a per-item Data Encryption Key (DEK).
- The DEK encrypts/decrypts the item's payload using AES-256-GCM.
- The backend validates envelope structure and authorization context but does not decrypt vault item contents.

Reported default Argon2id parameters: `m = 65536 KiB`, `t = 3`, `p = 1`. Reported minimum accepted parameters: `m = 19456 KiB`, `t = 2`, `p = 1`.

### Post-Quantum Research

The selected research direction is:

```text
X-Wing (ML-KEM-768 + X25519)
              |
              v
       HKDF-SHA-256
              |
              v
        AES-256-GCM
```

X-Wing is a hybrid key-encapsulation mechanism (KEM) for establishing shared key material. It does not replace AES-GCM, which performs authenticated data encryption.

Research-track results reported:
- ML-KEM-768 via OpenSSL 3.5.7 matched 105 NIST ACVP cases byte-for-byte, with 40 additional key-check verdicts.
- X-Wing draft-11 matched its three published Appendix C test vectors (15/15 field comparisons).

**Important:** These are research-track verification results. X-Wing is not integrated into the production product path. Draft-11 is an Internet-Draft, not a finalized RFC; independent review and broader interoperability testing remain outstanding.

---

## 🚀 Getting Started

### Prerequisites

- Git
- Python 3.11 or newer (use the version specified by the checked-in project configuration, if present)
- Node.js and npm
- PostgreSQL
- For Android development: Android Studio, Android SDK/platform tools, and an Android emulator

### Clone the Repository

```bash
git clone https://github.com/Tanishq07778/CypherHat.git
cd CypherHat
```

### Configure the Database

Create a local PostgreSQL database named:

```text
cypherhat
```

Configure the backend using the environment template provided in the repository. Keep real credentials and secrets in local environment files; never commit them.

```powershell
Copy-Item .env.example .env
```

If the environment template is located in a subdirectory in your checkout, copy the corresponding template from that directory instead. Review and set the database URL and other required settings before starting the API.

### Install Dependencies

Install backend dependencies using the requirements file provided by the backend checkout. For a root-level `requirements.txt`:

```powershell
python -m pip install -r requirements.txt
```

Install web dependencies:

```powershell
cd frontend
npm install
cd ..
```

### Run the Backend

Open a dedicated PowerShell terminal. From the backend package root used by your checkout, start the API:

```powershell
cd C:\AI-Tools\CypherHat
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --log-level info
```

If your checkout places the importable `app` package under `backend/`, run the same Uvicorn command from that directory instead:

```powershell
cd .\backend
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --log-level info
```

Backend URL:

```text
http://127.0.0.1:8000
```

### Run the Web App

Open another terminal:

```powershell
cd C:\AI-Tools\CypherHat\frontend
npx vite --host 127.0.0.1 --port 5173
```

Open the web app:

```text
http://127.0.0.1:5173
```

The frontend supports `VITE_API_URL` for configuring the API base URL where enabled by its configuration. The documented local API default is `http://localhost:8000`.

### Run the Android App

The actively maintained Expo mobile application currently lives in a **separate mobile repository/workspace** and is not assumed to be included in this repository clone.

For Android emulator development, the app's API URL should point to:

```text
http://10.0.2.2:8000
```

`10.0.2.2` is the Android emulator's host-loopback address. Follow the mobile repository's own setup instructions and `package.json` scripts to install dependencies, start the Expo development client, and launch the app.

> Do not publish local machine paths, test-account credentials, access tokens, database passwords, signing keys, or `.env` contents in this README or source control.

---

## 🖼 Screenshots

*Coming soon.*

Screenshots of the web dashboard, vault item management, password tools, and Android application will be added here.

---

## 🗺 Roadmap

### Completed / Verified in Reported Test Runs

- [x] Backend authentication and user/vault authorization foundation
- [x] Web application core vault workflows
- [x] Android application core vault workflows and Pixel 6 emulator walkthrough
- [x] Vault item CRUD for supported item types
- [x] Client-side envelope-v2 encryption foundation
- [x] Credential history, folders, favorites, search, and filtering
- [x] Supported import/export flows
- [x] Automated backend, web, and mobile test suites
- [x] Live web and mobile end-to-end test runs

### In Progress / Planned

- [ ] Integrate and verify the hybrid post-quantum key-establishment path in the product
- [ ] Reconcile the research envelope with the product envelope
- [ ] Complete independent cryptographic and application security review
- [ ] Complete iOS build and device verification
- [ ] Design and implement offline vault access, if retained in product scope
- [ ] Complete full manual web accessibility and acceptance testing
- [ ] Harden production deployment, TLS, browser security headers, and operational controls
- [ ] Strengthen and verify recovery, key rotation, device revocation, and multi-device lifecycle guarantees

### Latest Reported Test Results

The following figures were reported in project verification documents dated **11–12 December 2026**. They are point-in-time results and may change as the code evolves.

| Test Area | Reported Result |
| --- | ---: |
| Backend | 206 passed |
| Web | 262 passed, 1 skipped |
| Mobile | 179 passed, 1 skipped |
| Web live E2E | 1 passed |
| Mobile live E2E | 1 passed |
| Web production build | Passed |
| Mobile TypeScript check | Passed |

Test commands:

```powershell
# Backend
python -m pytest tests/backend -q --tb=line

# Web (run from frontend/)
npx vitest run --config vitest.config.ts
npx vite build

# Mobile (run from the mobile project root)
npx vitest run
npx tsc --noEmit
```

**Known limitations:** no independent security audit; no production post-quantum integration; no verified offline vault cache; iOS not device-tested; full manual web QA remains incomplete; the reported web TypeScript check has pre-existing errors in `useAuthNew.ts` and `useAuthTest.ts` even though the Vite build succeeds. Older records may also retain historical plaintext titles in a legacy database metadata column until an approved cleanup migration is completed.

---

## 📄 License

Released under the [MIT License](LICENSE).
See the [`LICENSE`](LICENSE) file for details.

<div align="center">

**CypherHat** · *Your secrets. Your vault.* 🐱🎩

</div>
