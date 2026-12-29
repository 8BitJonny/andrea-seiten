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

1. **Änderung an einer bestehenden Seite**, z. B. `https://www.lernegutzuleben.de/version2`
2. **Neue Unterseite erstellen**
3. **Beides**, z. B. eine neue Seite und eine Änderung an einer bestehenden

Danach wird immer gefragt, ob vorher eine Testkopie unter einem eigenen Link veröffentlicht werden soll. Immer die volle Adresse nennen, nie nur den Pfad. Die Frage wird in einfacher Sprache gestellt, z. B.:

"Soll ich die Seite https://www.lernegutzuleben.de/version2 direkt ändern, oder soll ich vorher eine Testkopie unter einer neuen Adresse veröffentlichen, z. B. https://www.lernegutzuleben.de/version-28-12-26-12-39?"

- **Ohne Testkopie:** Die Änderung oder neue Seite kommt direkt unter der echten Adresse.
- **Mit Testkopie:** Zuerst wird die Kopie unter einer temporären Adresse veröffentlicht, z. B. `https://www.lernegutzuleben.de/version-28-12-26-12-39`. Die echte Seite wird erst nach der Freigabe geändert.

## Nach einer Veröffentlichung

- Die Veröffentlichung dauert normalerweise etwa eine Minute. Ich warte nicht darauf.
- Stattdessen sage ich der Person in einfacher Sprache:
  1. Die Status-Seite öffnen: https://www.lernegutzuleben.de/status-seiten-veröffentlichung/
  2. Dort ist zu sehen, wann die neueste Änderung live ist.
  3. Den Titel der Änderung nennen, den ich bei der Speicherung vergeben habe. Damit kann die Person auf der Status-Seite danach suchen.
  4. Dazu sagen, dass es normalerweise etwa eine Minute dauert.
- Den direkten Link zur geänderten Seite gebe ich nur, wenn die Person sie schon sehen kann. Die Status-Seite ist der verlässliche Hinweis.

## Aufräumen alter Testkopien

- Temporäre Testkopien (z. B. `https://www.lernegutzuleben.de/version-28-12-26-12-39`) bleiben nicht ewig im Repo liegen.
- Wenn sich Testkopien häufen oder das Repo zu groß wird (z. B. Warnung von GitHub oder langsame Veröffentlichung), frage ich aktiv nach, welche alten Testkopien aufgeräumt werden können. Das gilt auch dann, wenn ich beim Anlegen einer neuen Testkopie merke, dass ältere nicht mehr gebraucht werden.
- Nichts wird ohne Rückfrage gelöscht. Die echten Seiten (z. B. `https://www.lernegutzuleben.de/version2`, `https://www.lernegutzuleben.de/`) werden nie entfernt.
- Gelöscht wird immer nur über den Workflow Dateien löschen. Wie das geht, steht im nächsten Abschnitt.

## Dateien löschen: nur über den Workflow Dateien löschen

Mit dem normalen Speichern lässt sich eine Datei nur anlegen oder überschreiben, nicht entfernen. Zum Entfernen gibt es den Workflow `Dateien löschen` (Datei `.github/workflows/dateien-loeschen.yml`). Er hat vier Sicherungen:

- Ohne das Bestätigungswort DELETE passiert nichts.
- Diese Einträge werden nie gelöscht: `CNAME`, `AGENTS.md`, `index.html`, `.gitignore`, alles unter `.github/` und der Ordner `status-seiten-veröffentlichung/`.
- Ordner werden nie gelöscht, nur einzelne Dateien.
- Mit Probelauf wird nur angezeigt, was gelöscht würde. Es wird dann nichts gespeichert.

Eine Datei nie dadurch entfernen, dass sie mit leerem Inhalt überschrieben wird. Dann bleibt eine leere Seite unter der Adresse stehen. Stattdessen diesen Workflow nutzen.

So gehe ich vor:

1. Fragen, welche Dateien weg dürfen. Immer die volle Adresse nennen, z. B. `https://www.lernegutzuleben.de/version-28-12-26-12-39`. Ohne klares Ja wird nichts gelöscht.
2. Erst einen Probelauf starten und der Person in einfacher Sprache sagen, was entfernt würde.
3. Nach dem Ja den echten Lauf starten.
4. Den Titel der Änderung nennen. Er beginnt mit dem Wort Gelöscht. Die Person sucht danach auf der Status-Seite.

Technischer Weg für die KI: Werkzeug zum Starten von Workflows benutzen. Repository `8BitJonny/andrea-seiten`, Workflow `dateien-loeschen.yml`, Zweig `main`. Eingaben: `pfade` (eine Datei pro Zeile oder mit Komma getrennt, höchstens 20), `bestaetigung` gleich `DELETE`, `probelauf` gleich `true` oder `false`. Der Workflow speichert selbst und startet die Veröffentlichung automatisch neu.

## Sprache bei Rückfragen

- Fragen werden in einfacher, verständlicher Sprache gestellt.
- Fachbegriffe wie Branch, Commit, Deployment, Pipeline oder main werden in Fragen nicht verwendet.
