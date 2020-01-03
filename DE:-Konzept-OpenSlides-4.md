# OpenSlides 4

... skalierbare Multi-Instanzen. Link zum Entwicklertreffen: [[Entwicklertreffen 3. bis 5.1.2020]]

## Inhaltsverzeichnis
- [Aufbau des Dokumentes](#aufbau-des-dokumentes)
- [Erfahrungen von Instanzgrößen aus OpenSlides 3](#erfahrungen-von-instanzgrößen-aus-openslides-3)
- [I) Features](#i-features)
  * [1) Veranstaltungen](#1-veranstaltungen)
  * [2) Nutzerverwaltung](#2-nutzerverwaltung)
  * [3) Persönliche Benachrichtigungen](#3-pers-nliche-benachrichtigungen)
  * [4) Sicherheitszentrale und 2FA](#4-sicherheitszentrale-und-2fa)
- [II) Architektur](#ii-architektur)
  * [Motivation](#motivation)
  * [1) Eventsourcing](#1-eventsourcing)
  * [2) Autoupdates: Server-Client-Kommunikation](#2-autoupdates-server-client-kommunikation)
    + [2a) Modellstruktur:](#2a-modellstruktur)
    + [2b) Autoupdates:](#2b-autoupdates)
  * [3) Persönliche Benachichtigungen](#3-persönliche-benachichtigungen)
  * [4) Papierkorb](#4-papierkorb)
  * [5) Aktionen und Domain-Logik](#5-aktionen-und-domain-logik)
  * [6) Offlinemodus](#6-offlinemodus)
  * [7) Docker](#7--docker)
  * [8) Vor-Ort-Cache](#8--vor-ort-cache)
  * [9) JSON-Serialisierung einer Veranstaltung](#9-json-serialisierung-einer-veranstaltung)
  * [10) Mediafiles](#10-mediafiles)
  * [11) Volltextsuche](#11-volltextsuche)
  * [12) Presenter](#12-presenter)
  * [13) Projektor](#13-projektor)
  * [14) Authservice](#14-authservice)
  * [15) Servereinstellungen](#15-servereinstellungen)
  * [16) API-Gateway](#16-api-gateway)
  * [17) Inter-Client-Kommunikation (ICC)](#17-inter-client-kommunikation--icc)
  * [18) Logging](#18-logging)
  * [19) Einheitliche Namensgebung](#19-einheitliche-namensgebung)
  * [20) Fehlerbehandlung](#20-fehlerbehandlung)
  * [21) Testing](#21-testing)
  * [22) Codestyle und Design innerhalb der Services](#22-codestyle-und-design-innerhalb-der-services)
  * [23) Migrationen](#23-migrationen)
  * [24) Inter-Service-Kommunikation](#24-inter-service-kommunikation)
- [III) Modellierungen](#iii-modellierungen)
  * [Organisation, Gremien, Veranstaltungen](#organisation-gremien-veranstaltungen)
  * [Berechtigungen in der Organisationsstruktur](#berechtigungen-in-der-organisationsstruktur)
  * [Weiterleitungen](#weiterleitungen)
  * [Nutzerverwaltung](#nutzerverwaltung)
  * [URLs](#urls)
  * [Anonymous](#anonymous)
  * [Config-Variablen](#config-variablen)
- [IV) Client](#iv-client)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


## Aufbau des Dokumentes

Als erstes werden neue Features(I) und Größenordnungen vorgestellt die als feste Anorderungen für OpenSlides 4 im Vordergrund stehen. Dann folgen architektonische Grundlagen und Ideen(II), um die Anforderungen aus einer Systemsicht zu erfüllen. Als drittes gibt es logische Betrachtungen(III) v.a. von den Datenmodellen (wie werden Anträge gespeichert, wie ist der Meta-Aufbau aus Gremien, Veranstaltungen, Nutzern...) für existierende Features aus OpenSlides 3 und auch Modellierungsvorschläge für neue Features. Kapitel IV umfasst alle Änderungen am Client.
Generell ist das Dokument Diskussionsgrundlage! Es sind zwar schon Ideen, neue Konzepte vorgeschlagen, dies soll als Basis dienen.

## Erfahrungen von Instanzgrößen aus OpenSlides 3
Aus zwei großen Konferenzen kann man die Nutzung gut anhand der Chronik beurteilen. Diese umfasst mehr als 99% der Datenbank und spiegelt zeitaufgelöst die Nutzung von OpenSlides im Bezug auf verschiedene Teile der Anwendung wieder:

(V):
- Instanz ca. 5 Monate genutzt, währenddessen 187000 History-Einträge, 415 MB
- In aktiver Konferenzzeit (7 Tage): 32000 Einträge/80 MB
- Gesamte Einträge > 1%: Anträge 75000 (40%), Item 45000 (24%), Redeliste 41000 (22%), Nutzer 9600 (5.1%), persönliche Notiz 9000 (4.8%), Projektor 2400 (1.3%)
- Gesamte Bytes > 1%: Anträge 317 MB (74.4%), persönliche Notiz 53 MB (12.4%), Projektor 23.4 MB (5.5%), Item 14.7 MB (3.4%), Redeliste 10 MB (2.4%), Nutzer 4.7 MB (1.1%)

(I):
- Instanz ca. 7.5 Monate genutzt, währenddessen 218000 History-Einträge, 496 MB
- In aktiver Konferenzzeit (7 Tage): 30000 Einträge/76 MB
- Gesamte Einträge > 1%: Anträge 133000 (61%), Item 43000 (19.8%), Redeliste 26000 (12%), Nutzer 7000 (3.2%), persönliche Notiz 4500 (2.1%)
- Gesamte Bytes > 1%: Anträge 445 MB (87%), Projektor 20.5 MB (4%), persönliche Notiz 17 MB (3.5%), Item 14 MB (2.9%), Redeliste 6.3MB (1.3%)

Anmerkung: Die Daten sind bereinigt (#5121): Persönliche Notizen mit >1MB wurden herausgenommen.

# I) Features
Ansich werden alle Features von OpenSlides 3 weiter behalten, sodass es kein Featureverlust gibt. OpenSlides soll um eine "Metaebene" über den klassischen OS3-Instanzen erweitert werden:
- _Gremien_ können angelegt werden, die ein oder mehrere OS3-Instanzen enthalten. Diese Instanzen sind nun _Veranstaltungen_, um regelmäßig wiederkehrende Sitzungen zu ermöglichen.
- Zentrale Nutzerverwaltung. Die Nutzer lassen sich Gremien und Veranstaltungen zuweisen, sind aber nicht gremien- oder veranstaltungspezifisch.
- Verbindende Elemente zwischen Veranstaltungen: Weiterleiten/Vertagen von Anträgen, geteilte Nutzergruppen für Gremien und Veranstaltungen, ...
- Die Chronik soll nicht nur für Anträge, sondern alle Anwendungsbereiche funktionieren.
- Importieren und Exportieren von Veranstaltungen und Importer für OS3 Datenbanken (Möglicherweise über "Export to OS4" Option in OS3).
- Intrinsische Skalierbarkeit, mehr Logging
- persönliche Benachrichtigungen
- größere Personifizierung: Persönliche Notizen und Favoriten für mehr Objekte, User-Label statt Tags:
  * Farbe, Tagname
  * Zuweisbar zu Anträgen, Topics, ...
  * Es muss nach Labels sortierbar und filterbar sein
- Sicherheitszentrale für jeden Nutzer und 2FA

## 1) Veranstaltungen
Veranstaltungen lassen sich klonen. Damit kann man diese Szenarien umsetzen: Eine Veranstaltung kann als Vorlage dienen, die man in eine neue Veranstaltung klonen kann. Ein Veranstaltungsbackup kann erstellt werden (zum Experimentieren, soll nicht Chronik ersetzten). Es ist ein Im- und Export von Veranstaltungen geplant (Klonen kann systeminternes Exportieren und Importieren sein). Zweck der Gremien ist es, dass zwischen Ihnen eine Struktur der Kompetenzbereiche aufgebaut werden kann, sodass Anträge _weitergeleitet_ werden können. Dabei kann zu jedem Gremium die logisch höheren Organisaitonen angegeben werden. Weitergeleitete Anträge werden dem Verwalter eines Gremiums angezeigt, der diese dann die passenden Veranstaltung zuweist. Auch sollen Anträge von einem Termin in einen anderen _vertagt_ werden können.

## 2) Nutzerverwaltung
Zunächst werden nur lokale Nutzer verwaltet, d.h. es ist keine externe Authentifizierung vorgesehen.

Gruppen und Berechtigungen sind für jede Veranstaltung einzeln einstellbar. Auf der Organisations- und Gremienebene gibt es keine Berechtigungen, die feingranular einstellbar sind. Nutzer können dort Rollen einnehmen, von denen es nur wenige gibt. Es muss Nutzer auf Organisationsebene geben, die alle Nutzer verwalten dürfen und zu Gremien zuordnen können. Diese Mitglieder eines Gremiums können innerhalb des Gremiums Verwalter sein. Innerhalb eines Gremiums können nur die Verwalter alle Mitglieder sehen und Veranstaltungen zuweisen. Innerhalb der Veranstaltung kann durch `can_see_names` die Sichtbarkeit von Teilnehmenden in der Veranstaltung geregelt werden.

## 3) Persönliche Benachrichtigungen
Nutzer sollen Benachrichtigungen pro Objekte einstellen können. Von einem Nutzern erstellte oder modifizierte Objekte sind automatisch abonniert solange sie nicht explizit deabonniert werden. Ein Nutzer erhält Benachrichtigungen zu jedem abonnierten Objekt bezogen auf die aktive Veranstaltung: Innerhalb einer Veranstaltung werden nur Benachrichtigungen der entsprechenden Veranstaltung angezeigt. Der Client erhält ein Benachrichtigungs-Center mit einer Übersicht über alle Benachrichtigungen pro Veranstaltung. Dabei gibt es zwei Möglichkeiten (TODO):
1) Alle Benachrichtigungen erhalten ein "gesehen"-Flag, sodass die vollständige Benachrichtigungshistorie abgespeichert wird (ähnlich zu Facebook)
2) Benachrichtigungen werden gelöscht, nachdem sie angesehen wurden (ähnlich zu Github)

Neben einem manuellen Setzen des "gelesen"-Flags (oder dementsprechend dem Löschen einer Benachrichtigung), sollte eine Logik existieren, die beim Aufrufen einer Seite, die entsprechenden Benachrichtigungen als gelesen markiert. Gibt es Benachrichtigungen zu einer Redeliste, soll diese Benachrichtigung markiert werden, wenn der Nutzer die Redeliste öffnet. In dem Benachrichtigungs-Center sollen alle Benachrichtigungen (gesamt und pro Veranstaltung) als gelesen markiert werden können, sowie (bei Option 1) der Benachrichtigungsverlauf angezeigt abgerufen werden können.

## 4) Sicherheitszentrale und 2FA
Jeder Nutzer hat die Möglichkeit seine Logins und Logouts nachzuverfolgen. Zudem werden alle aktiven Nutzersessions aufgelistet, sodass ein Nutzer diese Beenden kann. Im Gegensatz zu OpenSlides 3 soll es in den betroffenen Clients sofort ersichtlich sein, dass man ausgeloggt wurde.

Als weitere Sicherheitsmaßnahme können Zwei-Faktor-Authentisierungen (2FA) angeboten werden. Ein nativ unterstütztes Verfahren sollte eine Verifikation per EMail sein. Mutzer können ein Verfahren aus den gebotenen auswählen, oder keins benutzen (TODO: möglicherweise möchte man Nutzer zwingen eine 2FA zu nutzen). TODO: Welche Verfahren werden noch angeboten?

# II) Architektur

[Schaubild](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1#R5V1bd5u4Fv41WevMg7O4Xx4T59KeJpNO00nb8zJLsRVbDTEOl8TOrx9hhAFJASxzkXNeWhCCwNa%2Bfntv%2BUgfP60uA7CcX%2FtT6B1pynR1pJ8daZpqqA7%2BLxlZpyO2aqQDswBNyaR84Ba9QTKokNEYTWFYmhj5vhehZXlw4i8WcBKVxkAQ%2BK%2FlaQ%2B%2BV%2F6rSzCDzMDtBHjs6A80jeZk1DKN%2FMIniGZz8qc1XbfSK08gm00%2BJZyDqf9aGNLPj%2FRx4PtRevS0GkMvoV5GmPS%2Bi3eubt8sgIuoyQ3Lb1c%2Fzr78sxoDgIy%2F%2FMm5euKNdDN9zAvwYvLJ5G2jdUaDwI8XU5g8RT3ST1%2FnKIK3SzBJrr7iVcdj8%2BjJI5cfkOeNfc8P8PnCX%2BBJp1MQzre3s29NPuQFBhFcFYbIV1xC%2FwlGwRpPIVddg1CU8NSWWV7zFdqOzQuLY5pkEBCumG2fndMNHxDS7UBGgyEanGI%2BIqd%2BEM39mb8A3nk%2BejqJg5ctWXIaK%2Fgsv%2BHK95dkym8YRWsiISCO%2FDLd4QpFP8ntyfGv5PhYM8np2apw7WxNTt5djNCPg0n2JdpYf7m9BH%2FPfOVtdbP65%2B5%2F%2Fx3pRBZBMINR1Tw7nZiQo3JtA%2BiBCL2Uxa71dbIcSReqep3w8gTrn%2FnE5PRX8Vp%2B2%2BYsuy%2FE6xOdJGowl8bN2AVK6EbumGYzJh4IQzRJB8mUSpkVYRO%2B%2FKhSsYmtysMmuQz%2FKlzi84mM682fp8m13qzRG269my%2F3h1cLpikVmziyWg%2F7%2F9x8mJZcfOJW%2BNDD6AdLdXdZ%2Bc3ZVxggTBAYHBw7GEOxQ9VrNwuxlPoQq4UQylbMUgilmmwI5XIiKKOFAIpLI42h0aeT0dfAX60ZWuFPjMoECWCI3sD9ZkJCv6WPFtHmDc3TI%2FMMjyTyFKaildwAPDRb4GMPPiSPSuiGcMx%2FQoajRCZPQ7wAaDH7vhFQHOG1Q3iVIrzFEt7mEF7rivBGPXOGc7BMDh88uCLCzZfzoroSNDnvkrjepWwo8wVCmzyMgIw1Vg3kL3xNeK6wzmYZo1AVagFTZUfuKqI21IMsl3qQYZYflBKGeRBeHbAuTCMysfML57yVPjHntC1NxZmPBZ%2FOscTBOeYueKRZXiKc9wE%2BmiVH3%2BBzDMP0I7rSCBPMd4nB61cnlEnPUQkOh1P1rsCs7HUkcHOz491AkpLCyfXPriqn1h%2BxGvojzlDuCB%2FyrQYriWPX0RLWAJKia1hyTXODVPRO1bLVIp%2BZu6b9sILa1Ez1wwuuKY2oU0CX0pBPSOx7MCEth1F6As6F3AJVK%2FurmSXq1C2wGLfgZLn0sDWOkL%2FAF25h8IIwlQePopwycXTdZSy3mjn8JSfT3V%2BeuZRTVYZ0rIDXue5bgbS7hyJ31DbictcUmW6KJPUURhiU%2BImHEXw5rgsjBESa7wLZEhkaITtTYmu1hq0HNzOZ1hkAOhWyM4ZWjoEMXankZ91wqubvbZfi6fr57Yc2uvpuXpuP8Nc41sFIJmfJEvOWxLl4CK%2Bax8U95RPFuFgva1nDqOZiw6mc3413pbKoyzUMQzCD9zGLrWTg3xyuAObVBEsppAXI6DZToPXid%2BlWWVmYNouYqBrHKtNGr7U4SmMzPocFmeyqGAL%2FEVJlXuJini2VxNFz5XsXAxW8LvFyCiIoUZyiU9juFlMuyotR4cW2nxJjKfeu5hFMOxiOVWTpkXKs1cUivKSnSN61XUngE7BpwVQ%2FcYqhuiUOsy3BOIV%2BkEOj3O3FKZV0LTDmD3gf%2BpNHmBh%2B5S3G%2F4w9BBcfLw9BqwlHaagm2khOch1uvUZ17uVB74BuNHSExeU%2B81%2BLcs%2BlyGB1kpWvXTaAc%2Fz5HLCOTucNbhYNtQF8x%2BN3Wrm1R0%2Bboec1nCLwgDyZ%2FAlKT%2BgGR08ovdLNYeh2hl2wxT1YPL7rV0zWHsJkC%2BpJdp%2FS9%2Bp%2BOwAmj7MN1W%2FiCD8Ftkdbu0xbg1OYY3FI20Zkwyety5CWoSjXK3tHZw4EyO2hmh1WNe%2BXsenHJRu571jzXV2yrShTUFtf0LHJegFd5quVY7XEjseu1MW1ybvQMYs4sxsGy%2Bz8RZHLETHYMrZDNQCqQqFbhsG6JV2ZAPB8qVx9%2FvTsfbm4HK3vLLD%2BNBqxIdHXwP8NHyM%2FkMgpUSmvxORYTi4o2IZXwqVbg9JKUcspaAVFLK64MmkMZqhN2zx6SrpSBs%2BkDV5Ty%2BmUn2PTcFp7hpPLf2wZRev8p5YsXm2Zlkjvozj%2F8bJHVQpOEvbTW%2FLbBuY%2BNpQdg8mcgwM8oeSlsQ8TohCb7LcDs9cmnbke2lyzsXAHZseWw%2B5UcV57SeOe5J4q0bFdqkqsMYZOFQ3ZBvWgjiWfW4SWSn24BIsSK1rPcbL%2FxWkCnY8I%2BH2CZ2w6c7ZXM1Vx5c8wl4ZzVomceyEIIzQJIQgmnOtfEA4FAA%2BETEfwh6bvJgk2aVE9ASZnj4vOvFl%2B7pWjRg4qxb2bq9JI%2FVRV%2B9eqnyxmlaQUXJWouVmox3XA9eUTVK7mdVukAnPYJd0xumgJUdu94HgvNdA%2BmwiVrqkKFfVmFqitWrQqIhWz7QFKgEyaVaMAgcVsw5PdG1%2BXTsL06NLzW7a6SISLOvONRGI%2FdFmyLimb7ZgbZr%2Buwpo5VN9TPfYy9JYOlStdyxK2XCzhVielDmAjMXn75hozisyl4KpC4UJU5xxzA40jtd1pV0nVggG%2BiD1vdAYiMLpD8LVG8fWQ1mHoyGmPV3m7PXYWCWeJ9Y4T0m0liN8JkOxWIqQ967kHC4GfLm6%2FvX3%2FGf5%2Be3yFy883r7F5l%2BUBZIiQBqyCqVwpiQsDKt%2B7oOC%2BwRBHE5MITiVSc65pHZdRW8vh6LnMuPWD%2BLGNQiSFQxFL7gQNY0F0jgXpNZzbfkN%2FlQF1%2Fp3QdqPtenP7gWg95WgoZCDnrZ2TNBRTbjGHnqrqNDY%2F24wHuabLESuZEygfYPpz%2BtpAoDl40dSp6YdlVZXulnQFWVbV6KQUvR1gxzyrsxUt5y9JJ07kB6xVYrtxuG2LnA3ra5twntB0%2Bi4WWXYd2t78HmscaicHjbVmXTXpVO7dXViVP%2F0IPci3XwstCdzGhV6TqobG0O5g61apevM%2BOxf4tG2w7%2BpHqb%2BsZK72dt%2Fvy2KVNZx454JFFcJ0VwLHp6uoj9VHKdYueQdxr6nxPjSy8SD1GzM27Z435kFKLdq0He66e4a1zskeBQF6q23Q%2FA%2F2tZ8Q5j1%2F8cd%2BtpvjY7VgcVyzLN4mFzHhbL%2FWHTLMke%2FBamiEdm%2FbLSAbPCtkth6U9QNLmiwsufH7XhB8ZfcVkEDWLAr44PZKK33Kmsmik3e%2B5yVRXxjzUEoJqGha9R3nbp9EtDrdYWEHKLGVLspGW5R1oISabv6bLaMkSigzl0Plu8S2F9VVYyd%2Ft8Oyl5YqBXn8cwi%2FmmVy9umNo%2Fk4Rc1agn26UcSaYx832PyjVywoe%2FAHwIJ0XTIsyGJZ9RZrKbSYhXIzKt0HYmhDs6lrdeky6OXeDqfaKvDyQbml0A6rws0%2B0F%2FFs1mc9fvN2Q3rW3geWoYbsmbKy%2FPj6WCSReVRVM6miLxfYmpjT8Sqrb0%2BgPo3KGCmT%2FXPJS3b%2BnJQvWg9BzlcEjb1UYfreqp67YJQfR6P2zL5LYgKvWuJxcnmtmXf8Wn%2Ba%2FMpvow%2FaX7tT2Ey418%3D)

Hier geht es hauptsächlich um die Organisation des Servers: Welche Komponenten gibt es, wie sind einige davon aufgebaut/strukturiert und wie kommunizieren diese Komponenten miteinander. Zudem wird die Datenbanktechnologie festgelegt und Richtlinien/Beschränkungen für die Repräsentation von Modellen gegeben.

## Motivation

Folgende Ziele werden mit einer Neukonzipierung des Servers und der Client-Server-Kommunikation verfolgt:

1) Nachvollziehbarkeit: Chronik für das ganze System -> Event log
2) Weniger Daten für Autoupdates und gezieltere Autoupdates, um weniger Overhead bei personifizierten Daten zu haben:
3) Persönliche Benachichtigungen, Labels und Notizen (nicht nur für Anträge).
4) Papierkorb für alle Elemente
5) Klare Request-Routen
6) Expliziter Offlinemodus
7) Trennen von Verantwortungen in einzelne Services
8) Vor-Ort Cache für große Konferenzen
9) Im- und Export von Veranstaltungen

Die groben Lösungen sind hier angegeben:

1) Eventsourcing als Grundlegende DB-Architektur
2) Nur einzelne Keys im Autoupdate und beschränkte Modellstruktur
3) Pub-Sub Autoupdates und weiterleiten von Events aus dem Eventsourcing
4) Alle Modelle bekommen ein deleted-Flag. Entgültige Löschung durch Admins möglich.
5) Aktionen und Domain-Logik
6) Explizite Routen, um Daten abzufragen
7) Service-Orientiertes, orchestriertes Design (kein Monolith, aber nicht zwangsläufig Microservices) und Code-Organisation
8) Docker
9) JSON-Serialisierung einer Veranstaltung.

