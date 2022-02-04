# Einleitung

Der Vote-Service besteht aus zwei Komponenten. Dem Collector und dem Decrypter. 

Der Collector entspricht dem aktuellen Vote-Service. Er nimmt die Steuerungsbefehle des OpenSlides-backend entgegen, sowie die einzelnen Votes der Nutzer.

Der Decrypter hat zugriff auf die privaten krypografischen Schlüssel. Er ist in der Lage die verschlüsselten Stimmen der Clients zu öffnen.

Der Vote-Service wird entweder mit beiden Komponenten zusammen gestartet oder nur mit dem Collector. Im zweiten Fall muss ein separater Vote-Decrypt-Service gestartet werden. Dieser sollte von einer neutralen dritten Partei in auf einem eigenen Server betrieben werden.

Dem Decrypter wird beim Start ein asynchrones Schlüsselpaar übergeben: den Hauptschlüssel. Nur
der Decrypter darf den geheimen Hauptschlüssel kennen.

Der Vote-Decrypt-Service hat keinen Zugriff auf den Datastore oder
andere Services innerhalb von OpenSlides.


# Ablauf einer Abstimmung

## Vorbereitung der Clients

Vor den Abstimmungen erhalten die Clients den öffentlichen Hauptschlüssel von OpenSlides. Sie können den Fingerprint des Schlüssels sicherstellen, dass der Schlüssel nicht verfälscht wurde. Den Fingerprint des Hauptschlüssels müssen sie über eine sichere, vom OpenSlides Betreiber unabhängige Quelle erhalten.


## Starten einer Abstimmung

Beim starten einer Abstimmung erhält der Collector ein Kontrollsignal über das OpenSlides-Backend. Dieser leitet das Signal an den Decrypter weiter. Zusätzlich werden Meta-Daten zur Abstimmung übertragen. Zum Beispiel welche Abstimmungsmodi erlaubt sind (Ja, nein enthaltung, global yes, etc).

Der Decrypter genieriert daraufhin ein neues geheimes Schlüsselpaar. Dieser wird poll-key genannt. Der Poll-key wird mit dem Hauptschlüssel signiert und zusammen mit den Poll-Meta-Data gespeichert. Anschließend wird der öffentliche poll-key über den Collector an die stimmberechtigten User weitergegeben.

Der Decrypter legt für jede Poll ein Audit-Log an. In diesem werden alle wesentlichen vorgänge protokolliert.


## Abstimmung im Client

Der Client überprüft die mit dem öffentlichen Hauptschlüssel die Signatur des öffentlichen poll-key. Anschließend wird mit dem öffentlichen poll-key die Stimme sowie ein paar Metadaten verschlüsselt.

Das Request-Body ist fast wie bisher.

https://github.com/OpenSlides/OpenSlides/wiki/poll.vote

Der Key `value` wird verschlüsselt. Die anderen Keys sind im Klartext.

In das verschlüsselten `value`-object wird ein vom Client zufällig
gewähltes Token geschrieben.

Außerdem speichert der Client seinen
Vote-Weight. Das Ist der Wert, der im Key user/vote_weight steht.
Bisher wurde der Wert vom Server eingesetzt. Durch die
Verschlüsselung geht das nicht mehr. Der Client muss exakt den Wert
nutzen, der in der Datenbank steht. Anderenfalls wird seine Stimme
als ungültig zurückgewiesen.

[Der Vote-Weight ist problematisch. Dieser wird am Ende zusammen mit
der Stimme veröffentlicht. Wenn jeder Nutzer einen anderen
Vote-Weight hat, dann kann am Ende ganz leicht ausgelesen werden,
welche Stimme zu welchem Nutzer gehört.]

Außerdem schreibt in den verschlüsselten Bereich eine qualifizierte Poll-ID. Das ist die Domain der OpenSlides-Instanz (z. B. aus dem Key organization/1/url) sowie die poll id. Zum Beispiel `example.openslides.com/1`.



