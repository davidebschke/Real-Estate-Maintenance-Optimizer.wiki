# Ordnerstruktur (Monorepo)

```
Real-Estate-Maintenance-Optimizer/
├── frontend/                      # Vue.js 3 Anwendung (Vite)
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
├── backend/                       # Spring Boot Anwendung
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
│   │   ├── db/migration/          # Flyway-Migrationen für das PostgreSQL-Schema "remo"
│   │   └── locales/
│   ├── docker-compose.yml          # lokales PostgreSQL 17 für die Entwicklung
│   ├── .env.example                # dokumentiert die SPRING_DATASOURCE_*-Variablen für Produktion (Supabase)
│   ├── src/test/java/...
│   └── pom.xml
├── .claude/
│   ├── rules/
│   └── skills/                     # projektspezifische Skills, plus die GitHub-spec-kit-Skills (speckit-constitution, speckit-specify, speckit-plan, speckit-tasks, speckit-clarify, speckit-checklist, speckit-analyze, speckit-implement, speckit-converge, speckit-taskstoissues)
├── .specify/                       # GitHub-spec-kit-Infrastruktur (Spec-Driven Development): memory/constitution.md, templates/, scripts/bash/, workflows/speckit/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   └── workflows/                  # GitHub-Actions-CI (backend-tests.yml, frontend-tests.yml) und CD (deploy-oracle-cloud.yml — baut und deployed bei jedem Push auf main via SSH/rsync/scp auf die Oracle-Cloud-Instanz)
├── README.md
├── SECURITY.md
└── CLAUDE.md
```

## Backend-Paketstruktur (Vorschlag, klassischer Schichtenansatz)

```
com.remo.realestatemaintainceoptimizer
├── controller/     # REST-Endpunkte
├── service/        # Business-Logik
├── repository/     # Persistenz (Spring-Data-JPA-Repositories auf PostgreSQL)
├── entity/         # Domänenmodell (JPA-Entities)
├── dto/            # Data Transfer Objects
├── exception/      # Domain-Exceptions, in HTTP-Antworten übersetzt
├── security/       # JWT / Spring-Security-Konfiguration
├── ai/             # LangChain4j-Integration
└── config/         # Allgemeine Konfiguration
```

Details je Bereich siehe [Backend](DE-Backend) und [Frontend](DE-Frontend).
