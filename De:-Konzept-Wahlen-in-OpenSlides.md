# Elektronische Antragsabstimmungen und Personenwahlen in OpenSlides

OpenSlides soll so erweitert werden, dass Anträgeabstimmungen und Personenwahlen elektronisch in OpenSlides durchgeführt werden können - ohne externe Voting-Hardware (z.B. Keypads) oder Plugins. Elektronische Abstimmungen und Wahlen werden hier verkürzt mit dem allgemeinen Wort "Voting" beschrieben.
Es wird unterschieden zwischen öffentlichen/namentlichen Voting und geheimen/anonymen Voting.

## Sicherheit
Es muss der Software sowie der Installation vertraut werden. OpenSlides kann nicht für Manipulationen an der Software oder der Infrastruktur belangt werden. Dies schließt auch allt Systemadministratoren und die Verwaltung mit ein.

## Wer ist stimmberechtigt?

In den Einstellungen lässt sich eine Gruppe auswählen, dessen Mitglieder standardmäßig für alle Wahlen und Abstimmungen stimmberechtigt sind. Beim Anlegen einer Wahl kann diese Gruppe jedoch geändert werden, sodass es möglich ist, verschiedene Gruppen für verschiedene Wahldurchgänge auszuwählen.

## Arten von Wahlen

1. **Anonyme Wahlen**: Hierbei wird in zwei verschiedene Abläufen unterschieden, die sich in der Konfiguration festlegen lassen.

    a) **Voting über das eignene Benutzerkonto**: Ist ein Nutzer stimmberechtigt kann er über sein Nutzerkonto abstimmen. Nachdem eine Wahl gestartet wurde ist im Hinweis auf die Wahl und in der Wahl selber ein Link zur Stimmabgabeseite gegeben. Dabei wird der Nutzer in der Liste der stimmberechtigten Nutzer markiert, dass er bereits gewählt hat, um mehrfache Stimmabgaben zu vermeiden. OpenSlides speichert nicht die Zuordnung Nutzer<->Stimme, sodass die Stimmabgabe geheim bleibt.

    b) **Voting mit Tokens**: Es können in OpenSlides eine konfigurierbare Zahl an Tokens generiert und als PDF exportiert werden. Diese Tokens enthalten einen Einmal-Link mit einer zufälligen Kennung. Mit dieser URL kann abgestimmt werden, sobald diese freigeschaltet ist. Ein Wahlleiter muss die Tokens für jede Person freischalten und hat die Möglichkeit in der Liste der stimmberechtigten Nutzer den Nutzer als 'hat gewählt' zu markieren. Dies ist nicht verpflichtend, da man durch das Abhaken Rückschlüsse zwischen Nutzer und Stimme schließen kann. 

    Nach jeder Wahl (a sowie b) erhält der Nutzer ein Bestätigungstoken (einfache Nummer) über die der Nutzer seine Wahl prüfen kann. (Es wird nur die Zuordnung Bestätigungstoken<->Stimme gespeichert).


2. **namentliche Wahl**: Nachdem eine Wahl gestartet wurde ist im Hinweis auf die Wahl und in der Wahl selber ein Link zur Stimmabgabeseite gegeben. Nach dem Abstimmen wird das Ergebnis zum Server gesendet, der zu dem Wahlgang und dem Nutzer die Stimme speichert, sodass ein Einzelstimmennachweis möglich ist (Model 'Vote' mit Referenz zum Poll und User). Diese Einzelstimmen kann man pseudoanonymisieren, indem alle Referenzen zu den Benutzern gelöscht werden.

## Starten und Beenden einer Wahl
Der Dialog _[Stimmen eingeben]_ wird in seiner jetzigen Form ersetzt: Pro Wahlgang muss der Nutzer beim Erstellen des Wahlgangs eine der folgenden Möglichkeiten auswählen:
* **analoger Wahlgang**
* **elektronischer Wahlgang (geheim)**
* **elektronischer Wahlgang (namentlich)**

Zu **analoger Wahlgang**: Es erscheint der herkömmliche _[Stimmen eingeben]_-Button. Die ausgezählten Stimmen werden manuell in des Formular eingetragen.
Bei der geheimen Wahl wird der in den Einstellung gesetzte Wahlmodus verwendet.

Andernfalls (bei elektronischem Wahlgang), erscheint stattdessen ein Button:

Beim Auswählen einer elektronischen Wahl öffnet sich ein neuer Dialog, indem ausgewählt werden muss, welche Gruppen stimmberechtigt ist. Gibt es unterschiedliche Gruppen an Stimmberechtigten muss im Vorhinein für diese Personengruppen äquivalente Gruppen in OpenSlides angelegt werden. Mehrere Gruppen sind pro Wahlgang stimmberechtigt. Der elektronische Wahlgang wird mit dem Butten _[Elektronischen Wahlgang starten]_ gestartet. Daraufhin geben die Stimmberechtigten elektronisch ihre Stimme ab. Im Dialog wird angezeigt, wie viele Stimmen bereits eingegangen sind.

Mit einem Klick auf _[Elektronische Wahlgang beenden]_ wird der Wahlgang beendet und das Ergebnis an die Person gesendet, der den Wahlgang beendet hat. Der Ersteller des Wahlgangs prüft nun die Ergebnisse. Wenn diese OK sind, kann er sie bestätigen. Damit werden sie veröffentlicht. Falls sie nicht OK sind, kann er die Wahl verwerfen und den Wahlgang wiederholen. Dabei wird der eigentliche Wahlgang nicht gelöscht, sondern nur die darin enthaltenen Stimmabgaben.

Beim Starten einer Wahl wird auf dem Projektor sowie bei allen Clients eine Nachricht erscheinen (wie z.b. beim PDF generieren), dass der Wahlgang für die Wahl X gestartet hat. Die Nachrichten lassen sich für Projektor und Client in der Config abschalten. Ebenso wird eine kurze Nachricht erscheinen, wenn ein Wahlgang geschlossen wird.

## Votingseite für anonymes Wahlen mit Tokens
Diese Seite wird ein eigener Bereich (neben 'site' und 'projector') und nur minimal mit Autoupdates versorgt. Beim Aufrufen der Seite (Kein Singlepage Übergang --> Diese Seite muss einzel geladen werden!) wird nur die aktuelle Wahl übertragen, sodass alle Kandidaten und weitere Details der Wahl angezeigt werden können. Es werden keine Token übertragen. Der Server löscht alle Sessioncookies und meldet alle Nutzer ab. Falls ein Nutzer angemeldet war wird ein Hinweis angezeigt, dass möglicherweise die Anonymisierung aufgehoben ist (?).

Zuerst wird der Nutzer nach seinem Token gefragt (Eingabe über Tastatur oder Barcodescanner) und dieser via POST an der Server zur Prüfung gesendet. Dieser gibt als Antwort entweder Ja oder Nein. Es gibt einen konfigurierbaren Hilfetext auf dieser Seite. Danach kann der Nutzer wählen. Wenn er auf OK klickt, wird das Ergebnis **und der Token** zum Server gesendet, da der Server den Token nochmals prüft (Hintergrund: Die Antwort der ersten Überprüfung kann gefälscht sein; Dann kann der Nutzer nur die Kandidaten sehen, dies ist aber unkritisch). Der Server darf das Ergebnis dieser Stimmabgabe nicht via Autoupdate verteilen, da man sonst bei wenigen Wahlkabinen direkt nachvollziehen kann, wer gerade wie abgestimmt hat! Nach einer Erfolgsnachricht lädt sich die Seite für einen neuen Nutzer neu.

## Technische Details:
* Neue App `voting` mit den Models `Token` und `TokenPool`. Hier befindet sich auch Die List- und Detailviews für `Token` und `TokenPool`. Auch die neue Seite unter `/voting` (ebenso der neue Bereich) wird von hieraus verwaltet.
* Zum Erzeugen der Barcodes kann JsBarcode verwendet werden -> Canvas erzeugen und Base64 Bilddaten extrahieren.
* AssignmentPoll wird um die Eigenschaften `type` (choice: `analog`, `anonym`, `namely`) und 'active' erweitert.
* AssignmentPoll wird um die Eigenschaften `groups` (M2M zu Gruppen) und `token_pool` (ForeignKey zu `TokenPool`) erweitert. Je nach Typ wird hier die Stimmberechtigung festgelegt.
* AssignmentVote wird um die Eigenschaften `token` und `user` erweitert. Beim elektronischen Wählen wird hier die Referenz gespeichert, wer die Stimme abgegeben hat
* Ablauf beim Starten/Beenden einer Wahl: Beim Starten wird ein einfacher POST-Request gesendet, der Wahlgang wird als aktiv gekennzeichnet; nur ein Wahlgang zur Zeit darf aktiv sein. Beim Beenden wird ein POST request gesendet. Die Antwort enthält alle Ergebnisse. Wenn diese Bestätigt werden, wird der Wahlgang auf unaktiv gesetzt und gleichzeitig veröffentlicht. Autoupdates sind dann freigegeben.