# arka-auth

**Identity service** for Arka — a platform for a B2B distributor of tech products. Owns authentication, authorization, and user identity.

**For more information about this project visit**  [arkadistributions.co](https://docs.arkadistributions.co/)

> This service is one half of the Arka system. For the full architecture (service boundaries, event-driven flow, infra, diagrams), see the [system-level documentation](#) and the sibling repo, [`arka-core`](https://github.com/Davyd17/back-arka-core.git).

---

## What this service owns

- **Authentication** — JWT-based login, issued and validated statelessly (no session state, no callback from `arka-core` to check a token)
- **Authorization** — role-based access control (`USER`, `ADMIN`)
- **Registration** — creates the `User`, then calls `arka-core` synchronously (`RestClient`) to create the linked `Contact`; rolls back the `User` via a compensating transaction if that call fails
- **Email verification** — time-limited codes, HTML template stored in S3, sent via SES
- **Password reset** — time-limited tokens, same S3/SES template pattern

This service does **not** own business domain data (orders, products, inventory) — that's `arka-core`'s responsibility.

---

## Architecture

Follows the same Clean/Hexagonal layering as `arka-core`:

```
domain/model        → entities, enums, exceptions — no Spring dependency
domain/usecase       → use cases, DTOs, mappers, gateways
infrastructure/
  driven-adapters/   → jpa-repository, aws-provider, core-service-provider, security-provider
  entry-points/      → api-rest, security
main-app/boot        → Spring Boot entry point, wiring, configuration
```

`core-service-provider` holds the `RestClient` adapter used to call `arka-core` during registration — the only synchronous cross-service call in the system; everything else (reports, notifications) runs through SQS.

---

## Getting Started

### Prerequisites
- Java 21
- Docker
- PostgreSQL (or use the provided Docker setup)

### Run locally

```bash
git clone https://github.com/Davyd17/back-arka-auth.git
cd arka-auth

./gradlew clean build -x test
docker build -f deployment/Dockerfile -t arka-auth .
docker run -p 8080:8080 --env-file .env arka-auth
```

### Environment variables

| Variable | Description |
|---|---|
| `SPRING_PROFILES_ACTIVE` | Active Spring profile (`dev`, `prod`, etc.) |
| `API_BASE_URL` | Public base URL this service is served from |
| `SERVER_PORT` | Public HTTP port the app listens on |
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USERNAME`, `DB_PASSWORD` | PostgreSQL connection |
| `JWT_SECRET` | Signing key for issuing and validating JWTs |
| `JWT_EXPIRATION` | Access token lifetime *(confirm — remove if hardcoded)* |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION` | AWS credentials — S3, SES access |
| `BUCKET_NAME` | S3 bucket holding HTML email templates |
| `S3_VERIFICATION_EMAIL_TEMPLATE` | S3 key for the email verification template |
| `S3_PASSWORD_RESET_TEMPLATE` | S3 key for the password reset template |
| `EMAIL_SENDER` | Verified SES sender address for outgoing emails |
| `CORE_SERVICE_BASE_URL` | Base URL used to call `arka-core` when creating a `Contact` on registration |

---

## Testing

```bash
./gradlew test
```

JUnit 5, Mockito, AssertJ for domain/use case tests; Testcontainers (Postgres) for JPA adapter tests; `@WebMvcTest` + MockMvc for controllers; `RestClientTest` + `MockRestServiceServer` for the `arka-core` adapter.

---

## API Documentation

- **Swagger UI:** (Arka Auth API Docs)[https://api.arkadistributions.co/swagger-ui/index.html?urls.primaryName=auth-service]
- **Postman collection:** [link](https://www.postman.com/appi-team-1046/back-arka)
- **Full system docs:** [landing page](https://docs.arkadistributions.co/)

---

## Contact

**David Correa** — Java Backend Developer, Medellín, Colombia
📧 davidcq55@gmail.com# arka-auth
