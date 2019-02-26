## Events der Subdomäne "Ungewöhnliches Verhalten"

### Event "Ungewöhnliches Verhalten"

![DVP - Event](images/event-uve.svg)

_abonnierende Subdomäne:_ <br/> Behebung einer Notlage

_Zeitpunkt des Auftretens:_ <br/> Sobald ein MAS ein Ereignis meldet (Bilder ausgewählt und optional eine Sprachnachricht aufgenommen hat), wird das Event versendet. Es wird dabei ein Event pro potentieller DVP erstellt.

_Payload:_ <br/>

| Name | Typ  | Beschreibung |
|---|---|---|
| dvPerson | [dvPerson](#dvPerson) | hilfsbedürftige DVP mit GPS-Koordinaten, unter welchen das Ereignis gemeldet wurde (AS GPS)|
| sprachnachricht | [sprachnachricht](#sprachnachricht) | Pfad zur aufgenommenen Sprachnachricht|
| status | string | Status des DvpUves|
| dvpUveId | string | Id des DvpUves|

Beispiel:
```json
{
   "payload":{
      "dvPerson":{
         "dvpId":"d7351d9a-9965-4335-a324-77aaf0a8af41",
         "bild":{
            "bild":"DVP1ImageURL.png"
         },
         "position":{
            "latitude":{
               "latitude":10.0
            },
            "longitude":{
               "longitude":20.0
            }
         }
      },
      "sprachnachricht":{
         "sprachnachricht":"AAAAAAA="
      },
      "status":"ABGESCHICKT",
      "dvpUveId":"86a3a675-e4da-42de-8b6f-7dbe21feeaeb"
   },
   "id":"f8375b48-6d14-4286-a4e7-bc82d5993da2",
   "time":"2019-01-14T14:11:48.716Z",
   "type":"dvpuve",
   "version":0,
   "key":"86a3a675-e4da-42de-8b6f-7dbe21feeaeb"
}
```

## Events anderer Subdomänen, die die Subdomäne UV abonniert

### Event "Notlage"

![DVP - Event](images/event-dn.svg)

_Subdomäne:_ <br/> Behebung einer Notlage

_Zeitpunkt des Auftretens:_ <br/> Sobald sich der Status der Notlage verändert (Notlage wird bearbeitet, Notlage wurde behoben etc.), wird dieses Event versendet.

_Auswirkung auf Subdomäne UV:_ <br/> Wurde die Notlage behoben, wird der MAS der AS mittels einer generischen Danke-Nachricht mitgeteilt, dass die Notlage behoben ist. Zudem wird der Zustand des UV-Ereignisses auf "geschlossen" gesetzt.

_Payload:_ <br/>

| Name | Typ  | Beschreibung |
|---|---|---|
| notlageId | int | ID der Notlage (Fremde Subdomäne) |
| dvp | [DVP](#dvp) | Informationen über DVP (id etc.) |
| status | String  | Status der Notlage (IN_BEARBEITUNG, BEHOBEN etc.) |
| origin | String | Name der ursprünglichen Subdomäne |
| idOrigin | String | Enthält ID des UV-Ereignisses |
| geloest | boolean | Notlage behoben |
| bestaetigt | boolean | Notlage bestätigt |
| offen | boolean | Notlage offen |
| extraData | [extraData](#extradata) | extra Daten |
| notlageBestaetigung | [notlageBestaetigung](#notlage-bestätigung) | Bestätigung der Notlage |
| notlageLoesung | [notlageLoesung](#notlage-lösung) | Lösung der Notlage |

Beispiel: (entnommen aus [Notlage Event Dokumentation](https://github.com/Archi-Lab/fae-team-3/wiki/events_main))
```json
{
  "payload":{
    "notlageId":1,  
    "dvp":{
      "dvpID":1442
    },  
    "status":"IN_BEARBEITUNG",   
    "idOrigin":"4",  
    "geloest":false,  
    "bestaetigt":false,  
    "extraData": {
      "data":"zusatz Info"
    },  
    "offen":true,  
    "notlageBestaetigung":{
      "istBestaetigt":false,
      "notlageBestaetigungid":null
    },  
    "notlageLoesung":{
      "istGeloest":false,
      "notlageLoesungid":null
    }  
  }
}
```

### Event "Tracker"

![Tracker - Event](images/event-tracker.svg)


_Subdomäne:_ <br/> Draußen Ortung

_Zeitpunkt des Auftretens:_ <br/>
Event-Typ "tracker-tracked": In regelmäßigen Abständen übermittelt die Subdomäne _Draußen-Ortung_  GPS-Koordinaten, welche den aktuellen Standort einer DVP angeben.

_Auswirkung auf Subdomäne UV:_ <br/>
Event-Typ "tracker-tracked": Die GPS-Koordinaten werden für einen definierten Zeitraum (t = 300s) in einer Datenbank gespeichert, damit im Falle eines UV-Ereignisses auf diese Zugegriffen werden kann und gefiltert werden kann, welche DVP betroffen sein könnte.  

_Payload:_ <br/>

| Name | Typ  | Beschreibung |
|---|---|---|
| currentPosition | [GPS](#gps-koordinaten) | GPS-Koordinaten der DVP |
| trackerId | string | ID des dazugehörigen Trackers  |

Beispiel:
```json
{
  "payload":{
      "trackerId":"1df2d81d-c7d0-3981-9049-45af8f76fb6a",
      "currentPosition":{
          "longitude":6.95576,
          "latitude":50.94522,
          "altitude":0.0
        }
    },
    "id":"9ebdc9b8-20a9-469e-be92-e92819e4e004",
    "time":"2019-02-25T19:40:05.978Z",
    "type":"tracker-tracked",
    "version":0,
    "key":"1df2d81d-c7d0-3981-9049-45af8f76fb6a"
}
```


### Event "DVP"
<br/>

![DVP - Event](images/event-dvp.svg)

_Subdomäne:_ <br/> Dementiell veränderte Person

_Zeitpunkt des Auftretens:_ <br/>
Event-Typ "dvp-created": Eine neue dementiell veränderte Person wurde hinzugefügt. <br/>
Event-Typ "dvp-updated": Die Daten einer dementiell veränderten Person haben sich geändert. <br/>
Event-Typ "dvp-deleted": Eine dementiell veränderte Person wurde entfernt. <br/>

_Auswirkung auf Subdomäne UV:_<br/>
Event-Typ "dvp-created": Die neue dementiell veränderte Person wird mit ihren Daten hinzugefügt. <br/>
Event-Typ "dvp-updated": Beziehen sich die Datenänderung auf die Tracker-Id oder die , wird die in der Subdomäne UV vorgehaltene DVP Instanz dementsprechend angepasst. <br/>
Event-Typ "dvp-deleted": Die in der Subdomäne UV vorgehaltene DVP Instanz wird gelöscht.  <br/>

_Payload:_ <br/>

| Name | Typ  | Beschreibung |
|---|---|---|
| vorname | [vorname](#vorname) | Vorname der DVP |
| nachname | [nachname](#nachname) | Nachname der DVP |
| alter | [alter](#alter) | Alter der DVP |
| geschlecht | string | Geschlecht der DVP |
| id | string | ID der DVP |
| version | int | Version |
| einwilligung | [einwilligung](#einwilligung) | Einwilligung der DVP |
| bild | [bild](#bild) | Pfad zum Bild der DVP |
| tracker | [tracker](#tracker) | Tracker der DVP |
| aggregateName | string | Name des Aggregates |

Beispiel (entnommen aus [DVP Event Dokumentation](https://github.com/Archi-Lab/fae-team-2-dementiell-veraenderte-person/wiki/Events)):
```json
  {
    "payload": {
      "vorname": {
        "vorname": "Karla"
      },
      "nachname": {
        "nachname": "Kolumna"
      },
      "alter": {
        "alter": 65
      },
      "geschlecht": "F",
      "id": "d7351d9a-9965-4335-a324-77aaf0a8af41",
      "version": 0,
      "einwilligung": {
        "text": "Brauchte ich nie!"
      },
      "bild": {
        "pfad": "Pfad"
      },
      "tracker": {
        "key": "1df2d81d-c7d0-3981-9049-45af8f76fb6a"
      },
      "aggregateName": "dvp"
    },
    "id": "f2a1be6e-abd3-4b15-9aed-1ec246076272",
    "time": "2019-01-08T19:33:27.133209Z",
    "type": "dvp-created",
    "version": 0,
    "key": "d7351d9a-9965-4335-a324-77aaf0a8af41"
  }
```


### Datenmodelle

#### dvPerson

| Name | Typ | Beschreibung |
| --- | --- | --- |
| dvpID | string | Id der DVP |
| bild | [bild](#bild) | Bild der DVP |
| position | [position](#position) | Position der DVP |

#### Position

| Name | Typ | Beschreibung |
| --- | --- | --- |
| latitude | double | Längengrad der GPS-Koordinaten |
| longitude | double | Breitengrad der GPS-Koordinaten |

#### Bild

| Name | Typ | Beschreibung |
| --- | --- | --- |
| bild | string | Pfad zum Bild der DVP |

#### Sprachnachricht

| Name | Typ | Beschreibung |
| --- | --- | --- |
| sprachnachricht | string | Pfad zur Sprachnachricht |

#### GPS Koordinaten

| Name | Typ | Beschreibung |
| --- | --- | --- |
| latitude | double | Längengrad der GPS-Koordinaten |
| longitude | double | Breitengrad der GPS-Koordinaten |
| altitude | double | Höhe der GPS-Koordinaten |

#### DVP

| Name | Typ | Beschreibung |
| --- | --- | --- |
| dvpId | int | Id der DVP |

#### extraData

| Name | Typ | Beschreibung |
| --- | --- | --- |
| data | string | zusätzliche Informationen |

#### notlageBestaetigung

| Name | Typ | Beschreibung |
| --- | --- | --- |
| istBestaetigt | boolean | Notlage bestätigt |
| notlageBestaetigungid | string | Id der Bestätigung der Notlage |

#### notlageLoesung

| Name | Typ | Beschreibung |
| --- | --- | --- |
| istGeloest | boolean | Notlage gelöst |
| notlageLoesungid | string | Id der Lösung der Notlage |

#### Vorname

| Name | Typ | Beschreibung |
| --- | --- | --- |
| vorname | string | Vorname der DVP |

#### Nachname

| Name | Typ | Beschreibung |
| --- | --- | --- |
| vorname | string | Vorname der DVP |

#### Alter

| Name | Typ | Beschreibung |
| --- | --- | --- |
| alter | int | Alter der DVP |

#### Einwilligung

| Name | Typ | Beschreibung |
| --- | --- | --- |
| text | string | Einwilligungstext der DVP |

#### Tracker

| Name | Typ | Beschreibung |
| --- | --- | --- |
| key | string | Tracker-Id der DVP |
