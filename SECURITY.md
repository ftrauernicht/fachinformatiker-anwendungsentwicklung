# Sicherheit

## Eine Lücke melden

Bitte **nicht als öffentliches Issue.** Nutzen Sie bei GitHub die private
Meldung: *Security → Report a vulnerability*. Die Funktion ist für dieses
Repository eingeschaltet; was Sie dort schreiben, sieht nur ich.

Dies ist eine Lernsammlung, kein Produkt mit Bereitschaftsdienst. Eine Antwort
kann ein paar Tage dauern. Ein Dankeschön gibt es trotzdem.

## Welche Stände gepflegt werden

Nur `main` und das jeweils neueste Release. Die veröffentlichte Website wird
immer aus `main` gebaut.

## Angriffsfläche

Was hier liegt, ist Text. Es gibt keine Anwendung, keine Anmeldung, keine
Datenbank und keine Daten von Lesern. Angreifbar sind drei Dinge:

- **Die veröffentlichte Website.** Sie wird mit MkDocs aus `main` gebaut und
  über GitHub Pages statisch ausgeliefert. Wer einen Weg findet, über den
  Inhalt dieser Sammlung Skript in die ausgelieferte Seite zu bekommen, hat
  eine echte Lücke gefunden.
- **Die Werkzeuge in der CI.** Die Skripte unter `tools/` und die Prüfketten
  (markdownlint, cspell, lychee) verarbeiten den Inhalt dieser Sammlung bei
  jedem Pull Request. Ein Pull Request ist damit eine Eingabe, die Code
  ausführt.
- **Die verlinkten Quellen.** Die Sammlung verweist auf über 1300 fremde
  Adressen. Dass eine davon den Besitzer wechselt, ist kein Fehler dieser
  Sammlung, aber ein Risiko für Leser. Eine wöchentliche Prüfung sucht genau
  danach.

Inhaltliche Fehler sind **keine** Sicherheitsmeldung. Eine falsche Aussage in
einer Prüfungssammlung ist ärgerlich und wichtig — dafür gibt es Issues.

## Was dafür getan ist

| Maßnahme | Wo |
|---|---|
| Jeder Pull Request wird geprüft, die Website strikt gebaut | `.github/workflows/ci.yml` |
| Wöchentliche Prüfung aller verlinkten Quellen | `.github/workflows/links.yml` |
| Schreibrechte nur dort, wo nötig; sonst `contents: read` | `.github/workflows/` |
| Abhängigkeiten der Prüfwerkzeuge: Dependabot wöchentlich | `.github/dependabot.yml` |
| Dependabot-Sicherheitswarnungen und private Meldung | Repository-Einstellungen |
