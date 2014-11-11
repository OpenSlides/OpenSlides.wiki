### Problem
* In klassischen Parteien, auch und besonders auf den unteren Ebenen, ist das technische Know-How für eine saubere Veranstaltungstechnik mit OpenSlides nicht wirklich gegeben. Ein flüssiger Ablauf für Nicht-Techies ist schwer zu gewährleisten
* Nicht immer gibt es (öffentliches) WLAN am Veranstaltungsort und der Anschluss an das jeweilige System ist zumindest ausbaufähig. Auch bei wechselnden Örtlichkeiten sollten die Teilnehmer immer die selbe Infrastruktur vorfinden.
* Geräte, die nicht exklusiv für OpenSlides verwendet werden, werden aus Erfahrung am Tag der Veranstaltung nicht korrekt funktionieren, weil zwischenzeitlich irgend etwas verändert wurde.

### Szenario
Ein Ortsverein einer Partei lädt zum Parteitag. Das ganze findet in der Aula einer Schule statt, in der es weder WLAN/Netzwerk noch Beamer gibt. In der Vorbereitung nimmt die Sekretäring den speziellen OpenSlides Server, schaltet ihn ein und kann nach wenigen Minuten die Sitzung darauf vorbereiten. Sie schaltet das ganze danach wieder aus und alles wird für den nächsten Tag eingepackt. 

Am nächsten Tag am Veranstaltungsort wird der Beamer nur noch aufgestellt und an den Strom angeschlossen. Das Bild erhält er über ein bereits angeschlossenes Gerät, welches dezidiert nur für die Projektoransicht zuständig ist. Desweiteren wird eine weitere Box nur noch ans Stromnetz angeschlossen und stellt somit WLAN und OpenSlides Server zur Verfügung. Alle Anwesenden können gleichzeitig trotz wechselnder Örtlichkeiten die selben WLAN Zugangsdaten verwenden und sind sofort einsatzbereit.

### Umsetzungsvorschlag
Das ganze könnte auf Raspberry Pis aufbauen. Der Vorteil wäre, dass die Hardware vergleichsweise günstig wäre, gleichzeitig aber garantiert nicht für andere Zwecke mitbenutzt wird, da für den normalen Nutzer zu "obskur". Da ein einzelner Raspberry Pi momentan noch zu schwachbrüstig wäre um mehr als einen Teilnehmer zu bedienen, ist zu überlegen, wo man an OpenSlides optimieren könnte um hier mehr Leistung heraus zu holen und desweiteren, ob und wieviel Performance gewonnen werden könnte durch die Aufteilung des Servers und der Datenbank auf 2 Geräte. Auch das Zuspielgerät für den Beamer könnte man durch einen RasPi realisieren.

Realisierbarer Ansatz:

http://programm.openrheinruhr.de/2014/events/346.de.html