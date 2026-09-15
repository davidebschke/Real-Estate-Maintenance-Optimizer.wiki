# Tech Stack

## Architecture Diagram

```mermaid
flowchart TB
    subgraph FE["🖥️ Frontend"]
        direction TB
        FE0["Vue.js 3"]
        FE1["PrimeVue 4 (UI components)"]
        FE2["Vue.cal (calendar view)"]
        FE3["Vue Router"]
        FE4["Axios (HTTP client)"]
        FE5["Leaflet (route optimization, planned)"]
    end

    subgraph BE["☁️ Backend"]
        direction TB
        BE0["Java 25 (LTS) + Spring Boot 3"]
        BE1["Spring Security + JJWT (auth)"]
        BE2["Spring Data JPA (data access)"]
        BE3["Spring Mail"]
        BE4["LangChain4j (AI, planned)"]
    end

    subgraph DB["🗄️ Databases"]
        direction TB
        PG[("PostgreSQL\nUser / Auth\nSupabase / Neon.tech")]
        MG[("MongoDB\nAppointments & Objects\nMongoDB Atlas")]
        FILES[("JSON files\nAppointmentFileRepository\ntemporary stand-in for MongoDB")]
    end

    FE -- "REST API (Axios)" --> BE
    BE1 --> PG
    BE2 --> PG
    BE4 -.planned.-> MG
    BE -- "currently" --> FILES
```

## 🖥️ Frontend
| Area              | Technology        |
|--------------------|-------------------|
| Framework          | Vue.js 3          |
| UI Components      | PrimeVue 4        |
| Calendar View      | Vue.cal           |
| Routing            | Vue Router        |
| HTTP Client        | Axios             |
| Route Optimization | Leaflet (planned, see [Features](EN-Features) #6) |

## ☁️ Backend
| Area                     | Technology                  |
|--------------------------|-----------------------------|
| Language / Framework     | Java 25 (LTS), Spring Boot 3 |
| Authentication           | Spring Security, JJWT (JSON Web Token) |
| Data Access              | Spring Data JPA             |
| Mail Sending             | Spring Mail                 |

## 🗄️ Databases

Polyglot persistence approach with two separate databases:

| Area                             | Technology  | Hosting               |
|-----------------------------------|-------------|------------------------|
| Relational (User / Auth)         | PostgreSQL  | Supabase / Neon.tech   |
| NoSQL (Appointments & Objects)    | MongoDB     | MongoDB Atlas          |

- **PostgreSQL** stores user and authentication data, accessed via Spring Data JPA.
- **MongoDB** stores appointments and their associated objects.
- **Current (prototype deviation):** appointments are temporarily not stored in MongoDB but as individual JSON files via `AppointmentFileRepository` (`remo.storage.directory`, gitignored) — a placeholder mechanism until a real database is wired up, without changing the REST contract. Details in [Backend](EN-Backend).

## 🤖 AI / Intelligence
| Area       | Technology   |
|------------|--------------|
| Framework  | LangChain4j  |

The LangChain4j integration for AI-supported appointment duration estimation is planned as its own `ai/` package, but not yet implemented (see [Backend](EN-Backend)).
