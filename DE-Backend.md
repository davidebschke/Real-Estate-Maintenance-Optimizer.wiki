# Backend

## Zweck
Enthält die komplette Spring-Boot-Anwendung des Real-Estate-Maintenance-Optimizers (REST-API, Terminlogik, Routenoptimierung, KI-gestützte Dauerabschätzung).

## Technologien
Java 25 (LTS), Spring Boot 3, Spring Security, JJWT (JSON Web Token), Spring Data JPA, Spring Mail, PostgreSQL (User/Auth), MongoDB (Termine & Objekte), LangChain4j (KI-Integration)

## Ordnerstruktur

### `src/main/java/com/remo/realestatemaintainceoptimizer/`
Wurzelverzeichnis des eigentlichen Anwendungscodes.

**Bereits vorhanden:**

- **`controller/`** – REST-Endpunkte der Anwendung, z. B. Termin-, Material- und Routenverwaltung. Ein Controller pro fachlicher Domäne, keine Business-Logik im Controller; dafür `service/` nutzen. Aktuell enthalten:
  - `VersionController` – `GET /api/version`, liefert die aktuell gepackte Version aus `pom.xml` über Spring Boots `BuildProperties` (zur Build-Zeit erzeugt durch das `spring-boot-maven-plugin`-Ziel `build-info`, gebunden an die Phase `generate-resources`, sodass es vor Kompilierung/Tests läuft).
  - `AppointmentController` – `GET/POST /api/appointments`, `GET /api/appointments/{id}`, `PATCH /api/appointments/{id}/schedule` (Verschieben), `PATCH /api/appointments/{id}/complete` (als erledigt markieren, setzt `actualEnd` auf die aktuelle Zeit), `PATCH /api/appointments/{id}/reopen` (Erledigt-Status zurücksetzen) und `DELETE /api/appointments/{id}?scope=single|series` (Letzteres entfernt zusätzlich alle noch nicht vergangenen Vorkommen einer wiederkehrenden Serie).
  - `GlobalExceptionHandler` – übersetzt Domain-Exceptions (`exception/`) in lokalisierte `404`-/`409`-/`400`-Antworten.
- **`dto/`** – Data Transfer Objects für den Datenaustausch zwischen Backend und Frontend, entkoppelt von den internen Entities. Aktuell enthalten: `VersionResponse`, `ErrorResponse` sowie die Termin-DTOs (`CreateAppointmentRequest`, `MoveAppointmentRequest`, `AppointmentResponse` inkl. `actualEnd`/`completed`, `HistoryEntryResponse`).
- **`config/`** – Allgemeine Konfiguration der Anwendung. Aktuell enthalten: `CorsConfig` (CORS für den Frontend-Dev-Server, Origin über `remo.frontend.base-url` konfiguriert, erlaubt `GET`/`POST`/`PATCH`/`DELETE` auf `/api/**`), `LocalizationConfig` (löst die Locale der Anfrage anhand des `Accept-Language`-Headers auf, fällt auf Englisch zurück, wenn keine unterstützte Locale angefragt wird) und `StorageProperties` (Speicherordner für Termin-JSON-Dateien, `remo.storage.directory`).
- **`service/`** – Business-Logik. Aktuell enthalten: `AppointmentService` – Validierung, Materialisierung wiederkehrender Termine (ein wiederkehrender Termin legt sofort einen festen Horizont von 12 zukünftigen Vorkommen an, die sich eine `seriesId` teilen und jeweils unabhängig verschiebbar/sperrbar/löschbar sind), Verschieben mit Sperre für unverschiebbare Termine, Markieren als erledigt (`complete`, setzt `actualEnd` auf `LocalDateTime.now()`) bzw. Zurücksetzen (`reopen`, löscht `actualEnd` wieder), Löschen einzeln oder als Serie sowie Lokalisierung des History-Logs jedes Termins beim Lesen.
- **`repository/`** – Datenzugriff. Aktuell enthalten: `AppointmentFileRepository`, ein **vorläufiges**, JSON-Datei-basiertes Repository (eine Datei pro Termin) als Platzhalter für das in [Tech-Stack](DE-Tech-Stack) beschriebene MongoDB-Repository, bis eine echte Datenbank angebunden ist.
- **`entity/`** – Domänenmodell als Records. Aktuell enthalten: `Appointment` (inkl. `actualEnd`, `completed()` als abgeleitetem Zustand, Wither-Methoden `withSchedule`/`withActualEnd`), `HistoryEntry` und `HistoryEventType` (`CREATED`, `MOVED`, `COMPLETED`, `REOPENED`) – vorerst einfache Java-Records ohne JPA-/MongoDB-Mapping, da noch keine Datenbank existiert.
- **`exception/`** – Domain-Exceptions (`AppointmentNotFoundException`, `AppointmentLockedException`, `InvalidRecurrenceException`), die vom `GlobalExceptionHandler` in HTTP-Antworten übersetzt werden.

**Geplant, noch nicht implementiert:**

- **`security/`** – Konfiguration von Spring Security und JWT-Verarbeitung (Authentifizierung, Autorisierung, Token-Erstellung/-Validierung).
- **`ai/`** – LangChain4j-Integration für die KI-gestützte Abschätzung der Termindauer anhand ähnlicher vorangegangener Termine.
- Ablösung von `AppointmentFileRepository`s JSON-Dateien durch echte PostgreSQL- (User/Auth) und MongoDB-Persistenz (Termine & Objekte).

### `src/main/resources/`
Konfigurationsdateien der Anwendung: `application.yml` (Spring-Boot-Konfiguration, u. a. `spring.messages.basename`, `remo.frontend.base-url` und `remo.storage.directory`) sowie `locales/` (Deutsch/Englisch-Übersetzungen für dynamischen, serverseitig erzeugten Text via Springs `MessageSource`: `messages.properties`, `messages_de.properties`, `messages_en.properties`, aufgelöst über `LocalizationConfig`). Datenbank-Migrationen kommen hinzu, sobald die Persistenz implementiert ist.

### `ExampleTerms/`
Per `.gitignore` ausgeschlossen, wird zur Laufzeit im Arbeitsverzeichnis des Backends automatisch angelegt: eine JSON-Datei pro Termin, der unter `repository/` beschriebene, vorläufige Speicher.

### `src/test/java/...`
JUnit-Tests, Struktur spiegelt `src/main/java/...` wider. Deckt die Version-/Localization-/CORS-Konfiguration sowie die komplette Termin-Funktion ab (Repository, Service, Controller) – siehe [Testing](DE-Testing).

### `pom.xml`
Abhängigkeiten und Build-Konfiguration (Maven). Hält die einzige Quelle der Wahrheit für die Anwendungsversion (`<version>`), die über `GET /api/version` an das Frontend ausgeliefert wird.

## Konventionen
Siehe [Coding-Konventionen](DE-Coding-Konventionen): Variablennamen auf Englisch, Kommentare ausschließlich als JavaDoc (ein Satz, Englisch), Funktionen/Methoden stets wiederverwendbar gestalten.
