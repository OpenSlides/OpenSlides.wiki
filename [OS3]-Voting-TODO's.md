- Permissions: genau definieren, wann wer was sehen darf und entsprechend umsetzen
- ChangeState Chips:
  - Naming der Chips (Motionpoll) (nicht neuen state namen nehmen, sondern aktion: "start" vs. "started")
  - Sicherheitsabfrage bei State-Wechsel, wenn Votes vorhanden sind
  - Sicherheitsabfrage beim State-Wechsel in Wahlgängen
- Bug: Neuladen bei Navigation von der gemeinsamen poll list
- Motion Poll PDF reparieren
- Analog/eVoting als eigene Klassen und nicht nur als Property
- Ballot Paper PDF in dot-menu bei Assignment-Wahlgang
- Config für 100% Base wird nicht ausgelesen (Assignment Poll Form)

Optional:
- PDF generierung für Einzelstimmen
- spinner bei votes speichern, snackbar o.Ä. bei erfolg
- Bei Klick auf Banner direkt Filter in Poll List setzen
- Bug: Votes-per-user-Tabelle updated momentan nicht nach pseudoanonymize, da die Detail View kein Update für die neuen votes bekommt
- State chips: nicht mehr clickbar, dafür actions buttons daneben
- bei Y/N/A für assignment einzeln pro Kandidat abstimmen (auch leere Zeilen erlauben)
- Majority Service

Gabriel:
- Assignmentpoll-Detail
  - Diagramm erstellen für "only yes"
- Naming der Ergebnistabelle (plus Icons aus OS3)
- Result-table: Statische Tabelle statt Data-table

Joshua:
- Projector stuff for polls
- bei analog poll nur Created und Finished als states
- Config für Default-Gruppen bei Polls
- Poll-Methode bei Motion Create/Update komplett entfernen (Client)
- VScroll/Ngrid + Filter für Einzelstimmennachweistabelle
  - Beispiel: https://shlomiassaf.github.io/ngrid/stories/action-row
- Reihenfolge der Assignment polls?

Testing:
- Assignment Poll
  - Kandidaten nur nummerieren, wenn Haken gesetzt
  - Named voting mit method=votes
    - max n Kandidaten auswählen
    - Globales Nein/globale Enthaltung beachten
  - set default votes_amount from underlying assignment
- gemeinsame poll list
  - namen von motions + nummern
  - tooltips bei icons