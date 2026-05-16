# ApplyWise

Production-style Spring Boot backend for managing co-op applications, resume versions, interviews, referrals, reminders, and analytics.

## Prerequisites

- Java 21
- Maven 3.9+
- Docker & Docker Compose

## Quick Start

1. Start PostgreSQL:

   ```bash
   docker compose up -d
   ```

2. Run the application:

   ```bash
   cd backend
   ./mvnw spring-boot:run
   ```

   The application starts on `http://localhost:8080`.

3. Verify endpoints:

   - Actuator health: `http://localhost:8080/actuator/health`
   - Swagger UI: `http://localhost:8080/swagger-ui.html`

## Profiles

- `dev` – local development (default)
- `test` – used during Maven tests with Testcontainers

## Testing

