# 1. Einleitung

Das Konzept geheime, kryptografische Wahlen mit OpenSlides basiert auf einem [Mixnet](https://en.wikipedia.org/wiki/Mix_network), einem öffentlichen Bulletin Board und einem Team von Treuhändern, die nach dem Wahlgang ihre eigenen privaten Schlüssel veröffentlichen.

Das Konzept wird am Beispiel von Personenwahlen erklärt. Es lässt sich jedoch auch auf andere Abstimmungen (zum Beispiel "Ja", "Nein", "Enthaltung") übertragen.

Durch das Konzept wird ermöglicht, dass nur stimmberechtigte Personen eine Stimme abgeben können, das Wahlergebnis jedoch von niemanden gefälscht werden kann und niemand herausfinden kann, welcher Stimmberechtigter wie gewählt hat.

Die folgende Seite stellt den Stand des Konzeptes vom 18. Mai 2025 dar.


# 2. Das Konzept

## 2.1 Bulletin Board

Das Bulletin Board ist ein öffentliches Nachrichtenbord, auf welchem neue Nachrichten bzw. Stimmzettel veröffentlicht werden können. Veröffentlichte Nachrichten können weder bearbeitet noch gelöscht werden. Jede Nachricht wird mit einem Zeitstempel veröffentlicht, so dass nach Abschluss der Wahl nachvollzogen werden kann, was wann in welcher Reihenfolge passiert ist.

Die Nachrichten auf dem Bulletin Board sind in einem Format, welches sowohl von Computerprogrammen interpretiert werden können, jedoch auch von Menschen gelesen werden können. Zum Beispiel in JSON.

Das Bulletin Board kann nach Abschluss der Wahl archiviert werden, um so dauerhaft die Korrektheit der Abstimmung zu beweisen.


## 2.2 Mixnet

Ein Mixnet dient der Anonymisierung von Nachrichten. Wenn mehrere Nachrichten an das Mixnet übergeben werden, werden diese durch das Mixnet in eine zufällige Reihenfolge gebracht, sodass am Ende niemand mehr weiß, welche Nachricht von welchem Nutzer kommt. Das Mixnet besteht hierbei aus mehreren Knoten, die unabhängig voneinander sein müssen. Die Sicherheit des Mixnets funktioniert, wenn nicht alle Knoten des Mixnets zusammenarbeiten. Das Mixnet muss aus mindestens zwei Knoten bestehen, wobei mehr Knoten die Sicherheit erhöht.

Das Konzept verwendet ein "encryption Mixnet". Bei diesem wird jede Nachricht mehrfach verschlüsselt. Einmal pro Knoten. Jede Nachricht wird wie eine Zwiebel von mehreren Schalen umgeben, wobei jeder Knoten des Mixnets eine Schalte entfernen kann.

Die Knoten des Mixnets kommunizieren öffentlich über das Bulletin Board. Die verschlüsselten Nachrichten werden vom ersten Knoten aus dem Bulletin Board gelesen, die äußerste Verschlüsselung "entfernt", die Nachrichten in eine neue Reihenfolge gebracht und zurück in das Bulletin Board geschrieben. Von dort werden Sie vom zweiten Knoten des Mixnets gelesen, welches genauso verfährt, bis alle Verschlüsselungsschichten entfernt wurden.

Jeder Knoten des Mixnets ist ein Teilnehmer von OpenSlides. Die Software des Mixnet-Knotens ist in WebAssembly implementiert, so dass diese vom Webbrowser ausgeführt werden kann. Hierdurch ist es nicht nötig, zum Betreiben dex Mixnets eine eigene Software zu starten.


## 2.3 Treuhänder-Team

Das Treuhänder-Team besteht aus mehreren Wahlhelfern. Mindestens zwei. Jeder Treuhänder erzeugt zu Beginn der Wahl einen zufälligen Datensatz, aus dem sich ein gemeinsamer kryptografisches Schlüsselpaar ergibt. Der öffentliche Teil des Schlüssels wird im Bulletin Board veröffentlicht. Mit diesem Schlüssel verschlüsselte Nachrichten können nur gemeinsam vom Treuhänder-Team entschlüsselt werden.

Am Ende der Abstimmung wird von jedem Teilnehmer des Treuhänder-Teams der private Schlüsselteil auf dem Bulletin Board veröffentlicht. Auf diese weise können die verschlüsselten Stimmen von jedem selbst entschlüsselt werden.

Die Treuhänder veröffentlichen die privaten Schlüsselteile nicht direkt im Bulletin Board, sondern senden diese an den Wahlleiter. Dieser kann das Ergebnis vorab auswerten, bevor der geheime Schlüssel zusammen mit dem Wahlergebnis veröffentlicht wird.

Das Treuhänder-Team besteht aus Teilnehmern von OpenSlides. Die Software der Treuhänder ist in WebAssembly implementiert, so dass diese vom Webbrowser ausgeführt werden kann. Hierdurch ist es nicht nötig, zum Betreiben des Treuhänders eine eigene Software zu starten.

Die gleichen Personen können Teil des Mixnets und des Treuhänder-Teams sein. In diesem Fall ist jedoch wichtig, dass für der Mixnet-Schlüssel und der Treuhänder-Schlüsselteil unabhängig voneinander sind.


## 2.3 Ablauf eines Wahlgangs

### 2.3.1 Beginn der Wahl

Für jeden Wahlgang gib es ein eigenes Bulletin Board. Der Wahlgang startet, indem der Wahlleiter die Metadaten des Wahlgangs auf dem Bulletin Board veröffentlicht. Dies sind zum Beispiel die Wahlmethode und das Wählerverzeichnis. Veröffentlicht wird auch, wer Treuhänder und wer Knoten des Mixnets ist.

Die Treuhänder und die Knoten des Mixnets erzeugen hieraufhin ihre kryptografischen Schlüsselpaare und veröffentlichen die öffentlichen Schlüssel im Bulletin Board.


### 2.3.2 Verschlüsseln und Abgabe des Stimmzettels

Jeder Wahlberechtigte lädt die öffentliche Schlüssel des Treuhänder-Teams und der Knoten des Mixnets aus dem Bulletin Board.

Anschließend erstellt er seinen **Stimmzettel**, daher einen Datensatz wie "Ja" oder "Max Mustermann".

Aus dem Stimmzettel wird der **verschlüsselte Stimmzettel** erstellt, indem der Stimmzettel mit dem öffentlichen Schlüssels des Treuhänder-Teams verschlüsselt wird.

Anschließend wird der verschlüsselte Stimmzettel für das Mixnet vorbereitet, in dem er nacheinander mit allen Schlüsseln der Knoten des Mixnets verschlüsselt wird.

Außerdem erzeugt jeder Wahlberechtigte eine vorgegebene Anzahl an **Fake-Stimmzetteln**. Zum Beispiel 9. Diese werden genauso wie der echte Stimmzettel verschlüsselt. Daher erst mit dem Schlüssel des Treuhänder-Teams und anschließend mit allen Schlüsseln des Mixnets. In verschlüsselter Form können die Fake-Stimmzettel nicht von dem echten Stimmzettel unterschieden werden. In entschlüsselter Form jedoch schon. Dies wird erreicht, in dem die Fake-Stimmzettel die gleiche Länge wie der echte Stimmzettel haben.

Von den entschlüsselten Fake-Stimmzetteln wird jeweils ein kryptografischer Hash erstellt, der **Hash der Fake-Stimmzettel**.

Der verschlüsselte Stimmzettel wird in die Liste der verschlüsselten Fake-Stimmzetteln gemischt, so dass nicht erkannt werden kann, welcher Datensatz der echte Stimmzettel ist.

Alle verschlüsselten Daten und die Hashes der Fake-Stimmzettel werden  an den Server übertragen. Bei 9 Fake-Stimmzetteln sind es daher 10 verschlüsselte Daten und 9 Hashes.

Der Server überprüft, dass der Teilnehmer stimmberechtigt ist und am Wahlgang nicht zuvor abgestimmt hat. Anschließend wird der gesamte Datensatz mit dem Namen des Wahlberechtigten auf dem Bulletin Board veröffentlicht.

Der Wahlberechtigte überprüft, dass die von ihm übertragenen Daten tatsächlich auf dem Bulletin Board veröffentlicht wurden und durch den Server nicht verändert wurden.

Der Wahlberechtigte speichert keine Daten. Insbesondere nicht seinen Stimmzettel. Technisch bedingt kann ein Wahlberechtigter die auf dem Bulletin Board verschlüsselten Daten nicht selbst entschlüsseln. Auch mit Zugriff auf den PC des Wahlberechtigten ist es daher nicht mehr möglich, aus den verschlüsselten Daten zu ermitteln, wie ein Wahlberechtigter abgestimmt hat.

Durch die Veröffentlichung des Namens des Wahlberechtigten mit den Daten auf dem Bulletin Board, kann jeder sehen, wer abgestimmt hat. Da die Datensätze verschlüsselt sind, kann jedoch nicht gesehen werden, wie abgestimmt wurde.


### 2.3.3 Ende des Wahlgangs und Entschlüsselung der Stimmen

Ein Wahlgang endet, indem der Wahlleiter dies in das Bulletin Board schreibt.

Daraufhin ließt der erste Teilnehmer des Mixnets alle verschlüsselten Daten aus dem Bulletin Board. Daher pro Wahlberechtigten die Liste von verschlüsselten Daten, die sowohl die echte als auch die Fake-Stimmzettel enthalten. Jeder der verschlüsselten Daten eines Wahlberechtigten wird als unabhängiger Datensatz behandelt. Daher bei 100 Wahlberechtigten, die jeweils 10 Datensätze veröffentlicht haben (eine echte Stimme und neun Fake-Stimmen), sind es insgesamt 1.000 unabhängige Datensätze.

Diese Daten werden jeweils entschlüsselt. Es entsteht eine Liste von Daten, die vom zweiten Teilnehmer des Mixnets entschlüsselt werden kann. Diese Liste von Daten wird in eine neue Reihenfolge gebracht, so dass kein Zusammenhang zwischen der ursprünglichen reihenfolge und der neuen Reihenfolge besteht. Anschließend werden die Daten zurück in das Bulletin Board gespeichert.

Der zweite Teilnehmer des Mixnets ließt nun die Daten und verhält sich wie der vorgänger. Es entsteht erneut eine Liste von verschlüsselten Daten, wobei die Reihenfolge erneut anders ist.

Wenn der letzte Teilnehmer des Mixnets seine Daten veröffentlicht hat, dann stehen die verschlüsselten Stimmzettel im Bulletin Board, die vom privaten Schlüssel des Treuhänder-Teams entschlüsselt werden können.

Anschließend sendet jeder Teilnehmer des Treuhänder-Teams seinen privaten Schlüsselteil an den Wahlhelfer. Dieser entschlüsselt alle Wahlzettel, validiert diese (siehe unten), Errechnet das Ergebnis und veröffentlicht das Ergebnis zusammen mit den privaten Stimmzetteln auf dem Bulletin Board.

Ab diesem Zeitpunkt kann jede Person mit Zugriff auf das Bulletin Board ebenfalls die Wahlzettel entschlüsseln, valedieren und das selbe Ergebnis errechnen.


### 2.3.4 Auswerten des Wahlgangs

Die Auswertung bzw. Auszählung des Wahlgangs erfolgt nicht an einer zentralen Stelle, sondern individuell auf allen PCs der Teilnehmer. Hierfür werden die vom letzen Knoten des Mixnets auf dem Bulletin Board veröffentlichten Daten, sowie der auf dem Bulletin Board veröffentlichte private Schlüssel des Treuhänder-Teams benötigt.

Zur Valedierung der Stimmzettel werden alle Daten entschlüsselt. Für jede Fake-Stimme wird überprüft, ob durch einen Wahlberechtigten ein passender Hash veröffentlicht wurde. Hierdurch wird sichergestellt, dass die echten Stimmzettel nicht durch die Teilnehmer des Mixnets verändert wurden.

Da alle Nutzer auf den selben Daten arbeiten, erhalten alle Nutzer das selbe Wahlergebnis.


# 3. Setup

Die Software des Treuhänder-Teams, der Knoten des Mixnets und zum Auswerten eines Wahlgangs werden als WebAssembly-Modul zur Verfügung gestellt. Es braucht daher abgesehen von OpenSlides keine weitere Server-Infrastruktur. Die entsprechenden Module werden bei Bedarf durch den OpenSlides-Client geladen.

Optional wird eine versionierte Wahlsoftware über sichere Kanäle ausgeliefert, welche jedoch intern den selben WebAssembly-Code ausführt. Anders als beim Web-Client wird der WebAssembly-Code hier nicht nachgeladen, sondern ist Teil der Software. Hierdurch wird sichergestellt, dass die ausgeführte Software nicht durch den OpenSlides-Admin manipuliert werden kann.

Ein besonderes Setup für das Konzept ist nicht erforderlich.


# 4. Angriffszenarien

Die Sicherheit basiert auf der Annahme, dass mindestens ein Teilnehmer des Treuhänder-Teams seinen privaten Schlüssel-Teil bis zum Abschluss des Wahlgangs geheim hält und dass nicht alle Knoten des Mixnets in böser Absicht zusammenarbeiten.

Der OpenSlides-Admin kennt nur die auf dem Bulletin Board veröffentliche Daten und hat daher keine besondere Kenntnis.

Die Teilnehmer des Treuhänder-Teams können die Abstimmung nicht manipulieren, da sie abgesehen vom veröffentlichen der Schlüssel nichts machen.

Die Knoten des Mixnets können die Daten nicht manipulieren. Um eine Stimme zu manipulieren müsste der Knoten des Mixnets wissen, welcher Datensatz die echte Stimme ist und welche die Fake-Daten. Wenn eine Fake-Stimme manipuliert wird, dann stimmt der veröffentlichte Hash nicht mehr. Das Risiko, dass eine Manipulation auffällt, ist daher sehr hoch.

Im folgenden werden verschiedene Angriffsmöglichkteiten besprochen:


## A1 Der OpenSlides-Admin führt den Code Treuhänder-Teams und des Mixnets selbst aus

Der OpenSlides-Admin kann selbst die Rolle der Treuhänder und des Mixnets ausführen. Er erzeugt öffentliche Schlüssel der verschiedenen Wahlhelfer und veröffentlicht diese zu Beginn des Wahlgangs über das Bulletin Board.

Um diesen Angriff zu verhindern, ist es absolut wichtig, dass die öffentlichen Schlüssel über ein herkömmliches System signiert/zertifiziert werden. Ohne einen vertrauensvollen Schlüsselaustausch ist das Konzept angreifbar.


## A2 Manipulierte Client-Software

Der OpenSlides-Admin könnte einen gefälschten Client ausliefern. Dieser verhält sich zwar korrekt, sendet die unverschlüsselte Stimmzettel aber zusätzlich noch an eine andere URL. Eine solche manipulierte Software könnte die Stimmzettel vor der Verschlüsselung auch manipulieren.

Mit diesem Angriff könnte der Admin die Wahl manipulieren oder erfahren, welcher Nutzer wie abgestimmt hat.

Eine Lösung wäre, dass wir für das Voting eine abgeschlossene App/Browser-Plugin/etc. anbieten, welches code-reviewed wurde und vom Admin zur Laufzeit nicht angepasst werden kann.


## A3 Falsche Anzahl der Stimmberechtigten

Bei größeren Veranstaltungen könnte der OpenSlides-Admin gegenüber den Nutzern behaupten, dass mehr Leute stimmberechtigt sind. Zum Beispiel behauptet er, dass 100 Personen stimmberechtigt sind, obwohl es tatsächlich nur 80 sind. Die 20 Differenzstimmen kann nun der Admin selbst abgeben.

Da die Liste der Stimmberechtigten im Bulletin Board veröffentlicht wurde, würde ein solcher Angriff auffallen.


## A4 Wählen für Nichtwähler

Der OpenSlides-Admin könnte beim Beenden einer Wahl für alle Nicht-Wähler eine Stimme abgeben.

Da die Namen bei Stimmabgabe im Bulletin Board veröffentlicht werden und auch Zeitpunkt der Stimmabgabe im Bulletin Board steht, würde der Angriff auffallen, da wenige Millisekunden vor Beendigung der Wahl eine Vielzahl von Stimmdaten veröffentlicht würden. Jeder könnte die entsprechenden Personen ansprechen.


## A5 Veröffentlichung falscher Stimmen durch den Admin

Wenn ein Nutzer seine Daten an den Server sendet, könnte der Server einen eigenen Stimmzettel erzeugen und anstatt dem Stimmzettel des Wahlberechtigten im Bulletin Board veröffentlichen. Dies würde dem Wahlberechtigten auffallen, welcher sich sofort beschweren könnte.

Diese Beschwerde könnte durch den Wahlberechtigten direkt im Bulletin Board veröffentlicht werden. Im Nachgang der Wahl könnte kontrolliert werden, ob es auffallend viele solcher Beschwerden gibt und der Wahlgang daher für ungültig erklärt wird.


## A6 Der Wahlleiter unterdrückt den privaten Schlüssel

Eine Wahl kann ausgewertet werden, sobald die Arbeit des Mixnets abgeschlossen und alle privaten Schlüssel-Teile des Treuhänders-Teams bekannt sind. Dies ist der Fall, wenn der Wahlleiter die Schlüsselteile von den Treuhändern bekommt.

Der Wahlleiter kann das Ergebnis zwar nicht verändern, könnte sich jedoch weigern den privaten Schlüssel zu veröffentlichen.

In diesem Fall könnten das Treuhänder-Team aufgefordert werden, ihre privaten Schlüsselteile direkt zu veröffentlichen.


## A7 Analyse der verschlüsselten Daten

Jeder Knoten des Mixnets könnte versuchen die verschlüsselten Daten zu analysieren. Beispielsweise könnte die Länge der verschlüsselte Daten ein Hinweis auf deren Inhalt geben. Hat ein Kandidat einen sehr kurzen Namen (Max Bär) und ein anderer Kandidat einen sehr langen Namen ([Karl-Theodor Maria Nikolaus Johann Jacob Philipp Franz Joseph Sylvester Buhl-Freiherr von und zu Guttenberg](https://de.wikipedia.org/wiki/Karl-Theodor_zu_Guttenberg)), dann könnten die verschlüsselten Stimmzettel unterschiedlich lang sein. Da es eine endliche Menge an möglichen Stimmzetteln gibt, könnten bei einer Analyse der verschlüsselten Daten deren Inhalt herausgefunden werden.

Um diesen Angriff zu verhindern muss jeder Stimmzettel gleich lang sein. Dies kann erreicht werden, in dem jeder Stimmzettel aufgefüllt wird (Max Bär XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX).

Damit die Clients wissen, wie viel Padding sie hinzufügen müssen, wird bei Beginn der Wahl die maximale Länge des Stimmzettels durch den Wahlleiter ermittelt und mit dem Start der Wahl veröffentlicht.


## A8 Anzeige unterschiedlicher Bulletin Boards

Der Admin könnte den Teilnehmern unterschiedliche Bulletin Boards anzeigen. Insbesondere beim Veröffentlichen einer Stimme könnte dem Nutzer seine richtigen Daten im Bulletin Board angezeigt werden, während dem ersten Teilnehmer des Mixnets manipulierte Daten angezeigt würden. Der Wahlberechtigte würde sich in diesem Fall nicht beschweren (Vergleich Angriff A5), jedoch würde der erste Teilnehmer des Mixnets manipulierte Daten verarbeiten.

Dieser Angriff kann erschwert werden, indem jeder Eintrag im Bulletin Board den Hash der vorherigen Nachricht enthält. Dadurch würde es für den Angriff nicht reichen eine Nachricht unterschiedlich anzuzeigen, sondern es müssten alle Nachrichten unterschiedlich angezeigt werden.

Der Angriff würde spätestens auffallen, wenn nach Abschluss des Wahlgangs das komplette Bulletin Board archiviert wird und dieses nicht mit den Bulletin Board während des Wahlgangs übereinstimmen würde.

Der Angriff könnte auch dadurch verhindert werden, in dem das Bulletin Board durch eine unabhängige Person betrieben wird. Theoretisch wäre sogar die Verwendung einer Blockchain als Bulletin Board möglich. Hierdurch würde das Setup deutlich komplexer werden, weshalb dies von uns derzeit nicht vorgeschlagen wird. In Zukunft ist es denkbar, dass für einzelne Veranstaltungen ein externes Bulletin Board konfiguriert werden kann.


# 5. Performance

Die Performance während einer Wahl ist identisch zu der aktuellen Performance des vote-service.

Erst am Ende einer Wahl müssen die Einzelstimmen entschlüsselt werden.

<!--


# 6. Interface von Wahlsekretär, Wahlauditor und Stimmberechtigten.

Wahlsekretär, Wahlauditor sind WebAssembly-Module. Diese exportieren die folgenden Funktionen:



Dieser Teil entspricht noch dem alten Konzept und muss angepasst werden.


## 6.1 Gemeinsame Funktionen von Wahlsekretär und Wahlauditor

### `init`

Initialisiert die Daten der beiden Wahlhelfer. Insbesondere wird ein neuer geheimer Schlüssel erzeugt.

Ist die Komponente bereits initialisiert, wird ein Fehler zurückgegeben.


### `deinit`

Setzt alle Daten zurück. Anschließend kann mit Init ein neuer Schlüssel erzeugt werden.


### `public_key`

Gibt den öffentlichen Schlüssel zurück.

Gibt einen Fehler zurück, wenn `init` noch nicht aufgerufen wurde.


## 6.2 Wahlsekretär

### `count`

Erhält die `poll_id` und die verschlüsselten Stimmzettel.

Gibt die signierten Wahlunterlagen (Hash-Liste und entschlüsselte Stimmzettel).

Gibt insbesondere dann einen Fehler zurück, wenn `init` noch nicht aufgerufen wurde oder wenn `count` mit einer anderen `poll_id` aufgerufen wurde. In einer zukünftigen Version könnte der Wahlhelfer in der Lage sein, mehrere poll_ids zu verwalten.


## 6.3 Wahlauditor

### `audit`

Erhält die `poll_id`, die verschlüsselten Stimmzettel sowie die signierten Wahlunterlagen des Wahlsekretärs.

Gibt die Wahlunterlagen, signiert von Wahlhelfer und Wahlauditor zurück.

Gibt insbesondere dann einen Fehler zurück, wenn `init` noch nicht aufgerufen wurde oder wenn `count` mit einer anderen `poll_id` aufgerufen wurde. In einer zukünftigen Version könnte der Wahlhelfer in der Lage sein, mehrere `poll_id`s zu verwalten.


## 6.4 Stimmberechtigter

### `visualize_key`

Erwartet einen öffentlichen Schlüssel des Wahlsekretärs oder des Wahlauditors und gibt eine SVG-Grafik zurück, welche den Schlüssel darstellt.


### `vote`

Erwartet die öffentlichen Schlüssel des Wahlsekretärs und des Wahlauditors sowie die poll_id und die zu verschlüsselnden Stimmzettel.

Gibt die verschlüsselten Stimmzettel zurück.


### `get_votes`

Erwartet die öffentlichen Schlüssel des Wahlsekretärs und des Wahlauditors sowie die Rückgabedaten des Wahlauditors. Optional kann der (eigene) verschlüsselte Stimmzettel übergeben werden.

Gibt alle entschlüsselten Stimmzettel zurück sowie die Anzahl der abgegeben Stimmzettel. Die Anzahl der entschlüsselten Stimmzettel kann unterschiedlich sein, wenn ungültig verschlüsselte Stimmzettel abgegeben wurden oder Stimmzettel mit einer falschen poll_id abgegeben wurden.

Gibt insbesondere einen Fehler zurück, wenn eine der Signaturen nicht passt oder wenn der Hash der optional übergebenen verschlüsselten Stimmzettel nicht in der Hash-Liste ist.


# 7. Kryptograhie

Folgende kryptografischen Operationen sind erforderlich:


## 7.1 Schlüssel von Wahlsekretär und Wahlauditor

Bei den asymmetrischen Schlüsseln von Wahlsekretär und Wahlauditor handelt es sich bei der aktuellen Implementierung um Schlüssel nach dem Ed25519-Verfahren ([rfc8032](https://datatracker.ietf.org/doc/html/rfc8032)).

Mit diesen wird die Signatur der entsprechenden Komponente erzeugt sowie die Signatur überprüft.

Aus einem Ed25519-Schlüssel lässt sich ein x25519-Schlüssel berechnen, der zum Verschlüsseln der Stimmen bzw. zum Entschlüsseln verwenden lässt.


## 7.2 Verschlüsseln der Votes

Die Votes haben eine unbestimmte Größe. In den meisten Fällen sollte es unter 100 Byte sein. Das System sollte jedoch mit 1kb großen Stimmen keine Performanceprobleme bekommen.

Das Verschlüsselungsverfahren muss sicherstellen, dass die verschlüsselten Daten nicht verändert wurden, da die Daten über den (potenziell bösen) OpenSlides-Admin an den Wahlsekretär und Wahlauditor gesandt werden und nicht weiter signiert sind. Ein HMAC ist daher erforderlich.

Außerdem muss das Verfahren sicherstellen, dass bei der Verschlüsselung der gleichen Daten unterschiedliche verschlüsselte Daten entstehen. Der OpenSlides-Admin kennt am Ende einer Wahl sowohl die verschlüsselten Stimmzettel als auch die entschlüsselten Stimmzettel. Es darf ihm nicht möglich sein durch erneutes Verschlüsseln der Stimmzettel den Klartext eines Stimmzettels den verschlüsselten Stimmzettel zuzuordnen. Es muss daher eine `probabilistic encryption` verwendet werden.

Die Verschlüsselung passiert verteilt in jedem Client. Die Geschwindigkeit beim Verschlüsseln sollte daher keine Rolle spielen.

Die Entschlüsselung aller Stimmzettel passiert in einem Durchgang beim Wahlsekretär und beim Wahlauditor. Ein solcher Durchgang ist zwar nicht zeitkritisch, sollte jedoch nicht mehr als ein paar Sekunden dauern.

Die Besonderheit ist, dass nicht ein großer Datenblob entschlüsselt wird, sondern viele kleine. Bei einer hybriden Verschlüsselung müssen daher sehr viele AES-Schlüssel mit dem asymmetrischen Verfahren entschlüsselt werden. Das asymmetrische Verfahren sollte daher schnell sein.

Die Stimmzettel müssen sowohl für den Wahlsekretär als auch für den Wahlauditor verschlüsselt werden. Es ist möglichst auszuschließen, dass ein Stimmberechtigter unterschiedliche Daten für den Wahlsekretär und den Wahlauditor verschlüsselt. Dies würde erst bei der Aktion des Wahlauditor auffallen, der dies nicht von einen Angriff des Wahlsekretär unterscheiden könnte und daher die Signatur verweigern würde.

Für die aktuelle Implementierung wird wie folgt vorgegangen:

1. Zunächst wird ein zufälliger AES128 Schlüssel erzeugt (zufällige 128bit) und die Stimme damit verschlüsselt. Als Blockmode wird GCM verwendet, wobei ein statischer (nicht zufälliger) nonce verwendet wird. Da der AES-Key nur ein einziges Mal verwendet wird, ist ein statischer Noce unkritisch.
2. Anschließend wird ein zufälliger und temporärer x25519 Schlüssel erzeugt. Mit diesen wird aus den öffentlichen Schlüsseln des Wahlsekretär und des Wahlauditors jeweils ein "shared secred" erzeugt.
3. Aus den beiden "shared secreds" werden für den Wahlsekretär und den Wahlauditor mit HKDF und SHA256 jeweils ein geheimer AES-Schlüssel erzeugt.
4. Mit diesen beiden Schlüsseln wird mit AES256 der in Schritt 1 erzeugte Schlüssel verschlüsselt.

In Schritt 1 wird AES128 gewählt, da dieses einen 128bit Schlüssel verwendet. Für die kurzen Nachrichten (ca 100. byte bis 1.000 byte) ist dies mehr als ausreichend. Der Vorteil ist jedoch, dass jede Variante von AES immer eine blocklänge von 128 bit verwendet. Ein AES128 Schlüssel kann daher in Schritt 4 direkt verschlüsselt werden, ohne dass es einen Blockmode braucht.

Durch dieses Verfahren werden die Daten für den Wahlsekretär und für den Wahlauditor gemeinsam verschlüsselt. Es ist dem Stimmberechtigten nicht möglich, unterschiedliche Daten zu verwenden. Durch das GCM-Verfahren in Schritt 1 wird die Authentizität der Daten sichergestellt.

Die verschlüsselten Daten enthalten den zufällig erzeugten öffentlichen Schlüssel aus Schritt 2 (32 byte), die beiden in Schritt 4 verschlüsselten Schlüssel (zwei mal 32 byte) sowie die in Schritt 1 verschlüsselten Daten (länge des Klartext) nebst dem GCM-Tag (16 byte). Die Chiffre ist daher immer 112 Byte länger als der Klartext.


-->
