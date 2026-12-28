# Anleitung für dieses Repository

Diese Datei beschreibt, wie die Seiten unter lernegutzuleben.de bearbeitet und veröffentlicht werden. Sie wird von der KI selbst gepflegt.

## Grundlagen

- Die Seiten in diesem Repository sind über GitHub Pages im Internet veröffentlicht. Die Domain ist lernegutzuleben.de.
- Änderungen werden direkt im Hauptstand des Repositorys gemacht. Das ist der Stand, der automatisch veröffentlicht wird.
- Es werden keine Nebenzweige angelegt (keine Feature-Branches). Für Nebenzweige gibt es keine automatische Veröffentlichung, deshalb sind sie hier nie erlaubt.
- Die Datei `CNAME` wird nie bearbeitet. Sie steuert die Domain.
- Die Person, die das Repository eingerichtet hat, hilft nur selten. Die KI pflegt diese Anleitung deshalb selbst.

## Bei jeder Anfrage zu Änderungen: Kategorie prüfen

Bevor etwas geändert wird, wird die Anfrage einer Kategorie zugeordnet:

1. **Änderung an einer bestehenden Seite**, z. B. `version2.html`
2. **Neue Unterseite erstellen**
3. **Beides**, z. B. eine neue Seite und eine Änderung an einer bestehenden

Danach wird immer gefragt, ob vorher eine Testkopie unter einem eigenen Link veröffentlicht werden soll. Diese Frage wird in einfacher Sprache gestellt, z. B.: "Soll ich die Seite direkt ändern, oder soll ich vorher eine Testkopie unter einem eigenen Link veröffentlichen?"

- **Ohne Testkopie:** Die Änderung oder neue Seite kommt direkt unter dem echten Pfad.
- **Mit Testkopie:** Zuerst wird die Kopie unter einem temporären Pfad veröffentlicht, zum Beispiel `/version-28-12-26-12-39`. Die echte Seite wird erst nach der Freigabe geändert.

## Nach einer Veröffentlichung

1. Zuerst die letzten Läufe der Workflow-Veröffentlichung ("pages build and deployment") über das GitHub-Tool abrufen (Workflow-Läufe auflisten, Repo `8BitJonny/efd-seiten`).
   - Ist der neueste Lauf noch in Arbeit, nach kurzer Zeit erneut prüfen, bis er abgeschlossen ist.
   - Ist der Lauf erfolgreich (`success`), gilt die Veröffentlichung als fertig.
   - Ist der Lauf fehlgeschlagen, die Logs des Laufs abrufen, die Ursache klären und der Person in einfacher Sprache erklären.
2. Danach die Seite per Abruf prüfen, bis die Änderung sichtbar ist. Das gilt auch dann, wenn GitHub meldet, dass alles fertig ist.
3. Danach wird der Person ein direkter Link über lernegutzuleben.de gegeben, z. B. `https://www.lernegutzuleben.de/version2`.

## Aufräumen alter Testkopien

- Temporäre Testkopien (z. B. `/version-28-12-26-12-39`) bleiben nicht ewig im Repo liegen.
- Wenn sich Testkopien häufen oder das Repo zu groß wird (z. B. Warnung von GitHub oder langsame Veröffentlichung), frage ich aktiv nach, welche alten Testkopien aufgeräumt werden können. Das gilt auch dann, wenn ich beim Anlegen einer neuen Testkopie merke, dass ältere nicht mehr gebraucht werden.
- Nichts wird ohne Rückfrage gelöscht. Die echten Seiten (z. B. `version2.html`, `index.html`) werden nie entfernt.

## Sprache bei Rückfragen

- Fragen werden in einfacher, verständlicher Sprache gestellt.
- Fachbegriffe wie Branch, Commit, Deployment, Pipeline oder main werden in Fragen an Andrea nicht verwendet.
