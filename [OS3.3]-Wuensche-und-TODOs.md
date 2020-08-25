## Wünsche
- TN-CSV-Import optimieren: zusätzliche Felder (z.B. neue Gruppe) zum vorhandenen Nutzer _ergänzen_
- Übersicht über Jitsi-(Workshop)Räume, z.B. anzahl der TN pro Raum (wie bei https://youtribe.io/)
- Tagesordnung optional inkl. Topic-Beschreibung als PDF exportieren
- CSV-Import-Vorschau mit Pagination o.ä.! (5000 User lassen sich nicht anzeigen! Performanceprobleme)
  - v-scroll nötig.

## Probleme/Optimierungen
- Angular 10, nGrid 2 stable
- Chage Reco eines Amendments kann nicht projiziert werden (bug)
  - zurückgestellt - projector / server Anpassungen?
- Motion Detail - virtuell durch amendments Absätze scrollen
- Flackernde Autoupdates:
  - Projector List View wenn Motion Updates reinkommen
  - Chart.js animationen flackern
  - Redeliste Search Value Selector wird komisch
- Agenda Topics werden in falscher Reihenfolge angelegt
  - 1. Topic anlegen
  - 2. Topic anlegen
  - 3. Topic anlegen
  - 3. Topic löschen
  - 4. Topic anlegen mit Elternelement = 2. Topic
  - 5. Topic anlegen - ist vor dem zweiten Topic in der List view
    - weight ist 1000 in allen topics
- Teilnehmer löschen, der Kandidat einer Wahl ist -> Fehler in der assignment-detail-Ansicht
- Icon für Änderungsempfehlung im Titel hängt nach unten, ebenso der Favoriten-Stern
  - beides vertikal zentrieren
  - generische css-lösung nötig.
- Motion list view mit Status und Empfehlung: Empfehlung margin button anders bei Reload
  - Nachvollziehbar, Ursache jedoch unklar. nGrid? (geringe prio)
- Bestätigungsmeldung fehlt, wenn History erfolgreich gelöscht
- Übersetzungen fehlen:
  * History löschen Dialog
  * TN aktiv schalten (Multi-Action-Dialog)
  * Passwort-Zurücksetzen-E-Mail (serverseitig) übersetzen

## Optionale eVoting-Erweiterungen:
- PDF generierung für Einzelstimmen
- spinner bei votes speichern, snackbar o.Ä. bei erfolg
- Bei Klick auf Banner direkt Filter in Poll List setzen
- Majority Service
- Assignment Poll Detail: Single Vote Assignment Tabelle mit Icons und Farben (Nice2Have)
- Direktfilter für Einzelstimmen (Dropdownlist "Filter" mit den Einträgen Ja|Nein|Enthaltung)
- Assignment Ballot leer für mehr als ca. 20 Kandidaten 