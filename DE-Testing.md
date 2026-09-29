# Testing

Verbindliche Testkonventionen für das Real-Estate-Maintenance-Optimizer-Repository.

- **Frontend:** Vitest + Vue Test Utils konfiguriert (`vitest.config.ts`, `src/__tests__/`), Playwright für E2E-Tests (`playwright.config.ts`, `e2e/`); beide haben echte Abdeckung (z. B. die Kalender- und Termin-Anlegen/Lesen/Verschieben/Löschen-Abläufe).
- **Backend:** `spring-boot-starter-test` (JUnit 5, Mockito, AssertJ) über `pom.xml`; die Termin- und Objektfunktion ist abgedeckt (`AppointmentRepositoryTest`, `PropertyRepositoryTest` per `@DataJpaTest`, `AppointmentServiceTest`, `PropertyServiceTest`, `AppointmentControllerTest`, `PropertyControllerTest`). Jeder Spring-Testkontext läuft gegen einen Wegwerf-PostgreSQL-17-Container (Testcontainers, eingebunden über `TestcontainersConfiguration`), daher benötigt `mvn test` einen laufenden Docker-Daemon; Tests mit gemeinsamem Kontext leeren die Datenbank in `@BeforeEach` (das Löschen aller `users` kaskadiert auf deren Objekte und Termine). Die Authentifizierung ist durch `security/`-Unit-Tests, `SecurityConfigTest` (gesamte Filterkette inkl. echtem CSRF-Double-Submit), `AuthControllerTest`, `AuthServiceTest` und die Demo-Account-Tests abgedeckt; Datenendpunkte werden authentifiziert über `TestAccounts.mockMvcAs(...)` getestet, plus Fälle zur Account-Isolation. Niemals den `csrf()`-Post-Processor von spring-security-test verwenden: Er ersetzt dauerhaft das CSRF-Token-Repository des gecachten, gemeinsam genutzten Kontexts — stattdessen `TestAccounts.withCsrfToken()` verwenden, sowie `TestAccounts.uniqueClientAddress()` für alles, was ein Rate-Limit trifft. `src/test/resources/application.properties` enthält das nur für Tests gültige JWT-Secret.
- **E2E:** Das Playwright-`setup`-Projekt meldet sich einmalig als `E2E_USERNAME` (Standard `debschke`) mit dem erforderlichen `E2E_PASSWORD` an und speichert die Sitzung für jedes Browser-Projekt; E2E-Tests dürfen diesen gemeinsam genutzten Account niemals abmelden (das würde jede gespeicherte Sitzung widerrufen).

## Komponenten-Testabdeckung

- Für jede Komponente muss ein Test geschrieben werden (Frontend-Components ebenso wie Backend-Einheiten wie Services, Controller und Repositories).
- Falls Edge Cases existieren, sollte vor dem Schreiben der Tests der Nutzer gefragt werden, ob diese ebenfalls abgedeckt werden sollen.
