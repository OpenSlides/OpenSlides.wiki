# Elektronische Antragsabstimmungen und Personenwahlen in OpenSlides

OpenSlides soll so erweitert werden, dass Anträgeabstimmungen und Personenwahlen elektronisch in OpenSlides durchgeführt werden können - ohne externe Voting-Hardware (z.B. Keypads) oder Plugins. Elektronische Abstimmungen und Wahlen werden hier verkürzt mit dem allgemeinen Wort "Voting" beschrieben.
Es wird unterschieden zwischen öffentlichen/namentlichen Voting und geheimen/anonymen Voting.

## Sicherheit
Es muss der Software sowie der Installation vertraut werden. OpenSlides kann nicht für Manipulationen an der Software oder der Infrastruktur belangt werden. Dies schließt auch allt Systemadministratoren und die Verwaltung mit ein.

## Arten von Wahlen

1. **Anonyme Wahlen**: Es werden zur Anonymisierung pro Wahlgang Tokens an die Nutzer verteilt. Die Token können in OpenSlides eingegeben werden. Es wird nicht gespeichert, welcher Benutzer welchen Token verwendet hat. Der Account über dem Abgestimmt wird, muss über die Berechtigung 'Darf wählen' verfügen. Nach der Wahl wird dem Nutzer eine Ergebnistoken (einfache Nummer) gegeben, über die der Nutzer seine Wahl prüfen kann. (Es wird nur die Zuordnung Ergebnistoken <-> Ergebnis gespeichert).

   Da es mehrere Wahlen geben kann, werden mehrere Tokenpools erzeugt: Es ist frei konfigurierbar, wie viele Tokens per Pool generiert werden (Default: Anzahl der Teilnehmenden) sowie wie viele Pools es gibt (Default: Anzahl der Wahlen). Jeder Pool hat mehrere Tokens und jeder Token gehört zu genau einem Pool. Daraus ergeben sich zwei unterschiedliche Abläufe, wie gewählt werden kann:
   1. Jeder Benutzer ist im Besitz eines anonymen Endgerätes. Es kann eine Tokenliste an jeden Nutzer ausgeteilt werden, die aus jeden Pool ein Token enthält. So hat jeder Nutzer pro Wahl (ein Pool wird für eine Wahl benötigt) ein Token zum Abstimmen.
   2. Es gibt wenige Wahlrechner (z.b. in Wahlkabinen), sodass pro Wahlgang alle Tokens eines Pools ausgedruckt werden und an alle Stimmberechtigten verteilt werden können. Dies ist auch möglich, indem ein Berechtigter vor der Wahlkabine sitzt und die Tokens an den Stimmberechtigten beim Betreten der Wahlkabine aushändigt.
   
   Beide Arten unterscheiden sich nicht in der Implementierung, sondern nur, inwiefern die Tokens ausgedruckt und verteilt werden. Also entweder pro Zettel ein Token pro Pool oder alle Tokens nach dem Tokenpool geordnet. Für den Einzelstimmennachweis wird in der Datenbank für jeden Token das dazugehörige Ergebnis gespeichert.

2. **namentliche Wahl**: Nachdem eine Wahl gestartet wurde ist im Hinweis auf die Wahl und in der Wahl selber ein Link zur Stimmabgabeseite gegeben (nicht die /voting, sondern eine in dem Client integrierte View). Nach dem Abstimmen wird das Ergebnis zum Server gesendet, der zu dem Wahlgang und dem Nutzer die Stimme speichert, sodass ein Einzelstimmennachweis möglich ist (Model 'Vote' mit Referenz zum Poll und User). Diese Einzelstimmen kann man pseudoanonymisieren, indem alle Referenzen zu den Benutzern gelöscht werden.

## Tokens
Es muss darauf geachtet werden, dass die Tokens an möglichst wenige Nutzer (am besten keine Nutzer, das ist aber nicht möglich) ausgeliefert werden. Erhält ein Stimmberechtigter Tokens die ihm nicht gehören, kann er mehrfach für andere Personen über diese Tokens abstimmen. Nur wenn eine Wahl vorbei ist und ein Tokenpool benutzt wurde, sind die Tokens in diesem Pool nicht mehr kritisch, d.h. sie können z.b. für Einzelstimmennachweise veröffentlicht werden.

Die Tokens sollten recht kurz sein und ein menschenfreundliches Format aufweisen (Vorschlag: xxx-xxx-xxx-xxx mit Zahlen von 0-9). Dabei muss geprüft werden, dass es viel mehr Tokens gibt, als dass man diese erraten könnte. Dies muss nochmal extra überdacht werden.

Auf den ausgedruckten Zetteln sollte ein Token so aussehen (Barcode in der Config abschaltbar):

`` Pool: 3    Token: 293-591-391-309    <Barcode oder ähnliches>``

## Starten und Beenden einer Wahl
Der Dialog _[Stimmen eingeben]_ wird in seiner jetzigen Form ersetzt: Pro Wahlgang muss der Nutzer beim Erstellen des Wahlgangs eine der folgenden Möglichkeiten auswählen:
* **analoger Wahlgang**
* **elektronischer Wahlgang (geheim)**
* **elektronischer Wahlgang (namentlich)**

Zu **analoger Wahlgang**: Es erscheint der herkömmliche _[Stimmen eingeben]_-Button. Die ausgezählten Stimmen werden manuell in des Formular eingetragen.

