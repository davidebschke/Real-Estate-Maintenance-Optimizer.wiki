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
  - `PropertyController` – `GET /api/properties`, `GET /api/properties/{id}`, `POST /api/properties` (Anlegen), `PUT /api/properties/{id}` (Bearbeiten von Name/Adresse/Koordinaten, id und Icon bleiben erhalten), `DELETE /api/properties/{id}` (Löschen, kaskadierend über alle Termine, die auf dieses Objekt verweisen) – siehe "Objekte Auflisten" unten.
  - `GeocodingController` – `GET /api/geocode?address=...`, per Proxy vermittelte Adressauflösung für die Terminkarte (siehe "Adress-Geocoding" unten).
  - `GlobalExceptionHandler` – übersetzt Domain-Exceptions (`exception/`) in lokalisierte `404`-/`409`-/`400`-Antworten.
- **`dto/`** – Data Transfer Objects für den Datenaustausch zwischen Backend und Frontend, entkoppelt von den internen Entities. Aktuell enthalten: `VersionResponse`, `ErrorResponse`, die Termin-DTOs (`CreateAppointmentRequest`, `MoveAppointmentRequest`, `AppointmentResponse` inkl. `actualEnd`/`completed`, `HistoryEntryResponse`), `PropertyResponse` (inkl. `latitude`/`longitude`), `CreatePropertyRequest` (`name`, `address`, optional `latitude`/`longitude`) sowie `GeocodingResponse` (`latitude`/`longitude`, beide `null`, wenn kein Treffer gefunden wurde).
- **`config/`** – Allgemeine Konfiguration der Anwendung. Aktuell enthalten: `CorsConfig` (CORS für den Frontend-Dev-Server, Origin über `remo.frontend.base-url` konfiguriert, erlaubt `GET`/`POST`/`PATCH`/`DELETE` auf `/api/**`), `LocalizationConfig` (löst die Locale der Anfrage anhand des `Accept-Language`-Headers auf, fällt auf Englisch zurück, wenn keine unterstützte Locale angefragt wird), `StorageProperties` (Speicherordner für Termin-JSON-Dateien, `remo.storage.directory`), `PropertyStorageProperties` (Speicherordner für Objekt-JSON-Dateien, `remo.storage.properties.directory`) und `RestClientConfig` (stellt den von `GeocodingService` genutzten `RestClient.Builder` bereit).
- **`service/`** – Business-Logik. Aktuell enthalten: `AppointmentService` – Validierung, Materialisierung wiederkehrender Termine (ein wiederkehrender Termin legt sofort einen festen Horizont von 12 zukünftigen Vorkommen an, die sich eine `seriesId` teilen und jeweils unabhängig verschiebbar/sperrbar/löschbar sind), Verschieben mit Sperre für unverschiebbare Termine, Markieren als erledigt (`complete`, setzt `actualEnd` auf `LocalDateTime.now()`) bzw. Zurücksetzen (`reopen`, löscht `actualEnd` wieder), Löschen einzeln oder als Serie sowie Lokalisierung des History-Logs jedes Termins beim Lesen; `PropertyService` – Auflisten (sortiert nach Name), Suche per ID, Anlegen mit generierter ID sowie festem Standard-Icon (`pi-building`) und Löschen kaskadierend über alle Termine, die auf dieses Objekt verweisen (über `AppointmentFileRepository.findByPropertyId`); sowie `GeocodingService` (siehe "Adress-Geocoding" unten).
- **`repository/`** – Datenzugriff. Aktuell enthalten: `AppointmentFileRepository` und `PropertyFileRepository`, **vorläufige**, JSON-Datei-basierte Repositories (eine Datei pro Datensatz) als Platzhalter für die in [Tech-Stack](DE-Tech-Stack) beschriebenen MongoDB-Repositories, bis eine echte Datenbank angebunden ist.
- **`entity/`** – Domänenmodell als Records. Aktuell enthalten: `Appointment` (inkl. `actualEnd`, `completed()` als abgeleitetem Zustand, Wither-Methoden `withSchedule`/`withActualEnd`), `HistoryEntry` und `HistoryEventType` (`CREATED`, `MOVED`, `COMPLETED`, `REOPENED`) sowie `Property` (`id`, `name`, `address`, `icon`, `latitude`, `longitude` – die Koordinaten sind `null`, solange eine Adresse nicht geokodiert werden konnte) – vorerst einfache Java-Records ohne JPA-/MongoDB-Mapping, da noch keine Datenbank existiert.
- **`exception/`** – Domain-Exceptions (`AppointmentNotFoundException`, `AppointmentLockedException`, `InvalidRecurrenceException`, `PropertyNotFoundException`), die vom `GlobalExceptionHandler` in HTTP-Antworten übersetzt werden.

**Geplant, noch nicht implementiert:**

- **`security/`** – Konfiguration von Spring Security und JWT-Verarbeitung (Authentifizierung, Autorisierung, Token-Erstellung/-Validierung).
- **`ai/`** – LangChain4j-Integration für die KI-gestützte Abschätzung der Termindauer anhand ähnlicher vorangegangener Termine.
- Ablösung von `AppointmentFileRepository`s und `PropertyFileRepository`s JSON-Dateien durch echte PostgreSQL- (User/Auth) und MongoDB-Persistenz (Termine & Objekte).

