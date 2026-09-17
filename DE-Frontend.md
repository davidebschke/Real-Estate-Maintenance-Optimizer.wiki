# Frontend

## Zweck
Enthält die komplette Vue.js 3 Anwendung des Real-Estate-Maintenance-Optimizers (Kalenderansicht, Terminerstellung, Routenoptimierung).

## Technologien
Vue.js 3, PrimeVue 4, Vue.cal (Kalenderansicht), Vue Router, Axios, Leaflet (Terminkarte auf der Übersichtsseite, später auch Basis für die geplante Routenoptimierung)

## Ordnerstruktur

### `public/`
Statische Dateien, die vom Build-Prozess unverändert übernommen werden (z. B. `favicon.ico`, `index.html`, statische Bilder). Assets, die im Code importiert oder wiederverwendet werden, gehören nicht hierher, sondern in einen Assets-Ordner unter `src/`.

### `src/`
- **`components/`** – Wiederverwendbare UI-Bausteine, ein Component pro Datei, Dateiname in PascalCase (z. B. `AppointmentFormDialog.vue`). Keine Business-Logik oder direkte API-Aufrufe in Components; dafür `composables/` bzw. `services/` nutzen. Unterteilt in `components/layout/` (`AppHeader.vue`, `AppFooter.vue`, `NavigationMenu.vue`), `components/calendar/` (`AppCalendar.vue` kapselt `vue-cal`, daneben `CalendarToolbar.vue`, `CalendarDayHeader.vue`, `CalendarEventCard.vue`), `components/appointments/` (`AppointmentFormDialog.vue`, `AppointmentDetailDrawer.vue`, `AppointmentPropertySelect.vue`, `AppointmentMaterialInput.vue`, `AppointmentAiSuggestionBanner.vue`), `components/properties/` (`PropertyList.vue`, `PropertyCard.vue`), `components/overview/` (`DailyAppointmentList.vue`, `DailyAppointmentCard.vue`) und `components/map/` (`AppointmentMapCard.vue` für den Kartenrahmen, `AppointmentMap.vue` kapselt Leaflet).
- **`views/`** – Seiten bzw. Routenziele, eine View pro Route, Dateiname meist mit Suffix `View` (z. B. `CalendarView.vue`). Views orchestrieren Components und enthalten selbst möglichst wenig eigene Logik.
- **`router/`** – Zentrale Konfiguration von Vue Router: Routen-Definitionen, Zuordnung zu Views, Navigation Guards, Lazy-Loading.
- **`services/`** – Axios-basierte API-Clients für die Kommunikation mit dem Spring-Boot-Backend sowie mit externen Diensten, ein Service pro fachlicher Domäne (z. B. `versionService.ts`, `appointmentService.ts`, `propertyService.ts`, `geocodingService.ts` für die Adressauflösung über die OpenStreetMap-Nominatim-API).
- **`stores/`** – Globales State-Management (Pinia). `stores/appointments.ts` ist die erste echte Nutzung von Pinia in dieser Anwendung – nötig, weil der „+Termin“-Button im Header und das Kalender-Overlay auf denselben Zustand zugreifen müssen. `stores/properties.ts` hält die geladenen Objekte, gemeinsam genutzt von der „Immobilien“-Liste und dem „Objekt“-Dropdown im Terminformular. Kein direkter API-Zugriff im Store, dafür `services/` verwenden.
- **`composables/`** – Wiederverwendbare Vue-Composition-Functions, Namenskonvention `useXxx` (z. B. `useCalendarNavigation`, `useCalendarAppointments`, `useAppointmentDeleteConfirmation`, `usePropertyAppointmentSummaries`, `useTodaysAppointments`, `useAppointmentMapMarkers`).
- **`types/`** – Handgeschriebene TypeScript-Typen sowie Ambient-Shims für ungetypte Pakete (z. B. `vue-cal-shims.d.ts`).
- **`utils/`** – Kleine, wiederverwendbare, framework-unabhängige Hilfsfunktionen (z. B. lokalisierte Datumsformatierung, `appointmentSchedulingOptions.ts`).
- **`i18n/`** – Zentrales `vue-i18n`-Setup, führt alle Übersetzungsdateien aus `locales/` zusammen.
- **`locales/`** – Übersetzungsdateien für statische UI-Texte, aufgeteilt in `de/` (aktive Standardsprache) und `en/` (Fallback-Sprache), eine JSON-Datei pro Feature-Namespace.
- **`styles/`** – Component-Styles, ausgelagert aus den `.vue`-Dateien, spiegelt die Ordnerstruktur von `components/`.
- **`__tests__/`** – Vitest-Unit-Tests (Component-, Composable-, Service- und Store-Tests) plus gemeinsame `setup.ts`.

### `e2e/`
Playwright-End-to-End-Tests (z. B. `navigation.spec.ts`, `calendar.spec.ts`, `appointments.spec.ts`, `overview-map.spec.ts`), ausführbar über `npm run test:e2e`. Die Termin-Abläufe benötigen das lokal laufende Backend (`mvn spring-boot:run`), da Playwrights `webServer`-Konfiguration nur den Frontend-Dev-Server startet; `overview-map.spec.ts` mockt zusätzlich die Nominatim-Anfragen per Route-Interception.

### `package.json`
Abhängigkeiten und Build-/Start-Skripte.

## Implementierte Features