Andernfalls (bei elektronischem Wahlgang), erscheint stattdessen ein Button:

Bei Auswahl von **elektronischer Wahlgang (geheim)** öffnet sich ein neuer Dialog, um einen noch vorhandenen Token-Pool auszuwählen, dessen Tokens für diesen Wahlgang freigeschaltet werden. Der elektronische Wahlgang wird mit dem Butten _[Elektronische Wahlgang starten]_ gestartet. Daraufhin geben die Stimmberechtigten elektronisch ihre Stimme ab. Im Dialog wird angezeigt, wie viele Stimmen bereits eingegangen sind.

Bei Auswahl von **elektronischer Wahlgang (namentlich)** öffnet sich ein neuer Dialog, indem ausgewählt werden muss, welche Gruppen stimmberechtigt ist. Im einfachsten Fall wählt man 'Delegierte'. Gibt es unterschiedliche Gruppen an Stimmberechtigten muss im Vorhinein für diese Personengruppen äquivalente Gruppen in OpenSlides angelegt werden. Mehrere Gruppen sind pro Wahlgang stimmberechtigt. Anschließend wird mit dem Butten _[Elektronische Wahlgang starten]_ die Wahl gestartet. Im Dialog wird angezeigt, wie viele Stimmen (von der ausgewählten Gruppe) bereits eingegangen sind.

Mit einem Klick auf _[Elektronische Wahlgang beenden]_ wird der Wahlgang beendet und das Ergebnis an die Person gesendet, der den Wahlgang beendet hat. Der Ersteller des Wahlgangs prüft nun die Ergebnisse. Wenn diese OK sind, kann er sie bestätigen. Damit werden sie veröffentlicht. Falls sie nicht OK sind, kann er die Wahl verwerfen und den Wahlgang wiederholen. Dabei wird der eigentliche Wahlgang nicht gelöscht, sondern nur die darin enthaltenen Stimmabgaben.

Beim Starten einer Wahl wird auf dem Projektor sowie bei allen Clients eine Nachricht erscheinen (wie z.b. beim PDF generieren), dass der Wahlgang für die Wahl X gestartet hat. Die Nachrichten lassen sich für Projektor und Client in der Config abschalten. Ebenso wird eine kurze Nachricht erscheinen, wenn ein Wahlgang geschlossen wird.

## Votingseite für anonymes Wahlen
Diese Seite wird ein eigener Bereich (neben 'site' und 'projector') und nur minimal mit Autoupdates versorgt. Beim Aufrufen der Seite (Kein Singlepage Übergang --> Diese Seite muss einzel geladen werden!) wird nur die aktuelle Wahl übertragen, sodass alle Kandidaten und weitere Details der Wahl angezeigt werden können. Es werden keine Token übertragen. Der Server löscht alle Sessioncookies und meldet alle Nutzer ab. Falls ein Nutzer angemeldet war wird ein Hinweis angezeigt, dass möglicherweise die Anonymisierung aufgehoben ist (?).

Zuerst wird der Nutzer nach seinem Token gefragt (Eingabe über Tastatur oder Barcodescanner) und dieser via POST an der Server zur Prüfung gesendet. Dieser gibt als Antwort entweder Ja oder Nein. Es gibt einen konfigurierbaren Hilfetext auf dieser Seite. Danach kann der Nutzer wählen. Wenn er auf OK klickt, wird das Ergebnis **und der Token** zum Server gesendet, da der Server den Token nochmals prüft (Hintergrund: Die Antwort der ersten Überprüfung kann gefälscht sein; Dann kann der Nutzer nur die Kandidaten sehen, dies ist aber unkritisch). Der Server darf das Ergebnis dieser Stimmabgabe nicht via Autoupdate verteilen, da man sonst bei wenigen Wahlkabinen direkt nachvollziehen kann, wer gerade wie abgestimmt hat! Nach einer Erfolgsnachricht lädt sich die Seite für einen neuen Nutzer neu.

## Technische Details:
* Neue App `voting` mit den Models `Token` und `TokenPool`. Hier befindet sich auch Die List- und Detailviews für `Token` und `TokenPool`. Auch die neue Seite unter `/voting` (ebenso der neue Bereich) wird von hieraus verwaltet.
* Zum Erzeugen der Barcodes kann JsBarcode verwendet werden -> Canvas erzeugen und Base64 Bilddaten extrahieren.
* AssignmentPoll wird um die Eigenschaften `type` (choice: `analog`, `anonym`, `namely`) und 'active' erweitert.
* AssignmentPoll wird um die Eigenschaften `groups` (M2M zu Gruppen) und `token_pool` (ForeignKey zu `TokenPool`) erweitert. Je nach Typ wird hier die Stimmberechtigung festgelegt.
* AssignmentVote wird um die Eigenschaften `token` und `user` erweitert. Beim elektronischen Wählen wird hier die Referenz gespeichert, wer die Stimme abgegeben hat
* Ablauf beim Starten/Beenden einer Wahl: Beim Starten wird ein einfacher POST-Request gesendet, der Wahlgang wird als aktiv gekennzeichnet; nur ein Wahlgang zur Zeit darf aktiv sein. Beim Beenden wird ein POST request gesendet. Die Antwort enthält alle Ergebnisse. Wenn diese Bestätigt werden, wird der Wahlgang auf unaktiv gesetzt und gleichzeitig veröffentlicht. Autoupdates sind dann freigegeben.