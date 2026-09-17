# Tech-Stack

## 🖥️ Frontend
| Bereich            | Technologie        |
|--------------------|---------------------|
| Framework          | Vue.js 3            |
| UI-Komponenten     | PrimeVue 4          |
| Kalenderansicht    | Vue.cal             |
| Routing            | Vue Router          |
| HTTP-Client        | Axios               |
| Kartenansicht      | Leaflet — im Einsatz für die Terminkarte auf der Übersichtsseite; die vollständige Routenoptimierung ist noch geplant, siehe [Features](DE-Features) Nr. 6 |

## ☁️ Backend
| Bereich                  | Technologie                              |
|--------------------------|-------------------------------------------|
| Sprache / Framework      | Java 25 (LTS), Spring Boot 3              |
| Authentifizierung        | Spring Security, JJWT (JSON Web Token)    |
| Datenzugriff             | Spring Data JPA                           |
| Mailversand              | Spring Mail                               |

## 🗄️ Datenbanken

Polyglotte Persistenz mit zwei getrennten Datenbanken:

| Bereich                          | Technologie | Hosting               |
|-----------------------------------|-------------|------------------------|
| Relational (User / Auth)         | PostgreSQL  | Supabase / Neon.tech   |
| NoSQL (Termine & Objekte)         | MongoDB     | MongoDB Atlas          |

- **PostgreSQL** speichert Nutzer- und Authentifizierungsdaten, Zugriff über Spring Data JPA.
- **MongoDB** speichert Termine und die zugehörigen Objekte.
- **Aktuell (Prototyp-Abweichung):** Termine werden vorübergehend nicht in MongoDB, sondern als einzelne JSON-Dateien über `AppointmentFileRepository` gespeichert (`remo.storage.directory`, gitignored) — ein Platzhalter, bis eine echte Datenbank angebunden ist, ohne den REST-Vertrag zu ändern. Details siehe [Backend](DE-Backend).

## 🤖 AI / Intelligenz
| Bereich    | Technologie   |
|------------|----------------|
| Framework  | LangChain4j    |

Die LangChain4j-Integration für die KI-gestützte Terminschätzung ist als eigenes Paket `ai/` geplant, aber noch nicht implementiert (siehe [Backend](DE-Backend)).
