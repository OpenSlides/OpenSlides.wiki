# User API von OpenSlides 4

Um auf die Nutzerdaten von OpenSlides 4 zugreifen zu können muss mit
verschiedenen Services von OpenSlides kommuniziert werden.


## Authentifizierung

Zur authentifizierung wird ein Zugangstoken benötigt. Dies ist ausschließlich
über einen OpenSlides-User-Account möglich welcher über nötigen Rechte verfügt.


### Login

Der Login ist über den [[Auth-Service]] möglich.

Ein Beispielsrequest mit [curl](https://curl.se/) sieht wie folgt aus:

```
curl -k -D - -H "Content-Type: application/json" https://localhost:8000/system/auth/login -d '{"username":"admin","password":"admin"}'
```

Der Rückgabewert findet sich in den HTTP-Headern des Response. Wichtig sind die
Header `authentication` und `set-cookie`, bzw. das Cookie `refreshId`.


### Auth Token

Um ein Request zu authentifizieren müssen die beiden oben genannten HTTP-Header
gesetzt werden. Hier ein Beispiel:

```
 curl -k \
   --cookie "refreshId=bearer%20eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzZXNzaW9uSWQiOiI1OTVjZTRiOGUyMTI4OGQ5NTk4ZmY4ZGNiMTRiMDQ3ZSIsInVzZXJJZCI6MSwiaWF0IjoxNjY1NTkwNzU5LCJleHAiOjE2NjgxODI3NTl9.FXjZ_B3tJbr3jz2uan-YAC3htrV5VMXbs3Hli1Ba1vQ" \
   -H "authentication: bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzZXNzaW9uSWQiOiI1NjM4NDcxYjhjYzVmZmJlYThjN2EwZTdjZmQwZjIzNCIsInVzZXJJZCI6MSwiaWF0IjoxNjY1NTkwNzQxLCJleHAiOjE2NjU1OTEzNDF9.7VsxZ73bcXha29eO1u5bB9M8Z9Bt82NVDnDqVGXaEJs"  \
   'https://localhost:8000/system/autoupdate?k=user/1/username&single=true'
```

Die beiden Tokens sind im [jwt](https://jwt.io/) Format. Der Payload beider
Tokens enthalten das Feld `userId`. Über auslesen des Tokens ist es möglich die
User ID des Nutzers herauszufinden, für den das Login Request gesendet wurde.

In allen folgenden Beispielen werden die beiden auth Tokens zur besseren
Lesbarkeit ausgeblendet. Damit die Beispiele funktionieren müssen die Tokens
übergeben werden.


## Daten abrufen

Die Userdaten werden über den [[Autoupdate-Service]] abgerufen. Der
Autoupdate-Service erwartet einen Request-Body im JSON-Format. Die
Funktionsweise ist vergleichbar mit GraphQL. Die Daten von OpenSlides sind über
Referenzen verbunden. Über das Request-Format ist es möglich den Referenzen zu
"folgen". Die Anfrage muss jedoch immer bei einem konkreten Objekt mit einer
bestimmten ID  beginnen. Es ist über den Autoupdate Service nicht möglich User
oder andere Objekte anhand eines Feldes zu "suchen". Beispielweise ist es nicht
möglich einen Nutzer anhand seines Nutzernamens oder seiner E-Mail-Adresse
abzurufen.

Das Format wird auf der Seite des [[Autoupdate-Service]] abstrakt beschrieben.
Die möglichen Felder werden in der
[models.yml](https://github.com/OpenSlides/openslides-backend/blob/main/global/meta/models.yml)
definiert.

Im folgenden werden einige Beispiele genannt. Im ersten Beispiel wird das
vollständige Request dargestellt, in allen weiteren Beispielen wird nur noch der
Request-Body dargestellt.

Über das Attribute `single=true` wird das Request nach der Rückgabe beendet, wie
dies bei den meisten HTTP-Requests üblich ist. Wird das Attribute weggelassen,
dann bleibt die Verbindung offen. Änderung sich die angefragten Daten, dann
werden diese über die Verbindung gepusht.

Der Rückgabewert ist im [json line format](https://jsonlines.org/). Jede Zeile
ist ein JSON-Objekt mit Keys und Values. Ein Key ist eine sogenannte 'Full
Qualified ID'. Er besteht immer aus drei Teilen: Dem Namen der Collection, der
ID und dem Feldnamen. Die Teile werden durch ein `/` getrennt. Zum Beispiel:
`user/1/username`. Der Value ist der Wert des Feldes als JSON.

Angefragte Felder die nicht existieren oder für die der anfragende Nutzer keine
Rechte haben werden in der Rückgabe ignoriert.

Die Rückgabe sieht Beispielsweise wie folgt aus:

```
{"user/1/last_name":"Administrator","user/1/username":"admin"}
```


### Name eines Nutzers

```
curl -k https://localhost:8000/system/autoupdate?single=true -d '[{"collection":"user","ids":[1],"fields":{"username":null,"first_name":null,"last_name":null}}]'
```


### Username von allen Nutzern

```json
[{
    "collection": "organization",
    "ids": [1],
    "fields": {
        "user_ids": {
            "type": "relation-list",
            "collection": "user",
            "fields": {
                "username": null
            }
        }
    }
}]
```


### Username von allen Nutzern eines Meetings

Ein Nutzer gehört zu einem Meeting, wenn er in einer Gruppe des Meetings ist.
Das folgende Request gibt zu einem Meeting alle Gruppen und von diesen Gruppen
alle Nutzer zurück.

```json
[{
    "collection": "meeting",
    "ids": [1],
    "fields": {
        "group_ids": {
            "type": "relation-list",
            "collection": "group",
            "fields": {
                "user_ids": {
                    "type": "relation-list",
                    "collection": "user",
                    "fields": {
                        "username": null
                    }
                }
            }
        }
    }
}]
```


### Name aller Gruppen eines Meetings

```json
[{
    "collection": "meeting",
    "ids": [1],
    "fields": {
        "group_ids": {
            "type": "relation-list",
            "collection": "group",
            "fields": {
                "name": null
            }
        }
    }
}]
```

Über die Keys des Rückgabeobjektes erhält man eine Zuordnung von Gruppen-ID zu Gruppenname. Diese Information ist für schreibe Operationen wichtig. 

```json
{"group/1/name":"Default","group/2/name":"Admin","group/3/name":"Staff","group/4/name":"Committees","group/5/name":"Delegates","meeting/1/group_ids":[1,2,3,4,5]}
```


### Name aller Gruppen eines Users

```json
[{
    "collection": "user",
    "ids": [
        1
    ],
    "fields": {
        "group_$_ids": {
            "type": "template",
            "values": {
                "type": "relation-list",
                "collection": "group",
                "fields": {
                    "name": null
                }
            }
        }
    }
}]
```


## Daten schreiben

Die Userdaten werden über das Backend manipuliert. Alle Änderungen erfolgen über
eine sogenannte Action. Jede Action wird an die URL
`/system/action/handle_request` gesendet. Es wird ein `POST` Request mit einem
JSON-Body erwartet. Beispielsweise:

```
curl -k -H "content-type: application/json"  https://localhost:8000/system/action/handle_request -d  '[
    {
        "action": "user.create",
        "data": [
            {
                "username": "new-user",
                "default_password": "sicher",
                "is_active": true
            }
        ]
    }
]'
```

Mit jedem Request können mehrere verschiedene Actions gesendet werden. Von jeder
Action können mehrere Datensätze übergeben werden. Alle Actions in einem Request
werden von OpenSlides als eine atomare Änderung betrachtet.

Eine Übersicht über alle Actions und deren Payload findet sich auf [im Wiki](https://github.com/OpenSlides/OpenSlides/wiki/Actions-Overview). Die Seite ist sortiert nach den Objekten, die bearbeitet werden können, und den zugehörigen Aktionen.

Die meisten Actions haben abgesehen von der Erfolgsmeldung keine Rückgabe. Die
geänderten Daten müssen über den Autoupdate-Service abgerufen werden. Bei
`Create` Actions wird in die ID des neu angelegten Objekts zurückgegeben.

Über die Entwicklertools der Webbrowser können alle ausgehenden Requests
betrachtet werden. Auf diese Weise lässt sich leicht feststellen, welche Action der OpenSlides-Client verwendet und welcher Payload gesandt wird. Im folgenden ein paar Beispiele:


### Anlegen von zwei anwesenden Nutzern in einem Meeting.

Es werden zwei Nutzer im Meeting 1 in der Gruppe `Delegierte` angelegt. Das die
Gruppen-ID der Gruppe `Delegierte` die Nummer `5` ist, muss über den
Autoupdate-Service herausgefunden werden.

```json
[
    {
        "action": "user.create",
        "data": [
            {
                "username": "new-user1",
                "default_password": "sicher",
                "is_active": true,
                "is_present_in_meeting_ids": [1],
                "group_$_ids": {"1": [5]}
            },
            {
                "username": "new-user2",
                "default_password": "sicher",
                "is_active": true,
                "is_present_in_meeting_ids": [1],
                "group_$_ids": {"1": [5]}
            }
        ]
    }
]
```
Hinweis: Bei bestehenden Nutzern kann die An- oder Abwesenheit nur über die Aktion [[user.set_present]] gesetzt werden.

### Ändern des Namens eines Nutzers

```json
[
    {
        "action": "user.update",
        "data": [
            {
                "id": 1,
                "first_name": "Hans",
                "last_name": "Glück"
            }
        ]
    }
]
```


### Löschen eines Nutzers

```json
[
    {
        "action": "user.delete",
        "data": [
            {
                "id": 2
            }
        ]
    }
]
```
