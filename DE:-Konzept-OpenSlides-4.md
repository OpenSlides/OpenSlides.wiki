# OpenSlides 4

... skalierbar

Daten von zwei großen Konferenzen im Bezug auf die History:

V:
- Instanz ca. 5 Monate genutzt, währenddessen 187000 History-Einträge, 415 MB
- In aktiver Konferenzzeit (7 Tage): 32000 Einträge/80 MB
- Gesamte Einträge > 1%: Anträge 75000 (40%), Item 45000 (24%), Redeliste 41000 (22%), Nutzer 9600 (5.1%), persönliche Notiz 9000 (4.8%), Projektor 2400 (1.3%)
- Gesamte Bytes > 1%: Anträge 317 MB (74.4%), persönliche Notiz 53 MB (12.4%), Projektor 23.4 MB (5.5%), Item 14.7 MB (3.4%), Redeliste 10 MB (2.4%), Nutzer 4.7 MB (1.1%)

I:
- Instanz ca. 7.5 Monate genutzt, währenddessen 218000 History-Einträge, 496 MB
- In aktiver Konferenzzeit (7 Tage): 30000 Einträge/76 MB
- Gesamte Einträge > 1%: Anträge 133000 (61%), Item 43000 (19.8%), Redeliste 26000 (12%), Nutzer 7000 (3.2%), persönliche Notiz 4500 (2.1%)
- Gesamte Bytes > 1%: Anträge 445 MB (87%), Projektor 20.5 MB (4%), persönliche Notiz 17 MB (3.5%), Item 14 MB (2.9%), Redeliste 6.3MB (1.3%)

Anmerkung: Die Daten sind bereinigt (#5121): Persönliche Notizen mit >1MB wurden herausgenommen.

## Aufbau des Dokumentes

TODO

Zunächst Architektonische Grundlagen und Ideen. Als zweites gibt es logische Betrachtungen v.a. von den Datenmodellen (wie werden Anträge gespeichert, wie ist der Meta-Aufbau aus Organisationen, Terminen, Nutzern...).

# Architektur

Hier geht es hauptsächlich um die Organisation des Servers: Welche Komponenten gibt es, wie sind einige davon aufgebaut/strukturiert und wie kommunizieren diese Komponenten miteinander. Zudem wird die Datenbanktechnologie festgelegt und Richtlinien/Beschränkungen für die Representation von Modellen gegeben.

## Motivation

Folgende Ziele werden mit einer Neukonzipierung des Servers und der Client-Server-Kommunikation verfolgt:
1) Nachvollziehbarkeit: Chronik für das ganze System -> Event log
2) Weniger Daten für Autoupdates und gezieltere Autoupdates, um weniger overhead bei personifizierten Daten zu haben:
3) Persönliche Benachichtigungen, Labels, und Notizen (nicht nur für Anträge).
4) Papierkorb für alle Elemente
5) Klare Request-Routen
6) Expliziter Offlinemodus
7) Trennen von Verantwortungen in einzelne Services
8) Mehrere Userbackends
9) Vor-Ort Cache für große Konferenzen

Die groben Lösungen sind hier angegeben:
1) Event sourcing als Grundlegende DB-Architektur
2) Nur einzelne Keys im Autoupdate und beschränkte Modellstruktur
3) Pub-Sub Autoupdates und weiterleiten von Events aus dem Eventsourcing
4) Alle Modelle bekommen ein deleted-Flag. Entgültige Löschung durch Admins möglich.
5) Actions
6) Explizite Routen, um Daten abzufragen
7) Service-Orientiertes und orchestriertes Design (kein Monolith, aber nicht zwangsläufig Microservices)
8) ? TODO
9) ? TODO

Generell sollte über folgendes Nutzungsmuster nachgedacht werden: Es werden generell wenig Requests abgesendet, die geänderten Daten betreffen jedoch potentiell viele Nutzer. Es wird also wenig geschrieben aber viel gelesen, sodass der Server einen großen Fanout im Bezug auf die Datenmenge hat. Deutlich wird dies durch die Zahlen von (I) und (V): Bei 7 Tagen und angenommenen 18 Stunden ergibt dies ca. 250 History-Einträge pro Stunde. Dabei werden die Requests pro Stunde deutlich niedriger sein, da pro Request mehrere Einträge geschrieben werden können.

Folglich können Schreibzugriffe aufwändiger sein, um beim Lesen möglichen zusätzlichen Aufwand (z.B dem Folgen von Rückwärtsbeziehungen) zu minimieren. Die Latenz des Systems soll möglichst gering gehalten werden.

## 1) Event sourcing

https://www.youtube.com/watch?v=STKCRSUsyP0

Viel TODO, aber zwei mögliche Vorschläge:

a) Eventstore, welches für Eventsourcing ausgelegt ist -> Messaging System (Kafka/RabbitMQ)
b) Events in Kafka injizieren -> Eigenimplementation eines Eventstores + Snapshots-system -> Views zum Abfragen von Daten (aktuell oder Zeitpunkt X)

Für a) müssten DBs mit diesem Feature bewertet werden. V.a. https://eventstore.org/ scheint eine gute Möglichkeit zu geben.

