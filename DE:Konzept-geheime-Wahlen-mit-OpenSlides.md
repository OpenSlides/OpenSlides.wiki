# Einleitung

Das Konzept geheimer Wahlen mit OpenSlides basiert auf drei Komponenten. OpenSlides, dem Wahlhelfer und dem Wahlbeobachter. Das Konzept funktioniert, wenn diese drei Komponenten nicht unabhängig voneinander sind und nicht in böser Absicht zusammenarbeiten.

Durch das Konzept wird ermöglichst, dass nur wahlberechtigte Personen eine Stimme abgeben können, das Wahlergebnis jedoch von keiner der drei Komponenten gefälscht werden kann und keine der Komponenten herausfinden kann, welcher Wahlberechtiger wie abgestimmt hat.


# Das Konzept

Vor einer Abstimmung generien der Wahlhelfer und der Wahlbeobachter jeweils ein kryptogafisches Schlüsselpaar. Die öffentlichen Schlüssel werden an die Wahlberechtigten verteilt. Diese verschlüsseln ihre Stimme mit beiden Schlüsseln und senden diese an OpenSlides. OpenSlides überprüft die Wahlberechtigung und das jede Person nur einmal abstimmt. Am Ende der Abstimmung werden alle verschlüsselten Stimmen an den Wahlhelfer gesandt. Dieser entschlüsselt die Stimmen und gibt sie in zufälliger Reihenfolge an den Wahlbeobachter weiter. Dieser erhält ebenfalls die verschlüsselten Stimmen von OpenSlides und kontrolliert, dass diese richtig vom Wahlhelfer entschlüsselt wurden. Sowohl der Wahlhelfer als auch der Wahlbeobachter signieren das Ergebnis, welches an die Wahlberechtigten zurückgegeben werden.

Die verteilten öffetlichen Schlüssel werden während der Wahl sowohl im Client als auch auf dem Projektor grafisch dargestellt. Die Wahlberechtigten, der Wahlhelfer und der Wahlbeobachter sind aufgerufen zu überprüfen, dass die Darstellung auf ihrem eigenen Bildschirm identisch mit der Darstellung auf dem Projektor ist.

Der Ergebnis einer Abstimmung besteht aus drei Teilen:
1. Den entschlüsselten Stimmen in zufälliger Reihenfolge,
2. Eine Liste mit kryptografischen Hashes (Prüfsummen) von allen abgegebenen Stimmen und
3. den Signaturen des Wahlhelfers und des Wahlbeobachters.

Die Liste mit den Hashes stellt sicher, dass der Wahlhelfer und der Wahlbeobachter die selben Stimmen auszählen und keine Stimmen hinzufügen, entfernen oder verändern können. Außerdem kann jeder Wahlberechtige am Ende der Abstimmung kontrollieren, dass der Hash seines Stimmzettels im Ergebnis ist und somit gezählt wurde.