### Objekte Auflisten
`PropertyController`/`PropertyService`/`PropertyFileRepository` stellen dieselben Objekte, die auch bei der Terminerstellung auswählbar sind (`AppointmentPropertySelect.vue` im Frontend), als Liste für die "Immobilien"-Seite bereit, ergänzt um den `POST /api/properties`-Create-Endpunkt hinter der dort gepinnten Plus-Karte, den `PUT /api/properties/{id}`-Update-Endpunkt hinter dem Bearbeiten-Button jeder Karte (behält id und Icon bei, überschreibt Name/Adresse/Koordinaten und überträgt den neuen Namen/die neue Adresse auf jeden Termin, der auf das Objekt verweist) sowie den `DELETE /api/properties/{id}`-Endpunkt, der das Objekt und alle Termine löscht, deren `propertyId` darauf verweist. Ein neu angelegtes Objekt erhält immer das Standard-Icon `pi-building` (das Erstellungsformular hat kein Icon-Feld); sofern das Frontend während des offenen Formulars nicht bereits per Live-Geocoding Koordinaten aufgelöst hat, werden `latitude`/`longitude` als `null` gespeichert und später über denselben Fallback aufgelöst, den auch die Terminkarte schon nutzt. Offene/erledigte Termin-Anzahlen und der nächste Termin je Objekt werden nicht auf `Property` gespeichert; das Frontend leitet sie aus den bereits geladenen Terminen ab (gefiltert nach `propertyId`), sodass kein Aggregations-Endpunkt nötig war.

### Adress-Geocoding
`GeocodingService` löst Adressen über die OpenStreetMap-Nominatim-API zu Koordinaten auf, für die Terminkarte auf der Frontend-Übersichtsseite (siehe [Frontend](DE-Frontend)). Der Aufruf läuft **serverseitig** statt direkt aus dem Browser, weil Nominatims Missbrauchserkennung Anfragen ohne eine echte, identifizierende `User-Agent`-Kennung blockiert – ein Header, den ein Browser aus Sicherheitsgründen nie selbst setzen kann. `RestClientConfig` stellt dafür den `RestClient.Builder` bereit, `GeocodingService` setzt einen projektbezogenen `User-Agent` (Verweis auf das GitHub-Repository, keine persönlichen Daten), cached Ergebnisse pro Adresse im Arbeitsspeicher und drosselt neue Anfragen auf eine pro Sekunde (Nominatims Nutzungsrichtlinie). Findet die vollständige Adresse keinen Treffer, versucht der Service es erneut ohne einen angehängten Stadtteil-Suffix (z. B. "Köln-Porz"), da Nominatims Freitextsuche bei solchen Adressen sonst scheitert, obwohl die Straße selbst real existiert, und fällt erst danach auf eine strukturierte Suche nach der enthaltenen deutschen Postleitzahl zurück. Alle 23 Beispiel-Objekte in `ExampleObjects/` sind mit so ermittelten Koordinaten vorbefüllt; `GET /api/geocode` wird vom Frontend sowohl als Fallback für Objekte ohne gespeicherte Koordinaten als auch live, entprellt, während das "Neues Objekt"-Formular geöffnet ist, für die Positionsvorschau aufgerufen.

### `src/main/resources/`
Konfigurationsdateien der Anwendung: `application.yml` (Spring-Boot-Konfiguration, u. a. `spring.messages.basename`, `remo.frontend.base-url`, `remo.storage.directory` und `remo.storage.properties.directory`) sowie `locales/` (Deutsch/Englisch-Übersetzungen für dynamischen, serverseitig erzeugten Text via Springs `MessageSource`: `messages.properties`, `messages_de.properties`, `messages_en.properties`, aufgelöst über `LocalizationConfig`). Datenbank-Migrationen kommen hinzu, sobald die Persistenz implementiert ist.

### `ExampleTerms/`
Per `.gitignore` ausgeschlossen, wird zur Laufzeit im Arbeitsverzeichnis des Backends automatisch angelegt: eine JSON-Datei pro Termin, der unter `repository/` beschriebene, vorläufige Speicher.

### `ExampleObjects/`
Im Repository eingecheckt (anders als das per `.gitignore` ausgeschlossene `ExampleTerms/`), mit einer JSON-Datei pro Objekt vorbefüllt (entspricht den bei der Terminerstellung auswählbaren Objekten, z. B. "Wohnanlage Sonnenhof"); der vorläufige Speicher hinter `PropertyFileRepository`, konfiguriert über `remo.storage.properties.directory`. Weiterhin eingecheckt statt gitignored, damit ein frischer Checkout sofort Demo-Daten hat; zu beachten: die "Neues Objekt"-Funktion schreibt lokal eine zusätzliche JSON-Datei in diesen versionierten Ordner, daher vor dem Commit `git status` prüfen, um lokale Testdaten nicht versehentlich einzuchecken.

### `src/test/java/...`
JUnit-Tests, Struktur spiegelt `src/main/java/...` wider. Deckt die Version-/Localization-/CORS-Konfiguration sowie die komplette Termin-, Objekt- und Geocoding-Funktion ab (Repository, Service, Controller) – siehe [Testing](DE-Testing).

### `pom.xml`
Abhängigkeiten und Build-Konfiguration (Maven). Hält die einzige Quelle der Wahrheit für die Anwendungsversion (`<version>`), die über `GET /api/version` an das Frontend ausgeliefert wird.

## Konventionen
Siehe [Coding-Konventionen](DE-Coding-Konventionen): Variablennamen auf Englisch, Kommentare ausschließlich als JavaDoc (ein Satz, Englisch), Funktionen/Methoden stets wiederverwendbar gestalten.
