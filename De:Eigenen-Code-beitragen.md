# Eigenen Code zu OpenSlides beitragen

Zunächst sollten Sie auf Ihrer lokalen Maschine das OpenSlides Repository klonen.

`git clone https://github.com/OpenSlides/OpenSlides.git`

und den Master-Zweig auf den aktuellen Stand bringen.


`git fetch origin`
`git checkout master`
`git pull master`

Danach erstellen Sie einen neuen Zweig für Ihr Feature.

`git checkout -b MyFeatureBranch`

Jetzt können Sie Dateien im OpenSlides-Ordner verändern und Ihren Code einpflegen, dokumentieren und testen.

Mehrere Commits sollten mit `git rebase -i HEAD~<Anzahl der Commits>` in einen einzigen Commit zusammengefasst werden.

Sollte sich der Hauptstrom in der Zwischenzeit weiter entwickelt haben, müssen Sie zunächst den Master-Zweig aktualisieren und anschließend Ihre Arbeit an dessen Spitze setzen:

`git checkout master`
`git fetch origin`
`git pull master`
`git checkout MyFeatureBrnach`
`git rebase master`

Wenn alles fertig ist, enthält Ihr Feature-Zweig nur einen zusätzliche Commit mit allen Änderungen inklusive Codedokumentation, Tests und PEP8-Fixes sowie einer aussagekräftigen Commit-Nachricht. Gern kann in der ersten Zeile eine Kurzzusammenfassung und nach einer Leerzeile eine ausführliche Beschreibung des neuen Commits gegeben werden.

Nun benötigen Sie einen Github-Account, der als Fork das OpenSlides Repository enthält. In diesem können Sie Ihren Feature-Zweig einstellen.

`git remote add MyGitHub git@github.com:<username>/OpenSlides.git`
`git push MyGitHub MyFeatureBranch`

Schließlich können Sie bei GitHub einen Pull-Request zum OpenSlides Repository stellen.

Bei Fragen helfen die Core-Entwickler und die Mitglieder der Mailingliste (users-de@openslides.org) jederzeit gern weiter. Informationen zum Vorgehen bei Django, an das wir uns anlehnen wollen, finden Sie auch [hier](https://docs.djangoproject.com/en/dev/internals/contributing/writing-code/working-with-git/).