- **Layout:** Header und Footer der Anwendung. Der Footer zeigt einen Copyright-Hinweis sowie die vom Backend gemeldete Version.
- **Navigation:** Vier Hauptnavigationspunkte (Übersicht, Kalender, Statistik, Immobilien) führen zu eigenen Views. `OverviewView` rendert die Terminübersicht (siehe unten), `StatisticsView` rendert aktuell nur einen lokalisierten Platzhaltersatz, `CalendarView` rendert den Kalender und `PropertiesView` die Objektliste (siehe unten).
- **Terminübersicht (Übersichtsseite):** `OverviewView.vue` rendert `DailyAppointmentList.vue`, eine Liste ausschließlich der heutigen Termine aus `stores/appointments.ts` (über `useTodaysAppointments`, gefiltert nach Kalendertag und aufsteigend nach Startzeit sortiert, sodass der erste Eintrag der nächste anstehende und der letzte der letzte Termin des Tages ist). Jeder Termin erscheint als nummerierte `DailyAppointmentCard.vue` mit Uhrzeit, Titel, Objekt/Adresse, Materialien sowie Distanz/Termindauer (`travelDistanceKm` und `end - start` – eine echte Fahrzeitangabe fehlt noch, dafür ist die noch nicht implementierte Routenoptimierung nötig). Ein Klick öffnet dieselbe `AppointmentDetailDrawer.vue` wie an anderer Stelle. Am Ende erscheint zur Dekoration die bereits vorhandene `AppointmentAiSuggestionBanner.vue`.
- **Terminkarte (Übersichtsseite):** `OverviewView.vue` rendert links neben `DailyAppointmentList.vue` zusätzlich `AppointmentMapCard.vue`, eine Leaflet-Karte (`AppointmentMap.vue`) mit den heutigen Terminen als nummerierten, durch eine Linie verbundenen Markern in chronologischer Reihenfolge. Die Adressen werden zur Laufzeit über `geocodingService.ts` (OpenStreetMap-Nominatim-API, pro Adresse gecacht, auf eine Anfrage pro Sekunde gedrosselt) geokodiert; `useAppointmentMapMarkers` verbindet dies mit `useTodaysAppointments`. Die Karte zoomt automatisch so, dass alle Marker sichtbar sind (`fitBounds`), erlaubt daneben aber weiterhin manuelles Zoomen über die eingebaute Leaflet-Steuerung; nicht auflösbare Adressen werden übersprungen und mit einem dezenten Hinweis markiert.
- **Kalender:** `vue-cal`-basierter Tages-/Wochen-/Monats-/Jahreskalender mit dunklem Theme, eigener Toolbar mit lokalisiertem Datumsbereich-Titel, Navigation sowie Termin-Anzahl/Fahrstrecken-Kopfzeilen pro Tag und farbigen Event-Karten pro Kategorie.
- **Termine (Anlegen/Lesen/Verschieben/Löschen/Erledigt-Markieren):** vollständig implementiert über den gemeinsamen `stores/appointments.ts`-Pinia-Store und zwei Overlays: `AppointmentFormDialog.vue` (Titel/Objekt/Beschreibung/Tag/Uhrzeit/Dauer, „unverschiebbar“-Toggle, „Dauerauftrag“-Toggle mit Wiederholungsintervall, Material-Tag-Eingabe, statischer KI-Vorschlags-Banner) und `AppointmentDetailDrawer.vue` (Badges, Beschreibung, Material-Checkliste, History-Log, inline Verschiebe-Formular, Löschen-Aktion mit Serien-Rückfrage bei wiederkehrenden Terminen). Ein „Als erledigt markieren“-Button setzt `actualEnd` auf die aktuelle Zeit; ein erledigter Termin erhält ein Badge, einen Zurücksetzen-Button und wird im Kalender (gedämpft grau eingefärbt) bis zu seiner tatsächlichen statt der ursprünglich geplanten Endzeit dargestellt – kürzer bei vorzeitigem Abschluss, länger bei Überschreitung. Das „Objekt“-Dropdown liest aus dem gemeinsamen `stores/properties.ts`-Pinia-Store.
- **Objekte Auflisten:** `PropertiesView.vue` rendert `PropertyList.vue`, eine responsive Karten-Grid-Liste aus dem backend-gestützten `stores/properties.ts`. Jede `PropertyCard.vue` zeigt Icon, Name, Adresse sowie offene/erledigte Termin-Anzahlen und den nächsten anstehenden Termin – alle abgeleitet aus `stores/appointments.ts` über `usePropertyAppointmentSummaries`, nicht am Objekt selbst gespeichert. Ein Klick auf den Nächster-Termin-Link öffnet dieselbe `AppointmentDetailDrawer.vue` wie im Kalender. Vorerst rein lesend – Anlegen/Bearbeiten/Löschen von Objekten ist noch nicht implementiert.
- **Noch nicht implementiert:** Kontoverwaltung (nur nicht funktionaler Platzhalter), Anlegen/Bearbeiten/Löschen von Objekten, Routen-/Distanzberechnung sowie ortsbasierte automatische Terminplanung.

## Konventionen
Siehe [Coding-Konventionen](DE-Coding-Konventionen): Variablennamen auf Englisch, Kommentare ausschließlich als JSDoc/TSDoc (ein Satz, Englisch), Funktionen stets wiederverwendbar gestalten.
