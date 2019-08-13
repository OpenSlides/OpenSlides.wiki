# OpenSlides 4

... mit Zwischenschritten

## Features
Ergebnisse aus einer Brainstorming-Sitzung zu Must-Have-Features und zu neuen Größenordnungen

### wiederkehrende Sitzungen
* OS - Manager wird durch eine _Meta-Instanz_ ersetzt.
* Die Meta-Instanz hält alle Nutzer und verwaltet Organisationen (z.B. die Meta-Instanz einer Partei hält alle Untergruppen). Jede Organisation kann sich frei _Termine_ erstellen, die den aktullen OS3-Instanzen entsprechen.
* Es sollen einfach Termine angelegt, gelöscht und kopiert werden können, sodass man sich eine Vorlage erstellt und diese wiederkehrend für alle weiteren Termine nutzt.
* Dashboard zum Aussuchen einer Organisation; Organisations-Dashboard zum finden eines Termins.
* Innerhalb eines Termins gibt es wieder Autoupdates und pro Termin eine History
  * Taggen von Historypunkten ("Snapshot erstellen")

[Schaubild zum Konzeptdiagram auf Draw.io](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=OS%204%20DB%20Konzeot.drawio#R7Vpdd5owGP41XG4HAli8rB%2Frdk677axdZ3uzk0GErJG4GCvs1y%2BYIB%2Bhas%2B0eGhvlPchCeR58n6YaNjDWXLB4Dy6ogEiBjCDxLBHBgB9zxKfGZBKwAWmBEKGAwlZBXCN%2FyIF5s2WOECLSkNOKeF4XgV9GsfI5xUMMkZX1WZTSqpPncMQacC1D4mO%2FsABjyQKTLPAPyIcRrx2YwbztgpYRDCgqxJkjw17yCjl8mqWDBHJqMtpkf0%2BPHF3814MxXyfDve3ZHq1Avf3o%2FHNp4fbgXf18PMdkKM8QrKsznfB05wBMYwgWxiDVYQ5up5DP7uzEnILLOIzIixLXMLFXCowxQkSTx2owRHjKHnyra0NF2IJITpDnKWiiergKPbSqrkqpMihqKRCjkElfrgZtyBIXCiOnsFXT2cnEMtFmZTxiIY0hmRcoANGl3GQ8TEyhVW0uaR0rpj7jThP1dqHS06rvKIE80nW%2FT1wlXlXujVK1NBrI82NWMx3Ujbu1kO4uVl0W1t5PznBbFbbFRMk0CXz0RaybOWukIWIb2nnNK8Ahgjk%2BLH6HgdX9OxN0cMr6rapqK3FtC8sFIDhDm4uP4uLieEK1Pz%2B7XKiiS8iFa9qteCMPqAhJZQJJKZxtgKmmJAaBAkOY2H6glUk8EEW97BIJOfqxgwHAXkqjFaX1AECp1cNnK4eOC27IXKCY0VOS08sB3Mjq%2BRDJZdqdqMDuoOzpzt4bbqDZW%2BNcGr1HkmL7VKcQETbV8J%2BqxI6LUp41hkNLbNNER0tLV3sCok76u0DZAmrV00TXsv1tauTBE6OJAu0zJKnsQS7W8jUfwL2dPLBSxYyfY38Xx0m362S32%2BZ%2FHxXqMS%2B32H2nd2B52Xp1%2BOzXpnEwXm275bRSOBigf2mgLw78euslGbtNsw6x%2FZO5%2BoJXykWD96QbpvNKTEfQZYjqlN5v602juNtH0eWK9o4a102k%2F4PqXoNUvVI5hhTun5PX619Af9ZZruQQhp7OjXNjIAC6oXZ903eWbyM7C%2Fx7jqfbdX1e%2B%2B27H1nrynv2%2B7J8a%2FXXR1O%2FfaZnRN%2BOgroxVeH07%2BjZaK2%2BQd6%2BdVQAJzQedHmOK6tn2r5DJ6Zhk3T95vS8Gjw%2BvJwzQv2PAI8ng%2B8nQEa%2B%2B%2FNgX2PjECrp4Dg7RjwKKK2ehAI9JPAW8RWkPBlHHY3YPZrKdDSA6b3ogFT3%2FmWB7LnRulQNtkcyq6Nujpt7%2Fk2pR2rqfY6XiWh771IGgdlGtMyjenp0dhwwHAoGoVZ%2FJtKbqMU%2F0izx%2F8A)

### Voting (->Abstimmungen und Wahlen)
Dieses wird höchstwahrscheinlich schon zu 3.1 umgesetzt und in den Master integriert. Dies erlaubt eine umstrukturierung des polls-Modules und eine weniger abstrakte Beschreibung der Daten. Unterstützung von:
* namentliches Voting: Speichern von Nutzer zu Stimme, direkt sichtbar, im Nachhinein Pseudoanonymisierung durch Löschen von Nutzerreferenzen.
* pseudoanonymes Voting: Nutzer werden zur laufenden Wahl in der DB gespeichert, sodass doppeltes Abstimmen verhindert wird und der Nutzer sieht, wie er selbst abgestimmt hat. Stimmen sind nur für die jeweiligen Nutzer sichtbar. Die Nach Beendigung werden alle Referenzen gelöscht.

Für weitere Informationen siehe TODO [Altes Voting-Plugin Konzept]

Weitere Features:
  * Stimmen gewichten
  * Weisung + Mandate / Verträter (später umzusetzen da sehr komplex)

### User Komfort
* persönliche Benachrichtigungen
* persönliche Objekte, wie z.B.:
* User-Label statt Tags
  * Farbe, Tagname
  * Zuweisbar zu Anträgen, Topics, ...
  * Es muss nach Labels sortierbar und filterbar sein
* Erweitertes "personal Note" für mehr Objekte.
* User "Dashboard", alle Interaktionen mit OS in einer Seite darstellen

### Protokoll (Im Core statt als Plugin)
* mehrere Protokolle müssen angefertigt werden können
* Wählen, Agenda, Anträge, Nutzer, auswählen; gutes Menü, um passende Objekte schnell zu finden
* Freies Anordnen und ergänzen von Freitext
* Exportierbar als
  * PDF
  * XLSX
  * Vorschau in der UI anbieten

### Externe Login-Dienste
* SAML, ...

## Backend
Mit der monolithischen Struktur sind lediglich vertikal Skalierbar. Dies führt aktuell zu Performanceeinbußen ach schon für mittelgroße Instanzen. Mit den neuen Meta-Instanzen wird es eindeutig, dass die Struktur dynamischer hinsichtlich der Skalierung, Featureabspaltung und Development/Deployment werden muss

## Docker und Infrastruktur
* Docker compose zum zusammenstellen des neuen Stacks
* Docker Swarm/Kubernetes zum skalierenden Betrieb
* Erweitertes Logging
  * Wie viele Autoupdates pro Sekunde? Aufgeteilt auf welche Termine?
  * Auslastung von CPU/RAM -> Dashboard
  * Requests/sek; Round-trip-time
  * Redis queries/sek aufgeteilt nach a) Terminen b) collections
  * Aktive Nutzer, Anzahl WS-Verbindungen, In- und Outgoing-Traffic, durchschnittliche Kompression für WS