Es schließen sich weitere Vorgaben aus den vorgestellten Konzepten an:

10) Mediafiles
11) Volltextsuche
12) Presenter
13) Projektor
14) Authservice
15) Servereinstellungen
16) API-Gateway
17) Inter-Client-Kommunikation (ICC)

Nicht-Service spezifisch, aber wichtig!

18) Logging
19) Einheitliche Namensgebung (Architektur-Ebene)
20) Fehlerbehandlung
21) Testing
22) Codestyle und Design innerhalb der Services
23) Migrationen
24) Inter-Service-Kommunikation

Generell sollte über folgendes Nutzungsmuster nachgedacht werden: Es werden i.A. wenig Requests abgesendet, die geänderten Daten betreffen jedoch potentiell viele Nutzer. Es wird also wenig geschrieben aber viel gelesen, sodass der Server einen großen "Fanout" im Bezug auf die Datenmenge hat. Deutlich wird dies durch die Zahlen von (I) und (V) (siehe Abschnitt "Erfahrungen von Instanzgrößen aus OS3"): Bei 7 Tagen und angenommenen 18 Stunden ergibt dies ca. 250 History-Einträge pro Stunde. Dabei werden die Requests pro Stunde deutlich niedriger sein, da pro Request mehrere Einträge geschrieben werden können.

