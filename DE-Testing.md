# Testing

Verbindliche Testkonventionen für das Real-Estate-Maintenance-Optimizer-Repository.

- **Frontend:** Vitest + Vue Test Utils konfiguriert (`vitest.config.ts`, `src/__tests__/`), Playwright für E2E-Tests (`playwright.config.ts`, `e2e/`); beide haben echte Abdeckung (z. B. die Kalender- und Termin-Anlegen/Lesen/Verschieben/Löschen-Abläufe).
- **Backend:** `spring-boot-starter-test` (JUnit 5, Mockito, AssertJ) über `pom.xml`; die Terminfunktion ist abgedeckt (`AppointmentFileRepositoryTest`, `AppointmentServiceTest`, `AppointmentControllerTest`, `StoragePropertiesTest`), isoliert vom echten `backend/ExampleTerms/`-Speicher via JUnit `@TempDir`. Empfohlen: Testcontainers für PostgreSQL-/MongoDB-Integrationstests, sobald echte Datenbank-Persistenz die JSON-Datei-Speicherung ablöst.

## Komponenten-Testabdeckung

- Für jede Komponente muss ein Test geschrieben werden (Frontend-Components ebenso wie Backend-Einheiten wie Services, Controller und Repositories).
- Falls Edge Cases existieren, sollte vor dem Schreiben der Tests der Nutzer gefragt werden, ob diese ebenfalls abgedeckt werden sollen.
