# Build & Ausführung

**Backend:** `docker compose up -d` in `backend/` (lokales PostgreSQL), danach `mvn spring-boot:run` (benötigt Java 25 und Maven; Spring Boot 4.1.1 gemäß `pom.xml`). `mvn test` benötigt einen laufenden Docker-Daemon (Testcontainers).

**Frontend:** `npm install`, danach `npm run dev` (Vite-Dev-Server).
- `npm run build` für einen Produktions-Build
- `npm run test:unit` (Vitest) für Unit-Tests
- `npm run test:e2e` (Playwright) für End-to-End-Tests

Details zu Konventionen und Testabdeckung siehe [Testing](DE-Testing).
