# Git-Workflow

Verbindlicher Git-Workflow für das Real-Estate-Maintenance-Optimizer-Repository.

- Remote `origin`: https://github.com/davidebschke/Real-Estate-Maintenance-Optimizer
- Hauptbranch: `main`
- CODEOWNER: `@davidebschke` (siehe `.github/CODEOWNERS.md`)
- Neue Features/Fixes laufen über Feature-Branches und Pull Requests gegen `main`.

## Effort-Labels und Modellwahl für Issues

- Jedes in diesem Repository erstellte GitHub-Issue — ob manuell, über eine Vorlage unter `.github/ISSUE_TEMPLATE/` oder automatisch über den `speckit-taskstoissues`-Skill — muss bereits bei der Erstellung (nicht nachträglich) genau eines der bestehenden Effort-Labels bekommen: `Low-Effort`, `Medium-Effort` oder `High-Effort`.
- Richtlinie zur Einschätzung:
  - **Low-Effort**: Änderung beschränkt sich auf eine einzelne Datei oder eine kleine, in sich geschlossene Einheit (z. B. Tippfehlerkorrektur, Konfigurationsanpassung, ein einzelner neuer Endpunkt oder eine Komponente ohne neue Architektur).
  - **Medium-Effort**: ein vollständiger Feature-Ausschnitt über eine Handvoll Dateien (z. B. eine neue Frontend-Komponente samt Store/Composable/Tests, oder ein Backend-Endpunkt samt Service/Repository/Tests), ohne übergreifende Architekturänderung.
  - **High-Effort**: übergreifende oder architekturrelevante Änderung, alles was Spring Security/JWT betrifft, oder Arbeit, die Frontend und Backend samt deren Readmes/Wiki-Seiten umfasst.
- Wer das Issue umsetzt, muss die Reasoning-Effort-Stufe des Modells an das Label anpassen: `Low-Effort` → Sonnet 5 mit niedriger Reasoning-Effort, `Medium-Effort` → Sonnet 5 mit mittlerer Reasoning-Effort, `High-Effort` → Sonnet 5 mit hoher Reasoning-Effort.
- Wenn Claude Code das Issue selbst erstellt, muss diese Effort-Einschätzung vor dem Aufruf des Issue-Erstellungs-Tools erfolgen, sodass das Label im selben Aufruf gesetzt wird, der das Issue erstellt.

## Code-Review nach der Umsetzung

- Nach Abschluss jeder nicht-trivialen Umsetzungsaufgabe muss Claude Code zuerst das Ergebnis wie es ist committen, gemäß den Commit-Message-Konventionen des Repositories.
- Erst danach muss Claude Code ein kritisches Code-Review gegen diesen Commit durchführen, mit fest eingestellter hoher Reasoning-Effort-Stufe (Sonnet 5, hohe Reasoning-Effort) — unabhängig vom Effort-Label des zugrundeliegenden Issues aus dem Abschnitt oben. Das Review muss extrem kritisch sein und jedes plausible Korrektheits-, Sicherheits- und Robustheitsproblem aufdecken, nicht nur die offensichtlichen.
- Bestätigte Findings müssen behoben und separat committet werden, als Folgecommit auf dem ursprünglichen Umsetzungs-Commit, sodass Umsetzung und review-getriebene Fixes in der Historie unterscheidbar bleiben.
