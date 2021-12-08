# Setup

Der Vote-Service kann entweder alleinstehend oder in zwei separaten Services betrieben werden: Dem
Vote-Service und dem Vote-Decrypt-Service. Der Vote-Decrypt-Service
sollte von einer neutralen dritten Partei in einem anderen
Rechenzentrum betrieben werden.

Der Vote-Decrypt-Service wird beim Start ein asynchrones Schlüsselpaar übergeben. Nur
der Vote-Decrypt-Service darf den geheimen Schlüssel kennen.

Der Vote-Decrypt-Service hat keinen Zugriff auf den Datastore oder
andere Services innerhalb von OpenSlides. Er ist stateless. Das heißt, er speichert nichts.


# Abstimmung im Client

Wenn der Client abstimmt, dann zieht er sich vom Vote-Decrypt-Service
den öffentlichen Schlüssel. Mit diesem verschlüsselt er seine Stimme.

Das Request-Body ist fast wie bisher.

https://github.com/OpenSlides/OpenSlides/wiki/poll.vote

Der Key `value` wird verschlüsselt. Die anderen Keys sind im Klartext.

In das verschlüsselten `value`-object wird ein vom Client zufällig
gewähltes token geschrieben.

Außerdem speichert der Client seinen
Vote-Weight. Das Ist der Wert, der im Key user/vote_weight steht.
Bisher wurde der Wert vom Server eingesetzt. Durch die
Verschlüsselung geht das nicht mehr. Der Client muss exakt den Wert
nutzen, der in der Datenbank steht. Anderenfalls wird seine Stimme
als nicht valide zurückgewiesen.

[Der Vote-Weight ist problematisch. Dieser wird am Ende zusammen mit
der Stimme veröffentlicht. Wenn jeder Nutzer einen anderen
Vote-Weight hat, dann kann am Ende ganz leicht ausgelesen werden,
welche Stimme zu welchem Nutzer gehört.]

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
        }))
    }


Der Client schickt den Request an den Vote-Service.


# Validierung durch Vote-Service

Der Vote-Service funktioniert fast wie jetzt:

https://github.com/OpenSlides/openslides-vote-service/blob/fad912ac41081796005601849b00dd21ec5f1a50/internal/vote/vote.go#L175-L302


Er zieht aus der auth-session die UserID. Schaut, dass der Nutzer
anwesend ist, überprüft, dass der Request-user für den Vote-User
abstimmen darf (Stimm-Delegierung) und der Vote-User in einer Gruppe
ist, die abstimmen darf.

Anschließend wird der verschlüsselte Value an
den vote-decrypt-service gesandt. Jedoch ohne die user-id. Außerdem
werden die Poll-Metadaten mit gesandt (assignment- oder motion-poll,
Global_yes aktiviert etc.) und der Vote-Weight-Wert aus der Datenbank
für den Nutzer.


# Validierung durch Vote-Decrypt-Service

Der Vote-Decrypt-Service entschlüsselt die Stimme. Anschließend wird
sie validiert. Nach der Entschlüsselung wird daher dieser Code
ausgeführt:

https://github.com/OpenSlides/openslides-vote-service/blob/fad912ac41081796005601849b00dd21ec5f1a50/internal/vote/vote.go#L414-L500


Zusätzlich wird überprüft, dass der übergebene Vote-Weight-Wert mit
dem entschlüsselten Vote-Weight-Wert identisch ist.

Als Rückgabewert wird dem Vote-Service mitgeteilt, ob die Stimme
valide ist (true oder false). Die entschlüsselte Stimme wird nicht zurückgegeben. Die
Stimme wird NICHT gespeichert.


# Speichern der Stimme

Wenn der Vote-Service die Antwort bekommt, dass die Stimme valide
ist, dann speichert er in Redis oder Postgres sowohl die
verschlüsselte Stimme als auch die Information, dass der Nutzer
abgestimmt hat. In der selben Datenbank-Transaktion wird
sichergestellt, dass der Nutzer vorher noch nicht abgestimmt hat.