Folglich können Schreibzugriffe aufwändiger sein, um beim Lesen möglichen zusätzlichen Aufwand (z.B dem Folgen von Rückwärtsbeziehungen) zu minimieren. Die Latenz des Systems soll möglichst gering gehalten werden.

## 1) Eventsourcing
Als Einleitung: https://www.youtube.com/watch?v=STKCRSUsyP0

Der Eventstore wird selbst implementiert und mit Postgresql auf eine zuverlässige Datenbank zum Speichern von Events gesetzt. Ein Eventdatensatz ist wie folgt aufgebaut:
- Jedes Event gehört zu einem Modell. Die Modell-Id wird im Datensatz gespeichert und die Tabelle nach der Modell-Id partitioniert für kleine Indizes der Tabellenpartitionen
- Es gibt eine globale Position aller Events (bigint). Diese bietet ausschließlich eine totale Ordnung, ist aber nicht zwangsläufig ohne Lücken.
- Eventtyp
- Veranstaltungs_id: Dies ist zum gezielten Nachschlagen von Modellen einer bestimmten Instanz beim betrachten vergangener Datenstände wichtig. TODO: Kann in einer Meta-Tabelle gespeichert werden (Zuordnung veranstaltung<->Modell) und hier darauf verlinkt.
- Eventdaten als JSON.
- Meta Spalte als JSON für zusätzliche Infos (User, verbose Beschreibung, timestamp...). Verpflichtende Infos (User, verbose Beschreibung, ?) könnte man in einzelne Spalten auslagern.

Der Eventstore ist mit dem Messagebus verbunden und gibt die Events nach dem erfolgreichen Schreiben an das System weiter (dazu unten mehr). Dabei bleibt die Datenbank die einzige Quelle der Wahrheit. Daraus folgen zwei Beobachtungen:
1) Der Eventstore ist für die Generierung von Position zuständig und hält Eindeutigkeitsbedingungen dieser Werte ein.
2) Erst nach einem erfolgreichen Schreiben in die Datenbank darf in den Messagebus geschrieben werden.

[TODO: Der Abschnitt passt nicht mehr] Zudem besitzt der Eventstore einen LRU-Cache, der zum Key `(Modell-Id, Version)` den aktuellen Stand des Modells vorhält. Dies entlastet das System, falls nach einem Update viele Services genau die dazugehörigen Daten anfragen. Gibt es ein Cache-Miss, muss das Modell aus der Datenbank aufgebaut werden. Das Ergebnis wiederum kann in den Cache gelegt werden. Es ist davon auszugehen, dass von einem Modell mehrere Versionen im Cache liegen können. Gleichzeitig hilft der Cache bei der Skalierung: Nachdem eine Eventstore-Instanz eine Schreibanfrage bearbeitet hat, kommen Anfragen für die Daten durch ein Loadbalancing an potentiell alle Eventstore-Instanzen. Liegen die Daten im Cache, können alle Instanzen die Anfragen beantworten.

Schreiben und Optimisic Concurrency Control (OCC):
Damit auf einer pro-Key-Basis auf verpasste Änderungen geprüft werden kann, wird der Schreibpart des Eventstores als Single-Writer ausgelegt. Um Konflikte zu erkennen wird zu den geänderten Keys die Position mit angegeben. Die in den letzten X Sekunden betroffenen Keys und Modelle aller Events werden in einer Keyhistorie gespeichert. Wurde ein Key eines Modells seit der Anfrage verändert, wird die Schreibanfrage abgelehnt. Es können einzelne Keys angegeben werden oder ganze Modelle für Create/Delete. Um z.B. bei Create einen unique-Key zu blocken, kann unter `general_keys` eine Position zu einem Key und einer Collection angegeben werden, sodass in dieser Key nicht in der Keyhistorie nach der angegebenen Position auftreten darf.

Es gibt 6 Typen von Events in der Datenbank:
- Create: Daten sind das volle Modell.
- Update: Daten ist ein partielles Modell: `{<key>: <value>}`.
- DeleteKeys: Eine Liste an Keys eines Modells wird gelöscht.
- Delete: Löschen eines Modelles. Daten können ausgelassen werden.
- Restore: Wiederherstellen eines Modelles. Daten können ausgelassen werden. Siehe Punkt (4).
- Noop: Macht nichts (=leeres update), kann ignoriert werden

Außer bei Create/Noop muss die ausgelesene Position mitgegeben werden. Dies ermöglicht OCC, bei dem angenommen wird, dass potentiell weniger Konflikte auftreten. Bei Create wird geprüft, ob es ein Modell mit der gegebenen Modell-Id bereits existiert.

Nach einem erfolgreichen Schreiben in die Datenbank werden alle betroffenen Modelle berechnet. D.h. es wird die aktuelle Version der Modelle aus der Datenbank zusammengestellt, um diese in den Cache zu sichern (Nach einem Update wird es Autoupdates geben, die genau diese Daten benötigen). Danach werden die Modelle in die Views geschrieben (siehe unten). Als letztes werden Events über den Message-Bus verteilt und alle weiteren Dienste über Änderungen informiert. Es werden mehrere Events erzeugt:
1) *Ein* Event, das zu jedem Modell die dazugehörigen Keys enthält, aber keine Daten. Folglich sind die Daten bei Delete/Restore leer, Create enthält alle Keys und Update die geänderten.
2) Pro Modell ein Event, dass die aktuellen Daten beinhaltet.
3) Pro Modell ein Event, dass (analog zu 1) nur die Keys/Eventtyp beinhaltet.

Eine Schreibanfrage kann mehrere Events beinhalten, z.B. Das Gleichzeitige Update eines Modells und das Löschen von Keys des selben Modells. Der Eventstore muss sicherstellen, dass jeder Key eindeutig verwendet wird. Da diese Events mehrere Positionen ergeben werden zu den oben genannten Events eine Positionsspanne mit angegeben.

Nach einer bestimmten Metrik werden Snapshots eines Modelles angelegt: Das berechnete Modell wird in einer zweiten Snapshot-Tabelle gesichert, sodass das Berechnen von späteren Versionen immer auf dem letzten Snapshoteintrag vor der zu berechnenden Version basieren kann. Die Snapshots werden nicht beim Speichern angelegt. Es kümmert sich ein spezieller Snapshot-Worker (Singleton oder mehrere in einer Consumer-Group) um das Erstellen der Snapshots, indem er auf Messages pro Modell hört. Ist das Erstellkriterium erfüllt, wird ein neuer Eintrag in der Snaptshottabelle angelegt. Das Ziel dabei ist es, so viel Arbeit wie möglich von dem Eventstore abzukoppeln.

Eine Metrik wäre das Anlagen nach X Events eines Modells. Der Wert 50 ist aktuell ein guter Wert aus Erfahrungen der großen Konferenzen. Anders könnte man Snapshots jede Nacht anlegen (soweit es genügend Änderungen gaben), oder die Zeit der Wiederherstellung eines Objektes messen. Ist dort die Zeit zu groß, wird ein Snapshot angelegt.

Dazu eine weitere Idee. Dabei ist jedoch fraglich, inwiefern der Overhead eine Beschleunigung bringt:
der Eventstore berechnet die Daten vor und lädt den Cache mit diesen, jedoch sendet er nur ein Event. Durch eine Eventtransformation kann aus einem Event mehrere Events erstellt werden.

Zugriff auf aktuelle Elemente, Suchanfragen und Element-Discovery:

Der Eventstore bietet verschiedene Views, die den Zugriff auf die Daten ermöglichen. Eine spezielle Full-Data-View verwendet eine Datenbank (Im Auge: Elasticsearch, Couchbase), in der die aktuellen Modelle gespeichert werden. Diese Datenbank ermöglicht Abfragen, Suchen und (effiziente) Element-Discoveries in dem aktuellen Stand aller Daten. Diese DB löst Anfragetyp 1 (s.o.: Lesen von aktuellen Daten) von dem Eventstore. Für die Datenbank selbst ist Persistenz nicht wichtig und die Einfügeraten werden gering seien (~1000 Elemente/Minute). Wichtiger ist eine skalierende Datenhaltung (Erwartet werden >1TB an Daten), auf denen performante Abfragen dieser Arten unterstützt werden müssen:
- Filtern von Modellen nach einem/mehreren Key-Value-Werten
- Verknüpfen von Modellen: "Gebe alle Gruppen zu Nutzer X", "Gebe die Vereinigung aller Gruppen zu Nutzern X1,...,Xn"
Zudem muss die DB eine "direkte" Konsistenz unterstützen, da die Modelle nach dem Einfügen vom Eventstore sofort abrufbar seien müssen (Couchbase unterstützt dies, Elasticsearch muss recherchiert werden). Diese Abfragen werden systemintern v.a. vom Application-Service, aber auch für kleine Dienste benötigt. Häufige (zumindest erwartete) Abfragen sind Config-Werte, Nutzer und Gruppen für die Authentisierung.

Couchbase wird bevorzugt, da das Nutzungsszenario einer Datenbank entspricht, welche Couchbase ist. Bei Elasticsearch wird v.a. auf eine Volltextsuche, Bewertungen von Suchtreffern, automatische Pagination geachtet. Möglicherweise sollten beide Technologien parallel verwendet werden (siehe 19 Volltextsuche). TODO: Es müssen beide Technologien mit einem realistischen Datensatz verglichen werden in Hinsicht auf Querymöglichkeiten und -Ergebnisse sowie {Index, Insert}-Leistung und effektive Speichergröße.

Damit alle Implementationen unabhängig der speziellen Eigenschaften des Eventsourcings sind, erhält jedes Modell ein Meta-Feld: In diesem wird z.B: die aktuelle Position des Modells abgelegt. Dies ermöglicht herauszufinden, welche Position eines Modells bei einer Abfrage einer View vorliegt. Diese Daten setzt der Eventstore bei jedem herausgegebenen Datensatz.

Der Restriction-Service stellt auch eine View des Eventstores dar: Anstatt der vollen Daten in der Full-Data-View können hier die Daten parametrisiert für einen Nutzer angefordert werden, sodass dieser nur seine Daten erhält.

## 2) Autoupdates: Server-Client-Kommunikation