Der Request-Body ist Beispielsweise:

    {
        id: Id; // poll_id
        user_id: id; // vote-user. Für Vote-Delegation.
        
        value: base64(enc({
            // pollmethod in (Y, N)
            votes: {<option_id>: <amount>} | 'Y' | 'N' | 'A';

            // pollmethod not in (Y, N)
            votes: {<option_id>: 'Y' | 'N' | 'A'} | 'Y' | 'N' | 'A';
            
            weight: Decimal(6);
            token: string;
            poll_id: string;
        }))
    }


Der Client schickt den Request an den Vote-Service.


## Validierung durch Vote-Service

Der Vote-Service funktioniert fast wie jetzt:

https://github.com/OpenSlides/openslides-vote-service/blob/fad912ac41081796005601849b00dd21ec5f1a50/internal/vote/vote.go#L175-L302


Er zieht aus der auth-session die UserID. Schaut, dass der Nutzer
anwesend ist, überprüft, dass der Request-user für den Vote-User
abstimmen darf (Stimm-Delegierung) und der Vote-User in einer Gruppe
ist, die abstimmen darf.

Anschließend wird der verschlüsselte Value an
den Decrypter weitergegeben. Jedoch ohne die user-id. Außerdem
wird die qualifierzierte poll-id und der Vote-Weight-Wert aus der Datenbank
für den Nutzer mitgesandt.


## Validierung durch den Decrypter

Der Decrypter entschlüsselt die Stimme. Anschließend wird
sie validiert. Nach der Entschlüsselung wird daher dieser Code
ausgeführt:

https://github.com/OpenSlides/openslides-vote-service/blob/fad912ac41081796005601849b00dd21ec5f1a50/internal/vote/vote.go#L414-L500


Zusätzlich wird überprüft, dass der übergebene Vote-Weight-Wert mit
dem entschlüsselten Vote-Weight-Wert identisch ist und die verschlüsselte qualifizierte poll_id mit der übergeben poll_id.

Als Rückgabewert wird dem Vote-Service mitgeteilt, ob die Stimme
valide ist (true oder false). Die entschlüsselte Stimme wird nicht zurückgegeben. Die
Stimme wird NICHT gespeichert.


## Speichern der Stimme

Wenn der Collector die Antwort bekommt, dass die Stimme valide
ist, dann speichert er im Vote-Backend (Redis oder Postgres) sowohl die
verschlüsselte Stimme als auch die Information, dass der Nutzer
abgestimmt hat. In der selben Datenbank-Transaktion wird
sichergestellt, dass der Nutzer vorher noch nicht abgestimmt hat.

Dies entspricht der aktuellen Implementierung des Vote-Service.

Der einzige Unterschied ist, dass beim long-Backend (postgres) die
Information wer abgestimmt hat und wie er abgestimmt hat nicht mehr
getrennt gespeichert werden muss. Das long-Backend wird daher schneller.


## Ende der Abstimmung

Wie jetzt auch schon sendet das OpenSlides-Backend am Ende der Abstimmung ein
Signal an den Vote-Service, dass die Abstimmung zuende ist.

Der Vote-Service lädt alle verschlüsselten Stimmen aus dem Backend
(postgres/redis) und sendet diese an den Vote-Decrypt-Service.


## Entschlüsseln der Ergebnisse

Der Vote-Decrypt-Service entschlüsselt die Stimmen. Anschließend wird die Reihenfolge der
Stimmen zufällig getauscht. Die Liste der entschlüsselten Stimmen
wird an den Vote-Service zurückgegeben. Zum Beispiel:

[{
   votes: {<option_id>: <amount>} | 'Y' | 'N' | 'A'};
   token: string;
   weight: decimal(6);
   poll_id: string;
  },{
   votes: {<option_id>: <amount>} | 'Y' | 'N' | 'A'};
   token: string;
   weight: decimal(6);
   poll_id: string;
}]

Die Liste der Werte wird mit dem Hauptschlüssel signiert und die
Signatur mit zurückgegeben.

Es wird erneut nichts gespeichert. Geht beim Vote-Service etwas
schief, kann das selbe Request mehrfach gesandt werden.


## Auswerten der Abstimmung

Der Vote-Service leitet das Ergebnis an das Backend weiter (wie jetzt
auch schon).

