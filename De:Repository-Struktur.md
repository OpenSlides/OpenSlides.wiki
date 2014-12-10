# Vorbemerkungen
Im Laufe der Entwicklung ist das OpenSlides-Repository (Repo) um einiges angewachsen und auch etwas unübersichtlich geworden. Zum Beispiel befindet sich im Repo das Handbuch mit vielen großen Screenshots. Das macht das Repo insgesamt größer, als es sein müsste. Auch liegen manche Dateien und Skripte etwas verstreut. Im Vorfeld der Version 2.0.0 wollen wir daher ein bisschen aufräumen.

Nachfolgend findet ihr einen Vorschlag, wie das gehen könnte.

# Vorschlag
## Schritte
Aus dem bisherigen Repo werden einige Dinge entfernt und in andere Repos ausgelagert. Dies könnte man in zwei Schritten machen. In einem ersten Schritt werden in das bisherige Repo Lösch-Commits eingepflegt, die die ausgelagerten Dateien aus dem Master-Branch entfernen. Gleichzeitig werden entsprechende neue Repos angelegt. In einem zweiten Schritt wird das bisherige Repo umbenannt in `OpenSlides-1.x` oder dergleichen. Ein neues leeres Repo `OpenSlides` wird angelegt und der zuletzt im alten Repo verbliebene Code wird dahin kopiert. Dieser letzte Schritt sollte unmittelbar zum Release 2.0.0 erfolgen. Das hat den Vorteil, dass man im Repo `OpenSlides-1.x` noch die gesamte Historie zurückverfolgen kann, während das neue Repo `OpenSlides` deutlich kleiner ist, gerade weil viele Bilddateien nicht mehr in der Historie mitgeschleppt werden.

Zusätzlich dazu könnten externe Javascript-Bibliotheken entfernt werden. Zur Verwaltung derselben könnte bower oder etwas Ähnliches verwendet werden. Vielleicht machen wir auch ein eigenes kleines Skript. Auch die binären Sprachdateien könnten wegfallen. Entwickler und Distributoren würden die Sprachen per Skriptbefehl selbst kompilieren.

## Repos
Das Repo `OpenSlides` enthält folgende Dateien und Ordner: AUTHORS, LICENSE, MANIFEST.in, README.rst, manage.py, requirements.txt, setup.py, .travis.yml, .gitignore, openslides/, tests/. Die Datei CHANGELOG gibt es noch dazu, es sei denn, wir wollen ihren Inhalt mit in die README.rst packen. Hinzu kommt noch ein Ordner `make` (oder ähnlich), in der alle aktiven Entwickler Skripte ablegen können, die sie für irgendwelche Schritte im Entwicklungsprozess benötigen.

Das Handbuch wird in ein ein Repo `OpenSlides-Docs` oder so ähnlich ausgelagert.

Die Dateien zur Erzeugung der Windows-Distribution (extras/win32-portable und extras/openslides_gui) werden in ein gesondertes Repo ausgelagert.

Die csv_examples und die logo-Dateien kommen mit ins Handbuch. Das benchmark-Skript und die weiteren Skripte werden, soweit sie überhaupt noch benötigt werden, in im Wiki verlinkten GitHub Gists abgelegt.