### 2a) Modellstruktur:
- Modelle sind Dokumentenbasiert mit beliebigen Schlüsseln aufgebaut. _Nicht_ unterstützt werden verschachtelte Modelle in Hinsicht auf Autoupdates und DB-Änderungen (siehe Datenevents). D.h. das kleinst mögliche Autoupdate beinhaltet ein Key-Value-Paar eines Modells, jedoch kann der Wert aus komplexen Daten (JSON-Struktur) bestehen.
- Referenzen zwischen zwei Modellen A und B werden in beiden gespeichert. Folglich kann B_id in A eine Zahl oder ein Array an Zahlen sein (analog für B), wobei anhand des Types (1:1, 1:N, N:1, N:M) erkannt werden kann, welches von beiden Varianten bei welchem Model erwartet wird. Schreibrequests benötigen daher mehr Zeit, um alle Referenzen anzupassen und erzeugen dabei wohl möglich viele Dantenevents und Autoupdates. Ein Beispiel ist das Löschen einer Kategorie, bei der die category_id aller Anträge der Kategorie geändert werden müssen. Durch einen anderen Autoupdate-Ansatz wird jedoch keine Flut an Autoupdates zu den Clients ausgelöst und nur serverintern viele Datenevents generiert.
- Jedes Modell hat ein reservierten Key "meta" (siehe 1 Eventsourcing), der nicht geschrieben werden darf und in dem strukturierte Informationen zu der Position des Modells gespeichert sind. Möglicherweise folgen weitere Attribute.
- Jedes Modell muss ein `id` Feld haben. TODO: kann es auch ein String sein? Spricht irgendeine verwendete Technologie dagegen?
- Die Keys eines Modells bestehen aus `a-z_`. Um eine Struktur innerhalb eines Keys anzudeuten kann `:` als Trenner verwendet werden. Für die geänderten Paragraphen eines Antragen ist z.B. `amendment_paragraphs:3` der 3. geänderte Paragraph.
- Die Modelle sind in _Collections_ unterteilt. Dabei fällt im Vergleich zu OS3 der App-prefix weg, da dieser meist unnötig ist und sich von der App-Einteilung gelöst werden kann. Beispiel: `topic`, `projector`, `motion-state`. `workflow` und `state` müssen mit `motion-` geprefixed werden, da es möglicherweise mehrere Status- und Workflow-Modelle für andere Objekte geben kann.
- Der Zusammenschluss aus collection und id bezeichnet genau eine Modellinstanz und wird mit _fqid_ (full-qualified-id; nicht element_id, da nicht immer klar ist, was ein Element überhaut ist) bezeichnet. Als Trenner wird `/` benutzt. Um einen Key anzugeben (fqkey), wird dieser ebenfalls mit einem `/` angehängt. Beispiel: `motions/3982/amendment_paragraphs:62`. Dies hat den Vorteil, dass man fqids und fqkeys als URL verwenden kann.
- Ein Key, unter dem ein String gespeichert ist, kann in drei Kategorien geteilt werden:
  1) Der String wird vom Server geschrieben und niemals vom Client
  2) Der Client kann den String schreiben, enthält aber kein HTML
  3) Wie 2, nur mit HTML. Diese enthalten im Allgemeinen viel Text.
  Strings vom Typ 2 und 3 erhalten eine Maximallänge. Diese ist fest vorgegeben: Typ 2 ist maximal 256 Zeichen Lang und Typ 3 ist maximal 100.000 Zeichen lang. Neben einer HTML-Validierung von Typ 3 verhindert dies ungewolltes Hochladen von Megabytes an Texten und einer Flutung des Systems. Dies stellt der Application-Dienst sicher. Für bestimmte Veranstaltungen muss das Limit für Typ 3 geändert werden können. TODO: Entweder in den Settings oder der Veranstaltungsverwaltung - muss geklärt werden.

### 2b) Autoupdates:
Anstatt dem wahllosen Senden jeder geänderten Daten an jeden (berechtigten) Client können die Autoupdates selektiver stattfinden. In OpenSlides gibt es grundsätzlich verschiedene Ansichten (z.B. Listen- und Detailansichten), und jeder Client hat von diesen genau eine geöffnet. Die Liste eines Modells oder ein spezifisches Modell liegt somit im _Fokus_. Dieser wird vom Client bestimmt.

Der Client kann bestimmen, von welchen Modellen (dem fokussierten oder den fokussierten) welche Keys bekommen möchte und in wie weit die Fremdrelationen gefolgt werden sollen. Z.B. kann in der Kategory-Liste alle Kategorien nur mit Prefix und Titel angefordert werden, oder auch alle Anträge dazu, aber von diesen nur Titel und Identifier. Auch möglich wären zu allen Anträgen ebenfalls deren Status, sodass die Abhängigkeitskette Kategory->Antrag->Status für den Client relevant ist, jedoch nicht die Antragsblöcke eines Antrages.

Das Anfrageformat für eine Subscription könnte wie folgt aussehen:
```
interface ModelDescriptor {
  <key>: ModelDescriptor | null;
}
interface ModelRequest {
  ids: number | number[] | null; // ein spezifisches Modell, mehrere spezifische Modelle oder alle Modelle (siehe event_id)
  event_id: number; // Falls alle Modelle angefragt werden, muss eine event_id angegeben werden.
  collection: string;
  keys: ModelDescriptor | null; // Falls null, wird nur der Wert des keys zurückgegeben, ohne weitere Aktionen durchzuführen.
}
```
Der Client fragt mehrere ModelRequests an, d.h. es können mehrere Subscriptions gleichzeitig stattfinden, wobei jede Subscription durch ein Handle gekennzeichnet ist und Subscriptions einzeln verwaltet werden können. Der Server führt folglich eine Liste an aktiven Subscriptions pro Client. Der Einsatzzweck für mehrere Subscriptions wäre beispielsweise der im Client angemeldete Nutzer (Operator) und in der Projector-Detail-View alle Countdowns, Messages und ein Projektor. Die Anzahl an subscriptions soll der Möglichkeit nach gering gehalten werden.

Wird nun eine Ansicht im Client geöffnet, abonniert der Client die Daten für das fokussierte Objekt in Form des `ModelRequests`. Der Server sendet das gesamte Modell inklusive der Fremdrelationen und alle folgenden Events werden ebenfalls zu dem Client gesendet. Caching wird im ersten Konzept nicht berücksichtigt, da die Notwendigkeit fraglich ist (siehe ausführliche Diskussion unten) und der Aufwand nicht zu groß seien soll.

Eine für den Autoupdateservice wichtige Eigenschaft ist die aktuell betrachtete Veranstaltung (oder `null`, falls der Nutzer im Dashboard ist). Änderung der _aktiven Veranstaltung_ übergibt der Client immer dem Server.

Die referenzierten Modelle sollen nicht verschachtelt gesendet werden. Negativbeispiel: Die Liste von N Anträgen wird mit deren Kategorien abonniert und alle Anträge haben die selbe Kategorie. Für jeden Antrag soll die Kategorie-Id unter `category_id` inkludiert werden und die einzige Kategory ein Mal als selbstständiges Modell in der angeforderten Form anstatt N Mal in insgesamt jedem Antrag inkludiert zu sein. Eine Form der Art `{<collection>: {<id>: Modell | null}}` ist ausreichend, um auch das Löschen eines Modells zu berücksichtigen. Vermieden werden sollte die Notwendigkeit ein Modell auf zwei unterschiedlichen Darstellungsformen in einer Subscription anzufordern, da möglicherweise unterschiedliche Keys benöigt werden. Ein Fall der funktioniert ist die Subscription zum Operator (bei dem z.B. nur die Gruppen wichtig sind) und in der Nutzer-Detail-View der selbe Nutzer, nur mit mehr Informationen. Wird der Nutzer geupdated, erhalten beide Subscriptions die Daten, die unterschiedlich aufbereitet sind. Der Client kann genau dem Listener der Subscription die Daten geben, die er benötigt. Solche Dopplungen sollten bis auf den Operator nicht vorkommen.

Es erweist sich als sinnvoll, die Schlüssel einer Relation in beiden Modellen zu speichern. Diese redundante Datenhaltung erleichtert lesende Zugriffe und das Autoupdatesystem muss nicht mehr auf Relationen hören. Wird eine Nutzer-Gruppen-Relation geändert wird der Nutzer und die Gruppe geupdated, sodass kein Update verpasst wird. Diese Denormalisierung ist hierbei Notwendig und auch ein Resltat des dokumentenbasierten Speicherns von Modellen. Eine weitere Denormalisierung wäre das (wieder-)vereinen von Redeliste und Item. Da (a) kein Schema vorgegeben ist, welches eine Trennung befürwortet und (b) Autoupdates nur per Schlüssel sind und daher kein Overhead besteht, könnnen bestimmte Modelle wieder vereint werden.

Es gibt einen statuslosen Restrictionsservice, der einen `ModelRequest`, eine Nutzer-Id und optional eine Position entgegennimmt, und daraus die beschnittenen Daten (authentication und nur angefragte Keys) aus dem aktuellen Datenstand (bzw. Datenstand zum Zeitpunkt der Position) berechnet. Diese Ergenisse lassen sich optional Cachen, wobei die Möglichkeiten und vielseitigkeit der Anfragen wahrscheinlich zu groß ist, sodass die Cach-Hit-Rate sehr gering seien wird.

Was zuletzt noch betrachtet werden muss ist die Notwendigkeit vom Caching. Caching in OS3 hat folgende Gründe:
- Schnelles initiales Laden
- Offline Modus
Beide Aspekte sind in dieser Form in diesem Konzept nicht mehr vorhanden. Zudem wird das Caching wesentlich komplizierter, da durch den Pub-Sub Ansatz, man die Positionen aller in einer Relationen stehenden Objekte senden müsste.

In der ersten Implementation wird ganz auf Caching dieser Art verzichtet.

Um die Clients zu entlasten und die optimale Zustellung aller Daten an alle Clients zu gewährleisten, wird von einem Pushen des Servers abgesehen. Die Clients geben Empfangsbereitschaft an (kein traditionelles Polling), sodass der Client die Flusssteuerung übernimmt. Dieses soll Pufferüberläufe am Server verhindern, sodass Verbindungen zu langsamen Clients nicht abgebrochen werden. Der Server geht somit individueller auf jeden Client ein, denn es ist inakzeptabel, falls einige Clients benachteiligt werden, wenn die Verbindung dauerhaft abbricht. Zudem können Autoupdates gebündelt werden, indem der Client möglicherweise einige Sekunden wartet, bis er eine Empfangsbereitschaft signalisiert. Auch der Server könnte ein kleines Delay einbauen, um den Paketoverhead zu minimieren und nahe unter 1500 Bytes pro Autoupdate kommt. Fällt ein Client zu weit zurück (Wert für "zurückfallen", zeitlich, Datenmenge oder anhand der Events, muss ausprobiert werden), wird schnell ausgeholt, und analog zu einer Subscription alle Werte neu gesendet.

Eine weitere Funktion des Autoupdateservices ist die gesammelte Weiterleitung anderer Objekte. Da es nicht sinnvoll ist, dass jeder Dienst seine eigenen offenen Verbindungen hält, werden bestimmte Events des Messagebussess über den Autoupdateservice weitergeleitet. Dies betrifft z.B. Benachrichtigungsevents und Projektorupdates. Folglich muss die Kommunikation mit dem Client ebenfalls "Eventbasiert" sein, sodass jeder Nachricht ein Typ zugewiesen wird (was dann einem Event entspricht). Der Autoupdateservice muss dabei nur eine geringe Logik implementieren: Für Benachrichtigungsevents muss die Nutzer-ID passen (dann einfach weiterleiten) und für die Projektoren muss geprüft werden, ob der Nutzer die Projektordaten benötigt (mehr dazu in Abschnitt 12).

Der Autoupdateservice hört auf Logout-Events des Authservices (Siehe 13). Falls eine Verbindung zum Client mit dem im Logout-Event gegebenen Session aufgebaut wurde, wird die Verbindung zum Client getrennt. Der Autoupdate muss sich sen Session-Identifier (siehe 13) jeder Verbindung merken.

## 3) Persönliche Benachichtigungen

In einer Datenbank des Benachrichtigungsservice wird ein Mapping von Nutzer zu Objekten gehalten, bei dem drei Möglichkeiten modelliert werden:
- Status "?": Ein Mapping zwischen Nutzer und Objekt existiert nicht.
- Status "ja": Ein Mapping existiert mit einer Eigenschaft die "ja" repräsentiert (z.B. ein Boolean)
- Status "nein": Siehe "ja", nur für "nein".
Der Service hört auf den Eventstream und fragt für jedes Objekt alle Nutzer mit Status "ja" ab. für diese wird eine Benachrichtigung generiert. Der Nutzer, der für dieses Event verantwortlich war wird abgefragt: Ist der Status "?", wird der Status zu "ja" geändert, da der Nutzer "Interesse" in dem Objekt gezeigt hat, es aber nicht explizit deabonniert hat. Im "?" Status steht dem Server die Entscheidung zu, ob ein Nutzer das Objekt abonnieren soll, oder nicht.