Das Backend wertet das Ergebnis aus. Es wird zusätzlich im Datastore
der signierte Datenblob vom Vote-Decrypt-Service nebst der signatur
gespeichert.  Dieser Blob wird mit der Poll veröffentlicht.


## Löschen der Abstimmung im Vote-Service

Wie jetzt auch schon sendet das OpenSlides-Backend nach dem erfolgreichen Speichern der Daten im Datastore ein Clear-Request an den Vote-Service.

Der Collector löscht hieraufhin alle Informationen zur Abstimmung (die verschlüsselten Stimmen) aus dem Vote-Backedn.

Der Decrypter löscht hieraufhin den poll-key. Anschließend ist der Decrypter nicht mehr in der Lage Votes für diese Abstimmung entgegenzunehmen. Anschließend signiert er das audit-log und sendet über den Collector an OpenSlides zurück.

Geht bei dem Request etwas schief, kann das OpenSlides-Backend erneut das Clear-Request absenden. Das Audit-Log wird dann erneut zurückgegeben.

Es ist unschädlich, wenn der poll-key sich in einem Backup befindet und daher nicht endgültig gelöscht werden kann. Wichtig ist nur, dass der Decrypter nach einem Clear-Request keinen Zugriff mehr auf den poll-key hat.


## Überprüfung durch die Clients

Die Client erhalten nun die signierte Liste der Abstimmungsergebnisse sowie das signierte audit-log. Sie überprüfen mit dem öffentlichen Hauptschlüssel, ob die Daten verändert wurden. Da der Client sein Token kennt, überprüft
er, ob seine Stimme in der Liste finden kann und ob diese richtig. Außerdem überprüft ob die Anzahl der Stimmen in der List richtig ist. Hierfür muss der Client während der Abstimmung wissen, wieviele User Stimmberechtigt waren. Im audit log wird kontrolliert, ob es Auffälligkeiten gibt.

Optional kann der Client den signierte Abstimmungsliste und den Auditlog durch eine externe software überprüfen. Diese externe software könnte der vote-decrypt-service sein oder ein weiterer "vote-validate-service". Auch eine unabhängige "validate-App" wäre möglich.


# Kommunikation zwischen Collector und Decrypter

Werden beide Komponenten im selben vote-service betrieben, dann läuft die Kommunikation über direkte Funktionsaufrufe.

Wird der vote-decrypt-service und der vote-service separat betrieben, dann werden die Funktionen über gRPC aufgerufen.

Hierbei kann optional sichergestellt werden, dass kein Man in the middle angriff passiert und nur berechtigte Services miteinander kommunizieren. Dies ist jedoch außerhalb des vorliegenden Konzepts sondern wird über entsprechende Firewall Regeln bzw. TLS Zertifikate sichergestellt.


# Setup des vote-decrypt-service

Das setup eines separat betriebenen vote-decrypt-service ist möglichst einfach. Es wird keine Datenbank benötigt. Die wenigen Daten, die gespeichert werden müssen, werden direkt auf der Festplatte abgelegt. Dies ist der audit log sowie die poll-keys zusammen mit den poll-meta-data.

Alternativ zum Speichern der Daten auf der Festplatte, wird es auch möglich sein die Daten in eine Postgres-Datenbank zu speichern.

Der vote-decrypt-service kann so betrieben werden, dass er nur requests vom vote-service/OpenSlides-Server annimmt. Über entsprechende Firewall einstellungen können alle anderen IPs gesperrt werden. Auf diese weise besteht ein hoher Schutz gegen DDOS- und andere Angriffe.


# Angriffszenarien

Die Sicherheit basiert auf der Annahme, dass der Admin des
Vote-Service und der Admin des Vote-Decrypt-Service nicht
zusammenarbeiten. Wird der Vote-Service mit der Decrypter-Komponente gestartet oder beide Services durch den selben Admin betrieben, dann besteht kein Schutz.

