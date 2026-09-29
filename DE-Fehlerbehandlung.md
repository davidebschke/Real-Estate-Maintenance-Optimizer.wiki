# Fehlerbehandlung & Robustheit

Verbindliche Konventionen zu Fehlerbehandlung und Robustheit für das Real-Estate-Maintenance-Optimizer-Repository.

## Fail Fast vs. bewusste Degradation

- **Fail fast**: Ein ungültiger Zustand muss die Anfrage stoppen, nicht still weiterlaufen. Fehlende Pflichtkonfiguration oder eine fehlende Pflichtabhängigkeit schlägt beim Anwendungsstart fehl, nicht über einen stillen Fallback-Standardwert. Ungültige Eingaben werden an der Grenze (`@RestController`, Bean Validation) mit einem klaren 4xx abgelehnt, nicht still „korrigiert“.
- **Bewusste Degradation** ist nur für wirklich optionale Funktionen akzeptabel — z. B. ein Termin-Kartenmarker, der von den gespeicherten Koordinaten eines Objekts nur dann auf den `GET /api/geocode`-Proxy zurückfällt, wenn diese fehlen (siehe [Frontend](DE-Frontend), „Tageskarte der Termine“). Die Leitfrage: *Ist die Antwort, die der Aufrufer bekommt, bei einem Fehlschlag immer noch korrekt?* Falls nicht, den Fehler weitergeben statt zu loggen und weiterzumachen.
- Eine bewusste Degradation muss in der JavaDoc/TSDoc der umschließenden Methode dokumentiert werden (gemäß der Kommentarregel in [Coding-Konventionen](DE-Coding-Konventionen) — keine Inline-Kommentare) und muss den Fehlschlag loggen statt still zu scheitern. `GeocodingService.fetchStructured` ist das Referenzbeispiel: Es loggt eine fehlgeschlagene Nominatim-Anfrage per `log.warn`, bevor es auf ein leeres Ergebnis zurückfällt.

## Externe Aufrufe

- Jeder ausgehende HTTP-Aufruf muss ein Timeout haben; Springs Standard-Request-Factories für `RestClient`/`RestTemplate` haben keines. Das Timeout wird einmalig auf der gemeinsamen `RestClient.Builder`-Bean konfiguriert (`config/RestClientConfig.java`), nie pro Aufrufstelle.
- Ein Fehlschlag eines externen Aufrufs wird an der Service-Grenze abgefangen (siehe `GeocodingService`) und in eine Domain-Exception oder einen expliziten Fallback umgewandelt — nie unverändert als rohe `RestClientException`/Axios-Fehler an Controller oder Komponente durchgereicht. Eine fehlgeschlagene Anfrage darf niemals so gecacht werden, als hätte sie wirklich nichts gefunden — `GeocodingService.geocode()` cached ein Ergebnis erst, wenn die zugrunde liegende Anfrage tatsächlich erfolgreich war.

## Exceptions (Backend)

- Exceptions werden ausschließlich über den `GlobalExceptionHandler` auf HTTP-Antworten abgebildet; Controller und Services werfen Domain-Exceptions aus `exception/`, sie bauen keine Fehler-`ResponseEntity`s inline.
- Eine gefangene Exception wird entweder erneut geworfen (optional mit zusätzlichem Kontext umschlossen) oder gemäß obigem Abschnitt mit einem geloggten, bewussten Fallback behandelt — nie durch einen leeren `catch`-Block oder eine bloße Log-Zeile ohne weitere Aktion verschluckt.
- Beim Umschließen einer Exception wird die ursprüngliche als Ursache übergeben (`throw new XyzException("...", originalException)`), damit die eigentliche Fehlerquelle in Logs und Stacktraces sichtbar bleibt.

## Ressourcen

- Alles, was eine Ressource öffnet (HTTP-Response-Body, Datei-Handle, eine außerhalb Spring-verwalteter Transaktionen erworbene JDBC-Verbindung), wird über Try-with-Resources oder eine äquivalente Spring-verwaltete Abstraktion geschlossen, nie dem Garbage Collector überlassen.

## Frontend (Axios/Pinia)

- Eine Store-Action oder ein Service-Aufruf, der fehlschlagen kann, muss den Fehlschlag an die aufrufende Komponente durchreichen (ein geworfener/abgelehnter Fehler oder ein expliziter Fehlerzustand im Store) — nicht in einem bloßen `.catch(console.error)` verschlucken.
- `services/httpClient.ts` zentralisiert bereits die Behandlung abgelaufener Sitzungen (ein 401 außerhalb der sitzungsunabhängigen Auth-Endpunkte löst einen Callback für abgelaufene Sitzungen aus); neue übergreifende Axios-Fehlerbehandlung erweitert diesen Interceptor, statt Ad-hoc-Behandlung pro Aufrufstelle zu duplizieren.
