**15. OpenSlides-Entwicklertreffen | virtuell, 7.-8.1.2021**

Thema: OS4-Code-Sprint


## Teilnehmer
1. Emanuel
1. Norman
1. Oskar
1. André
1. Finn 
1. Sean
1. Gabriel
1. Joshua
1. Ralph
1. ..

## Themen

OS4-Aufgaben:
- models.yml anpassen (Synchronisationspunkte zwischen den Anpassungen wichtig)
- opentelemetry [André]
- OS4-Gesamtsystem startbar machen (example-Daten sollten geladen werden)
  - prüfen: Starten des Gesamtsystems mit allen aktuellen master-Branches
- Permission-Service 
  - Permissionstrings in permissions.yml prüfen (inkl. issue #106)
  - Anpassung Interface [Oskar/Norman/Finn]
  - Testsystem [Oskar]
- Client
  - neue Permissionstrings in Clients übernehmen 
  - ...
- Backend
  - race conditions klären (testen: 2 Services schreiben gleichzeitig, client sendet mehrere Datensätze in einem Request) 

- OS3+
- Lasttests (für OS3/3+/4) [Sean/André]