## Wünsche / Features
(in Reihenfolge ihrer Priorität und Umsetzbarkeit):

- videoJS player bei 404 des Videos nichtanzeigen // platzhalter/Bild wenn Stream nicht erreichbar sein wird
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

- [ ... ] - Menü in Dateien nicht für deligierte sichtbar - können nicht mehrere herunterladen.
- **Angeda item - Zugriffsbeschränkung in Workflow - Anträge, Wenn Deligierter den Antrag nicht sehen kann, gibt es ein leeres Agenda item, Angeda liste wirft: "getIdentifiers of undef error"**
- Von assignment zu assignment über die Voting-Notification navigieren
- Ellipsis / maximale länger in der Projector Warteliste fehlt.
- Abstimmungsergebnisse im Antrags-PDF voneinander abtrennen mit Teilüberschrift ("Abstimmung 1", "Abstimmung 2", etc.)
- Change Reco PDF in Bullet Points
- Chage Reco eines Amendments kann nicht projiziert werden (bug)
  - zurückgestellt - projector / server Anpassungen?
- Motion Detail - virtuell durch amendments Absätze scrollen
  - geringe Prio, da Amendments nun schnell genug sind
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
- Icon für Änderungsempfehlung im Titel hängt nach unten, ebenso der Favoriten-Stern; beides vertikal zentrieren -> generische CSS-Lösung nötig.
- Motion list view mit Status und Empfehlung: Empfehlung margin button anders bei Reload
  - Nachvollziehbar, Ursache jedoch unklar. nGrid? (geringe prio)
- Bestätigungsmeldung fehlt, wenn History erfolgreich gelöscht
- Übersetzungen fehlen:
  * can see the autopilot
  * Passwort-Zurücksetzen-E-Mail (serverseitig) übersetzen
- namentliche Wahlen n aus m (bei n<m und n>3). Im Einzelstimmenergebnis werden nur max 3 Zeilen (gewählte Namen) angezeigt, erst nach Reload sind alle n Zeilen sichbar (Zeilenhöhenberechnung mit ngrid fehlerhaft) -> ngrid ohne virtual scrolling nutzen
- Search-Value-Selector bei Datei-Zugriffsgruppen: virtual-Scrolling-Buffer bei sehr viele Gruppen fehlerhaft (selektieren schlecht möglich!)

## Umgesetzt:
- CSV-Import-Vorschau mit Pagination o.ä.! (5000 User lassen sich nicht anzeigen! Performanceprobleme)
  - v-scroll nötig.
- mat-select-search mit vscroll optimieren
- Angular 10, nGrid 2 stable

## Optionale eVoting-Erweiterungen:
- PDF generierung für Einzelstimmen
- spinner bei votes speichern, snackbar o.Ä. bei erfolg
- Bei Klick auf Banner direkt Filter in Poll List setzen
- Majority Service
- Assignment Poll Detail: Single Vote Assignment Tabelle mit Icons und Farben (Nice2Have)
- Direktfilter für Einzelstimmen (Dropdownlist "Filter" mit den Einträgen Ja|Nein|Enthaltung)
- Assignment Ballot leer für mehr als ca. 20 Kandidaten 