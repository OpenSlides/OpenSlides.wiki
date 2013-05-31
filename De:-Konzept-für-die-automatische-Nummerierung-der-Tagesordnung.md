Stefan Frauenknecht:
> Dann einfach mal ins Blaue gedacht:

> - Die Agenda lässt sich erstmal so bearbeiten, wie ich es beschreiben habe. (http://mail.openslides.org/pipermail/users-de/2013-May/000182.html)
> - In in der Konfiguration gibt es einen Schalter mit dem man die Agenda fixieren kann.
> - Wenn man die Agenda fixiert, werden alle Nummerierungen gesichert, z.B. in einem weiteren Attribut des Items.
> - Die Elemente einer Agenda können auch nach der Fixierung noch verschoben werden. Die Nummerierung ändert sich dann aber nicht mehr. Grund: Es kann GO-Anträge, die eine andere Reihenfolge  fordern, geben. Also Bitte Punkt 4.1 vor Punkt 7. behandeln. 
> - Werden Punkte nach der Fixierung hinzugefügt, werden sie als zusätzlich betrachtet, z.B. 2.3.1a

> So weit ist das wohl ganz sauber.

> Wenn wir aber zulassen wollen, dass man die Fixierung wieder aufheben kann, haben wir ein paar Probleme. Wenn man bspw. ein Punkt zwischen zwei bestehende einfügen will wird's schwierig, weil Vorgänger- und Nachfolger- Nummern schon feststehen. Es sei denn wir führen Reelle Zahlen ein   Das ist genau der Punkt, der mir Kopfzerbrechen bereitet. Wie bekommen wir das in eine für den Benutzer nachzuvollziehende Logik?

Norman Jäckel:
> Ich denke, wir können das so, wie oben beschrieben machen, aber mit folgenden Zusätzen:
> * Der erste „Fix me“ Schalter ist zwar im Backend eine Konfigurationsvariable, sollte aber bei der Tagesordnung erscheinen.
> * Werden Punkte nach der Fixierung hinzugefügt, erhalten sie gar keine Nummer. Der Manager muss von Hand irgendeine Nummer oder einen Bezeichner eingeben. Das erspart uns den gesamten Algorithmus für die zusätzlichen Items und löst die Probleme mit dem Einfügen am oberen Ende einer Ebene. Zumeist werden die Punkte ohnehin erst unten eingefügt und dann nach oben oder in die Mitte verschoben.
> * Eine Möglichkeit, die Fixierung wieder aufzuheben gibt es nicht, dafür aber einen Knopf „Neu Setzen“. Drückt man diesen, werden nach vorheriger Warnung alle Tagesordnungseinträge von oben nach unten komplett neu nummeriert. Die bisherigen Einträge in der Datenbank werden überschrieben. (Auch in diesem Fall braucht es keine besondere Beachtung von Vorgänger- oder Nachfolgereinträgen oder Zusatzeinträge.)
> Wegen einiger Details hatte ich vor einiger Zeit mal hier (http://piratepad.net/qNrrKucuci) etwas formuliert, aber das kann man getrost auch anders machen.