Der Admin des Vote-Decrypt-Service kennt die Reihenfole, in der die
Stimmen abgegeben wurden. Er weiß aber nicht, welche Nutzer wann
abgestimmt hat. Der Admin des Vote-Service kennt die Reihenfolge,
in der die Nutzer abgestimmt haben, kann aber die unverschlüsselten
Stimmen nicht den Nutzern zuordnen. Insbesondere kann er die
entschlüsselte Stimme nicht neu verschlüsseln um sie mit den gespeicherten verschlüsselten Stimmen zu vergleichen. Wenn er die entschlüsselten Stimmen neu verschlüsselt entstehen anderer Datenblobs.

Keiner der Admins kann eine Stimme entfernen, verändern oder
hinzufügen. Dies würde bei der Auswertung durch die Clients auffallen.

Der Vote-Service-Admin hat nicht die Möglichkeit jedem User
unterschiedliche Daten anzuzeigen (jeder Nutzer wird seine korrekte
Stimme angezeigt, aber alle anderen Stimmen sind manipuliert), weil
dann die Signatur fehlschlagen würde. Der Vote-Crypt-Service-Admin
gibt nur einen Datensatz zurück, weshalb dieser ebenfalls Nutzern
nicht unterschiedliche Daten geben kann.

Der Vote-Service-Admin kann keinen angepassten JS-Code an die Clients
ausliefern, der die Signatur falsch prüft, da die Client den
Datenblob auch manuell prüfen können. Entweder im Terminal oder über
einen externen service.

Der Vote-Service-Admin kann eine Stimme nicht mit unterschiedlichen Poll-Meta-Daten an den Vote-Decrypt-Service übersenden um so über unterschiedliche Rückgaben der Validate-Funktion Rückschlüsse auf die Stimme zu erhalten. Denn der Vote-Service-Admin kann pro Poll-ID nur ein Satz an Poll-Meta-Daten übergeben. Durch die in der verschlüsselten Stimme enthaltene qualifizierte poll-id wird sichergestellt, dass nur dieser eine Datensatz für die validierung verwendet wird.

Mögliche Angriffe sind folgende:


## Vote-Service-Admin betreibt eigenen Vote-Decrypt-Service

Der Vote-Service-Admin betreibt illegal seinen eigenen vote-decrypt-service und teilt den Usern über die Konfig die URL zu seinem eigenen Service mit. Diese bekommen den den öffentlichen Hauptschlüssel des falschen vote-decrypt-service.

Dieser Angriff fällt auf, wenn die Clients die Signatur des Hauptschlüssels über eine sichere Quelle überprüfen.


## Vote-Service-Admin markiert User über Vote-Weight

Der Vote-Weight ist eine Dezimal-Zahl mit 6 Stellen. Ohne das Ergebnis wesentlich zu manipuliern kann der Admin jedem User ein individuelles Vote-Weight geben (User1: 1.000001, User2: 1.000002, etc). Am Ende wird der Vote-Weight zu jeder Stimme veröffentlicht. Der Admin weiß daher, wer wie abgestimmt hat.

Dieser Angriff fällt auf, wenn die Nutzer am Ende die Gesamtstimmliste erhalten. Alternativ könnte Nutzern bei der Abstimmung der eigene Vote-Weight angezeigt werden, welcher in den verschlüsselten Bereich der Vote geschrieben wird. In diesem Fall fällt der Angriff bereits vor der Stimmabgabe auf.


## Manipulierte Client-Software

Der Vote-Service-Admin könnte einen gefälschten Client ausliefern. Dieser verhält sich zwar korrekt, sendet die unverschlüsselte Stimme (oder mit einem Schlüssel des Vote-Admins) aber zusätzlich noch an eine andere URL.

Mit dem Angriff wird die Wahl nicht manipuliert. Der Admin erfährt jedoch, wie welcher Nutzer abgestimmt hat.

Da OpenSlides sehr viele Requests absendet, währe es selbst für einen aufmerksmane Nutzer kaum möglich die Daten zu entdecken.

Eine Lösung wäre, dass wir für das Voting eine abgeschlossene App/Browser-Plugin/etc anbieten, welches Code-Reviewed wurde und vom Admin zur Laufzeit nicht angepasst werden kann.


