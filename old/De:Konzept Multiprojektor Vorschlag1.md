# Multiprojektor Vorschlag 1
Anmerkungen:

Mit "aktiv" meine ich im aktuellen Fall, dass die Schaltfläche blau ist (CSS-Klasse `btn-primary`).

### Generell:

1. Jeder Projektor hat ein Name und eine ID. Die URL lautet `/projector/{id}`
2. Es gibt einen Standardprojektor "Defaultprojector" (ID: 1).
3. Es können beliebig viele Projektoren hinzugefügt werden.
4. Es können alle Projektoren außer der "Defaultprojector" gelöscht werden.
5. Es gibt Standardprojektionen für jeden Projektor (Anträge, Wahlen, Tagesordnung, Redelisten, ...).
6. Jede Standardprojektion darf nur einmal vergeben sein.
7. Alle Standardprojektionen müssen immer vergeben, zu Beginn hat der "Defaultprojector" alle Standardprojektionen.
8. Man kann einen Projektor verbreiten, sodass das Bild des Projektors auf allen Projektoren angezeigt wird.
9. Man kann jeden Projektor ausblenden, sodass ein weißes Bild gezeigt wird.
10. Es gibt eine Funktion um die Projektoren zu identifizieren. Es wird auf jedem Projektor eine Nachricht mit dem Namen und der ID des Projektors angezeigt.


Zu 7.)
In einem Auswahlmenü (Dropdown, ...) von Projektor A darf man eine gesetzte Standardprojektion nicht entfernen. Man muss bei einem anderen Projektor B diese Eigenschaft anwählen, sodass sie bei Projektor A deaktiviert ist.

Zu 9.)
In der Konfiguration sollte wählbar sein, ob das Bild schwarz oder weiß ist. Andere Farben sind nicht notwendig?

### Projektorschaltfläche:

1. Neben der Projektorschaltfläche ist ein Dropdownmenü mit allen gelisteten Projektoren. Man kann einen auswählen.
2. Klickt man auf die Projektorschaltfläche wird das Objekt auf dem Projektor mit der dazugehörigen Standardprojektion projiziert. Die Projektorschaltfläche wird aktiv.
3. Wird ein Projektor aus dem Menü gewählt, wird das Objekt auf dem gewählten Projektor gezeigt. Das Dropdownmenü wird aktiv und neben dem Projektor wird ein Haken angezeigt.

Zu 3.)
Wie sollen die Fälle gelöst werden, bei denen das Menü jetzt schon vorhanden ist (z.B. Agenda: Nur Hauptpunkt oder Unterpunkte)?
Es soll die Wahl nicht gespeichert werden: Ist Projektor A für diese Standardprojektion vorgesehen und es wird Projektor B gewählt, dann wird beim Klick auf die Projektorschaltfläche Projektor A gewählt.

### Messages und Countdown:

1. Neben der Projektorschaltfläche ist ein Dropdownmenü mit allen gelisteten Projektoren. Man kann beliebig viele anwählen.
2. Im Menü gibt es die Möglichkeit alle Projektoren anzuwählen oder abzuwählen.
3. Standardmäßig sind alle Projektoren ausgewählt.
4. Wird die Projektorschaltfläche gedrückt, wird auf die gewählten Projektoren projiziert. Wie Auswahl muss gespeichert werden.

### Projektorvorschau:

1. In der Vorschau wird immer nur ein Projektor angezeigt (Platz- und Estetikgründe).
2. Es gibt ein Dropdownmenü zum wählen des gezeigten Projektors.
3. Mit einem Klick auf "Projector" wird der aktuell angezeigte Projektor geöffnet.
4. Für das Verteilen und Ausblenden sind Schaltflächen vorgesehen.
5. Es gibt ein Dropdownmenü für die Standardprojektionen.
6. Es gibt eine Schaltfläche, um auf die Projektorverwaltungsansicht zu gelangen.

### Projektorverwaltungsansicht:

1. Es gibt eine neue Ansicht mit allen Vorschauansichten.
2. Hier werden die Schaltflächen "Identifizieren", "Hinzufügen" und "Löschen" implementiert (Löschen jeweils pro Vorschau).
3. Für jede Ansicht wird der Titel und die ID angezeigt. Es gibt eine Schaltfläche, um den Namen zu bearbeiten.

### Sonstiges:

1. Es gibt keine neuen Rechte. Für die Verwaltung wird `projector.can_manage` benutzt.