Der verschlüsselte Wahlzettel besteht aus der Stimme des Nutzers ("ja, "Nein" oder der Name eines Kandidaten) und der poll_id, daher einer für jede Abstimmung eindeutigen Nummer.

Dem Wahlhelfer und dem Wahlbeobachter wird mitgeteilt, die Stimmen welcher poll_id sie entschlüsseln. Enthält ein entschlüsselter Stimmzettel eine andere poll_id, so wird dieser nicht entschlüsselt. Der Wahlhelfer und der Wahlbeobachter merken sich das Ergebnis zu einer poll_id. Werden sie mit der selben poll_id erneut aufgerufen geben sie das selbe ergebnis zurück, selbst wenn andere Daten übergeben wurden. Hierdurch wird sichergestellt, dass OpenSlides jeden Stimmzettel nur einmal entschlüsseln lassen kann.

## Vor der Abstimmung

Vor der Abstimmung wird ein Wahlhelfer und ein Wahlbeobachter bestimmt. Diese können vom Wahlleiter bestimmt, durch das Gremium gewählt oder auf einen anderen Weg festgelegt werden. Diese laden den entsprechenden WebAssembly-Code und generieren darüber ihr Schlüsselpaar. Der öffentliche Schlüssel wird an das Backend gesandt und über die in OpenSlides üblichen Wege in die Datenbank gespeichert und über den Autoupdate-Service an alle Wahlberechtigten verteilt. Während der Abstimmung wird der generierte öffentliche Schlüssel auf dem Bildschirm des Wahlhelfer und des Wahlbeobachter angezeigt.

Während der Abstimmung halten der Wahlhelfer und der Wahlbeobachter eine Verbindung zum Vote-Service offen, damit Daten gepusht werden können.


## Abstimmung im Client

Die Clients ziehen die öffentlichen Schlüssel des Wahlhelfers und des Wahlbeobachters und zeigen eine grafische Darstellung auf ihrem Bildschirm an. Gleichzeitig wird die gleiche Darstellung auf dem Projektor angezeigt. Der Client ist angehalten, die Darstellungen zu vergleichen. Anschließend verschlüsselt er seine Stimme zusammen mit der poll_id mit den öffentlichen Schlüsseln des Wahlhelfers und des Wahlbeobachters. Dieser verschlüsselte Stimmzettel wird an den Vote-Service gesendet.

Der Request-Body an den Vote-Service ist beispielsweise:

    {
        id: Id; // poll_id
        user_id: id; // vote-user. Für Vote-Delegation.
        
        value: base64(enc({
            // pollmethod in (Y, N)
            votes: {<option_id>: <amount>} | 'Y' | 'N' | 'A';

            // pollmethod not in (Y, N)
            votes: {<option_id>: 'Y' | 'N' | 'A'} | 'Y' | 'N' | 'A';
            
            poll_id: id
        }))
    }



## Validierung und Speichern durch den Vote-Service

Der vote-service prüft wie bisher, dass der Nutzer authentifiziert ist und abstimmen darf.

Anschließend speichert er im Vote-Backend (Redis oder Postgres) sowohl die
verschlüsselte Stimme als auch die Information, dass der Nutzer
abgestimmt hat. In der selben Datenbank-Transaktion wird
sichergestellt, dass der Nutzer vorher noch nicht abgestimmt hat und die Abstimmung noch läuft.


## Ende der Abstimmung

Das OpenSlides-Backend sendet am Ende der Abstimmung ein Signal an den vote-service.

Der vote-service lädt alle verschlüsselten Stimmen aus dem Backend
(postgres/redis) und pusht diese an den Wahlhelfer zusammen mit der poll_id.


## Entschlüsseln der Stimmen durch den Wahlhelfer

Der Wahlhelfer kontrolliert, ob ihm zu der poll_id bereits Daten vorliegen. Wenn ja, werden diese zurückgegeben. Anderenfalls werden die Daten berechnet.

Hierfür hasht er alle verschlüsselten Stimmen. Anschließend werden die Stimmen entschlüsselt und in eine zufällige Reihenfolge gebracht.


Enthält die entschlüsselte Stimme eine poll_id, die nicht mit der vom vote-service übergebenen poll_id übereinstimmt, wird diese nicht in die Liste der entschlüsselten Stimmen aufgenommen. Das selbe kann passieren, wenn die Stimme technisch nicht entschlüsselt werden kann.

Die Liste der Hashes und die Liste der entschlüsselten Stimmen wird aneinandergefügt und zusammen signiert.

Zuletzt werden die Daten zusammen mit der Signatur unter der poll_id gespeichert und an den Vote-Service zurückgegeben.


## Entschlüsseln der Stimmen durch den Wahlbeobachter

Der Wahlhelfer gibt die Daten des Wahlhelfers an den Wahlbeobachter weiter. Außerdem wird die poll_id und die verschlüsselten Stimmen übergeben.

Der Wahlbeobachter führt die selben Schritte wie der Wahlhelfer durch. Anstatt die entschlüsselten Stimmen in eine zufällige Reihenfolge zu bringen, wird überprüft, dass jede entschlüsselte Stimme in dem Datenpaket des Wahlhelfers vorhanden ist.

Zuetzt wird eine weitere Signatur über die Daten des Wahlhelfers gebildet und alle Daten gemeinsam an den Vote-Service zurückgegeben. Dieser erhält daher die folgenden Daten:

  {
    hash_liste: Liste der hashes aller verschlüsselten Stimmzettel,
    entschlüsselte_stimmen: Liste aller entschlüsselten Stimmen, die entschlüsselt werden konnten und die passende poll_id hatten,
    signatur_wahlhelfer: Die Signatur des Wahlhelfers,
    signatur_wahlbeobachter: Die Signatur des Wahlbeobachters
  }

Durch die zufällige Reihenfolge der entschlüsselten Stimmen kann kein Zusammenhang zwischen einem Hash und der entsprechenden entschlüsselten Stimme gebildet werden.


## Auswerten der Abstimmung

Der Vote-Service leitet das Ergebnis an das Backend weiter.

Das Backend wertet das Ergebnis aus. Zusätzlich zu der Auswertung wird das doppelt signierte Datenpaket gespeichert. Bei veröffentlichung der Wahl werden die Daten im Original an alle Wahlberchtigten verteilt.


## Löschen der Abstimmung im Vote-Service

Das OpenSlides-Backend sendet nach dem erfolgreichen Speichern der Daten im Datastore einen Clear-Request an den Vote-Service.

Der vote-service löscht hieraufhin alle Informationen zur Abstimmung (die verschlüsselten Stimmen) aus dem Vote-Backend.

Der vote-service informiert den Wahlhelfer und den Wahlbeobachter über das erfolgreiche Speichern der Daten. Diese löschen daraufhin alle Daten inklusive ihrer geheimen Schlüssel.


###### Ab hier TODO ######

## Überprüfung durch die Clients

Die Clients erhalten nun die signierte Liste der Abstimmungsergebnisse. Sie überprüfen mit dem
öffentlichen Hauptschlüssel, ob die Daten verändert wurden. Da der Client sein Token kennt,
überprüft er, ob er seine Stimme in der Liste finden kann und ob diese richtig ist. Außerdem überprüft er,
ob die Anzahl der Stimmen in der Liste richtig ist. Hierfür muss der Client während der Abstimmung
wissen, wie viele User stimmberechtigt waren.

Optional kann der Client die signierte Abstimmungsliste durch eine externe Software überprüfen. Hierdurch wird sichergestellt, das der OpenSlides-Client nicht manipuliert wurde.


# Kommunikation zwischen Collector und Decrypter

Die Kommunikation zwischen vote-service und dem decrypter passiert über gRPC.

Hierbei kann optional sichergestellt werden, dass kein Man-in-the-middle-Angriff passiert und nur berechtigte Services miteinander kommunizieren. Dies ist jedoch außerhalb des vorliegenden Konzepts und wird über entsprechende Firewall-Regeln bzw. TLS-Zertifikate sichergestellt.


# Setup des decrypters

Das Setup eines decrypters ist möglichst einfach. Es wird keine Datenbank benötigt. Die wenigen Daten, die gespeichert werden müssen, werden direkt auf der Festplatte abgelegt. Dies sind pro Poll der Poll-Key zusammen mit dem Entschlüsselungs-Hash.

Alternativ zum Speichern der Daten auf der Festplatte wird es auch möglich sein die Daten in eine Postgres-Datenbank zu speichern.

Der Vote-Decrypt-Service kann so betrieben werden, dass er nur Requests vom Vote-Service/OpenSlides-Server annimmt. Über entsprechende Firewall-Einstellungen können alle anderen IPs gesperrt werden. Auf diese Weise besteht ein hoher Schutz gegen DDoS- und andere Angriffe.


# Angriffszenarien

Die Sicherheit basiert auf der Annahme, dass der Admin des
Vote-Service und der Admin des decrypters nicht
zusammenarbeiten.

Der Admin des decrypters kennt die Reihenfole, in der die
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
dann die Signatur fehlschlagen würde. Der decrypter
gibt nur einen Datensatz zurück, weshalb dieser ebenfalls Nutzern
nicht unterschiedliche Daten geben kann.

Der Vote-Service-Admin kann keinen angepassten JS-Code an die Clients
ausliefern, der die Signatur falsch prüft, da die Clients den
Datenblob auch manuell prüfen können. Entweder im Terminal oder über
einen externen Service.

Mögliche Angriffe sind folgende:


## Vote-Service-Admin betreibt eigenen Vote-Decrypt-Service

Der Vote-Service-Admin betreibt illegal seinen eigenen decrypter und verteilt seinen eigenen öffentlichen Hauptschlüssel des falschen decrypters.

Dieser Angriff fällt auf, wenn die Clients die Signatur des Hauptschlüssels über eine sichere Quelle überprüfen.


## Manipulierte Client-Software

Der Vote-Service-Admin könnte einen gefälschten Client ausliefern. Dieser verhält sich zwar korrekt, sendet die unverschlüsselte Stimme (oder mit einem Schlüssel des Vote-Admins) aber zusätzlich noch an eine andere URL.

Mit dem Angriff wird die Wahl nicht manipuliert. Der Admin erfährt jedoch, wie welcher Nutzer abgestimmt hat.

Da OpenSlides sehr viele Requests absendet, wäre es selbst für einen aufmerksmane Nutzer sehr schwer, möglich die Daten zu entdecken.

Eine Lösung wäre, dass wir für das Voting eine abgeschlossene App/Browser-Plugin/etc. anbieten, welches code-reviewed wurde und vom Admin zur Laufzeit nicht angepasst werden kann.


## Falsche Anzahl der Wahlberechtigten 

Bei größeren Veranstaltungen könnte der Vote-Service-Admin gegenüber den Nutzern behaupten, dass mehr Leute stimmberechtigt sind. Zum Beispiel behauptet er, dass 100 Personen stimmberechtigt sind, obwohl es tatsächlich nur 80 sind. Die 20 Differenzstimmen kann nun der Admin selbst abgeben.

Nach der oben beschriebenen Überprüfung durch die Clients fällt dies nicht auf. Der Angriff fällt nur auf, wenn ein Nutzer weiß, dass es (nach der Satzung) nur 80 Delegierte hätte geben dürfen, aber 100 Stimmen abgegeben wurden.


## Abstimmen für Nichtwähler

Der Vote-Service-Admin könnte beim Beenden einer Wahl für alle Nicht-Wähler eine Stimme abgeben. Der Angriff funktioniert nur für Nicht-Wähler, die auf Anwesend gesetzt sind.

Dieser Angriff fällt nur auf, wenn Nutzer später beweisen könnten, dass sie nicht abgestimmt haben. Dies dürfte sehr schwierig sein.


## Abfangen und einzelnes Entschlüsseln der Stimmen

Der Admin kann bei einer Person herausfinden, wie diese abgestimmt hat, wenn er dafür in Kauf nimmt, dass die Abstimmung ungültig wird. Er sendet dafür die eine Stimme an zur Entschlüsselung an den Decrypt-Service. Dieser entschlüsselt die Stimme. Da es nur eine Stimme gibt, kann die Reihenfolge nicht geändert werden und der Admin erfährt, wie diese eine Stimme unverschlüsselt aussieht.

Allerdings kann der Admin anschließend die anderen Stimme nicht mehr entschlüsseln, da dies zu einem anderen Entschlüsselungs-Hash führen würde. Insbesondere kann er die anderen Stimmen nicht unter einer anderen poll_id an den decrypter senden, da dann die Stimmen mit einem anderen Poll_key verschlüsselt sind.

Der Angriff kann nicht dadurch abgewehrt werden, dass der Vote-Decrypt-Service die Stimmen nur dann entschlüsselt, wenn mindestens X Stimmen übergeben werden. Denn der OpenSlides-Admin kann ohne Probleme X Fake-Stimmen erstellen und mit dem öffentlichen poll_key verschlüsseln. Wenn er die Fake-Stimmen und die eine User-Stimme übersendet und entschlüsseln lässt, dann kann er in der Rückgabeliste ohne Probleme seine eigenen Stimmen aussortieren und erhält nur die User-Stimme.

Eine Verteidigung gegen diesen Angriff existiert noch nicht.


# Performance

Die Performance währned einer Abstimmung ist identisch wie der aktuelle
Vote-Service.

Erst am Ende einer Abstimmung müssen die Einzelstimmen entschlüsselt werden.


# Interface der Services

Der decrypter hat drei URLs. Alle urls werden nur vom Vote-Service aufgerufen, es ist aber unkritisch, wenn
jemand anderes diese aufruft. Alle urls sind idempotent.

## vote-start

Erzeugt einen asymmetrischen Poll-Key und gibt den öffentlichen Key zurück.


## vote-results

Nimmt eine Liste von verschlüsselten Stimmen entgegen und gibt diese
entschlüsselt in zufälliger Reihenfolge zurück. Speichert den Hash und stellt sicher, dass dieser bei weiteren Requests nicht unterschiedlic hist.


## vote-clear

Löscht alle Daten zu einer Poll


# Kryptograhie

Folgende kryptografischen Operationen sind erforderlich:


## Hauptschlüssel

Der asynchrone Hauptschlüssel wird nur zum Signieren verwendet. Er muss vom Decrypter nur gelesen werden. Für ein einfaches Setup sollte jedoch ein Tool angeboten werden, um den Schlüssel zu erstellen. Der Hauptschlüssel sollte sicher genug sein, dass er für einen längeren Zeitraum nicht ausgewechselt werden muss. 

Theoretisch kann - wenn gerade keine Abstimmung läuft - der Hauptschlüssel ausgetauscht werden. Da der Fingerprint des öffentlichen Schlüssels an die Clients verteilt werden muss, sollte dies nur überlegt passieren.


## Poll-Keys

Die Poll-Keys werden pro Abstimmung erstellt. Dies passiert beim Starten einer Abstimmung. Zu diesem Zeitpunkt gibt es (solange nicht parallel andere Veranstaltungen laufen) keine hohe CPU last. Das Erstellen sollte jedoch nur wenige 100 Millisekunden dauern, damit der Poll-Manager auf den Response nicht lange warten muss.

Die Poll-Keys werden nur zum Verschlüsseln verwendet.


## Verschlüsseln der Votes

Die Votes haben eine unbestimmte Größe. In den meisten Fällen sollte es unter 100 Byte sein. Das System sollte jedoch mit 1kb großen Stimmen keine Performanceprobleme bekommen.

Das Verschlüsselungsverfahren muss sicherstellen, dass die verschlüsselten Daten nicht verändert wurden, da die Daten über den (potenziell bösen) OpenSlides-Admin an den Decrypter gesandt werden und nicht weiter signiert sind. Ein HMAC ist daher erforderlich.

Außerdem muss das Verfahren sicherstellen, dass bei der Verschlüsselung der gleichen Daten unterschiedliche verschlüsselte Daten entstehen. Der OpenSlides-Admin kennt am Ende einer Abstimmung sowohl die verschlüsselten Einzellstimmen als auch die entschlüsselten Einzelstimmen. Es darf ihm nicht möglich sein durch erneutes verschlüsseln der Einzelstimmen den Klartext einer Stimme der verschlüsselten Stimme zuzuordnen. Es muss daher eine `probabilistic encryption` verwendet werden.

Die Verschlüsselung passiert verteilt in jedem Client. Die Geschwindigkeit beim Verschlüsseln sollte daher keine Rolle spielen.

Die Entschlüsselung passiert in einem Request. Grundsätzlich sind es gleichviele Einzelstimmen. Eine Parallelisierung sollte (auf die Anzahl der CPU-Kerne) möglich sein. Ein solcher Request ist zwar nicht zeitkritisch, sollte jedoch nicht mehr als ein paar Sekunden dauern. Während dem Request dürfte es keine weiteren Anfragen an den Decrypter geben.

Die Besonderheit ist, dass nicht ein großer Datenblob entschlüsselt wird, sondern viele kleine. Bei einer hybriden Verschlüsselung müssen daher sehr viele AES-Schlüssel mit dem asymmetrischen Verfahren entschlüsselt werden. Das asymmetrische Verfahren sollte daher schnell sein.


## Signieren 

Durch den Hauptschlüssel werden die öffentlichen Poll-Keys sowie die Liste aller Stimmen signiert. Dies passiert immer in nicht kritischen Momenten. Die Signatur des poll-keys muss nur für den Zeitraum der Abstimmung halten. Die Signatur für die Gesamtliste sollte jedoch für einen längeren Zeitraum die Echtheit beweisen können.