## Falsche Anzahl der Wahlberechtigten 

Bei größeren Veranstaltungen könnte der Vote-Service-Admin gegenüber den Nutzern behaupten, dass mehr Leute Stimmberechtigt sind. Zum Beispiel Behauptet er, dass 100 Personen stimmberechtigt sind, obwohl es tatsächlich nur 80 sind. Die 20 Differenzstimmen kann nun der Admin selbst abgeben.

Nach der oben beschriebenen Überprüfung durch die Clients fällt dies nicht auf. Der Angriff fällt nur auf, wenn ein Nutzer weiß, dass es (nach der Satzung) nur 80 Delegierte hätte geben dürfen, aber 100 Stimmen abgegeben wurden.


## Abstimmen für Nichtwähler

Der Vote-Service-Admin könnte beim Beenden einer Wahl für alle Nicht-Wähler eine Stimme abgeben. Der Angriff funktioniert nur für Nicht-Wähler, die auf Anwesend gesetzt sind.

Dieser Angriff fällt nur auf, wenn Nutzer später beweisen könnten, dass sie nicht abgestimmt haben. Dies dürfte sehr schwierig sein.


## Abfangen und einzelnes entschlüsseln der Stimmen

Der Vote-Service-Admin kann die eingehenden Requests (welche sowohl die User-ID als auch die verschlüsselte Stimme enthalten) überwachen und dann jeweils einzeln einen `vote-results` Request zum Vote-Decrypt-Service schicken, der nur genau eine Stimme enthält. Der Vote-Decrypt-Service wird diese ordnungsgemäß entschlüsseln, die nicht vorhandene Reihenfolge vertauschen und das entschlüsselte Ergebnis zurückgeben. Somit erfährt der Vote-Service-Admin, wer wie abgestimmt hat.

Dieser Angriff fällt nach der Abstimmung im Audit-Log auf. Jeder `vote-result` request wird mit der Anzahl der übergebenen Stimmen überprüft. Sind hier viele Requests mit unterschiedlicher Anzahl an Votes vorhanden, dann gilt die Abstimmung als manipuliert.

Der Angriff ist nur möglich, bevor das `clear`-request an den Decrypter gesandt wurde. Danch kann der poll-key nicht mehr verwendet werden. Eine Abstimmung darf daher nur als nicht manipuliert gelten, wenn der letzte Eintrag im audit-log ein `clear`-request ist.


# Performance

Die Performance dürfte nicht viel schlechter sein als der aktuelle
Vote-Service. Vorausgesetzt ist natürlich eine schnelle
Netzwerkverbindung zwischen Vote-Service und Vote-Decrypt-Service. Da
die Requests parallel gesandt werden, dürfte sich die
Gesamtzeit nicht verschlechtern. Nur jeder Nutzer muss die Zeit des
Roundtripps zwischen den Services länger warten (wenige Millisekunden).

Außerdem kommt die Entschlüsselung hinzu. Das sollte aber relativ
schnell gehen. Es ist lediglich mehr CPU im vote-decrypt-Service. Den
Vote-Decrypt-Service sollte gut skaliert werden können. Jedenfalls die `validate` requests, da bei diesen keine Daten gespeichert werden müssen, auch keine Einträge in das audit-log.


# Interface der Services

Das Interface des Vote-Service verändert sich nicht. Nur die Rückgabe
des Stop-Request ist nicht mehr die Einzellstimmen, sondern der
Vote-Blob mit Signatur. Außerdem gibt das Clear-Request nun den audit-log zurück, der in der Datenbank gespeichert werden muss. Das Backend muss beim Stoppen einer Abstimmung entsprechend angepasst werden. 

Der Vote-Decrypt-Serivce hat vier URLs. Alle urls werden nur vom Vote-Service aufgerufen, es ist aber unkritisch, wenn
jemand anderes diese aufruft.


## vote-start

Erhält und speichert die poll-meta-data. Erzeugt einen asymetrischen poll-key und gibt den öffentlichen zurück.


## vote-validate

Nimmt eine verschlüsselte Stimme und vote-metadaten entgegen und teilt mit, ob
die stimme valide ist.


