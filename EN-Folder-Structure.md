# Folder Structure (Monorepo)

```
Real-Estate-Maintenance-Optimizer/
├── frontend/                      # Vue.js 3 application (Vite)
│   ├── src/
│   │   ├── assets/icons/
│   │   ├── components/
│   │   │   ├── ViewPlaceholder.vue
│   │   │   ├── layout/
│   │   │   ├── calendar/
│   │   │   └── appointments/
│   │   ├── views/
│   │   ├── router/
│   │   ├── services/
│   │   ├── stores/
│   │   ├── composables/
│   │   ├── data/
│   │   ├── types/
│   │   ├── utils/
│   │   ├── i18n/
│   │   ├── locales/
│   │   │   ├── de/
│   │   │   └── en/
│   │   ├── styles/
│   │   └── __tests__/
│   ├── e2e/
│   ├── public/
│   ├── .env.example
│   └── package.json
├── backend/                       # Spring Boot application
│   ├── src/main/java/com/remo/realestatemaintainceoptimizer/
│   │   ├── config/
│   │   ├── controller/
│   │   ├── service/
│   │   ├── repository/
│   │   ├── entity/
│   │   ├── exception/
│   │   ├── dto/
│   │   └── ...
│   ├── src/main/resources/
│   │   ├── application.yml
│   │   └── locales/
│   ├── ExampleTerms/               # gitignored, runtime storage (see backend page)
│   ├── src/test/java/...
│   └── pom.xml
├── .claude/
│   ├── rules/
│   └── skills/
├── .github/
│   └── ISSUE_TEMPLATE/
├── README.md
├── SECURITY.md
└── CLAUDE.md
```

## Backend Package Structure (Proposal, Classic Layered Approach)

```
com.remo.realestatemaintainceoptimizer
├── controller/     # REST endpoints
├── service/        # business logic
├── repository/     # persistence (Spring Data JPA once a database backs it; currently a JSON-file repository for appointments)
├── entity/         # domain model (JPA entities once a database backs them; currently plain records for appointments)
├── dto/            # data transfer objects
├── exception/      # domain exceptions mapped to HTTP responses
├── security/       # JWT / Spring Security configuration
├── ai/             # LangChain4j integration
└── config/         # general configuration
```

Details per area in [Backend](EN-Backend) and [Frontend](EN-Frontend).
