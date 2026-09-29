# Refactoring-Workflow

Verbindlicher Refactoring-Workflow für das Real-Estate-Maintenance-Optimizer-Repository.

Dies regelt **Refactoring** — das Ändern der Struktur bestehenden Codes ohne Verhaltensänderung. Es ergänzt die Minimal-Diff-Regel in [Coding-Konventionen](DE-Coding-Konventionen), ersetzt sie aber nicht: Minimal-Diff gilt für punktuelle Fixes und kleine Feature-Änderungen; dieser Workflow gilt, wenn die Aufgabe explizit eine Umstrukturierung bestehenden Codes ist (Umbenennen über Dateien hinweg, Extrahieren von Funktionen/Komponenten, Aufteilen einer Klasse/Komponente, Ändern einer internen Datenstruktur) ohne beabsichtigte Verhaltensänderung.

## Der Sechs-Monats-Test

Vor einem Refactoring den Smell benennen: Könnte jemand (auch der zukünftige Autor selbst) diesen Code in sechs Monaten verstehen, ohne den Autor zu fragen? Falls nicht, ist das die konkrete Begründung für das Refactoring — sie gehört in die Commit-/PR-Beschreibung, nicht nur „Aufräumen“. Typische Smells: unklare Namen, ein Service/eine Komponente, der/die zu viel tut, um in einem Satz beschrieben zu werden, tiefe Verschachtelung, doppelte Logik, magische Werte, eine Änderung, die für eine konzeptionelle Anpassung viele unzusammenhängende Dateien anfassen muss.

## Ablauf

```
Assess → Characterize → Plan → Execute → Verify
```

1. **Assess**: das konkrete Problem benennen und was dabei kaputtgehen könnte.
2. **Characterize**: Bevor Code ohne Testabdeckung für das betroffene Verhalten angefasst wird, einen Test hinzufügen, der einfängt, was der Code *heute* tut — auch wenn ein Ergebnis fragwürdig aussieht. Einen Bug zu fixen und zu refactorn sind zwei getrennte Änderungen. Über die öffentliche Schnittstelle testen (einen Controller-Endpunkt via `MockMvc`, das gerenderte Ergebnis/die ausgelösten Events einer Komponente via Vue Test Utils), nicht über Interna, damit der Test das Refactoring übersteht.
3. **Plan**: Schritte vom geringsten zum größten Risiko ordnen — zuerst umbenennen, dann extrahieren, Datenstrukturen oder APIs zuletzt ändern. Jeder Schritt muss den Code funktionsfähig hinterlassen.
4. **Execute**: ein Schritt nach dem anderen; nach jedem Schritt die betroffenen Tests laufen lassen.
5. **Verify**: die komplette relevante Testsuite (`mvn test` / `npm run test:unit`) laufen lassen und den Diff vor dem Commit lesen.

Schlägt ein Charakterisierungstest mitten im Refactoring fehl, hat sich das Verhalten geändert: entweder den Schritt rückgängig machen, oder ihn zu einem bewussten, separat committeten Fix machen und im selben Commit die Testerwartung anpassen — niemals still einen Test ändern, damit ein Refactoring „durchläuft“. Ein reines Umbenennen darf auch Testcode anfassen (einen Bezeichner); die Assertions des Tests sind der Vertrag, nicht die Bezeichnernamen.

## Grundlegende Refactoring-Schritte

| Schritt | Was er tut |
|------|--------------|
| Rename | Einer Variable, Methode, Klasse, Komponente oder einem Prop einen klareren Namen geben |
| Extract Method/Function | Einen Block in eine benannte Methode (Backend) oder Composable/Funktion (Frontend) auslagern |
| Extract Component | Markup und Logik in eine eigene Vue-Komponente im passenden `components/<feature>/`-Ordner auslagern |
| Extract Variable | Einen komplexen Ausdruck durch eine benannte Zwischenvariable ersetzen |
| Inline | Eine Methode/Variable durch ihren Rumpf ersetzen (eine Über-Extraktion rückgängig machen) |
| Move | Eine Methode/Klasse ins richtige Package (Backend) oder eine Komponente/Composable in den richtigen Ordner (Frontend) verschieben, gemäß [Ordnerstruktur](DE-Ordnerstruktur) |

## Legacy-Code

- **Boy-Scout-Regel**: Nur den gerade bearbeiteten Bereich verbessern; nicht in derselben Änderung unzusammenhängenden Code mit refactorn.
- Vor jeder Änderung an Code ohne Abdeckung für das betroffene Verhalten einen Charakterisierungstest hinzufügen oder erweitern.
- Bei einer groß angelegten Umstrukturierung (z. B. das Aufteilen eines großen Service) wird Branch-by-Abstraction (ein Interface einführen, die Ersetzung dahinter aufbauen, erst bei Bereitschaft umschalten) einem einzelnen Big-Bang-Rewrite vorgezogen, damit die Änderung in kleinen, überprüfbaren Commits bleibt, gemäß [Git-Workflow](DE-Git-Workflow).

## KI-gestütztes Refactoring

- Immer einen konkreten, benannten Schritt bearbeiten („Validierung in `validateAddress` extrahieren“), nicht „diese Datei aufräumen“ — ein vager Prompt erzeugt einen nicht überprüfbaren Diff.
- Vor dem Ändern einer Testerwartung, um einen Schritt zum Laufen zu bringen, nachfragen; nicht annehmen, dass eine daraus resultierende Verhaltensänderung beabsichtigt war.
- Unabhängige, klar spezifizierte Refactoring-Schritte (z. B. Charakterisierungstests für mehrere unabhängige Endpunkte schreiben) können an parallele Subagenten delegiert werden; ein einzelner großer Prompt wie „Backend und Frontend refactorn“ darf das nicht, da der entstehende Diff zu groß für eine echte Überprüfung wäre.