Alle Events werden in eine Tabelle mit den Spalten `(id, user-id, object-id, assembly-id, seen, timestamp, message)` gespeichert (Je nach Modellierung in I.3 kann `seen` wegfallen). Für Objekte, die keiner Veranstaltung zugeordnet werden können (z.B.: Veranstaltungen selbst, Gremien oder Nutzern) ist `assembly-id=null`. Es gibt mehrere Request-Endpunkte:
- Abonnieren und Deabonnieren eines Objektes
- Den Abonnementstatus eines Objektes abfragen ("?" ist dabei "nein")
- Das Seen-Flag einer Benachrichtigung setzen
- Abfragen aller Benachrichtigungen (für das Benachrichtigungs-Center). Dabei kann können alle nicht gelesenen Benachrichtigungen abgefragt werden oder, (Siehe I.3) falls die Benachrichtigungshistorie gewünscht ist, alle Events nach einem Timestamp X oder die letzten X Benachrichtigungen unabhängig des Seen-Flags abgefragt werden.
- Bulk-Requests zum Setzen der Seen-Flags und zum (De-) Abonnieren.

Neue Benachrichtigungen (=Zeilen in der Benachrichtigungstabelle) werden in den Message-Bus geschrieben und über das Autoupdatesystem an die passenden Nutzer verteilt, solange dieser in der passenden aktiven Veranstaltung ist. Im Benachrichtigungscenter kann er allgemeine Benachrichtigungen und alle Benachrichtigung pro Veranstaltung sehen und verwalten.

## 4) Papierkorb
Da Objekte im Eventstore nicht gelöscht werden, sondern ein letztes Delete-Event gespeichert wird, kann dies Rückgängig gemacht werden. Ein Restore-Event kann das Delete-Event aufheben. Der Normalfall ist, dass Nutzer gelöschte Elemente nicht sehen können. Ein Admin kann über spezielle Views (nicht über das Autoupdate, für Views siehe 11), gelöschte Daten anfragen kann und potentiell wiederherstellen kann. Dabei kann es passieren, dass die Daten (z.B. durch Eindeutigkeitsbedingungen) mit dem aktuellen Datensatz inkompatibel sind.

Das Wiederherstellen übernimmt der Application-Service. Das Objekt wird gelesen und für alle Referenzen und unique-Keys wird überprüft ob die Objekte existieren, bzw. die Bedingungen eingehalten werden. Ist dies der Falls, kann das Element wiederhergestellt werden. Der Eventstore sendet ein create-Event auf den Messagebus, sodass alle anderen Dienste das Objekt wie ein neu erstelltes behandeln können. Gibt es Konflikte (da ein Objekt nicht vorhanden ist, oder eine Bedingung verletzt wird), wird dem Client das Modell gesendet. Dabei werden alle fehlerhaften Referenzen entfernt und alle Keys mit verletzten Bedingungen auf None gesetzt. Gleichzeitig wird dem Client eine Liste an verletzten Keys mitgegeben. Der Nutzer kann die Werte ändern und dem Server erneut eine Anfrage auf Wiederherstellung des Modells schicken, jedoch sendet er die geänderten Keys mit. Es dürfen nur Keys geändert werden, die als verletzt markiert sind. Der Server startet einen neuen Wiederherstellungsvorgang, und ersetzt bei jedem Konflikt den Wert des verletzten Keys mit dem Wert des gleichen übergebenen Key. Wird ein Key nicht gefunden, muss der Vorgang wiederholt werden. Ansonsten schließt die Wiederherstellung erfolgreich ab.

## 5) Aktionen und Domain-Logik
Neben ein paar speziellen Routen (auth, mediafiles, Benachrichtigungen, ...) gibt es eine zentrale Route für die Domain-Logik. Diese wird von dem _Application-Service_ ausgeführt. Die Requests der Clients enthalten _Aktionen_:

Eine Aktion beschreibt eine atomare Aktion auf den Daten (die meist zu einer Änderung führen). Beispiel: motion/set_state, user/add_group, group/create, agenda/speak, assignment/add_to_agenda, ... Eine Aktion kann durch einen Identifikator (Vorschlag: Das Namensschema wie oben: <Modell>/<action>) aufgerufen werden und erwartet Daten, die vom Client gegeben werden (auch None). Das Wort "atomar" bezieht sich hierbei nicht nur auf die Logik, sondern auch auf die Datenveränderung. Dies kann durch [Optimistic Concurrency](https://de.wikipedia.org/wiki/Optimistic_Concurrency) (OCC) in dem verteilten System sichergestellt werden. Dazu unten mehr.

Eine Aktion ist wie folgt aufgebaut: Sie besitzt zwei Methoden `validate(data, user_id)` und `execute(data, user_id)` und ist dabei statefull. D.h. falls beim Validierungsschritt schon Daten aus der DB gelesen werden, müssen diese in der Ausführungsphase nicht noch ein weiteres Mal gelesen werden. `data` wird vom Client gesendet, die Nutzerid wird von dem Authentifizierungsdienst gestellt.

Die Route nimmt nicht nur eine Aktion, sondern ein Array an Aktionen an (z.B. `{"actions": [{action: "agenda/delete", data: {id: 8}}, {action: "motion/set_category", data: {motion_id: 2, category_id: 3}}], "mode": 2}`). Falls mehrere Aktionen gegeben sind, gibt es verschiedene Möglichkeiten, mit Fehlern umzugehen:
 * Sukzessive bearbeiten, nach dem Validieren sofort ausführen, beim ersten Fehler abbrechen
 * Sukzessive bearbeiten, nach dem Validieren sofort ausführen, alle Fehler melden (aber nicht abbrechen)
 * Erst alle Validieren, dann alle ausführen, alle Fehler melden (diese können nur durch Race-Conditions entstehen)
Die Fehler können in einem Array zurückgegeben werden, sodass der Client jeden Fehler zu der gesendeten Action zuordnen kann (None im Array für Erfolgsfall). Das Array muss nicht gesendet werden, falls kein Fehler auftrat.

Das Ausführen der Aktionen führt letztendlich zu einer Menge an Datenevents pro Aktion, die in die Datenbank geschrieben werden und per Autoupdate gesendet werden. Ein oft in OpenSlides 3 bemängelter Aspekt ist die hohe Latenz für den Nutzer, der den Request abgesendet hat. Dieser bekommt möglicherweise sehr spät das Autoupdate, falls viele andere Clients vor ihm sind, und erhält erst spät eine Reaktion auf den Request. Die generierten Datenevents können speziell für die Aktion und den Request-Nutzer mit dem Restrictionsservice wie ein normales Autoupdate behandelt werden, sodass der Nutzer direkt in der Antwort das Autoupdate erhält.

Im 3. Modus (bulk-Validieren und bulk-Ausführen) kann es gerade durch die OCC zu Problemen kommen. Wenn zwei Aktionen den selben Key der selben Modellinstanz bearbeiten ist klar, das die letztere Aktion beim Schreiben in den Eventstore fehlschlagen wird. Dabei ist es vom Client die Aufgabe sicherzustellen, dass dies nicht vorkommt. Gibt es Anfragen, die dies benötigen, muss eine passende Aktion dafür geschrieben werden (z.B. Hinzufügen eines Submitters und Sortieren der neuen Liste). Der Application-Service kann diese Fälle auch vor dem Speichern erkennen und eine Warnung loggen, sodass diese Fälle von Entwicklern behandelt werden können.

## 6) Offlinemodus
In OpenSlides 3 wurde ein impliziter Offlinemodus genutzt: Da der Client jederzeit immer alle Daten hatte, konnte er offline agieren. Durch die partiellen Autoupdates ist dies nicht mehr der Fall. Ein Nutzer kann explizit Snapshots des Systems zu dem aktuellen Zeitpunkt laden, d.h. ein Service (siehe 11) bietet alle Daten (analog zum Initialen Autoupdate) dem Nutzer an. Der Client speichert sich diese Daten und die dazugehörige Position und kann von Zeit zu Zeit diese Daten aktualisieren (z.B. jede Stunde), falls es vom Nutzer gewünscht ist. Der Nutzer kann, falls gewünscht sofort in den Offlinemodus wechseln, sodass die Verbindungen zum Server getrennt werden. Dies sind viele Details für die Clientimplementation, sodass hier nur wichtig ist, dass Daten bereitgestellt werden, sowie eine View existiert zum Abfragen der aktuellen Datenposition.

## 7) Docker
Das OpenSlides Repository wird nur für Meta-Informationen (Authors, Changelog, ...) verwendet und enthält Scripte und Dateien zur Orchestrierung der einzelnen Services. Jeder Service wird in einem eigenen Repository mit dem Namensschema `openslides-<Servicename>` verwaltet. TODO: Eine Defaultstruktur muss festgelegt werden.

Das OpenSlides-Repository bindet über eine Komposition aus docker-compose-Dateien alle Services ein (Beachte möglicherweise https://github.com/docker/compose/issues/3874).Unterstützende Scripts helfen mit einem möglichen Setup und Verwaltung. Es muss möglich sein (wenn Docker installiert ist) nach dem Klonen des Repositories mit einem einzigen Befehl OpenSlides zu starten (produktiv sowie zum Entwickeln).

Jeder Service soll ein Skript `run-tests.sh` (TODO: oder über make?) zur Verfügung stellen, alle Tests des Services in einem Dockercontainer auszuführen. Generell soll ein Entwickler keine zusätzlichen Bibliotheken/Compiler/... installieren, d.h. dass alle Abhängigkeiten im Dockercontainer selbst sind. Anmerkung: Da einige IDEs sich schwer tun, ohne die Dateien der Abhängigkeiten eine Codeanalyse durchzuführen, sollte ein Script existieren, dass die Dependencies aus einem laufenden Dockercontainer auf das Hostsystem kopiert. Dies vermeidet, dass ein Entwickler weiteren Abhängigkeiten installieren müssen, jedoch mit einer gewohnten Entwicklungsumgebung arbeiten können. Dabei ist dieser Schritt optional und falls Abhängigkeiten auf dem Hostsystem benötigt werden, muss der Befehl nur nach Updates der Abhängigkeiten ausgeführt werden.

## 8) Vor-Ort-Cache
Idee: Einen Vor-Ort Server in den Swarm integrieren und wichtige Services (z.B: Messagebus, Autoupdate-Service, Eventstore-Views) auf diesen beschränken. Welche Ressourcen dieser benötigt und ob das wirklich hilft muss getestet werden. Zumindest wird die Anzahl der Events des Messagebus über den Uplink gering sein, da erst die Autoupdate-Services die Events an die Clients verteilen. Gleichzeitig stellen diese jedoch viele Anfragen an die Eventstore-Views, sodass die Views (die selbst wiederum wenig Daten aus dem Messagebus und der dem Eventstore zugrunde liegender Datenbank benötigen) eine Art Vor-Ort-Cache bilden.

## 9) JSON-Serialisierung einer Veranstaltung
Veranstaltungen können exportiert werden indem alle Modelle (inkl. der Veranstaltung selbst und alle Nutzer) in ein JSON-Objekt gepackt werden. Diese Veranstaltung lassen sich in ein Gremium importieren. Beim Importieren muss auf das Verwalten der Nutzer geachtet werden. In OpenSlides 3 wird eine Option zum extrahieren der Daten in genau diesem Format angeboten.

## 10) Mediafiles
Die Mediafiles werden analog zu OS3 in Postgresql gespeichert. Damit die Mediafile sofort abrufbar ist, wird die (optimistisch) in Postgresql gespeichert bevor sie im Eventstore angelegt wird. Scheitert das Erstellen im Eventstore, wird die Datei wieder gelöscht.

Ein Mediafile-Service kümmert sich um die Auslieferung der Mediafiles: Über eine einzige Route `/media/<assembly_id>/<requested-path-to-mediafile>` wird die angefragte Mediafile ausgeliefert, falls sie existiert und Zugriff gewährt ist. Dieser Service sammelt die benötigten Daten (Nutzer authentisieren, Pfad zur Mediafile, die Datei selbst, ist sie ein Logo/Schriftart/projiziert, Berechtigungen?), cached diese pro Mediafile und hört auf Events, die eines dieser Attribute ändern. Die Struktur ist soweit ähnlich zu der in OS3, jedoch kann der Service Erstell-Requests entgegennehmen. Damit die Mediafiles zu jedem Zeitpunkt der Historie valide sind, dürfen die Mediafiles nicht gelöscht werden. Für allgemeine Mediafiles (z.B. Logo der Organisation) ist `assembly_id` 0. 

## 11) Volltextsuche
Da der Client nicht mehr alle Daten hat, muss eine serverseitige Volltextsuche implementiert werden.

Es kann nicht einfach die Full-Data-View durchsucht werden, da möglicherweise nach Inhalten gesucht wird, die der Nutzer durch seine Berechtigungen nicht sehen darf. TODO: 3 Vorschläge:
- Da Volltextsuchen möglicherweise (spekuliert; das kann sich durch OS4 auch ändern...) selten sind, können die Daten einer Veranstaltung kopiert und vollständig beschnitten werden. Dann kann in diesen Daten gesucht werden. Dies ist nicht performant, da die Daten nicht indiziert sind, sowie hierbei die Volltextsuche Veranstaltungsspezifisch ist. Auch ist es eine wage Prämisse, dass die Suche wenig verwendet wird.
- Für einen Nutzer könnte man eine Query erstellen, die zunächst die Beschneidungen in der DB "simuliert" werden. Dabei ist die Abfrage nicht auf eine Veranstaltung beschränkt. Das muss getestet werden (auch in Kombination mit dem 3. Vorschlag)
- Die Full-Data-View kann modifiziert in eine Suchengine (z.B. Elasticsearch) geklont werden, sodass nur Texte (oder "wichtige Informationen"; TODO) indiziert werden und Abfragen nur spezifisch stattfinden. Damit ist gemeint, dass beispielsweise immer Antragstexte, aber keine Kommentare durchsucht werden, sodass die Anfragen nicht mehr (oder nur wenig) nutzerspezifisch sind. Nutzerspezifische Aspekte können durch geeignete Abfragen oder nachträglich gefiltert werden.

## 12) Presenter
Werden mehr Daten benötigt als in der fokussierten View des Clients, stellt ein Datenservice Abfragemöglichkeiten für Clients bereit. Diese können genutzt werden, falls einmalig Daten benötigt werden, z.B. zum Generieren von Antragslisten als PDF. Das Anfrageformat ist das selbe wie zum Autoupdateservice, jedoch ist dies nicht an Subscriptions gebunden. Die Daten werden einmalig berechnet (auch zu einer gegebenen Position) und dem Client übertragen. Dieser Dienst bietet neben einer Nutzerauthentifizierung eine Schnittstelle zum Restricter-Service.

Ein weiterer Aspekt ist der explizite Offlinemodus, für den der Datenservice die Daten einer Veranstaltung zusammenstellen kann und dem Client inklusive der aktuellen Position zurückschicken kann. Auch muss eine View angeboten werden, die nur die aktuelle Position zurückgibt, sodass der Client abfragen kann, wie weit die Events vergangen sind (vllt. auch zeitlich).

## 13) Projektor
Ein Projektorservice übernimmt das Erstellen von Projektordaten. Die Projektorelemente werden gezwungen genau auf ein content-objekt zu verweisen, d.h. jede Folie ist an ein Element gekoppelt, sodass die element_id verpflichtend ist. Alle weiteren Werte der Projektorelemente sind optional. Jede Folie für die Collection spezifiziert (deklarativ) Abhängigkeiten zu benötigten Objekten. Der Projektorservice kann nun für alle aktuellen Folien auf den Eventstram hören und falls Änderungen eines Objektes selbst oder einer Anhängigkeit festgestellt werden, werden die Projektordaten neu berechnet. Die Projektordaten werden über den Messagebus versendet.

Der Autoupdateservice hört auf dieses Topic des Messagebus und leitet die Nachrichten einfach an die Clients weiter. Dabei kann jeder Client (analog zu OS3) spezifizieren, welche Projektoren er gerne empfangen würde. Dies kann durch ein Array an Projektorids realisiert werden.

## 14) Authservice
Der Authservice kümmert sich um die Nutzerauthentisierung und Session-Verwaltung. Es sind Routen für Login, Logout und Whoami vorhanden. Bei einem Login wird ein Sessioncookie mit einem Sessiontoken im Cookie generiert. Der Authservice cached persistent die Zuordnung von Sessiontoken und Nutzer sowie einer Session-Id. Diese Id wird, anders als das Sessiontoken, intern zur Referenzierung zu der Session verwendet. Dies trennt die Sessiontokens von der internen Handhabung anderer Services (z.B. Autoupdateservice). Unter einer internen Route (`/auth/`) kann der Authservice angesprochen werden, um Requests zu authentisieren. Dabei werden alle HTTP-Header weitergeleitet, sodass der Authservice durch andere Authenticationbackends ersetzt werden kann. Auch hierbei dient die Session-Id zur Abstraktion des genutzten Authenticationbackends. Der Authservice verfügt über eine interne Schnittstelle, die Session-Ids jedes Nutzers abzufragen und eine Session (gegeben durch eine Session-Id) zu beenden. Für jedes Login und Logout soll ein Event veröffentlicht werden.

Der Authservice verwaltet zudem alle Passwörter und bietet Endpunkte, um ein Passwort zurücksetzen (eigenes oder ein Admin das Passwort eines anderen Nutzers). Dafür hat der Service seine eigene Datenbank, in der er das Passwort zu einem Nutzer speichern kann. Dadurch sind Passwörter aus der History herausgenommen und jeder Auth-Service benötigt keinen Schreib-Zugriff auf den Eventstore. Beim Erstellen eines Nutzers muss der Application-Dienst den Nutzer auch beim Auth-Service registrieren.

Ein AuthCenterService (abgekoppelt vom Authservice für die Flexibilität wechselbarer Authenticationbackends) protokolliert alle Logins und Logouts jedes Nutzers, indem die Events in eine Datenbank gespeichert werden. Zusätzlich wird ein timestamp und der User-Agent des Nutzers gespeichert. Dem Client werden Routen bereitgestellt den Loginverlauf des Nutzers abzufragen. Zudem können alle aktiven Sessions abgefragt werden, welche durch Timestamp und User-Agent charakterisiert werden und dem Client mit einem eindeutigen Handle versehen werden (z.B. md5 der Session-Id). Ein Client kann nun ausgewählte Sessions (gegeben durch das Handle) beenden. Der AuthCenterService loggt diese Session über den Authservice anhand der Session-Id aus. Für diese Aktionen sind die beiden internen Routen des Authservices vorgesehen.

## 15) Servereinstellungen
Eine globale settings.py wird es in dieser Form nicht geben, da der Aufwand diese Datei für alle Services synchron zu halten (in Docker) schwierig ist. Ein Einstellungs-Dienst (Singleton?) stellt eine Route zum Abfragen von Settings zur Verfügung. Änderungen werden über den Messagebus verteilt. Live-Änderungen werden somit möglich, werden dem Client jedoch nicht verfügbar gemacht. Ein Script kann im Docker-context ausgeführt werden, welches eine bestimmte Nachricht in den Messagebus injiziert, auf die der Einstellungs-Dienst hört.

## 16) API-Gateway
Um viele Anfragen des Clients zu bündeln kann ein API-Gateway benutzt werden. Dieses wird zunächst nicht weiter ausgeführt und erst implementiert, wenn die Client-Server-Kommunikation "zu gesprächig" ist. Dieses Gateway kann für HTTP-Requests, aber auch für die bidirektionale Kommunikation vor dem Autoupdateservice verwendet werden, falls die Kommunikation dort aus zu vielen kleinen (logisch gekoppelten) Nachrichten besteht. Dies soll nur als Gedankenstütze dienen.

## 17) Inter-Client-Kommunikation (ICC)
Dieser Dienst behandlet "Notify" aus OS3. Um eine Namenstrennung zum Notifikation Service zu bekommen, ist dieses Feature nach Inter-Client-Kommunikation (ICC) umbenannt worden. Dieser Service hört auf alle Client-Nachrichten, die der Autoupdateservice einfach in den Messagebus weitergibt. Dann wird die Nachricht geprüft, Berechtigungen geprüft, die Menge an betreffenden Nutzern ermittelt und passend in den Messagebus geschrieben. ICC-Nachrichten sind Veranstaltungsgebunden. Der Autoupdateservice gibt eine ICC-Nachricht an die Clients weiter, wenn die aktive Veranstaltung und der Nutzer stimmt.

## 18) Logging
Docker erlaubt eine einheitliche und zentrale Sammlung von Stdout/Stderr jeder Container. Ein ELK-Stack wird zur Visualisierung, Speicherung und Auswertung aller Logs verwendet. Dabei sollte auf ein ausreichendes, aber nicht zu gesprächiges/unnötiges Logging geachtet werden. Dazu zählen:
- Logging von Konfigurationen beim Startup (einmalige Logs). Diese dienen v.a. zur Verifikation der richtigen Einstellungen und werden nicht visualisiert.
- Loggen von externen Requests inkl. der Authentifizierung.
- Loggen von Security-Events, z.B. Login eines Nutzers (Nuter-Id) mit der internen Session-Id, Logout.
- Loggen zum Erstellen von Performance-Metriken. Dies sollte hauptsächlich vom Messagebus geschehen. Auch Dienste sollen Statistiken über Dauern wichtiger und zentraler Vorgänge loggen.
- Loggen zum Erstellung von Nutzungs-Metriken: Anzahl an verbundenen Clients, eingeloggten Nutzern, Sessionlänge, Projektoren, Schreibe-Requests aufgeteilt nach Veranstaltung/Gremium/Collection...
- Loggen von Fehlerfällen aller Art (siehe 18).

TODO: Einheitliches Loggingformat. Dazu sollte geklärt werden, welche Meta-Informationen Docker den Zeilen mitgibt (Node, Container, Service, ...).

## 19) Einheitliche Namensgebung
Eine konsistente Benennung aller Konzepte und deren Eigenschaften ist ein wichtiger Bestandteil eines einheitliches Gesamtsystems. An folgende Namen sollten sich alle Dienste halten:
- _eventstore_: Die Datenspeicher und -Versionierungseinheit. Dazu folgende weitere Begriffe:
  * _writer_: Schreib-Part des Eventstores
  * _database_: In Bezug auf den Eventstore die Speichereinheit
  * _views_:  Zugriffsdienste des Eventstores zum Bereitstellen von Daten. Eine spezielle View ist die _Full-Data-View_.
   * _position_: Generelle Eventposition. Eindeutig im ganzen System.
- _messagebus_: Der Bus, über dem die _Events_ verteilt werden. Dabei gibt es _Producer_ und _Consumer_, sowie die Nachrichten in _Topics_ gegliedert werden.
- _event_: Bezieht sich auf Events, nicht auf Veranstaltungen
- _assembly_: Eine Veranstaltung. Um Verwirrung zu vermeiden wird nicht "Event" genutzt.
- _committee_: Ein Gremium (angelehnt an OS3). TODO: könnte auch "council" sein.
- _organisation_: Die Organisation der OS4-Instanz.
- _action_: Eine definierte Aktion in der Domain-Logik.

Namen, die nicht einfach so genutzt werden sollten:
- _database_ (im allgemeinen/losen Kontext): Ist in diesem Fall zu allgemein, da das System mehrere Datenbanken und -technologien verwendet.
- _webserver_: Damit ist nicht klar, welcher dienst gemeint ist, ob eine Menge an Diensten gemeint ist oder der ganze Server.
- _collectionstring_: `collection` ist besser und enthäöt redundanten `string`-Teil nicht.

## 20) Fehlerbehandlung
Mit der in diesem Kapitel angesprochenen Fehlerbehandlung ist die Behandlung und Weitergabe an Fehlern zwischen Services gemeint. Bei Fehlern soll (analog zu HTTP) zwischen Client- und Serverfehler unterschieden werden. Clientfehler können nur bei externen Requests (=Requests vom Client) auftreten. Diese werden dem Client gemeldet, sodass er diese behandlen kann. Diese Fehler sind Nutzerfehler (Client als Benutzer des Servers) und müssen nicht geloggt werden. Tritt ein Serverfehler (interner Fehler) auf, muss die aktuelle Operation abgebrochen werden und der Fehler geloggt werden. Mögliche Fehler müssen immer in der API mit spezifiziert werden. Wichtig ist eine konsequente Behandlung aller Fehler. Tritt ein Fehler auf, sollte der Code so gebaut sein, dass kein Recovery notwendig ist, d.h. es muss auf atomare Operationen geachtet werden. Vor allem in Bezug auf den Eventstore ist es nicht möglich, geschriebene Event zu entfernen. Man kann diese zwar Rückgängig machen, jedoch könnte das System in diesem Fall kurzzeitig in einem inkonsistenten Zustand sein. Serverfehler lassen sich grob in Kategorien teilen:

1) Inter-Service Kommunikationsfehler ("Auf Docker/Netzwerk-Ebene"): Ein benötigter Dienst ist nicht erreichbar, oder der Timeout der Anfrage ist abgelaufen. Dies sollte zunächst geloggt werden, sodass Sysadmins diese Fehler in der Visualisierung sehen können. Weiterhin muss die aktuelle Operation abgebrochen werden.
2) Programmierfehler ("Auf Service-Ebene"): Werden wie Inter-Service-Kommunikationsfehler behandelt.
3) Logikfehler: Diese können möglicherweise behandlet werden. Falls nicht, kann ein solcher Fehler an den Client weitergegeben werden (bei einem externen Request; Propagation von Services zum initialen Service, sodass aus dem Serverfehler ein Clientfehler erstellt werden kann), oder dieser wird die 1) und 2) behandelt.

