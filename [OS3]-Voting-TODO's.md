- Detail seite für polls
  - Naming der Ergebnistabelle (plus Icons aus OS3)
- Majority Service
- Projector stuff for polls
- genau definieren, wann wer was sehen darf und entsprechend umsetzen
- tooltip für icons in poll list
- Assignmentpoll-Detail
  - Diagramm erstellen für "only yes"
- Naming der "ChangeState"-Chips (Motionpoll)
- Config für Default-Gruppen bei Polls
- Bug: Neuladen bei Navigation von der poll list
- Sicherheitsabfrage bei State-Wechsel, wenn Votes vorhanden sind
- Poll-Methode bei Motion Create/Update komplett entfernen (Client)
- Motion Poll PDF reparieren
- Result-Table als Statische Tabelle und nicht als Data-Table
- VScroll/Ngrid + Filter für Einzelstimmennachweistabelle
  - Beispiel: https://shlomiassaf.github.io/ngrid/stories/action-row
- Analog/eVoting als eigene Klassen und nicht nur als Property
- einzelne Requests für abgegebene Stimmen bei Assignment eVoting
- Ballot Paper PDF in dot-menu bei Assignment-Wahlgang
- Sicherheitsabfrage beim State-Wechsel in Wahlgängen
- Kritischer Fehler: AutoUpdate zerstört Formeingabe
- Config für 100% Base wird nicht ausgelesen (Assignment Poll Form)

Optional:
- PDF generierung für Einzelstimmen
- spinner bei votes speichern, snackbar o.Ä. bei erfolg
- Bei Klick auf Banner direkt Filter in Poll List setzen
- Bug: Votes-per-user-Tabelle updated momentan nicht nach pseudoanonymize, da die Detail View kein Update für die neuen votes bekommt

Gabriel:
- Diagramme für Assignment Polls
  - Named/Pseudo: Kreisdiagramm

Joshua:
- Assignment Poll
  - Kandidaten nur nummerieren, wenn Haken gesetzt
  - Named voting mit method=votes
    - max n Kandidaten auswählen
    - Globales Nein/globale Enthaltung beachten
  - set default votes_amount from underlying assignment