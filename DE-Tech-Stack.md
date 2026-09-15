# Tech-Stack

## Architekturdiagramm

```mermaid
flowchart TB
    subgraph FE["🖥️ Frontend"]
        direction TB
        FE0["Vue.js 3"]
        FE1["PrimeVue 4 (UI-Komponenten)"]
        FE2["Vue.cal (Kalenderansicht)"]
        FE3["Vue Router"]
        FE4["Axios (HTTP-Client)"]
        FE5["Leaflet (Routenoptimierung, geplant)"]
    end

    subgraph BE["☁️ Backend"]
        direction TB
        BE0["Java 25 (LTS) + Spring Boot 3"]
        BE1["Spring Security + JJWT (Auth)"]
        BE2["Spring Data JPA (Datenzugriff)"]
        BE3["Spring Mail"]
        BE4["LangChain4j (KI, geplant)"]
    end

    subgraph DB["🗄️ Datenbanken"]
        direction TB
        PG[("PostgreSQL\nUser / Auth\nSupabase / Neon.tech")]
        MG[("MongoDB\nTermine & Objekte\nMongoDB Atlas")]
        FILES[("JSON-Dateien\nAppointmentFileRepository\nvorlaeufig statt MongoDB")]
    end

    FE -- "REST API (Axios)" --> BE
    BE1 --> PG
    BE2 --> PG
    BE4 -.geplant.-> MG
    BE -- "aktuell" --> FILES
```

## 🖥️ Frontend
| Bereich            | Technologie        |
|--------------------|---------------------|
| Framework          | Vue.js 3            |
| UI-Komponenten     | PrimeVue 4          |
| Kalenderansicht    | Vue.cal             |
| Routing            | Vue Router          |
| HTTP-Client        | Axios               |
| Routenoptimierung  | Leaflet (geplant, siehe [Features](DE-Features) Nr. 6) |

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
