# Tech Stack

## 🖥️ Frontend
| Area              | Technology        |
|--------------------|-------------------|
| Framework          | Vue.js 3          |
| UI Components      | PrimeVue 4        |
| Calendar View      | Vue.cal           |
| Routing            | Vue Router        |
| HTTP Client        | Axios             |
| Map View           | Leaflet — used for the appointment map on the overview page; full route optimization is still planned, see [Features](EN-Features) #6 |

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
