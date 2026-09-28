# Testing

Verbindliche Testkonventionen für das Real-Estate-Maintenance-Optimizer-Repository.

- **Frontend:** Vitest + Vue Test Utils konfiguriert (`vitest.config.ts`, `src/__tests__/`), Playwright für E2E-Tests (`playwright.config.ts`, `e2e/`); beide haben echte Abdeckung (z. B. die Kalender- und Termin-Anlegen/Lesen/Verschieben/Löschen-Abläufe).
- **Backend:** `spring-boot-starter-test` (JUnit 5, Mockito, AssertJ) über `pom.xml`; die Termin- und Objektfunktion ist abgedeckt (`AppointmentRepositoryTest`, `PropertyRepositoryTest` per `@DataJpaTest`, `AppointmentServiceTest`, `PropertyServiceTest`, `AppointmentControllerTest`, `PropertyControllerTest`). Jeder Spring-Testkontext läuft gegen einen Wegwerf-PostgreSQL-17-Container (Testcontainers, eingebunden über `TestcontainersConfiguration`), daher benötigt `mvn test` einen laufenden Docker-Daemon; Tests mit gemeinsamem Kontext leeren die Datenbank in `@BeforeEach`.

## Komponenten-Testabdeckung

- Für jede Komponente muss ein Test geschrieben werden (Frontend-Components ebenso wie Backend-Einheiten wie Services, Controller und Repositories).
- Falls Edge Cases existieren, sollte vor dem Schreiben der Tests der Nutzer gefragt werden, ob diese ebenfalls abgedeckt werden sollen.
