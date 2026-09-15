# Coding-Konventionen

Verbindliche Konventionen für das Real-Estate-Maintenance-Optimizer-Repository.

- **Variablennamen:** immer auf Englisch.
- **Kommentare:** nur als Dokumentationskommentare erlaubt – JSDoc (TSDoc für TypeScript) im Frontend, JavaDoc im Backend, Beschreibung auf einen Satz begrenzt, ausschließlich Englisch. Methoden müssen selbsterklärend sein; keine erklärenden Inline-Kommentare.
- **Funktionen/Methoden:** stets wiederverwendbar gestaltet, keine Insellösungen für Spezialfälle.
- **Commit-Nachrichten:** aussagekräftig, im Stil von Conventional Commits (`feat:`, `fix:`, `docs:`, `refactor:`, `chore:`, `test:`), wie bereits in der bestehenden Historie praktiziert.
- **Branch-Namen:** Schema `<Issue-Nummer>-<Kurzbeschreibung>` (z. B. `4-chore-refaktor-folder-structure-from-frontend`).
