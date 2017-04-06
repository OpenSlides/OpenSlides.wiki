# Konzept: Notify-System

Ziel: Es können nicht persistente Nachrichten versendet durch Clients und Server versendet werden. Alle berechtigten Clients werden benachrichtigt, sodass sie darauf reagieren können (z.B. eine Warnung anzeigen).
Dieses System soll eine Art 'Event-System', wie man Events aus verschiedenen Programmiersprachen kennt, über mehrere Clients ermöglichen.

Rahmenbedingungen:
 - Nicht persistent.
 - Transport der Nachrichten über das Autoupdate-System. Vorschlag für den Aufbau:
```
{
    collection: 'notify', // zum Abfangen in onMessage in der core/base.js
    name: <name>,
    [param: <param>,]
}
```
 - Auch der Projektor kann Nachrichten erhalten und senden.
 - Eine Nachricht hat einen Namen (z.B. `motion_edit_dialog_opened`).
 - Eine Nachricht kann einen optionalen, json-serialisierbaren Parameter haben.
 - Clientseite:
    * Eine `Notify`-Factory.
    * Registrieren auf Nachrichten: `Notify.register(name, function (param) { ... });` (auch `deregister`!)
    * Senden einer Nachricht: `Notify.send(name, [param]);`
 - Serverseite (Norman: Deine Vorstellungen?)
    * Ein `Notify`-Signal.
    * Abonieren des Signals, um alle Nachrichten zu erhalten. Als Parameter wird der Name und das Nachrichtparameter übergeben. Anhand des Namens kann gehandelt werden.
    * etwas in der Art von `inform_changed_data`, z.B. `send_notify_message_to_all(message)`, `send_notify_message_to_users(message, [users])`
 - Nachrichten können ausgewählten Benutzern/Gruppen/Projektoren zugestellt werden. Standardmäßig werden alle Clients erreicht.

Fragen:
 - Kann der Client etwas auf die WebSocket-Verbindung schreiben? Falls ja, muss dies Serverseitig angenommen und verarbeitet werden.
 - Wie gestalten wir die Auswahl der Empfänger? Sollte ein Client die `[user_ids]`, `[group_ids]`, `[projector_ids]` (Möglichkeit mehrere ids anzugeben) senden? Wer regelt dies sonst?
 - 