Dies entspricht der aktuellen Implementierung des Vote-Service.

Der einzige Unterschied ist, dass beim long-Backend (postgres) die
Information wer abgestimmt hat und wie er abgestimmt hat nicht mehr
getrennt gespeichert werden muss. Das long-Backend wird daher schneller.


# Ende der Abstimmung

Wie jetzt auch schon sendet das Backend am Ende der Abstimmung ein
Signal an den Vote-Service, dass die Abstimmung zuende ist.

Der Vote-Service lädt alle verschlüsselten Stimmen aus dem Backend
(postgres/redis) und sendet diese an den Vote-Decrypt-Service.


# Entschlüsseln der Ergebnisse

Der Vote-Decrypt-Service entschlüsselt die Stimmen. Anschließend wird die Reihenfolge der
Stimmen zufällig getauscht. Die Liste der entschlüsselten Stimmen
wird an den Vote-Service zurückgegeben. Zum Beispiel:

[{
   votes: {<option_id>: <amount>} | 'Y' | 'N' | 'A'};
   token: string;
   weight: decimal(6);
  },{
   votes: {<option_id>: <amount>} | 'Y' | 'N' | 'A'};
   token: string;
   weight: decimal(6);
}]

Die Liste der Werte wird mit dem geheimen Schlüssel signiert und die
Signatur mit zurückgegeben.

Es wird erneut nichts gespeichert. Geht beim Vote-Service etwas
schief, kann das selbe Request mehrfach gesandt werden.


# Auswerten der Abstimmung

Der Vote-Service leitet das Ergebnis an das Backend weiter (wie jetzt
auch schon).

Das Backend wertet das Ergebnis aus. Es wird zusätzlich im Datastore
der signierte Datenblob vom Vote-Decrypt-Service nebst der signatur
gespeichert.  Dieser Blob wird mit der Poll veröffentlicht.


# Überprüfung durch die Clients

Die Clients kontrollieren, das Datenblob. Insbesondere kontrollieren
sie die Signatur mit dem öffentlichen Schlüssel des
vote-decypt-service. Es ist der Schlüssel, mit dem sie ihre stimme am
Anfang verschlüsselt haben. Da der Client sein Token kennt, überprüft
er, ob seine Stimme richtig ist und ob die Anzahl der Stimmen in der
Vote richtig ist. Hierfür muss der Client während der Abstimmung wissen, wieviele User Stimmberechtigt waren.

Optional kann der Client den Datenblob mit Signatur an den
Vote-Decrypt-Service senden, damit dieser bestätigt, dass die
Signatur richtig ist.


# Angriffszenarien

Die Sicherheit basiert auf der Annahme, dass der Admin des
Vote-Service und der Admin des Vote-Decrypt-Service nicht
zusammenarbeiten.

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
den Vote-Decrypt-Service.

Mögliche Angriffe sind folgende:


## Vote-Service-Admin betreibt eigenen Vote-Decrypt-Service

Der Vote-Service-Admin betreibt illegal seinen eigenen Vote-Decrypt-Service und teilt den Usern über die Konfig die URL zu seinem eigenen Service mit. Diese ziehen den öffentlichen Schlüssel zum Vote-Service-Admin, wodurch dieser alles mitlesen kann.

Dieser Angriff fällt auf, wenn die Clients am Ende das Abstimmungsergebnis validieren und den Datenblob an den Vote-Decrypt-Service senden. Die User müssen dafür aber sehr genau kontrollieren, dass sie die richtige URL aufrufen und keine Tippfehler-URLs haben. In der Regel machen Nutzer das nicht.


## Vote-Service-Admin markiert User über Vote-Weight

Der Vote-Weight ist eine Dezimal-Zahl mit 6 Stellen. Ohne das Ergebnis wesentlich zu manipuliern kann der Admin jedem User ein individuelles Vote-Weight geben (User1: 1.000001, User2: 1.000002, etc). Am Ende wird der Vote-Weight zu jeder Stimme veröffentlicht. Der Admin weiß daher, wer wie abgestimmt hat.

