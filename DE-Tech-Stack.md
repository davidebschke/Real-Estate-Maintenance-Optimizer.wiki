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

## 🗄️ Datenbank

Alle persistenten Daten liegen in einer einzigen relationalen Datenbank:

| Bereich                                        | Technologie | Hosting                                                               |
|------------------------------------------------|-------------|-----------------------------------------------------------------------|
| Termine, Objekte & User/Auth                   | PostgreSQL  | Supabase (Projekt "RemoDB"); lokal über `backend/docker-compose.yml` |

- **PostgreSQL** wird über Spring Data JPA angesprochen, das Schema (`remo`) verwalten Flyway-Migrationen. Details siehe [Backend](DE-Backend), Abschnitt "Persistenz".

## 🤖 AI / Intelligenz
| Bereich    | Technologie   |
|------------|----------------|
| Framework  | LangChain4j    |

Die LangChain4j-Integration für die KI-gestützte Terminschätzung ist als eigenes Paket `ai/` geplant, aber noch nicht implementiert (siehe [Backend](DE-Backend)).
