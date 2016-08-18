# Multiprojektor Vorschlag 1
Anmerkungen:
Mit "aktiv" meine ich im aktuellen Fall blau, bzw die CSS-Klasse `btn-primary`.

1. Generell:

1.1 Jeder Projektor hat ein Name und eine ID. Die URL lautet `/projector/{id}`

1.2 Es gibt einen Standardprojektor "Defaultprojector" (ID: 1).

1.3 Es können beliebig viele Projektoren hinzugefügt werden.

1.4 Es können alle Projektoren außer der "Defaultprojector" gelöscht werden.

1.5 Es gibt Standardprojektionen für jeden Projektor (Anträge, Wahlen, Tagesordnung, Redelisten, ...).

1.6 Jede Standardprojektion darf nur einmal vergeben sein.

1.7 Alle Standardprojektionen müssen immer vergeben, zu Beginn hat der "Defaultprojector" alle Standardprojektionen.

1.8 Man kann einen Projektor verbreiten, sodass das Bild des Projektors auf allen Projektoren angezeigt wird.

1.9 Man kann jeden Projektor ausblenden, sodass ein weißes Bild gezeigt wird.

1.10 Es gibt eine Funktion um die Projektoren zu identifizieren. Es wird auf jedem Projektor eine Nachricht mit dem Namen und der ID des Projektors angezeigt.

2. Projektorschaltfläche:

2.1 Neben der Projektorschaltfläche ist ein Dropdownmenü mit allen gelisteten Projektoren. Man kann einen auswählen.

2.2 Klickt man auf die Projektorschaltfläche wird das Objekt auf dem Projektor mit der dazugehörigen Standardprojektion projiziert. Die Projektorschaltfläche wird aktiv.

2.3 Wird ein Projektor aus dem Menü gewählt, wird das Objekt auf dem gewählten Projektor gezeigt. Das Dropdownmenü wird aktiv und neben dem Projektor wird ein Haken angezeigt.

3. Messages und Countdown:

3.1 Neben der Projektorschaltfläche ist ein Dropdownmenü mit allen gelisteten Projektoren. Man kann beliebig viele anwählen.

3.2 Im Menü gibt es die Möglichkeit alle Projektoren anzuwählen oder abzuwählen.

3.3 Standardmäßig sind alle Projektoren ausgewählt.

3.4 Wird die Projektorschaltfläche gedrückt, wird auf die gewählten Projektoren projiziert. Wie Auswahl muss gespeichert werden.

4. Projektorvorschau:

4.1 In der Vorschau wird immer nur ein Projektor angezeigt (Platz- und Estetikgründe).

4.2 Es gibt ein Dropdownmenü zum wählen des gezeigten Projektors.

4.3 Mit einem Klick auf "Projector" wird der aktuell angezeigte Projektor geöffnet.

4.4 Für 3., 4., 8., 9. und 10. sind Schaltflächen vorgesehen (Hinzufügen, Löschen, Verteilen, Ausblenden, Identifizieren).

4.5 Es gibt ein Dropdownmenü für die Standardprojektionen.

5. Sonstiges:

5.1 Es gibt keine neuen Rechte. Für die Verwaltung wird `projector.can_manage` benutzt.

Zu 1.7)

In einem Auswahlmenü (Dropdown, ...) von Projektor A darf man eine gesetzte Standardprojektion nicht entfernen. Man muss bei einem anderen Projektor B diese Eigenschaft anwählen, sodass sie bei Projektor A deaktiviert ist.

Zu 1.9)

In der Konfiguration sollte wählbar sein, ob das Bild schwarz oder weiß ist. Andere Farben sind nicht notwendig?

Zu 2.3)

Wie sollen die Fälle gelöst werden, bei denen das Menü jetzt schon vorhanden ist (z.B. Agenda: Nur Hauptpunkt oder Unterpunkte)?
Es soll die Wahl nicht gespeichert werden: Ist Projektor A für diese Standardprojektion vorgesehen und es wird Projektor B gewählt, dann wird beim Klick auf die Projektorschaltfläche Projektor A gewählt.