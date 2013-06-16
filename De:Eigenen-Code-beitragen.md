# Eigenen Code zu OpenSlides beitragen

## Clone, fetch und pull ##
 
Zunächst solltest Du auf Deinem lokalen Rechner das OpenSlides Repository klonen:
```bash
$ git clone https://github.com/OpenSlides/OpenSlides.git
```

Vor neuen Änderungen bringe den Master-Branch auf den aktuellen Stand:
```bash
$ git fetch origin
$ git checkout master
$ git pull master
```

## Eigener Branch ##
Danach erstelle Dir einen neuen Branch für Dein geplantes Feature:
```bash
$ git checkout -b MyFeatureBranch
```

Jetzt kannst Du Dateien im OpenSlides-Verzeichnis verändern und Dein Feature einpflegen, dokumentieren und testen.

## Rebase ##
Mehrere Commits sollten mit `git rebase -i HEAD~<Anzahl der Commits>` in einen einzigen Commit zusammengefasst werden.

Sollte sich der Hauptstrom in der Zwischenzeit weiter entwickelt haben, musst Du zunächst den Master-Branch aktualisieren und anschließend Deine Arbeit an dessen Spitze setzen:

```bash
$ git checkout master
$ git fetch origin
$ git pull master
$ git checkout MyFeatureBrnach
$ git rebase master
```

Wenn alles fertig ist, enthält Dein Feature-Branch nur einen zusätzliche Commit mit allen Änderungen inklusive Codedokumentation, Tests und PEP8-Fixes sowie einer aussagekräftigen Commit-Nachricht. Gern kann in der ersten Zeile eine Kurzzusammenfassung und nach einer Leerzeile eine ausführliche Beschreibung des neuen Commits gegeben werden.

## Push zu GitHub ##
Nun benötigst Du einen Github-Account, mit dem Du einen [Fork](https://help.github.com/articles/fork-a-repo) vom OpenSlides Repository erstellst. In diesem kannst Du nun Deinen Feature-Zweig einstellen.

```bash
$ git remote add MyGitHub git@github.com:<username>/OpenSlides.git
$ git push MyGitHub MyFeatureBranch
```

## Pull Request ##
Schließlich kannst Du bei GitHub einen [Pull Request](https://help.github.com/articles/using-pull-requests) zum OpenSlides Master-Repository stellen.

## Fragen? ##
Bei Fragen helfen die Core-Entwickler und die Mitglieder der Mailingliste (users-de@openslides.org) jederzeit gern weiter. Informationen zum Vorgehen bei Django, an das wir uns anlehnen wollen, findest Du auch [hier](https://docs.djangoproject.com/en/dev/internals/contributing/writing-code/working-with-git/).