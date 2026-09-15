# Build & Run

**Backend:** `mvn spring-boot:run` (requires Java 25 and Maven; Spring Boot 4.1.1 per `pom.xml`).

**Frontend:** `npm install`, then `npm run dev` (Vite dev server).
- `npm run build` for a production build
- `npm run test:unit` (Vitest) for unit tests
- `npm run test:e2e` (Playwright) for end-to-end tests

See [Testing](EN-Testing) for conventions and coverage details.
