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
│   │   └── locales/
│   ├── ExampleTerms/               # gitignored, Laufzeit-Speicher (siehe Backend-Seite)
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

## Backend-Paketstruktur (Vorschlag, klassischer Schichtenansatz)

```
com.remo.realestatemaintainceoptimizer
├── controller/     # REST-Endpunkte
├── service/        # Business-Logik
├── repository/     # Persistenz (Spring Data JPA, sobald Datenbank angebunden; aktuell JSON-Datei-Repository für Termine)
├── entity/         # Domänenmodell (JPA-Entities, sobald Datenbank angebunden; aktuell einfache Records für Termine)
├── dto/            # Data Transfer Objects
├── exception/      # Domain-Exceptions, in HTTP-Antworten übersetzt
├── security/       # JWT / Spring-Security-Konfiguration
├── ai/             # LangChain4j-Integration
└── config/         # Allgemeine Konfiguration
```

Details je Bereich siehe [Backend](DE-Backend) und [Frontend](DE-Frontend).
