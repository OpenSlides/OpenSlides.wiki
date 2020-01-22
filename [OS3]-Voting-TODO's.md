- Detail seite für polls
  - Naming der Ergebnistabelle (plus Icons aus OS3)
- Majority Service
- Projector stuff for polls
- genau definieren, wann wer was sehen darf und entsprechend umsetzen
- tooltip für icons in poll list
- Assignmentpoll-Detail
  - Ergebnisse für Admin auch schon in State 3 einsehbar (plus Diagramm)
  - Diagramm erstellen für "only yes"
  - Named voting mit method=votes
    - max n Kandidaten auswählen
    - Globales Nein/globale Enthaltung beachten
- Motionpoll-Detail
  - Header in Motion-Title ändern
- Naming der "ChangeState"-Chips (Motionpoll)
- Breadcrumbs: Buttons statt Text nutzen (bspw. ButtonGroup vom Material Design)
- Config für Default-Gruppen bei Polls
- Client: Yes/No bei MotionPolls entfernen (nur Y/N/A) (Server done in https://github.com/OpenSlides/OpenSlides/pull/5179)
- Typ des Polls nach pseudoanonymize auf pseudoanonymize ändern? (Namenstabelle etc macht dann keinen sinn mehr)

Optional:
- PDF generierung für Einzelstimmen
- spinner bei votes speichern, snackbar o.Ä. bei erfolg
- Bei Klick auf Banner direkt Filter in Poll List setzen
- Diagramm neben der Ergebnistabelle
- Bug: Votes-per-user-Tabelle updated momentan nicht nach pseudoanonymize, da die Detail View kein Update für die neuen votes bekommt

Gabriel:
- Diagramme für Assignment Polls
  - Named/Pseudo: Kreisdiagramm

Joshua:
- matrix/tabelle mit einzelstimmen filterbar machen (an mediafiles-list orientieren)
- Assignment Poll
  - Kandidaten nur nummerieren, wenn Haken gesetzt