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

## 🗄️ Database

All persistent data lives in a single relational database:

| Area                                          | Technology  | Hosting                                                              |
|-----------------------------------------------|-------------|----------------------------------------------------------------------|
| Appointments, Objects & User/Auth              | PostgreSQL  | Supabase (project "RemoDB"); locally via `backend/docker-compose.yml` |

- **PostgreSQL** is accessed via Spring Data JPA, with the schema (`remo`) managed by Flyway migrations. Details in [Backend](EN-Backend), section "Persistence".

## 🤖 AI / Intelligence
| Area       | Technology   |
|------------|--------------|
| Framework  | LangChain4j  |

The LangChain4j integration for AI-supported appointment duration estimation is planned as its own `ai/` package, but not yet implemented (see [Backend](EN-Backend)).
