# Features & Epics (MVP)

Implementierungsrelevante Reihenfolge:

## 1. 📅 Terminübersicht
- **Kurzansicht:** Übersichtliche Kalenderdarstellung aller anstehenden Termine.
- **Detailansicht:** Ein Klick öffnet sämtliche Kunden- und Auftragsdetails.
- **Erledigt-Status:** Ein Auftrag kann direkt in der Detailansicht als erledigt markiert werden; er wird daraufhin farblich hervorgehoben und im Kalender bis zur tatsächlichen Endzeit dargestellt.

> Umsetzungsstatus: siehe [Frontend](DE-Frontend), Abschnitt „Implementierte Features“ (Kalender vollständig implementiert, inklusive Erledigt-Status).

## 2. ➕ Terminerstellung
- **Eingabemaske:** Schnelle manuelle Erstellung von Aufträgen (im MVP ausschließlich manuelles Formular).
- **Spracheingabe / Audio-Funktion:** Freihändige Terminerstellung per Sprachbefehl (Backlog, noch nicht Teil des MVP).

> Umsetzungsstatus: Anlegen/Lesen/Verschieben/Löschen/Erledigt-Markieren von Terminen ist vollständig implementiert (Backend `AppointmentController`/`AppointmentService`, Frontend `stores/appointments.ts` + Overlays).

## 3. 🗺️ Ortsabhängige Planung
- Intelligent abgestimmte Routen zur **Reduzierung von Fahrzeiten** zwischen Einsatzorten.
- Effizientes Einschieben kleinerer Aufträge in der Nähe des vorherigen Einsatzorts.

> Umsetzungsstatus: noch nicht implementiert.

## 4. ⏱️ Zeitbasierte Planung
- Automatische Terminvergabe und Umplanung mit konfigurierbarem zeitlichem Abstand (Pufferzeiten).
- **Vordefinierte Vorlagen:** Schnelles Anlegen wiederkehrender Aufgaben (z. B. Kellerreinigung, Pflege der Außenanlage).

> Umsetzungsstatus: noch nicht implementiert.

## 5. 📦 Materialplanung
- Zuordnung von benötigtem Material direkt zum Termin, um unnötige Fahrten zum Lager oder Baumarkt zu vermeiden.

> Umsetzungsstatus: Materialeingabe pro Termin ist im Formular/Detail-Overlay vorhanden (`AppointmentMaterialInput.vue`, Material-Checkliste in `AppointmentDetailDrawer.vue`).

## 6. 🚗 Routenoptimierung
- Routenoptimierung und Kartenanzeige laufen ausschließlich über **Leaflet**, direkt in der Terminübersicht eingebettet.

> Umsetzungsstatus: noch nicht implementiert.

## 7. 🔒 Unverschiebbare Termine
- Fixierte Termine werden durch den KI-Optimierungsalgorithmus nicht verändert.

> Umsetzungsstatus: implementiert (Sperre gegen Verschieben im Backend, „unverschiebbar“-Toggle im Frontend-Formular).

## 8. 🔄 Wiederkehrende Termine
- Automatische Daueraufträge (z. B. Inspektion alle 3 Monate), ohne manuell daran denken zu müssen.

> Umsetzungsstatus: implementiert. Ein wiederkehrender Termin legt sofort einen festen Horizont von 12 zukünftigen Vorkommen an, die sich eine `seriesId` teilen und jeweils unabhängig verschiebbar/sperrbar/löschbar sind.

---

## 📋 Backlog & zukünftige Features
- Native App-Portierung für **Android** und **iOS**
- Sprach-/Audio-Terminerfassung (siehe Feature 2)

## 🐳 Docker & Deployment

### Lokale Entwicklung mit Docker
Beide Services sollen künftig containerisiert laufen, jeweils mit eigenem mehrstufigen (`multi-stage`) `Dockerfile` und lokaler Orchestrierung über Docker Compose (noch nicht im Repository vorhanden):
- **Frontend:** gebaut mit Vite, ausgeliefert über nginx.
- **Backend:** gebaut mit Maven, als ausführbares Jar verpackt, betrieben auf einem schlanken JRE-Basis-Image.

PostgreSQL und MongoDB bleiben gehostet (Supabase/Neon.tech, MongoDB Atlas) und sind **nicht** Teil des Compose-Setups.

### Deployment

| Service   | Plattform          | Hinweise                                                                                          |
|-----------|--------------------|------------------------------------------------------------------------------------------------------|
| Frontend  | **Oracle Cloud**   | Gebaut mit Vite (`npm run build`); der resultierende `dist`-Ordner wird direkt deployed, ohne Dockerfile |
| Backend   | **Oracle Cloud**   | Gebaut mit Maven zu einem ausführbaren Jar, direkt auf Oracle Cloud Infrastructure (OCI) ausgeführt (`java -jar ...`), ohne Dockerfile |

Beide Services deployen ihr Build-Ergebnis direkt (der `dist`-Ordner des Frontends, das ausführbare Jar des Backends) — für dieses Deployment wird kein Docker-Image und keine Container-Registry genutzt.
