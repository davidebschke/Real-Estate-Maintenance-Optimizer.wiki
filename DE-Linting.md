# Linting

Verbindliche Linting-Konventionen für das Real-Estate-Maintenance-Optimizer-Repository.

Linting erkennt eine definierte Klasse mechanischer Probleme (Bug-Pattern, ungeprüfte Nebenläufigkeitsprobleme, einige Sicherheitsmuster, toten Code); es ersetzt weder die Tests in [Testing](DE-Testing) noch menschliches Review — ein Code-Review muss weiterhin beurteilen, ob Namen klar sind oder ein Fallback einen echten Fehler still verdeckt.

## Backend — PMD

- `mvn pmd:check` (an die `verify`-Phase gebunden und als eigener CI-Schritt ausgeführt) lässt `maven-pmd-plugin` gegen die konfigurierten Rulesets laufen: `bestpractices`, `errorprone`, `multithreading`, `security`.
- SpotBugs wurde zuerst geprüft und verworfen: `spotbugs-maven-plugin` 4.9.3.0 kann Java-25-Class-Files nicht lesen (`Unsupported class file major version 69`), die das Java-25-Ziel dieses Projekts erzeugt. PMD analysiert Quellcode statt Bytecode und ist davon nicht betroffen. SpotBugs erneut prüfen, sobald ein Release Java-25-Bytecode unterstützt, da dessen Bug-Pattern-Erkennung gründlicher ist als die von PMD.
- `backend/pmd-exclusions.properties` erfasst als Altlast die Funde, die beim Einführen von PMD bereits vorhanden waren (eine Zeile pro vollqualifiziertem Klassennamen mit den ausgeschlossenen Regeln), damit CI bei der Einführung grün blieb statt an unabhängiger Altlast zu scheitern. Das ist kein dauerhafter Freifahrtschein: ein Eintrag wird verkleinert (oder die Zeile entfernt), sobald diese Klasse aus anderem Grund erneut angefasst wird, gemäß der Boy-Scout-Regel im [Refactoring-Workflow](DE-Refactoring). Ein wirklich neuer Verstoß auf einer beliebigen Klasse — gelistet oder nicht — bricht weiterhin den Build.

## Frontend — ESLint

- `npx eslint .` (Flat Config mit `eslint-plugin-vue`, `@vue/eslint-config-typescript`, `eslint-plugin-playwright` für `e2e/` und `@vitest/eslint-plugin` für `src/**/__tests__/`) läuft als eigener CI-Schritt, ohne `--fix`, damit ein Verstoß den Build wirklich bricht statt still automatisch korrigiert zu werden. `npm run lint` (mit `--fix`, plus `oxlint`) bleibt der lokale, automatisch korrigierende Einstiegspunkt für die tägliche Entwicklung.
