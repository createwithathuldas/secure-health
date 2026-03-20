# Secure Health Platform

**Assignment — Advanced Cloud Technologies | MCA, LEAD College Palakkad**

A full-stack, production-grade secure healthcare platform combining a hardened backend API with a patient records management module. The system demonstrates Identity and Access Management (Keycloak RBAC), TLS encryption in transit, AES-256 encryption at rest, observability via Loki, compliance auditing, and Jenkins CI/CD — all containerized and orchestrated within a single repository.

---

## Table of Contents

1. [Repository Structure](#repository-structure)
2. [System Architecture](#system-architecture)
3. [Technology Stack](#technology-stack)
4. [Security Implementation](#security-implementation)
5. [Observability & Compliance](#observability--compliance)
6. [Getting Started](#getting-started)
7. [API Documentation](#api-documentation)
8. [Continuous Integration & Deployment](#continuous-integration--deployment)
9. [Author](#author)

---

## Repository Structure

This repository is organized into two primary components:

```text
secure-health/
├── secure-health-api/                  # Core backend API with observability
│   ├── app/
│   │   ├── compliance/                 # Compliance audit logic
│   │   └── tests/                      # Backend unit test suite
│   ├── certs/                          # TLS certificates (generated at build)
│   ├── data/                           # Persistent data volumes
│   ├── jenkins/                        # CI/CD pipeline configuration
│   ├── keys/                           # Cryptographic key material
│   ├── monitoring/                     # Loki observability stack
│   │   ├── loki-data/
│   │   │   ├── cache/
│   │   │   └── chunks/
│   │   └── loki-wal/                   # Write-Ahead Log for Loki
│   └── scripts/                        # Utility and automation scripts
│
└── secure-patient-records/             # Patient records management module
    ├── app/                            # Flask application core
    ├── certs/                          # TLS certificates
    ├── jenkins/                        # Pipeline definitions
    ├── keycloak/                       # Realm and RBAC configuration
    └── tests/                          # Module unit tests
```

---

## System Architecture

### Infrastructure Layout

```text
+------------------------------------------------------------------------+
|                        Docker Compose Network                          |
|                                                                        |
|  +--------------+    +-------------------+    +---------------------+  |
|  |   Keycloak   |    |    Flask API      |    |       MySQL         |  |
|  |  port: 8080  |<-->|   port: 8443      |<-->|     port: 3306      |  |
|  |  IAM + RBAC  |    |   HTTPS / TLS     |    |   AES-256 at rest   |  |
|  +--------------+    +-------------------+    +---------------------+  |
|                                                                        |
|  +--------------+    +-------------------+    +---------------------+  |
|  |   Jenkins    |    |       Loki        |    |      Grafana        |  |
|  |  port: 8081  |    |   port: 3100      |    |     port: 3000      |  |
|  |   CI / CD    |    |   Log Aggregation |    |   Observability UI  |  |
|  +--------------+    +-------------------+    +---------------------+  |
+------------------------------------------------------------------------+
```

### Request Lifecycle

1. **Client Request** — HTTPS request arrives at `https://localhost:8443`.
2. **Authentication** — Flask API validates the JWT token via Keycloak JWKS.
3. **Authorization** — System enforces role-based access (`viewer` vs. `editor`).
4. **Data Processing**
   - **Editor:** Payload is AES-256 encrypted and stored as ciphertext in MySQL.
   - **Viewer (GET):** Ciphertext is retrieved, decrypted, and returned to the client.
5. **Observability** — All request events are streamed to Loki and visualized in Grafana.
6. **Compliance** — An audit record is generated for every sensitive operation.

---

## Technology Stack

| Component | Technology | Version |
|---|---|---|
| API Framework | Flask | 3.1.0 |
| Database | MySQL | 8.0 |
| ORM | Flask-SQLAlchemy + PyMySQL | 3.1.1 / 1.1.1 |
| IAM | Keycloak | 24.0.1 |
| Encryption | cryptography (AES-256-CFB) | 44.0.2 |
| JWT Validation | python-jose | 3.3.0 |
| Log Aggregation | Grafana Loki | Latest |
| Observability UI | Grafana | Latest |
| CI/CD | Jenkins LTS | 2.541.3 |
| Containerization | Docker + Docker Compose | 29.x / v5.x |
| Testing | pytest + pytest-flask | 8.3.5 / 1.3.0 |
| TLS | OpenSSL (self-signed cert) | Built-in |
| Base Image | python:3.12-slim | N/A |

---

## Security Implementation

### 1. Identity & Access Management (Keycloak RBAC)

Access is strictly enforced through Role-Based Access Control configured via the Keycloak realm export in `secure-patient-records/keycloak/`.

| Role | Credentials | POST /patient | GET /patients |
|---|---|---|---|
| `editor` | `lab_editor` / `editor123` | Permitted — 201 Created | Permitted — 200 OK |
| `viewer` | `lab_viewer` / `viewer123` | Denied — 403 Forbidden | Permitted — 200 OK |

### 2. Encryption in Transit (TLS)

The API operates exclusively on HTTPS port `8443`. A self-signed TLS certificate is generated via OpenSSL at container build time. Certificate material resides under `secure-health-api/certs/` and `secure-patient-records/certs/`.

### 3. Encryption at Rest (AES-256)

All sensitive patient fields are AES-256-CFB encrypted before being written to MySQL. Direct database inspection yields only unreadable ciphertext. Encryption keys are isolated within `secure-health-api/keys/` and injected at runtime via environment configuration.

---

## Observability & Compliance

### Log Aggregation (Loki)

The platform integrates Grafana Loki for structured log collection and long-term retention. Log data is persisted across the following paths within `secure-health-api/monitoring/`:

- `loki-data/cache/` — Query result cache
- `loki-data/chunks/` — Compressed log chunk storage
- `loki-wal/` — Write-Ahead Log ensuring durability across restarts

All API events, authentication attempts, and error states are streamed to Loki and are queryable via Grafana at `http://localhost:3000`.

### Compliance Auditing

The `secure-health-api/app/compliance/` module generates structured audit records for all sensitive data operations. Every record creation, read, and access denial produces a compliance entry suitable for regulatory review and export.

---

## Getting Started

### Prerequisites

| Tool | Minimum Version | Notes |
|---|---|---|
| Docker Desktop | 20.0+ | Must be running before starting |
| Docker Compose | v2.0+ | — |
| Git | Any | Required for cloning |
| Postman | Any | Disable SSL verification in settings |

### Installation & Execution

**1. Clone the repository**

```bash
git clone https://github.com/createwithathuldas/secure-health.git
cd secure-health
```

**2. Start the secure-health-api stack**

```bash
cd secure-health-api
docker-compose up --build
```

**3. Start the secure-patient-records module**

Open a separate terminal from the repository root:

```bash
cd secure-patient-records
docker-compose up --build
```

> Initial execution may take 5–10 minutes to pull all required images.

**4. Verify running services**

```bash
docker ps
```

| Container | URL |
|---|---|
| Flask API | https://localhost:8443 |
| Keycloak | http://localhost:8080 |
| Jenkins | http://localhost:8081 |
| MySQL | port 3306 |
| Loki | http://localhost:3100 |
| Grafana | http://localhost:3000 |

**5. Teardown**

```bash
docker-compose down

# To also remove database and log volumes:
docker-compose down -v
```

---

## API Documentation

### Endpoints Overview

| Method | Endpoint | Authentication | Required Role | Description |
|---|---|---|---|---|
| `GET` | `/health` | None | N/A | Public system health check |
| `POST` | `/patient` | JWT | `editor` | Create a new encrypted patient record |
| `GET` | `/patient/<id>` | JWT | `viewer` or `editor` | Retrieve a specific decrypted patient record |
| `GET` | `/patients` | JWT | `viewer` or `editor` | Retrieve all decrypted patient records |

### Requesting Access Tokens

Request a JWT from Keycloak before calling any protected endpoint:

```http
POST http://localhost:8080/realms/patient-realm/protocol/openid-connect/token
Content-Type: application/x-www-form-urlencoded

grant_type=password&client_id=patient-client&client_secret=patient-client-secret&username=lab_editor&password=editor123
```

Attach the returned `access_token` as a `Bearer` token in the `Authorization` header of all subsequent requests.

### Example: Create a Patient Record

```http
POST https://localhost:8443/patient
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "name": "John Doe",
  "age": "35",
  "diagnosis": "Hypertension"
}
```

### Example: Retrieve All Patients

```http
GET https://localhost:8443/patients
Authorization: Bearer <access_token>
```

---

## Continuous Integration & Deployment

The Jenkins pipeline at `http://localhost:8081` automates the full delivery process across 6 stages:

| Stage | Description |
|---|---|
| Checkout | Source code verification |
| Install Dependencies | Python package environment preparation |
| Run Unit Tests | Executes 7 pytest cases (mocked Keycloak + SQLite) |
| Build Docker | Container image construction |
| Deploy | API brought live on `https://localhost:8443` |
| Health Check | Verifies API responsiveness post-deployment |

### Unit Test Coverage

| # | Test | Endpoint | Role | Expected Result |
|---|---|---|---|---|
| 1 | Health check | `GET /health` | None | 200 OK |
| 2 | Editor creates record | `POST /patient` | editor | 201 Created |
| 3 | Viewer blocked from write | `POST /patient` | viewer | 403 Forbidden |
| 4 | Viewer reads single record | `GET /patient/1` | viewer | 200 OK |
| 5 | Editor reads all records | `GET /patients` | editor | 200 OK |
| 6 | Missing required fields | `POST /patient` | editor | 400 Bad Request |
| 7 | No token provided | `GET /patients` | none | 401 Unauthorized |

---

## Author

**Athuldas**

- MCA Candidate — LEAD College, Palakkad (2026)
- GitHub: [@createwithathuldas](https://github.com/createwithathuldas)
- Repository: [secure-health](https://github.com/createwithathuldas/secure-health)

---

*Advanced Cloud Technologies — MCA Assignment | March 2026*