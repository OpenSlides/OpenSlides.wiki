# OpenSlides 4

... skalierbar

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
* Development mit/in Dockerumgebung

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
* [Schaubild](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1#R7Vxdd6M2EP01fnQOIMDwmO%2B0mz2bs2l3u33pkW3FpiEoATmx8%2BsrjMAgyUHGfNnpS4IEls3V1dzRzMAAnD8tr0P4PP%2BKp8gfGNp0OQAXA8PQ9ZFD%2F8U9q6THduykYxZ6U3bRpuPee0esU2O9C2%2BKosKFBGOfeM%2FFzgkOAjQhhT4YhviteNkD9ovf%2BgxnSOi4n0Bf7P3pTcmc9dqWuTlxg7zZnH21AQC7wSeYXs1uJZrDKX7LdYHLATgPMSbJ0dPyHPkxeikwyeeutpzNflmIAqLyAfhyrd3%2BdvPif7m6Hq5%2B2HB1Mxy6ySiv0F%2BwO2Y%2FlqxSCOgoFG3aOHubewTdP8NJfOaNTjjtm5Mnn7Z0esiGQiFBy62%2FUc%2FunHIG4SdEwhW9JP2AxsBidDFc1n7bgG%2BMWN88h7vD%2BiCb71k29AYResBAkQOEjHPwen8N%2F5xh7X35bfnPj79%2FH9pa7QgJcEhA24qQrVsFhIA7EhAyLUtEKL2udoQsp98I6ZZ5YkkwkrDI1RvCCJRDFOJFMEXxIForMI20IkymuNJcCURmUwvNECC6OR3ehXi5EqCid0iKeIQo8t7heH1BDN8z9gKy%2FoXW2cC6oD1wQXCUyEv8Aeh7s4Ae%2B%2BghHiqGzaNW%2F5R1ExwDHlH8vWD2R9y4GJo14c7R0xJxlxk4oynczXJqUuV6jg8ffLQ8jUWVIoGCKTu8mPgwirxJcUYoQOHqLzYd68avuEFXImteLPMnL1astRVhAsMZIuVrDE0Lii7OQw5omQ1I%2B0LkQ%2BK9Fv0AGfrsG%2B5iyuWskFlUMpubvwgvwgliH8qrNj%2BOWxwHWMVxEliEcdZUyG56D%2BMusOOSrgg0p9OPBobtx4tnHNKjWXz0Hb0sUEQX3lGtWMsuToEpqokjIRJozCXpn5jYJqe5jpqaAKchjEYCRj%2FROEIhvaXjIqdt8ci73eqJgjfYNjtdgZ2gW3aKu64jZafLs9M1umVnGlf4cLOycW0CHMSblimM5mu%2B6orc7IkTMnKK8BtaRS%2FE1UoGatgN0fWdpk3ukS49snZITwyLNX%2FlTm380biRuqMbN3bjuf4qOK47urEJ4uVubKm7a%2FeLaZyJdSu7u5zBGLVMNIWdujrR1Hm2N1%2F6wgOrHh44gBeOlnmgsC1W58HoGAyO0yuiWTanSJUtDhePESJcTTNN3GILTEsDMHO0hDMcxD4fCj36zdRfzHrv0i6jnfjhaMsE5OZfNyQEaCxUr4sb468oiuCMurVirOJ%2BFRH0JEB90O62w6VPgC6GKmTudmOhCl3ch7cipzkrCkYt2VFb0Y6mc9JTQ2ry9q%2BqIQVtS7ZKHko5al2T%2Bh4aG3i%2FK0vEHxwbVDLbzVoe22jJ8jiHybWjsTypl9OnmKdtFV0B0xDdM1nM02rKFTDEEM4VDPCCDH%2Fi8DEOfPIemoDhQftmwoQA0TfLyl9aiYWmLO0TbflQffe0FQNCn4q2woR0T9vd9hSHHsIf1SSSrl4yUMMiCRREskqhSd8n0OEWkMUvDOWQKD9Qy14OEAU8zlriySOKKz609wX9c%2B57KDi2AhB%2BDdqaKEq62aYNBKJ0ny7InN4ihYR4OKDn7lH46k0kVTqdizxwiq4QUMWTL6KqD88dgrBtVMHJd57ZZnO3FFLpvtCSh%2FZVcgdGl6aViliBR4ZtVzOtwCgSsu30NlAo6dqPfieaNuIo6DplJIxbd7lEw3ZmNpbcNBQpnFqGnoh%2BFlHPqjYrij7PTJMP1TfNTNHZ%2FoqmHnzwKC9zGtOxouicQksVRZaMak5RxGj0mY%2FHEcGhCFe6ticr36O4heWYjROAb8dZB5w8ztawf1sQOgqqD1yDf1IgTY7nwLUl2DaW6ANVY7sRXS2kUgJAb1Owy82iJOL70eNdPbGKnFG0KxeHcOO0vJNNv66O1MKQKrOuKytp3BAUubcVI6l4%2FE%2B%2FeBzKB7jKXcY2vB%2F83OL3pPq1YXMyYr3clkTpqdQPj%2FPJDsBXmSlGm5t7GEssO%2FtO3S0R9n57DLrGxaqyqpOuXAZT9GOpHY28iKDgfQCutgMMw2k7Liz%2F7DOQYCYr3kmzqPVjVrWgogU3a5uTpVt5ycxavGZW176USKXily7lvogfZ%2Boqqx%2Fgnilo2%2FuyxITczRmMDm1TpWtG6XPArVpIq84QqIIFYCtZ37aSP6qsMQs240QDlUJZ1Y2ApVpxY%2FWrOt%2FlHkrW%2BSfcVI0A1SrOc2o5YmrVGTHdSa%2F04ibrRCuN5X8URlXf%2BrXA1p5JlkAyoTS%2FMl2FN300TVeFmoW%2BGFee4G4lglena6p6h0ZX1ympQlRnK%2BerCdmD%2BtgqjRqKMYC7EP%2BLHgkOB7XG%2FPd6VxT%2FWoZWY%2F5S3Ko%2BO9jcfkm6QPYpVO%2BsigbUVAbVXuxYSpGqjxXuRBHukZdPQ5IRF0Ex%2BTjdgZBEYSe2P0m4pxOaS3CpEKvUKUgh6DkDDy%2FDJSWgwuZqXwLqg4KTqVwQlSdfRsXG6ZfWzpYmXD9zgqsu9ol7pY5yIHu5p5n4pGKkGZLXUDYV4pMC2%2BN4fuOq8hHTyhPZRpfLurZ13fXClr18SZJ66zqlvN8bjLnMZ1bAl3%2BDcUMpZTnoslcnJSXhFICgAL39sojfRn0Wz8CQYXhKr1jDmJ1N68hv8YxahmguVphf%2BhGMKOIRguFEcv6LN4YBlFWmJz30RpPfVl%2FB%2Bn62nNtYWJLXG9YVaqDNzTvBk5W3ebU6uPwP)
* Request wird duch ein Nginx/HA-Proxy an mehrere Webserver verteilt. Diese behandeln den Request und schreiben Daten zurück zu Redis.
* Redis wird als DB verwendet, jedoch werden die Daten anders vorgehalten
* Blobstore (oder ähnliches, noch nicht genau befasst) zum Halten der Mediafiles. EInen eigenen Service zum Ausliefern der Dateien.
* Wide-Column-Store (z.B. HBase, Cassandra) für History und mögliche Analytics
* Autoupdates werden durch ein Messagingsystem (RabbitMQ vs. Kafka; steht noch aus) an Fanout-Worker verteilt
* Fanout-Worker nehmen nur die Rolle eines jetzigen Consumers ein: Diese halten Websocket Verbindungen, verteilen Autoupdates und stehen in direkter Kommunikation mit den Clients. Diese verteilen auch Projektordaten und Notify; Notify kann auch über das Messagesystem behandelt werden.
* Authentication Service: Schmales Interface zum Abfragen von Sessiondaten und bereitstellen Session-Management (TODO: gute Integration in HA-Proxy möglich?). Halten von Nutzerdaten (globale Nutzer für Orbanisationen) Eigene DB zum Halten dieser Daten (z.B. Redis).

## Technisch
* Keine Pluginunterstützung mehr; Große Features (z.B: Voting; SAML) lassen sich über eine settings.py-ähnliche Datei an und abschalten.
* Autoupdates pro KEY (datensparsamkeit)
* neuste Autoupdates (inkl Daten!) in Redis vorbereiten nach einem Schreibzugriff. Mit TTL versehen. Autoupdates können von Fanout-Workern dann entweder direkt aus Redis gelesen werden (cache hit) order müssen auf den Daten aufbereitet werden, falls zu alt (cache miss, wie aktuelle Implementation)
* Durch vorberechnung in Webservern und einer (erwartet) höheren Latenz des Systems müssen die Autoudpates als Request-antwort gesendet werden.
* Messaging-System nicht nur für Autoupdates und Notify:
  * Broadcasten von Events, z.B. Infos über geänderte Objekte -> Ein potentieller Nutzerservice kann diese Verarbeiten und nutzerdefinierte Benachichtigungen erstellen.
  * Projektorservice: Aktualisieren von Projektordaten und verteilen an Fanout-Server
* Umorganisierung im Redis: Kein JSON mehr speichern, sondern Keys eines Objektes direkt in Redis. Keine nested-Strukturen mehr, kein Reverse-Mapping gebraucht, da der Client das kann.
* Im Server vorgesehen: Kopieren von Terminen -> Tools zum Im-/Export von Terminen (äquivalent zu Instanzen in OS3)