## Stack
Woraus besteht aktuell das Backend?
* Authentication
* Views (Behandlung von Requests); da SQL verwendet wird zwangsweise auch Serializer.
* Channels zum Verteilen von Nachichten zwischen Workern
* Redis: Halten von Daten (temporär)
* DB: Persistenter write-back Speicher
* Nginx: Proxy und Load-Balancer
* Consumers: WS-Verbindungen

Scenario: Deutlich mehr lesende Operationen als schreibende -> Lawine an Autoupdates nach einer einzigen Schreiboperation. Beim Schreiben kann mehr Zeit benötigt werden, die Daten aufzubereiten, sodass das Fanout der Daten schneller erfolgen kann. Splitten von Services, um einzeilne Dienste besser Skalieren zu können.

Stack nach Datenpfad:
* [Schaubild](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Untitled%20Diagram.drawio#R7Vzfc6o4FP5rfLQDhAA%2BtrU%2FZmfv3M7t7na7LztRU2WKxIXYav%2F6DUIUEiyRQkTvfWnJASN8%2BXLOd06CPXA9X91FaDH7RiY46FnGZNUDw55lmabrsX%2BJZZ1aHM9JDdPIn2QX7QyP%2FgfOjEZmXfoTHBcupIQE1F8UjWMShnhMCzYUReS9eNkLCYrfukBTLBkexyiQrU%2F%2BhM5Sq2e5O%2Fs99qcz%2Fs2mM0jPzBG%2FOHuSeIYm5D1nAjc9cB0RQtOj%2BeoaBwl4HJf0c7d7zm5vLMIhVfkAtq7B2%2BMd%2BnNKjI%2FV99W%2Ff%2F3zW9%2FJbu4NBcvsibO7pWsOAeuGoc0aV%2B8zn%2BLHBRonZ97ZgDPbjM4D1jLZoXxH2U2%2B4YjiVc6U3eEdJnNMozW7JDsL%2BLhndAGDDOj3Hfg2hKltlgOeX4ey8Z5uu95Bwg4yVA5ACHrdRsiE9gUswcgowchsCSNQDVFEluEEJ50YWmCyjSJMtiFhNCiBiF%2FWOESWBNH9Zf8hIqu1BBV7QlrEI8Kx%2F4FGmwsS%2BBbED%2BnmDuFVDw6ZBS0piVPnmXwABf40ZMcBfkm6SmDzmU%2B7zMyUJIDHDH8%2FnP6RNIZ9uyHcBXpCGXe3BHerLdztamoyx7xIDl8CvLpMQgZDAoeT7HA4DlAc%2B%2BPiiDCAovXf2XBsGs9Jg83ErDlc5U8O11lrL8IURVNMq%2BcYnhTilTwOOaDLfAC3RThA1H8rRrky9LNveEgol%2FNCABaG2RHGLybLaIyzD%2BWDktiPV%2ByHd8v7SWGR%2BtlQYfvQX3DuEjtu2IzAMzb8uGc5QTJ5RhE7miZHP%2FB%2FSxyziXdWM9aCxSGw5WjilRAJtDVjne4FE2ALMddTiybAawkjV8LoCY9iHLFHOi9yAigiPzhuPFFQg7rZ6UjsBMdl5%2BBnYacjsnNgHZedXHx9mqzspE1IwiRpmaB4tuGrqcjNjogQ2yvCbxk1VYhjVHTUsgwxzYOGrVyRrny6EaQXFsyaz7lTOz2aNLgc3cnYnXJ9LgjXA2Vsini1jK2Uu063mCa42EFNooGB4DBczURTyNTViabOsy%2FzpSs8gM3wAAIxcGjmgUJarM4D9xwcjtcpom0Tah6RanscoR4jVbjaZpqcYktM4wWYGV6hKQkTzYcjn30z04tb6wM3WXrqh%2B6eAciNv2mVEMAz9o%2F117SdnBh%2Fw3GMpkzWyrWKx3VM8VyC%2BqTltj0QikWWPCZlcru1UoUp5%2BFawmnOiwJXkx91FP0on%2FAddaS26P%2FqOlKgO2SrrEMpV60bir6nxgZRd22XmU%2BODXKNRbfncSxNnsc7Ta6djefhUbZLNU9gC4sWJVKgrOYJ25ICllzCuUUhWdL%2BE4lek8KnqNAkDE9am0kDAuRlJNMoGZHWaqGcpV2irViqPz5t5YLQT0VbaUCOT9smSjM1dd5OEYADajr1IzuP2JWhnaPd0dAOmwrttu7QflgCe%2BrrRUJNp7Yic8Rh01xUs5rIBbWW8TuuzWtPYDGhtMVaU9tMaDQPdDq9dKgeLazzJNuxowXndtObKbseN6AgEqEo%2FpS9hdiR7gGUk9RkZw4Zv%2BJkV6PxsWR%2FrgMfh%2Be2yVEM%2FdsdH3mdb5dQqDWdDzqYnpriqqOriJK4%2Fbc5lOT89HJJZ%2BwRGXGoT0J27hFHbz4D5awIazrFekrp%2BiPQStgDVnK7vZUedmytn6f8fKgdp6Y%2BsITpq3kbG1DYuv01hlwYhiuwZOBVFTWS1kNuQ0Gx0qFlE5OlyEzuR7vCTCG7AWIdsi4zdadJQK5zfMMTH734jJf7I4j2VQ2F8Fu256S98CsXGq4CMoopiWS0%2BNQerwOfwRZVQzZK8f19tDWg8et0g%2Fr3JWW94OawFaQNKHmFwymBtrXtPKBu5h6zuUJrlX%2FNKk9Z6hSNtpyi6roun7wdcYrCJHXq7swTNq87mmuI%2FOuaqBz1WWA2TeVAmjSkgNzZjaG%2F6Jfvh%2FEBrXOXZSnU3ts1hcjP08cdm9Mem%2BV2yWI8i%2FT983yBU8zaTb48ULGo3N471%2FIS5g%2BmtmTYu60YXKFaVybHtEoGW1axzI3Gfkxx%2BNEDt%2FvxRdFEi4B1hfcjQAlkZTt0HdgWZHVXyjSorH0ay4T5gLltiRGzfuTjPKoMfXwi%2Fwp9TUYnKNc0769QfGoJlVv9Sx9avSNssj6pMP2zaWzum8afrZjaBYdxYYBaRaz6HgCq5l6wW%2B%2FfOcLPjpjiO%2ByqLsAV3vg1NZdKYZOl0oNilVlMry6Mqjr7p%2FVT9aRPA1k7Fq5Ejkmv3tUlq%2FRDXm2TVWGXWFc8q0jvQS161ycrD3mnRlZHEEXSSwbKZK1aM6hNVtbc%2FVpievnuNyfBzf8%3D)
* Request wird duch ein Nginx/HA-Proxy an mehrere Webserver verteilt. Diese behandeln den Request und schreiben Daten zurück zu Redis.
* Redis wird als DB verwendet, jedoch werden die Daten anders vorgehalten
* Blobstore (oder ähnliches, noch nicht genau befasst) zum Halten der Mediafiles. EInen eigenen Service zum Ausliefern der Dateien.
* Wide-Column-Store (z.B. HBase, Cassandra) für History und mögliche Analytics
* Autoupdates werden durch ein Messagingsystem (RabbitMQ vs. Kafka; steht noch aus) an Fanout-Worker verteilt
* Fanout-Worker nehmen nur die Rolle eines jetzigen Consumers ein: Diese halten Websocket Verbindungen, verteilen Autoupdates und stehen in direkter Kommunikation mit den Clients. Diese verteilen auch Projektordaten und Notify; Notify kann auch über das Messagesystem behandelt werden.
* Authentication Service: Schmales Interface zum Abfragen von Sessiondaten und bereitstellen Session-Management (TODO: gute Integration in HA-Proxy möglich?). Eigene DB zum Halten dieser Daten (z.B. Redis)

## Technisch
* Keine Pluginunterstützung mehr; Große Features (z.B: Voting; SAML) lassen sich über eine settings.py-ähnliche Datei an und abschalten.
* Autoupdates pro KEY (datensparsamkeit)
* neuste Autoupdates (inkl daten!) in Redis vorbereiten nach einem Schreibzugriff. Mit TTL versehen. Autoupdates können von Fanout-Workern dann entweder direkt aus Redis gelesen werden (cache hit) order müssen auf den Daten aufbereitet werden, falls zu alt (cache miss, wie aktuelle Implementation)
* Durch vorberechnung in Webservern und einer (erwartet) höheren Latenz des Systems müssen die Autoudpates als Request-antwort gesendet werden.
* Messaging-System nicht nur für Autoupdates und Notify:
  * Broadcasten von Events, z.B. Infos über geänderte Objekte -> Ein potentieller Nutzerservice kann diese Verarbeiten und nutzerdefinierte Benachichtigungen erstellen.
  * Projektorservice: Aktualisieren von Projektordaten und verteilen an Fanout-Server
* Umorganisierung im Redis: Kein JSON mehr speichern, sondern Keys eines Objektes direkt in Redis. Keine nested-Strukturen mehr, kein Reverse-Mapping gebraucht, da der Client das kann.
* Im Server vorgesehen: Kopieren von Terminen -> Tools zum Im-/Export von Terminen (äquivalent zu Instanzen in OS3)