## vote-results

Nimmt eine Liste von verschlüsselten Stimmen entgegen und gibt diese
entschlüsselt in zufälliger Reihenfolge zurück.


## vote-clear

Löscht den poll-key und gibt das audit-log zurück.


# Kryptograhie

Folgende kryptografischen Operationen sind erforderlich:


## Hauptschlüssel

Der asyncrone Hauptschlüssel wird nur zum signieren verwendet. Er muss vom Decrypter nur gelesen werden. Für ein einfaches Setup sollte jedoch ein Tool angeboten werden, um den Schlüssel zu erstellen. Der Hauptschlüssel sollte sicher genug sein, dass er für einen längeren Zeitraum nicht ausgewechselt werden muss. 

Theoretisch kann - wenn gerade keine Abstimmung läuft - der Hauptschlüssel ausgetauscht werden. Da der Fingerprint des öffentlichen Schlüssels an die Clients verteilt werden muss, sollte dies nur überlegt passieren.


## Poll-Keys

Die Poll-Keys werden pro Abstimmung erstellt. Dies passiert beim Starten einer Abstimmung. Zu diesem Zeitpunkt gibt es (solange nicht parallel andere Veranstaltungen laufen) keine hohe CPU last. Das erstellen sollte jedoch nur wenige 100 Millisekunden dauern, damit der Poll-Manager auf den Response nicht lange warten muss.

Die Poll-Keys werden nur zum verschlüsseln verwendet.


## Verschlüsseln der Votes

Die Votes haben eine unbestimmte größe. In den meisten Fällen sollte es unter 100 Byte sein. Das System sollte jedoch mit 1kb großen Stimmen keine performance Probleme bekommen.

Das Verschlüsselungsverfahren muss sicherstellen, dass die verschlüsselten Daten nicht verändert wurden, da die Daten über den (potenziell bösen) OpenSlides-Admin an den Decrypter gesandt werden und nicht weiter signiert sind. Ein HMAC ist daher erforderlich.

Außerdem muss das Verfahren sicherstellen, dass bei der Verschlüsselung der gleichen Daten unterschiedliche verschlüsselte Daten entstehen. Der OpenSlides-Admin kennt am Ende einer Abstimmung sowohl die verschlüsselten Einzellstimmen als auch die entschlüsselten Einzelstimmen. Es darf ihm nicht möglich durch das erneute verschlüsseln der Einzelstimmen den Klartext einer Stimme der verschlüsselten Stimme zuzuordnen. Es muss daher eine `probabilistic encryption` verwendet werden.

Die Verschlüsselung passiert verteilt in jedem Client. Die Geschwindigkeit beim verschlüsseln sollte daher keine rolle spielen.

Alle stimmen werden zweimal entschlüsselt. Einmal zur validierung während der Abstimmung und einmal zum erstellen des Ergebnisses am Ende der Abstimmung.

Zeitkritisch ist die Entschlüsselung zur Validierung. Die Validierung passiert innerhalb eines "vote"-requests eines Clients. Der Client erwartet daher eine schnelle Rückgabe. Viele dieser Requests werden gleichzeitig abgesendet. Es sollte daher möglich sein viele tausend einzelne votes in unter einer Sekunde zu entschlüsseln.

Die Entschlüsselung am Ende passiert in einem Request. Grundsätzlich sind es gleichviele einzel-votes. Eine parallelisieung sollte (auf die Anzahl der CPU-Kerne) möglich sein. Ein solcher Request ist zwar nicht zeitkrisch, sollte jedoch nicht mehr als ein paar Sekunden dauern. Während dem Request dürfte es keine weiteren Anfragen an den Decrypter geben.


## Signieren 

Durchd den Hauptschlüssel werden die öffentlichen poll-keys sowie die Liste aller Stimmen und das autit-log signiert. Dies passiert immer in nicht kritischen Momenten. Die Signatur des poll-keys muss nur für den Zeitraum der Abstimmung halten. Die signatur für die Gesamtliste und den Audit-Log sollte jedoch für einen längeren Zeitraum die Echtheit beweisen können.
