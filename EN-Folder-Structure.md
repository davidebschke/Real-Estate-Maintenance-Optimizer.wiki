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
│   │   │   ├── appointments/
│   │   │   ├── properties/
│   │   │   ├── overview/
│   │   │   ├── map/
│   │   │   └── auth/                # login/demo account building blocks
│   │   ├── views/                 # incl. LoginView
│   │   ├── router/
│   │   ├── services/
│   │   ├── stores/
│   │   ├── composables/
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
│   │   ├── security/               # Spring Security + session JWT
│   │   ├── dto/
│   │   └── ...
│   ├── src/main/resources/
│   │   ├── application.yml
│   │   ├── db/migration/          # Flyway migrations owning the PostgreSQL schema "remo"
│   │   └── locales/
│   ├── docker-compose.yml          # local PostgreSQL 17 for development
│   ├── .env.example                # documents the production (Supabase) SPRING_DATASOURCE_* and REMO_AUTH_* variables
│   ├── src/test/java/...
│   ├── src/test/resources/          # application.properties with the test-only JWT secret
│   └── pom.xml
├── .claude/
│   ├── rules/
│   └── skills/                     # project-specific skills, plus the GitHub spec-kit skills (speckit-constitution, speckit-specify, speckit-plan, speckit-tasks, speckit-clarify, speckit-checklist, speckit-analyze, speckit-implement, speckit-converge, speckit-taskstoissues)
├── .specify/                       # GitHub spec-kit (Spec-Driven Development) infrastructure: memory/constitution.md, templates/, scripts/bash/, workflows/speckit/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   └── workflows/                  # GitHub Actions CI (backend-tests.yml, frontend-tests.yml) and CD (deploy-oracle-cloud.yml — builds and deploys to the Oracle Cloud instance via SSH/rsync/scp on every push to main)
├── README.md
├── SECURITY.md
└── CLAUDE.md
```

## Backend Package Structure (Proposal, Classic Layered Approach)

```
com.remo.realestatemaintainceoptimizer
├── controller/     # REST endpoints
├── service/        # business logic
├── repository/     # persistence (Spring Data JPA repositories backed by PostgreSQL)
├── entity/         # domain model (JPA entities)
├── dto/            # data transfer objects
├── exception/      # domain exceptions mapped to HTTP responses
├── security/       # JWT / Spring Security configuration
├── ai/             # LangChain4j integration
└── config/         # general configuration
```

Details per area in [Backend](EN-Backend) and [Frontend](EN-Frontend).