Zu b): Man könnte Kafka auch zum Speichern der Events nutzen (https://www.confluent.io/blog/publishing-apache-kafka-new-york-times/), aber man sollte die Nachteile im Auge behalten, für die man wiederum Eigenlösungen entwickeln müsste (https://medium.com/serialized-io/apache-kafka-is-not-for-event-sourcing-81735c3cf5c). Ansich ist Kafka für das reine (persistente) Speichern ausgelegt: https://www.confluent.io/blog/okay-store-data-apache-kafka/

Generell sollten Datenevents von folgenden 3 Typen im System erzeugt werden:
- Create: Daten sind das volle Modell
- Update: key->value aus dem Modell (siehe Modellstruktur)
- Delete: boolean (ob es gelöscht oder wiederhergestellt wurde). Siehe Punkt (4).

E sollte damit gerechnet werden, dass mehrere hundert Datenevents pro Sekunde generiert werden. Für einen Tag (18 h) und 100 Datenevents pro sekunde entspricht dies 6.5 Millionen Events.

TODO: Eventposition erklären (Grob: ist das selbe wie change_id nur im event-sourcing-kontext)

## 2) Autoupdates: Server-Client-Kommunikation

### 2a) Modellstruktur:
- Modelle sind Dokumentenbasiert mit beliebigen Schlüsseln aufgebaut. _Nicht_ unterstützt werden verschachtelte Modelle in Hinsicht auf Autoupdates und DB-Änderungen (siehe Datenevents). D.h. das kleinst mögliche Autoupdate beinhaltet ein Key-Value-Paar eines Modells, jedoch kann der Wert aus komplexen Daten (JSON-Struktur) bestehen.
- Referenzen zwischen zwei Modellen A und B werden in beiden gespeichert. Folglich kann B_id in A eine Zahl oder ein Array an Zahlen sein (analog für B), wobei anhand des Types (1:1, 1:N, N:1, N:M) erkannt werden kann, welches von beiden Varianten bei welchem Model erwartet wird. Schreibrequests benötigen daher mehr Zeit, um alle Referenzen anzupassen und erzeugen dabei wohlmöglich viele Dantenevents und Autoupdates. Ein Beispiel ist das Löschen einer Kategorie, bei der die category_id aller Anträge der Kategorie geändert werden müssen. Durch einen anderen Autoupdate-Ansatz wird jedoch keine Flut an Autoupdates zu den Clients ausgelöst und nur Serverintern viele Datenevents generiert.

### 2b) Autoupdates:
Anstatt dem wahllosen Senden jeder geänderten Daten an jeden (berechtigten) Client können die Autoupdates selektiver stattfinden. In OpenSlides gibt es grundsätzlich Listen- und Detailansichten, und jeder Client hat von diesen genau eine geöffnet. Die Liste eines Modells oder ein spezifisches Modell liegt somit im _Fokus_.

Analog zu SQL-Modellierungen werden Modelldarstellungen definiert: Detail, Liste, ... Eine Darstellung ist dabei eine Menge an Keys des Modells. Eine Detaildarstellung enthält in der Regel alle Keys, wobei die Keys in der Listendarstellung z.B: nur aus den Titel und selektierte Metainformationen bestehen. Dies ist in einer gewissen weise ein full-vs.-restricted data, nur nicht über Berechtigungen  definiert, sondern der Sichtweise eines Nutzers. Es können weitere Darstellungen für z.B. Exportformate geben.

Wird nun eine Ansicht im Client geöffnet, abboniert der Client die Daten für das fokussierte Objekt in der passenden Darstellung und gibt deine Eventposition mit (Caching). Der Server sendet entweder das gesammte Modell in der Darstellung falls die Position zuweit zurückliegt, oder die seitdem aufgetretenden Events. Alle folgenden Events werden ebenfalls zu dem Client gesendet.

Zudem achtet der Server auf Abhängigkeiten erster Ordnung, d.h. es werden alle Referenzen des fokussierten Modells gefolgt, aber keine weiterführenden. Folglich können diese Events bei den Autoupdates mit berücksichtigt werden. Bsp.: TODO: weitermachen.

TODO:
- Detaildarstellung per default alles
- Restriction wie immer, aber man braucht immer die Detaildarstellung als Referenz, um über sichtbarkeit entscheiden zu können
- Notwendigkeit vom Caching: Nicht für Offline modus; Kein Initiales Laden; bei Pub-sub Fraglich da sehr speziell.
- Denormalisierung. z.b. von Item und Redeliste -> doch in einem Item? Was waren Gründe für Trennung (Autoupdate oder Schema)?

Zusätzlich gibt es weitere Modelle (z.B. Config), die man immer benötigt.

- Pub-Sub
- Scope der Subscription
- TODO: Liste an views erstellen
- Caching über Logposition, liegt Position zu weit zurück, wird volles Modell gesendet.
- Technisch: Pulling des Clients anstatt Pushing vom Server -> http://kafka.apache.org/documentation/#design_pull
  * Autoupdates können gebündelt werden
  * Clients geben Empfangsbereitschaft an -> kein traditionelles Polling notwendig


## Schreibende Requests:
- Atomare Actions
- Eine Action besteht aus Validierungs- und Ausführungsteil
- Ein Request kann mehrere Actions beinhalten. Modi:
 * Sukzessive bearbeiten, nach dem Validieren sofort ausführen, beim ersten Fehler abbrechen
 * Sukzessive bearbeiten, nach dem Validieren sofort ausführen, alle Fehler melden (aber nicht abbrechen)
 * Erst alle Validieren, dann alle ausführen, alle Fehler melden (diese können nur duch Race-Conditions entstehen)
- Optimistic Concurrency
- Autoupdates in Response??
- Liste von Actions: TODO

# DB
- Dokumentenbasiert
- Relationen (ForeignKeys) in beiden Modellen speichern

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