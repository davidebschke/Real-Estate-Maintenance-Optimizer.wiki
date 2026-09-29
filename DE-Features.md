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

## ☁️ Deployment

| Service   | Plattform          | Hinweise                                                                                          |
|-----------|--------------------|------------------------------------------------------------------------------------------------------|
| Frontend  | **Oracle Cloud**   | Gebaut mit Vite (`npm run build`); der resultierende `dist`-Ordner wird direkt deployed |
| Backend   | **Oracle Cloud**   | Gebaut mit Maven zu einem ausführbaren Jar, direkt auf Oracle Cloud Infrastructure (OCI) ausgeführt (`java -jar ...`) |

Beide Services deployen ihr Build-Ergebnis direkt (der `dist`-Ordner des Frontends, das ausführbare Jar des Backends) — für dieses Deployment wird kein Docker-Image und keine Container-Registry genutzt. Die PostgreSQL-Datenbank bleibt bei Supabase gehostet (Projekt "RemoDB") und wird von der Oracle-Cloud-Instanz über Supabases Session-Pooler erreicht; die Verbindung wird über die GitHub-Secrets `REMO_DB_URL`, `REMO_DB_USERNAME` und `REMO_DB_PASSWORD` übergeben. Die Anmeldung braucht zusätzlich die GitHub-Secrets `REMO_AUTH_JWT_SECRET` (Signaturschlüssel des Sitzungs-Tokens, mindestens 32 Byte, ohne ihn schlägt das Deployment fehl) und `REMO_AUTH_INITIAL_USER_PASSWORD` (initiales Passwort des Accounts `debschke`); die Seite muss über HTTPS ausgeliefert werden, andernfalls ist die Repository-Variable `REMO_AUTH_COOKIE_SECURE` auf `false` zu setzen.
