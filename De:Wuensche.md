Wünsche für Verbesserungen von OpenSlides (berichtet von Anwendern):

## Allgemein:
 * einfachere Konfiguration von Farbe, Schriftart, Logo von Dashboard und Projektor
 * Logo auf PDFs
    * definierbare QR-Codes auf PDFs (z.B. erste Anmeldung der Teilnehmer zusätzlich)
    * einblendbare QR-Codes beim Projektor
 * alle PDF-Fenster in neuem Tab/Fenster öffnen
 * Mehrfachauswahl um mehrere Datensätze zu löschen/bearbeiten/usw. oder ausgewählte Daten zu Drucken/PDF exportieren
 * Export der Tagesordnung/Versammlung als Protokoll -> extra Feld für Protokoll in Einstellung für Punkt auf Tagesordnung
 * Bessere DAU-sichere Installation (oder Step-by-Step Anleitung)
 * Installation auf Webserver mit MySQL-Datenbank mittels FTP-Zugang ohne Root-Zugriff ermöglichen (ähnlich wie Installation bei WordPress oder OwnCloud usw.)
 * Möglichkeit bei Installation zwischen SQLite und MySQL zu wählen und bei letzterem die Datenbankdaten abfragen
 * integrierter Updatemodus (z.B. in Konfiguration als Admin einen Button auf Update prüfen und bei Bedarf automatisch aktualisieren incl. vorhandener Datenbank) - Das mit dem Update ist echt ein dickes Thema, ich habe mir nach der Anleitung von der Homepage sowohl meine Mac-Openslides-Konfiguration als auch die auf meinem Linuxrechner vollkommen zerschossen. Sowohl mit virtualenv als auch ohne. Das ist echt entmutigend und kann Nutzer kosten. Ich weiß aktuell auch nicht, wo sich überall was reininstalliert hat, um alles wieder vollkommen sauber vom Rechner zu bekommen, dazu steht nirgends was. Hier wäre ein Reinigungsscript (mit Sicherheitsabfragen und -tests) hilfreich.
 * Export-/Importfunktion für alles (sprich Backup/Restore)
 * Export-/Import für eine fertig eingestellte Konfiguration (incl. austauschbarer Logos für Projektor, Dashboardeinstellungen usw.)
 * Dokumentation um Anleitung für rückstandsfreies entfernen von OpenSlides ergänzen bzw. Installer/Deinstall-Script dafür anbieten
 * Markdown-Unterstützung in den Editoren