Dieser Angriff sollte leicht auffallen.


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

Dieser Angriff fällt nur auf, wenn Nutzer später beweisen könnten, dass sie nicht abgestimmt haben. Dies dürfte sehr unwahrscheinlich sein.


## Abfangen und einzelnes entschlüsseln der Stimmen

Der Vote-Service-Admin kann die eingehenden Requests (welche sowohl die User-ID als auch die verschlüsselte Stimme enthalten) überwachen und dann jeweils einzeln einen `vote-results` Request zum Vote-Decrypt-Service schicken, der nur genau eine Stimme enthält. Der Vote-Decrypt-Service wird diese ordnungsgemäß entschlüsseln, die nicht vorhandene Reihenfolge vertauschen und das entschlüsselte Ergebnis zurückgeben. Somit erfährt der Vote-Service-Admin, wer wie abgestimmt hat.

Dieser Angriff würde nur auffallen, falls der Vote-Decrypt-Service irgendwie die Requests überwacht und die Diskrepanz zwischen entweder der Anzahl der Stimmen in den Polls und in den "falschen" Anfragen bemerkt oder zwischen den angelegten Polls und den gesandten Requests (beides extrem unwahrscheinlich/schwer sicherzustellen). Eine alternative Lösung wäre, `vote-result`-Requests mit nur einer Stimme nicht zuzulassen; dies würde allerdings bedeuten, dass, wenn ein Poll zufällig tatsächlich nur eine Stimme hat, dieser nicht ausgewertet werden kann und dieser Ausnahmefall zusätzlich von Vote-Service, Backend und Client abgefangen und dargestellt werden würde.

# Performance

Die Performance dürfte nicht viel schlechter sein als der aktuelle
Vote-Service. Vorausgesetzt ist natürlich eine schnelle
Netzwerkverbindung zwischen Vote-Service und Vote-Decrypt-Service. Da
die Requests parallel gesandt werden, dürfte sich die
Gesamtzeit nicht verschlechtern. Nur jeder Nutzer muss die Zeit des
Roundtripps zwischen den Services länger warten (wenige Millisekunden).

Außerdem kommt die Entschlüsselung hinzu. Das sollte aber relativ
schnell gehen. Es ist lediglich mehr CPU im vote-decrypt-Service. Den
Vote-Decrypt-Service kann man aber beliebig skalieren, da er
stateless ist.


# Interface der Services

Das Interface des Vote-Service verändert sich nicht. Nur die Rückgabe
des Stop-Requests sind nicht mehr die Einzellstimmen, sondern der
Vote-Blob mit Signatur. Das Backend muss beim Stoppen einer Abstimmung entsprechend angepasst werden.

Der Vote-Decrypt-Serivce hat vier URLs:


## vote-validate

Nimmt eine verschlüsselte Stimme und poll-metadaten entgegen und teilt mit, ob
die stimme valide ist.

Wird nur vom Vote-Service aufgerufen, es ist aber unkritisch, wenn
jemand anderes die URL aufruft.


## vote-results

Nimmt eine Liste von verschlüsselten Stimmen entgegen und gibt diese
entschlüsselt in zufälliger Reihenfolge zurück.

Wird nur vom Vote-Service aufgerufen, es ist aber unkritisch, wenn
jemand anderes die URL aufruft.


## Key

Gibt den öffentlichen Schlüssel zurück.

Wird vom Client aufgerufen.


## Validate-Signature

Erhält einen signierten Daten-Blob und teilt mit, ob der Blob mit dem
geheimen Schlüssel signiert wurde.

Wird vom Client bzw. Manuell vom User aufgerufen.


# Verschlüsselungsbibliothek

Für die Verschlüsselung sollte [tink](https://developers.google.com/tink) verwendet werden. Es ist eine Bibliothek die sowohl für Javascript/Typescript als auch für Go entwickelt wird und alle für die crypographie wichtigen Schritte befolgt.