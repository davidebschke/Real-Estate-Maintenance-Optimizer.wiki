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
│   │   │   └── map/
│   │   ├── views/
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
│   │   ├── dto/
│   │   └── ...
│   ├── src/main/resources/
│   │   ├── application.yml
│   │   └── locales/
│   ├── ExampleTerms/               # gitignored, runtime storage (see backend page)
│   ├── ExampleObjects/              # checked in, seeded property JSON files (see backend page)
│   ├── src/test/java/...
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
├── repository/     # persistence (Spring Data JPA once a database backs it; currently JSON-file repositories for appointments and properties)
├── entity/         # domain model (JPA entities once a database backs them; currently plain records for appointments and properties)
├── dto/            # data transfer objects
├── exception/      # domain exceptions mapped to HTTP responses
├── security/       # JWT / Spring Security configuration
├── ai/             # LangChain4j integration
└── config/         # general configuration
```

Details per area in [Backend](EN-Backend) and [Frontend](EN-Frontend).