## Dashboard:
 * ein/mehrere permanenter Ticker (Nur im Dashboard eingeblendet, nur am Projektor eingeblendet, sowohl Dashboard als auch Projektor eingeblendet, Farbe, und bei Projektor auch Position und Größe frei wählbar) für wichtige Sachen welche länger als die Einblendung dargestellt werden sollen
    * konfigurierbarer Inhalte (z.B. neue Anträge eingereicht, Freitext usw.)
 * Mehrere (verschieden farbige) Timer anzeigen:
    * mehrere Redezeiten (z.B. Pro/Contra, Farbe/Beschriftung/Position anpassbar) 
    * auch parallel anzeigbar (einzeln ein-/ausblendbar)
    * Pro/Contrazähler (wie Anzahl/"Strichliste", + / - /Reset im Dashboard 
    * einfacher Zähler
    * universeller Timer (fortlaufende Zeit/Countdown, Farbe/Beschriftung/Position anpassbar)
 * Dashboard auch 3-spaltig und fixierbare Widgetfenster beim scrollen
 * Schnellumschaltknopf zwischen aktueller und vorheriger Folie (wie beim TV auf der Ferbedienung zw. den letzten beiden Programmen wechseln)
 * Widget mit einstellbarer Anzahl der letzten Projektoranzeigen (z.B. man stellt Anzahl 10 ein und das Widget zeigt die Reihenfolge der letzten 10 Projektoranzeigen/Folien/TO/Anträge/Personen/Whatever)
 * Überblendungsanzeige (navigierbar) beliebiger externer Medien (PDF, Texte, Bilder usw.) analog "Message" - Hintergrund: z.B. der nächste Redner steht plötzlich mit nem USB-Stick da und will was eben mal schnell angezeigt haben, also Stick rein, Option anklicken, Datei wählen und am Projektor im Design eingebunden zeigen
 * Steuerung von mehreren Projektoren auf welchen unterschiedliche Inhalte dargestellt werden kann (z.B. Tagesordnung, Anträge, Seiten aus dem Internet/Wiki, Sonstiges). (praktisch wäre zu definieren,
welche Inhalte per Standard auf welchem Projektor dargestellt werden sollen, z.B. Tagesordnung nur auf Projektor #1, Anträge auf #2, etc.)
 * festlegbare Zoomstufe pro Anzeige (Antrag, Tagesordnung usw.) bzw. Memoryfunktion, dass die zuletzt verwendete Zoomstufe wieder verwendet wird
 * One-Klick-Übersichtsanzeige - mit einem Klick den gesamten Text auf eine Projektorseite automatisch verkleinert/vergrößert anzeigen und mit einem Klick wieder zur vorherigen Zoomstufe zurück wechseln
 * Widget zur Anzeige, welche Teilnehmer gerade angemeldet sind.
 * responsive Seite mit "Remote"-Seite für Smartphone/Tablets, womit man Projektor fernsteuern kann (z.B. Redner kann selbst seine PDF-Präsentation bzw. seinen Antrag scrollen/blättern, Benutzer/Gruppe muss explizit das Recht erhalten diese Steuerung nutzen zu dürfen)
 * Dashboardeinstellungen (wo welches Widget liegt, ob erweiter oder nicht usw.) nicht als Cookie sondern direkt pro Benutzer in Datenbank speicher, damit Erscheinungsbild bei anmelden an anderen System wieder passt (wenn z.B. Bedienrechner gewechselt werden muss)
 * unnötige Sicherheitsnachfragen/Informationseinblendungen (grüner Balken ganz oben) auf Wunsch deaktiviern (vollständig systemweit oder pro Benutzer/Gruppe)
 * Sicherheitsnachfragefenster an aktueller Position anzeigen und nicht immer am oberen Teil der Anzeige


## Anträge:
 * Zeilennummerierung, ein/auschaltbar (analog Etherpad oder pastebin.com)
 * Export Antragsbuch auch als navigierbares ePub und als CSV sowie als fertiges Importfile für http://pirat.ly/spicker#/info
 * Modulanträge
   * ein Gesamtantrag besteht aus 1..n einzelnen Modulen, welche einzeln abgestimmt werden
   * Module können zu einander konkurrieren oder sich ergänzen
   * die abgestimmten und angenommenen Module werden am Ende als "der Antrag" gesamt abgestimmt
 * Diff-Anzeige von zwei Anträgen/Antragmodulen
 * Splitanzeige (vertikal/horizontal) auf Projektor um zwei Anträge/Module gegenüberzustellen (separat und/oder synchron scrollbar)
 * Button für Antrag zurückziehen/Anzeige "Antrag zurückgezogen" und Button für Antrag übernehmen/Anzeige "Antrag übernommen"
 * selbst definierbare Antragsvorlagen

## Protokollfunktion:
 * Protokollfunktion a la Etherpad integrieren (Multiuserfähig)
 * je nach Benutzer/Gruppe lese/schreibberechtigt oder read-only
 * Einblendung des Protokolls am Projektor
 * PDF-Export modulweise definierbar (anhaken, was in eine PDF-Datei integriert werden soll, z.B. definierbares Deckblatt, Teilnehmerliste mit/ohne Zusatzinfo wie VCF als QR-Code, Anträge, Wahlen, Protokolle, Projektor-Folien, hochgeladene PDF-Dateien etc. pp.) mit erzeugen eines Hashcodes zum verifzieren auf nachträgliche Manipulation, damit man z.B. nach einem Parteitag eine vollständige PDF-Gesamtdatei hat
 * selbst definierbare Protokollvorlagen

## Projektor:
 * mehrere Projektoren, auf welchen unterschiedliche Inhalte dargestellt werden können (Tagesordnung, Anträge, Seiten aus dem Internet/Wiki/Tweetwall usw., sonstiges)
 * aus dem Dashboard mehrere Projektoren steuern (ev. Benutzerbezogen bzw. Gruppenbezogen => Gruppe 1 darf Projektor 1 und 2 steuern, Gruppe 2 darf nur Projektor 2 steuern usw.)
 * Standardinhalt pro Projektor festlegbar bzw. in Antrag/Wahl/etc. definierbar, auf welchem Projektor per default angezeigt werden kann
 * festlegbare Zoomstufe für Projektor pro Anzeige (Antrag, Tagesordnung usw.) incl. Memoryfunktion, dass zuletzt verwendete Zoomstufe am Projektor wieder verwendet wird
 * One-Klick-Übersichtsanzeige - mit einem Klick den gesamten Inhalt auf eine Projektorseite automatisch verkleinert/vergrößert und mit einem Klick wieder zur letzten Zoomstufe zurück wechseln


## Tagesordnung:
 * PDF-Ausgabe für Tagesordnung selbst konfigurierbar, welche Informationen ausgegeben werden (je nach Gruppenzugehörigkeit, z.B. Teilnehmer bekommen allgemeinere Informationen, Orgamitglieder alle Details, Versammlungseitung nur die für VL nötigen Infos usw.)
 * Möglichkeit von mehrtägigen Veranstaltungen (Definition Tagesstart, Tagesende und Berücksichtigung bei Zeitkalkulation in der TO)
 * Zeitangabe bei übergeordneten TOP sollte bei Zeitangaben bei untergeordnet TOP nicht mit einkalkuliert werden, wenn die Summe der untergeordneten TOP größer ist als die angegebene Zeit des übergeordneten TOPs


## Teilnehmer:
 * fehlende Teilnehmer direkt beim Antragserfassen eingeben können
 * ev. Zugriff auf LDAP-Verzeichnis für Teilnehmer
 * Teilnehmer/Gruppen exportieren/importieren zur Vorbereitung neuer OpenSlides-Veranstaltungen
 * Avatar/Bild pro Teilnehmer/Gruppe, welches auf Redeliste, Projektor usw. auf Wunsch angezeigt werden kann
 * VCF-Dateien pro Teilnehmer importieren/exportieren können und Anzeige von VCF als scannbarer QR-Code auf Projektor (auf Wunsch auch auf Teilnehmerliste usw.)

## Wahlen:
  * Wahlen über einzelne Personen und auch Gruppen von Personen
  * Wahlen über einzelne Anträge und auch Gruppen von Anträgen
  * Wahlen über einzelne $Dinge und auch Gruppen von $Dingen
  * Approval-Voting (Zustimmungswahl im Block, 2 oder mehrere Optionen [Personen, Anträge, sonstiges], Ankreuzen = Ja, Nicht Ankreuzen = Nein, leerer Stimmzettel = komplette Enthaltung, es wird pro Option [nicht] angekreuzt)
  * Meinungsbilder einreichen und Abstimmung dokumentieren (stark positiv, leicht positiv, gemischt, leicht negativ, stark negativ, ev. Anzahl/Bezeichnung frei definierbar)
  * Meinungsbilder durch (berechtigte/akkreditierte) Teilnehmer auch durch Ja/Nein/Enthaltung-Button im Dashboard möglich (de/aktivierbar)
  * Fragen an KandidatInnen einreichen


## Plug-Ins:
### Brainstorming:
 * pro Gruppe/Benutzer aktivierbares Modul Brainstorming, wo man auf digitale Moderationskarten seine Gedanken sammeln kann
 * Moderator kann diese Karten sortieren
 * Darstellung auf Projektor möglich
 * Moderation kann übergeben werden an anderen User
 * sortieren offen/verdeckt
 * Endergebnis auf Projektor darstellbar und exportierbar (PDF, SVG, CSV, MindMap/Freemind-Format)

### Veranstaltungsvor-/nachbereitung:
 * Kalkulationsmodule
 * Abrechnungsmodule
 * Erfassen/Verwaltung von Quittungen etc.pp.