Durch den verteilten Aufbau werden wesentlich mehr Inter-Service Requests durchgeführt. Im Allgemeinen sollte auf ein eher geringes Timeout geachtet werden. Falls die Aktion idempotent war, kann mehrfach versucht werden, die Aktion druchzuführen. Bei nicht-idempotenten Aktionen ist es möglich, dass diese ausgeführt wurden, jedoch die Antwort nicht übermittelt wurde. Folglich darf diese Aktion nicht wiederholt werden.

## 21) Testing
Test Driven Development (TDD) wird für jeden Service verpflichtend (!) vorausgesetzt. Die drei Gesetze des TDD (nach Robert C. Martin):

1) Erst Produktionscode schreiben, wenn ein scheiternder Unit-Test geschrieben wurde.
2) Der Unit-Test darf nicht mehr Code enthalten, als für das Scheitern (und Kompilieren) des Testes notwendig ist.
3) Nur soviel Produktionscode schreiben, wie für das Bestehen des scheiternden Tests erforderlich ist.

Für Unit-Tests sollte das _Build-Check-Operate_-Pattern eingehalten werden. Um gleichzeitig die Tests einfach zu halten, muss eine domänenspezifische Testsprache entwickelt werden. Für Unit-Tests sollte das F.I.R.S.T.-Prinzip eingehalten werden. Für jeden behobenen Fehler (im späteren Entwicklungszyklus) muss ein Regression-Test geschrieben werden.

## 22) Codestyle und Design innerhalb der Services
Die [Smells und Heuristiken](https://moderatemisbehaviour.github.io/clean-code-smells-and-heuristics/) aus Clean Code werden als grundsätzliche Regeln für den Codestyle verwendet. Für jede Sprache müssen nicht behandelte (oder passende) Regeln geklärt, dokumentiert und in einem Code-Formatting-Tool implementiert werden!

Das Design eines Services muss die fünf Design-Prinzipien von _SOLID_ einhalten. Dies wird durch das TDD begünstigt, da man durch die Tests gezwungen ist, eine überzeugende Abstraktion und De-Isolation im Quelltext zu haben.

## 23) Migrationen
Zwei Vorschläge (TODO):

1) Einführen einer `schema_id` für jedes Event. Da Events nicht geändert werden dürfen, werden bei einer Migration Events erstellt, die z.B. alte Keys löschen und die Daten zu neuen Keys eines Modells konvertieren (=Migrationslogik ausführen). Dabei muss das System offline genommen werden. Die aktuelle Version der Daten entspricht dem aktuellen Schema-Stand. Falls vergangene Daten abgerufen werden sollen, müssen die Schema-Stände der einzelnen Modelle Schritt für Schritt migriert werden, sodass alle Modelle im Anschluss auf dem aktuellen Stand sind.
2) Eine Datenabstraktionsschicht wrappt die Views des Eventstores (oder pro View?). Es werden die Daten immer mit der aktuellen Version zum Lesen angeboten und zum Schreiben entgegengenommen. Intern (hinter der Schicht) können alte Datenstände verarbeitet werden, sodass die Schicht beim ausgeben der Daten mögliche Migrationen durchführt. Beim Schreiben wird der Datenbestand langsam migriert: Ist ein altes Schema in den Daten vorhanden wird es gelöscht und die neue Form geschrieben. Dieses Prinzip ermöglicht Schemaänderungen und Updates des Systems, ohne dass es offline genommen werden muss. Die Daten werden wieder versioniert, d.h. Services fragen Daten in einer bestimmten Version an. Nach einer Schemaänderung kann die alte und neue Version aus der Datenabstraktionsschicht gelesen werden. Im 2. Schritt werden alle Services auf das neue Schema umgestellt. Als drittes wird das alte Schema zum Lesen und Schreiben aus der Datenabstraktionsschicht entfernt.

Gibt es noch weitere Möglichkeiten?

## 24) Inter-Service-Kommunikation
Etwas Generelles vorweg: Einige Services müssen einen HTTP-Server implementieren, soweit sie eine Interaktion mit dem Client bieten. Dies sind v.a. die Services, zu denen im Schaubild ein Pfeil vom HaProxy ausgeht. Dementsprechend sollte HTTP die erste Wahl sein, da es gute HTTP-Frameworks (für den Webserver) und Request-Bibliotheken für alle Sprachen gibt. Bibliotheken, um Anfragen über andere Protokolle zu stellen, sollten sich in der Regel ebenfalls gut einbinden lassen. Bedacht sollte auf Services gelegt werden, die Schnittstellen für mehrere Protokolle implementieren: Falls die Selbe Schnittstelle auf mehreren Wegen angesprochen werden kann, muss für eine passende Abstraktion im Quelltext gesorgt werden. Wenn zwei Technologien verwendet werden, die jeweils einen Server (=Code der auf einen Socket binded) verwenden, muss geprüft werden, ob beide Server in einer Programminstanz laufen oder ebenfalls die Schnittstellen abstrahiert und zwei Versionen des Services gestartet werden muss. Dabei gibt es eine Version für Protokoll A, weine weitere für Protokoll B, usw.

# III) Modellierungen

## Organisation, Gremien, Veranstaltungen

