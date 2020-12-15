## Wünsche / Features
(in Reihenfolge ihrer Priorität und Umsetzbarkeit):

- Minimum amount of votes
- mat chip list in os-search-value-selector nicht responsiv
  - list of speaker component buttons
- stimmrechtsübertragung in user liste überarbeiten
  - beidseitiges übertragen
  - indikator für die vollachtgeber
  - vollmachtnehmer unter den usernamen andeuten (evtl tooltip)
- codec Probleme auf mobil
  - nachvollziehbar nur auf .openslides.com remote Instanzen; meine eigenen OpenSlides installationen funktionieren.
  - Zurückgestellt

- Navigation nach löschen eines Elementes fehlt
  - server sendet kein "OK" nach delete requests. Zurückgestellt.
- ~zoom tests integration:~
  - zoom SDK proprietär, API schlüssel erforderlich, API schlüssel muss in JS hinterlegt werden
---
- mehr responsive design für Autopilot (z.B. RL-Buttons)
- Error Service überarbeiten
- Sprache in local Store speichern
- Zeilennummern von Anträgen im Amendment Create Wizzard.
- Tab schließen verhindern wenn in Jitsi Konferenz
- chat in OpenSlides ( über Jitsi (?) )
- TN-CSV-Import optimieren: zusätzliche Felder (z.B. neue Gruppe) zum vorhandenen Nutzer _ergänzen_
- ÄÖÜ in Settings Input Feldern sind nicht zu erkennen (CSS)
- Übersicht über Jitsi-(Workshop)Räume, z.B. anzahl der TN pro Raum (wie bei https://yotribe.io/)
  - mit jitsi-meet nicht lösbar, benötigt prosody plugin um räume abzufragen
- Tagesordnung optional inkl. Topic-Beschreibung als PDF exportieren
- mxGraph / OS for Workshops (heavy) (X Prototype unter branch: sean/integrate-mx-graph)
- mute-indicator in user-liste (jisi)
- Convergence Server / Colaboration (heavy)
- Ellipsis für Projector
- iOS warnung für Jitsi einbauen
- Schlagwörter in der Tagesordnung per Mehrfachauswahl hinzufügen/entfernen
- Voting: Sprungmarke zur Abstimmung
- "alle Änderungen anzeigen" ergänzen um "nur offene Änderungen anzeigen"
- Stimmungsbilder in Agenda aka Wahlen in Topics mit beliebigen Strings statt Teilnehmern
- für Wahlen mit nur 1 Kandidat mit YNA: Kreisdiagramm anstatt Tabelle anzeigen

#### zurückgestellt
- Pro Nutzer optional eine Grafik zuweisen, die vor dem aktuellen Redner angezeigt werden kann (z.B. Flagge)
- neues Recht (can_see_list-of-speakers) um Redelisten-Buttons auszublenden
- Benachrichtigung über neue Anträge
- Default-Beamer pro Nutzer speichern
- Jitsi-Sound (beim Ein-/Austreten) ein/ausschaltbar
  - keine möglicchkiet hierfür im jitsi frame

## Probleme/Optimierungen

- Ellipsis / maximale länger in der Projector Warteliste fehlt.
- Motion Detail - virtuell durch amendments Absätze scrollen
  - geringe Prio, da Amendments nun schnell genug sind
- Flackernde Autoupdates:
  - Projector List View wenn Motion Updates reinkommen
- Agenda Topics werden in falscher Reihenfolge angelegt
  - 1. Topic anlegen
  - 2. Topic anlegen
  - 3. Topic anlegen
  - 3. Topic löschen
  - 4. Topic anlegen mit Elternelement = 2. Topic
  - 5. Topic anlegen - ist vor dem zweiten Topic in der List view
    - weight ist 1000 in allen topics
- Teilnehmer löschen, der Kandidat einer Wahl ist -> Fehler in der assignment-detail-Ansicht
- Icon für Änderungsempfehlung im Titel hängt nach unten, ebenso der Favoriten-Stern; beides vertikal zentrieren -> generische CSS-Lösung nötig.
- Motion list view mit Status und Empfehlung: Empfehlung margin button anders bei Reload
  - Nachvollziehbar, Ursache jedoch unklar. nGrid? (geringe prio)
- Bestätigungsmeldung fehlt, wenn History erfolgreich gelöscht
- Übersetzungen fehlen:
  * can see the autopilot
  * Passwort-Zurücksetzen-E-Mail (serverseitig) übersetzen

## Optionale eVoting-Erweiterungen:
- PDF generierung für Einzelstimmen
- Bei Klick auf Banner direkt Filter in Poll List setzen
- Majority Service
- Assignment Poll Detail: Single Vote Assignment Tabelle mit Icons und Farben (Nice2Have)
- Direktfilter für Einzelstimmen (Dropdownlist "Filter" mit den Einträgen Ja|Nein|Enthaltung)
- Assignment Ballot leer für mehr als ca. 20 Kandidaten 