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

1. Zuerst versuchen, den Stand der Veröffentlichung direkt über GitHub zu verfolgen. Falls das GitHub-Tool später eine Funktion bekommt, um GitHub Actions zu beobachten, wird diese genutzt.
2. Falls das nicht geht, wird die Seite per Abruf geprüft, bis die Änderung sichtbar ist.
3. Danach wird der Person ein direkter Link über lernegutzuleben.de gegeben, z. B. `https://www.lernegutzuleben.de/version2`.

## Sprache bei Rückfragen

- Fragen werden in einfacher, verständlicher Sprache gestellt.
- Fachbegriffe wie Branch, Commit, Deployment, Pipeline oder main werden in Fragen an Andrea nicht verwendet.
