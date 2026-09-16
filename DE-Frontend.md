# Frontend

## Zweck
Enthält die komplette Vue.js 3 Anwendung des Real-Estate-Maintenance-Optimizers (Kalenderansicht, Terminerstellung, Routenoptimierung).

## Technologien
Vue.js 3, PrimeVue 4, Vue.cal (Kalenderansicht), Vue Router, Axios, Leaflet (Routenoptimierung, geplant)

## Ordnerstruktur

### `public/`
Statische Dateien, die vom Build-Prozess unverändert übernommen werden (z. B. `favicon.ico`, `index.html`, statische Bilder). Assets, die im Code importiert oder wiederverwendet werden, gehören nicht hierher, sondern in einen Assets-Ordner unter `src/`.

### `src/`
- **`components/`** – Wiederverwendbare UI-Bausteine, ein Component pro Datei, Dateiname in PascalCase (z. B. `AppointmentFormDialog.vue`). Keine Business-Logik oder direkte API-Aufrufe in Components; dafür `composables/` bzw. `services/` nutzen. Unterteilt in `components/layout/` (`AppHeader.vue`, `AppFooter.vue`, `NavigationMenu.vue`), `components/calendar/` (`AppCalendar.vue` kapselt `vue-cal`, daneben `CalendarToolbar.vue`, `CalendarDayHeader.vue`, `CalendarEventCard.vue`) und `components/appointments/` (`AppointmentFormDialog.vue`, `AppointmentDetailDrawer.vue`, `AppointmentPropertySelect.vue`, `AppointmentMaterialInput.vue`, `AppointmentAiSuggestionBanner.vue`).
- **`views/`** – Seiten bzw. Routenziele, eine View pro Route, Dateiname meist mit Suffix `View` (z. B. `CalendarView.vue`). Views orchestrieren Components und enthalten selbst möglichst wenig eigene Logik.
- **`router/`** – Zentrale Konfiguration von Vue Router: Routen-Definitionen, Zuordnung zu Views, Navigation Guards, Lazy-Loading.
- **`services/`** – Axios-basierte API-Clients für die Kommunikation mit dem Spring-Boot-Backend, ein Service pro fachlicher Domäne (z. B. `versionService.ts`, `appointmentService.ts`).
- **`stores/`** – Globales State-Management (Pinia). `stores/appointments.ts` ist die erste echte Nutzung von Pinia in dieser Anwendung – nötig, weil der „+Termin“-Button im Header und das Kalender-Overlay auf denselben Zustand zugreifen müssen. Kein direkter API-Zugriff im Store, dafür `services/` verwenden.
- **`composables/`** – Wiederverwendbare Vue-Composition-Functions, Namenskonvention `useXxx` (z. B. `useCalendarNavigation`, `useCalendarAppointments`, `useAppointmentDeleteConfirmation`).
- **`data/`** – Fest hinterlegte Beispiel-/Referenzdaten als Platzhalter für ein noch nicht existierendes Backend (z. B. `exampleProperties.ts`).
- **`types/`** – Handgeschriebene TypeScript-Typen sowie Ambient-Shims für ungetypte Pakete (z. B. `vue-cal-shims.d.ts`).
- **`utils/`** – Kleine, wiederverwendbare, framework-unabhängige Hilfsfunktionen (z. B. lokalisierte Datumsformatierung, `appointmentSchedulingOptions.ts`).
- **`i18n/`** – Zentrales `vue-i18n`-Setup, führt alle Übersetzungsdateien aus `locales/` zusammen.
- **`locales/`** – Übersetzungsdateien für statische UI-Texte, aufgeteilt in `de/` (aktive Standardsprache) und `en/` (Fallback-Sprache), eine JSON-Datei pro Feature-Namespace.
- **`styles/`** – Component-Styles, ausgelagert aus den `.vue`-Dateien, spiegelt die Ordnerstruktur von `components/`.
- **`__tests__/`** – Vitest-Unit-Tests (Component-, Composable-, Service- und Store-Tests) plus gemeinsame `setup.ts`.

### `e2e/`
Playwright-End-to-End-Tests (z. B. `navigation.spec.ts`, `calendar.spec.ts`, `appointments.spec.ts`), ausführbar über `npm run test:e2e`. Die Termin-Abläufe benötigen das lokal laufende Backend (`mvn spring-boot:run`), da Playwrights `webServer`-Konfiguration nur den Frontend-Dev-Server startet.

### `package.json`
Abhängigkeiten und Build-/Start-Skripte.

## Implementierte Features

- **Layout:** Header und Footer der Anwendung. Der Footer zeigt einen Copyright-Hinweis sowie die vom Backend gemeldete Version.
- **Navigation:** Vier Hauptnavigationspunkte (Übersicht, Kalender, Statistik, Immobilien) führen zu eigenen Views. `OverviewView`, `StatisticsView` und `PropertiesView` rendern aktuell nur einen lokalisierten Platzhaltersatz; `CalendarView` rendert den Kalender.
- **Kalender:** `vue-cal`-basierter Tages-/Wochen-/Monats-/Jahreskalender mit dunklem Theme, eigener Toolbar mit lokalisiertem Datumsbereich-Titel, Navigation sowie Termin-Anzahl/Fahrstrecken-Kopfzeilen pro Tag und farbigen Event-Karten pro Kategorie.
- **Termine (Anlegen/Lesen/Verschieben/Löschen/Erledigt-Markieren):** vollständig implementiert über den gemeinsamen `stores/appointments.ts`-Pinia-Store und zwei Overlays: `AppointmentFormDialog.vue` (Titel/Objekt/Beschreibung/Tag/Uhrzeit/Dauer, „unverschiebbar“-Toggle, „Dauerauftrag“-Toggle mit Wiederholungsintervall, Material-Tag-Eingabe, statischer KI-Vorschlags-Banner) und `AppointmentDetailDrawer.vue` (Badges, Beschreibung, Material-Checkliste, History-Log, inline Verschiebe-Formular, Löschen-Aktion mit Serien-Rückfrage bei wiederkehrenden Terminen). Ein „Als erledigt markieren“-Button setzt `actualEnd` auf die aktuelle Zeit; ein erledigter Termin erhält ein Badge, einen Zurücksetzen-Button und wird im Kalender (gedämpft grau eingefärbt) bis zu seiner tatsächlichen statt der ursprünglich geplanten Endzeit dargestellt – kürzer bei vorzeitigem Abschluss, länger bei Überschreitung.
- **Noch nicht implementiert:** Kontoverwaltung (nur nicht funktionaler Platzhalter), Routen-/Distanzberechnung sowie ortsbasierte automatische Terminplanung.

## Konventionen
Siehe [Coding-Konventionen](DE-Coding-Konventionen): Variablennamen auf Englisch, Kommentare ausschließlich als JSDoc/TSDoc (ein Satz, Englisch), Funktionen stets wiederverwendbar gestalten.
