# Konzept: Antragsverwaltung

Für OpenSlides 1.4 wurde die Antragsverwaltung (motion App) komplett überarbeitet. Hier einige Konzept-Ideen.

## Anträge

Attribute:
* Ersteller -> Many2Many(Person)
* Unterstützer -> Many2Many(Person) (In eins mit Ersteller)
* Status (variabel definierbare Werte)
* Aktive Version (passenden Namen finden)
* log (übersetzbar)
* Präfix/Bezeichner (unique = True)
* Kategorie (Foreinkey) Null=True
* Verfahrens Vorschläge (definierbare Werte)
* Dupliziert woher (parrent)

## Änderungsantrag

Attribute:

## Antrags-Version

Attribute:
* Titel
* Text
* Begründung
* Versions-Präfix/Bezeichner
* Versionsbegründung
* Motion = ForeinKey(Antrag)
* Rejected
* Erstellungszeit

## Kategorie

Attribute:
* (Voller) Name
* Präfix

## Kommentar

Attribute:
* Verweis auf Antrags-Version.
* Verweis auf Zeile/Absatz(?)
* Ersteller (Person)
* Zeit
* Text

## Funktionalität

* Es kann konfiguriert werden ob bei einer Änderung eine neue Version angelegt werden muss, angelegt werden kann, oder immer in die alte Version gespeichert wird.
* Das Zulässigkeitssystem kann ausgeschaltet werden (P! Gibt es den Status nicht zugelassen?)
* Einstellung ob Antragseintragende Person die Antragssteller und Unterstützer selbst definieren kann.
* Anzahl nötige Unterstützer kann ausgewählt werden. Bei 0 ist Unterstützersystem deaktiviert.
* Präfix-Config: freies Textfeld oder Numerische oder Alphanumerisch mit Vorauswahl der Buchstaben
* Wenn ich eine Kategorie auswähle bekommt er eine Nummer.
* Wenn das Kategorisierungssystem abgeschaltet ist, gibt es einen Knopf "Nummer setzten", ggf. mit dem Status verbinden
* Gibt es keine, oder nur eine Kategorie, fällt die Funktionalität weg.
* Art der Antrags-Stadi werden in der Settings konfiguriert. Standardmäßig sind mehrere Definiert, können in der Config ausgewählt werden.
* Recht Kommentare zu schreiben und zu lesen.
* Antrag Duplizieren (Mit verweis woher, wohin)
* Änderungsantrag:
** Es gibt keine Änderungsanträge zu Änderungsanträgen
** Antrag mit allen Änderungsanträgen als Übersicht, mit Sortierung(Antragssteller, Empfehlung, etc)

## Fragen

* Was passiert wenn ich bei den Phasen(Stadien) Kein Zugelassen, oder einen anderen Begriff habe?
* Kommentare auf alte Versionen.