[ER-Diagramm](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1#R7V3bcts2EP0avXTGGpHg9dF2EqdNk6Z1mjZ9ydASLLGlCAWkLNtfX9ACJBKAJEgiATCTF5sELyIXZw92F4vlAFzPH29wspi9RxOYDdzR5HEAXg1c1%2FGciPyrWp7WLaHjrRumOJ3Qk7YNt%2BkzpI0j2rpMJ7BonFgilJXpotk4RnkOx2WjLcEYrZqn3aOs%2BauLZAqFhttxkomtf6WTckZbA9%2FbHngL0%2BmM%2FrQLQLA%2BMk%2FY2fRVilkyQataE3g9ANcYoXK9NX%2B8hlklPSaY9XVvdhzdPBmGealywYdf8Cr6VlwWq%2FBh%2FOXLo7%2F4PbuoLqhu85BkS%2FrK9GnLJyYDjJb5BFZ3cQbgajVLS3i7SMbV0RXpddI2K%2BcZPTxJitnmXPER6VM%2FQFzCx1oTfeQbiOawxE%2FkFHo0Dqn4KICc0F%2Fvr2rdEdNzZrWeAAxCCYXAdHPvrZDIBpXTETJjmJaKaEReG%2BFyhqYoT7JfEVpQWfwLy%2FKJAjxZlqgpNviYln9Xlw99uveF3qzafvVY33liOzl5m9pF1e4Xdr9qZ3vZy972usllpRpkN0c5XLe8SSshvBzf2WsFWuIx3CcZqqEJnsJyz3lUgHDSUD4RAxhmSZk%2BNHWx9f5kCKvpwFzo4epZb%2BkulVpHne6c1Okj6zs9iBV7nWr%2BxWjojUBT%2BWlPKeOC3vwjSslbbU9B9%2FcFeVYeOJtnOIMbBCjdYDhPlyKgmug5wKotEKkHmkTqRhIidSVEGnTFo57Io91qWdhnNXMV1cwLrCLXGJjsZNUB1I7hU7WLY9eqLhZNyM8QJ3lRJlm5zKfGmS90bGO%2BwNesFG6fmQ%2BoGhiOVWoRBD%2BMyPb7GFjVx5HoOuRae92p9Xlt7DtmvKthwNpuD72jfYcoCprOA%2FM67XUeImAVmtzvFU2Rqv20RVO4eQrmirq2oym2i5u%2BWzAdH9YgFmjQAFNoEZbur%2B%2F%2Fe07eXTwW07%2FvPz%2B8Gf%2F57e7C%2BwGldqEklbKqbVMLkIG4SUsXgUVQ2ieMGpQ%2BLMtniAU8mQ6QecbdRF8Q1TXK71PzHnXMicr3XcOiYjc2wEfKrpZria8VKI5sviIdaXKnBWUYuEFGnv9qSTam1cY7%2BMTayE9smkVkZFm6KKAWVYkiTlVGoqoEsunLzkgl1qopx4UluoJ82EvIhwLkP79smsRz7PsH8RzqxHN0mBc%2BJHNoHTF4oClIF4jmhlZBMo%2B210a%2Ba87KjxU5RjVKTXFCJBEzHWOxB%2BqO2WvkO6KVvz%2BlYgub19vWFkchC%2FxHmN29HKwoIh0npPlqvMQPh5OlzCEv8KMm8i4cm0IV%2B4RRQ94KEi7HWfVXJDQ8Q%2FO7ZaGF8sng2aR8X6T8SEL5UVeU74ohQkeQUKfW4Sl66bSrl6frndOR4lUhQk7trE982mhDn62HHkDJPRNK9iPJERl8lpRGiTsYHc4gkTnxnYW7IjEaojlltaFtqjOF1jC3qzy7oxoRaEw8N4d560PyrmitX5KOSMwHmp0R5%2FrIvGS9kWZXjMq%2FS0o4RTgVIzPG5QVGxuUlUtUNXi4WVgirSetAtrZEr7DEkN9wOBQkRV6wbIojydJpTrbHRBwQkwbmZV7SA%2FN0Mln71LBIn5O7l1tVcl5UNPPyHv7VwH9ViZbcjhB%2FsR4DOtNkJvyasIFE1m5nshYjh9%2BrrD3fsKzBD0fzLHOlbe%2BgP34lMOZXdhUGPMFf1YGc4w1dzw3jBs3EXYFpe86OBATAM9daMPSqDlCpd1VLv2Mb6hhsPblbET2eZvR4P9DTAXpaX%2FhmJ3pc%2B%2BJjUWhZfAzIsoV4lRMgK01fGRGur%2BtPdECByM5HiFPyHpVv8NLWqIlwqnV5hgbJl9urqFQs7%2FZat%2FqSbvXPtCqZonlNVHk8XHYo2vEauxZEd3wvevUKaGygRmaYHuueUEgTy605IoDjEX0GGFVTsRjNHaRzPWDc1BhhQV1%2BUrY3YJQmTH1bVmVorn67BRc%2FVyt38%2Bdto4DVXoZEAo5MJCERWRmZzkIivoQDrDMCrclZBm1HQPRkcALRVvuUlpnZFM7A49JQXFEVpJmHfleqYPNK6a4Q7bW%2BWl0%2B3oS7bHNN440nBvBuyU%2BKDotWFeCy8p0wHCqm33amBHqDAv0uF%2BC5vRwO2GPXdOE16U6jqhByCf02qILm8iinKEJoiyZ4%2FdQEcUXxFSzGMwzTO1nNIK1LtlxuxGQPeyBNtzt90DtX2nNXgVm3fdMIMa9IWMj088S6ZUwB51e7figoiyfzq6Ou5ChJjURlivLi609MeneYyS4pinSaz8n7y44uC4iLrwhPIE4rUpIfX2A4hvkYfn1I4UryE1mGVl8TgvKnOVoW4gmyrBOtFgBnDINI9AcdWR%2FGnRGe7sqQJ9nCtpgAvmpI1a76aL4sKm4%2F4fm8dcDmmkwRXiA62H2Qo8clX%2FqBzO%2BQzRq6XdFOEOqlnbqdZSgKFbRuBMmjUB43feJ7eqNQ7D1rSvIHyjKYZ%2FCh%2BmSBSULhi6nEyg54Z9VUxAUBlamTv6yjN8kZPjcJJ8lu1ysozYbKEYyxw0wxV904UI1U2FXiMxAjFWlRMVsJ5wuEB9dgcOlhswzCJUr4voxBWNxfS8giNJ%2B2226s%2BhRf4QxdUZ3uPLJkXPufVGAQ5GpsewGHrIPpEd2nkocGzTv1MJolTqUyAkO7wmjsuWvE8z4tp1lKupTvfZ0pkp7vDpsTLSCMZHaehKVD0BVLi1bxemz7DPEqyUpJVUad4xrgFtJ6ksWfsWxUa0Fe0gKd4qB26LsuhtO2Q3N526HyxJRq3vZmDIsBcBvAsH6FdbjLiEzNVqQJAc9K0npuOjkpEkWlt7RBK9Nf5twsVrGp7Uoio6ETscJjzHZ0bNc7Joz64vOkMLtYwo%2BbUgSS4rlsAqSRyNxVADkSA%2FF6S%2FecZClz2e8GC%2F9FqhPOR5aBGg0jL4waWDmtvDd57%2BSpdgLNud7pzAVcmI3lvm9Btr6jfnUW58jXxd2elxaUd%2BMzLWNxGlWWYd5ZdbdYxVy1ZyQ9EH%2FZ4SEfGmjPUOuOSnJVBT2Z48WMrvPG0R34AzGHrB1zLFo1WHTPk3wFC9LZRnU3cHzOEN4EyuqGMBDVlw90tae%2BO51zhLPqs9UmXfOI%2F6ae6kxMC9KSuubiyDAaDnuRN6ffb9j38ZH22S50WeCVGTFWFZHdJ4wamvbP9milKuYv8MtiNRBVAPL8I3r%2Fycluxm%2Bf%2F8n9fy5Syfc%2F9%2Btdx7We21DDduLuwoLrA3opla7yWm1wSA8Dr6mHNn0PT%2Frqx34Oz8oi4p3kRVuGrJBzU60qK7Xv3WvQegvxf8v8%2FuzYkEDkks7ZKUuhcpukkEZLFcLJLkbV%2Bu6tWMkbzd6jCazO%2BB8%3D)

[Schaubild](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Untitled%20Diagram.drawio#R5Vhdb5swFP01PFYCDCR5TNoum7Ssk6qtH29ucMETYGpMk%2FTX7xpMAthRUy1kkfqS2Mfm2j7n3usLFrpM13OO83jBQpJYrh2uLXRlua7jOWP4k8imRkaOVwMRp6GatANu6RtRoK3Qkoak6EwUjCWC5l1wybKMLEUHw5yzVXfaM0u6q%2BY4Ihpwu8SJjt7RUMQKDXxvN%2FCV0ChWS7sIBfVIipvZ6ihFjEO2akHo2kKXnDFRt9L1JUkkew0x9XNf9oxud8ZJJg554E%2B54C8P3t3jt0X68KsokySeXygrrzgp1YnVZsWmoYCzMguJNGJbaLaKqSC3OV7K0RWIDlgs0gR6DjT1TTUrEC7IugWpTc4JS4ngG5iiRt2RImzTOJHqr3YCjAKFxS3uUfMgVqJHW9s7WqChmPkAS66BpSCBZWdP0IhEdfAaeGZw8DZ%2FwUvJmoGLonLwKUxwgny9G2ys3PAIZ7TAgrKssQg7ro12FwK4tXhPM6BadIXBCY0yaC9BGMIBkIJQcPSpGkhpGMrHZ5zALvFTZUoqnjOaiYpRf2b5V3I5MFcKVh%2FmaLKP%2Fa7sji77FmvL7g6lOtqr%2Br%2BJrPnOj1K8Ef5KVjgRZRaZFd7jDP87WCe9YA0MweoaVBsPpZp3hhmtR5J7KEkuGool%2F1QZbc5JSsv0syWzSTeZbe%2B0luKTU%2Bay4CNR4ZwkKoLePe%2BOfI0jhAwkbW%2BBo7M0eZ8lsAK1J3mfIenmqp6FmvcojCG3yxiyda9yPRNjg%2FlVI0WLst%2BEy4sM4vKsuOvlYGTIwY5t4M4bjDq99l5QESWUhAbuTp0EB5DAs3sSuLoE41MmRUev6%2B8IOCZP5G8ml5Q%2F1RVWde8tF1ayH%2Bq%2FR00keMXLZbMQRHp0TjiFnUpxKujnrv9uBNA1aV6HB5LD78nhIV0OdNqI2F9xH7kqgRyFs0Jo9fZnqE2CfjU6MWRCYzU6mO56zT63LpE19SBqzuoWGXsHcGeqWYaLGb2yEyTNGa8J5MCfXb9fnjWRyPCRZzAib0rbJ9gLrmi4uHkWM%2Fr9%2FsXwJWyasWyTsrI4NnMaTQYyDw7fIZmD7u77ZDXW%2BsyLrv8C)

Die Organisation stellt die höchste Verwaltungsstruktur dar. Innerhalb dieser gibt es mehrere Gremien und in diesen Veranstaltungen. TODO: Ausführen...

## Berechtigungen in der Organisationsstruktur

Rollenlevel auf Organisationsebene:

0) Keine Berechtigungen (Standard). Ein Nutzer darf die Gremien sehen, in der er Mitglied ist, oder in einer Veranstaltung Gast.
1) Nutzer-Manager: Darf Nutzer verwalten (erstellen, temporär zu fest, bearbeiten, Löschen, Passwort managen, sperren)
2) Organisations-Manager: Nutzer-Manager + Darf alle Gremien sehen, erstellen, löschen, Nutzer zuweisen, Nutzer als Verwalter im Gremium ernennen und die Weiterleitungsstruktur bearbeiten.
3) Superadmin: Wie Organisations-Manager, hat jedoch in allen Gremien und Veranstaltungen alle Rechte

Jeder darf seine eigene Rolle ändern, jedoch nur herabstufen. Alle Nutzer mit einem Rollenlevel ab (inkl.) 1 dürfen die Rollen anderer Nutzer setzen, jedoch nur auf seine eigene Rolle, oder eine darunterliegende. Beispiel Nutzer X hat das Rollenlevel 2, darf somit allen anderen Nutzern die Rollenlevel 0, 1 und 2 zuweisen. Es muss immer ein Nutzer im System mit dem Rollenlevel 3 geben.

In Gremien:
- Mitglieder können Verwalter sein.
- Superadmins auf Organisationsebene sind Verwalter.
- Verwalter können Veranstaltungen verwalten: Erstellen, Löschen, Kopieren, Vorlage auswählen, Importieren, Exportieren, Eigenschaften der Veranstaltung ändern.
- Mitglieder und Gäste sehen alle/ausgewählte Veranstaltungen.

In Veranstaltungen:
- Rechte auf Basis der Gruppenzuweisung des Gremiums.
- Superadmins auf Organisationsebene haben alle Rechte.
- Gremienverwalter haben alle Rechte.
- Es gibt eine Superadmingruppe.
- Admins können Nutzer Gruppen zuweisen und Gruppenberechtigungen einstellen.
- Nutzer bekommen neues Feld "Funktion", damit die Gruppen nur für die Rechtezuweisungen benutzt werden.

## Weiterleitungen

Ein Nutzer ab Rollenlevel 2 kann die Weiterleitungsstruktur bestimmen. Jedem Gremium können mehrere Gremien zugewiesen werden, an die Weitergeleitet werden kann. Zyklische Abhängigkeiten und Selbstzuweisungen sind dabei erlaubt.

## Nutzerverwaltung
- Gästegruppe als Default
- Temporäre Nutzer: Admins in Veranstaltungen können temporäre Nutzer anlegen. Diese sind normale Nutzer, haben ein temporär-Flag, nur einen Nutzernamen, haben Gruppenzuweisungen, können sich einloggen (optional, wenn Password vergeben) und sind genau einer Veranstaltung zugeordnet. Nur diese Veranstaltung können temporäre Nutzer sehen. Admins können diese Nutzer löschen. In der zentralen Nutzerverwaltung können temporäre Nutzer in "echte" Nutzer umgewandelt werden. Dabei muss es möglich sein, mehrere temporäre Nutzer mehrerer Veranstaltungen zu einem Nutzer zusammenzufassen, sodass alle Nutzerreferenzen angepasst werden müssen.

## URLs
Veranstaltungen sind unter `org.openslides.com/<veranstaltungs-id>/` erreichbar. Unter `/` Ist das Dashboard. Für Unterseiten des Dashboards (Nutzerverwaltung, ...) gibt es `/dashboard/` und für Login `/login/`. Veranstaltungen können eine eindeutige Subdomain angeben, z.B. `event3` Anstatt der Veranstaltungsid kann auch diese Subdomein (soweit konfiguriert) verwendet werden: `org.openslides.com/<subdomain>/`. Folglich gibt es reservierte Namen, wie z.B: `dashboard`. Der Server kann so konfiguriert werden, dass `<subdomain>.org.openslides.com/` intern als `org.openslides.com/<subdomain>/` umgeschrieben wird, sodass der Nutzer beide Schreibweisen nutzen kann. Zumindest könnte es ein redirect geben.

## Anonymous
Der Anonymous kann pro Veranstaltung ein- und ausgeschaltet werden. Das Gremien/Veranstaltungs-Dashboard ist für anonymous nicht sichtbar. Ein Nutzer muss die URL der Veranstaltung kennen, um diese zu öffnen. Der Anonymous wird als Nutzer mit Id 0 (analog zu OS3) behandelt, ist (implizit) in der Gäste-Gruppe und hat den Rollenlevel 0.

## Config-Variablen
Da es nun Modelle für Gremien und Veranstaltungen gibt, können viele Config-Variablen aus OS3, die diesen zugeordnet sind, als Modelleigenschaften behandelt werden. Für Configs für die Organisation muss wieder ein eigenes Modell angelegt werden.

Aufteilung der OS3-Config-Werte:
Für die Organisation (Aus Allgemein-configs):
- Organisationsname
- Impressum
- Datenschutz
- Login-Text
- Theme
- Logos, Schriftarten für Dashboard und weiteres.

Nutzerverwaltung (Ebenfalls unter dem Config-Modell gespeichert):
- Alles von PDF-Export und Email

Für jedes Gremium
- Gremienname

Für jede Veranstaltung
- Teilnehmende: Allgemein
- Rest von Allgemein:
  * Veranstaltungstitel
  * Veranstaltungsbeschreibung
  * Verasntaltungsort
  * Dauer
  * Startseitentitel
  * Startseitentext
  * Anonyme Nutzer zulassen (!)
  * Export-Sektion
- Anträge, Wahlen
- Benutzerdefinierte Übersetzungen

# IV) Client
- Gremien-Dashboard
- Ausgelagerte Nutzerverwaltung
- Verwaltung des Dashboards/der Organisation (Logos, Schriftarten, ...)
- Umbau des Repository-Systems
- erweiterte Fehlerbehandlung: Abgebrochene Requests, da dienste nicht verfügbar sind, ...