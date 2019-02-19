## Events der Subdomäne "Ungewöhnliches Verhalten"

### Event "Ungewöhnliches Verhalten"

![DVP - Event](images/event-uve.svg)

_abonnierende Subdomäne:_ <br/> Behebung einer Notlage

_Zeitpunkt des Auftretens:_ <br/> Sobald ein MAS ein Ereignis meldet (optional Bilder ausgewählt und eine Sprachnachricht aufgenommen hat), wird das Event versendet. Es wird dabei ein Event pro potentieller DVP erstellt.

_Daten:_ <br/>

| Name | Typ  | Beschreibung |
|---|---|---|
| UVEventId | int | ID des UV-Ereignisses |
| DVP | DVP  | potentielle DVP, die sich ungewöhnlich verhält |
| GPS | GPS | [GPS-Koordinaten](#gps-koordinaten) unter welchen das Ereignis gemeldet wurde (AS GPS) |

## Events anderer Subdomänen, die die Subdomäne UV abonniert

### Event "Notlage geändert"

![DVP - Event](images/event-dn.svg)

_Subdomäne:_ <br/> Behebung einer Notlage

_Zeitpunkt des Auftretens:_ <br/> Sobald sich der Status der Notlage verändert (Notlage wird bearbeitet, Notlage wurde behoben etc.), wird dieses Event versendet.

_Auswirkung auf Subdomäne UV:_ <br/> Wurde die Notlage behoben, wir dem MAS der AS mittels einer generischen Danke-Nachricht mitgeteilt, dass die Notlage behoben ist. Zudem wird der Zustand des UV-Ereignisses auf "geschlossen" gesetzt.

_Daten:_ <br/>

| Name | Typ  | Beschreibung |
|---|---|---|
| notlageId | int | ID der Notlage (Fremde Subdomäne) |
| dvp | DVP | Informationen über DVP (id etc.) |
| status | String  | Status der Notlage (IN_BEARBEITUNG, BEHOBEN etc.) |
| origin | String | Name der ursprünglichen Subdomäne |
| *idOrigin* | String | Enthält ID des UV-Ereignisses |
| geloest | boolean | Notlage behoben |
| bestaetigt | boolean | Notlage bestätigt |
| offen | boolean | Notlage offen |

### Event "Tracker tracked"

![Tracker - Event](images/event-tracker.svg)


_Subdomäne:_ <br/> Draußen Ortung

_Zeitpunkt des Auftretens:_ <br/> In regelmäßigen Abständen übermittelt die Subdomäne _Draußen-Ortung_  GPS-Koordinaten, welche den aktuellen Standort einer DVP angeben.

_Auswirkung auf Subdomäne UV:_ <br/> Die GPS-Koordinaten werden für einen definierten Zeitraum (t = 300s) in einer Datenbank gespeichert, damit im Falle eines UV-Ereignisses auf diese Zugegriffen werden kann und gefiltert werden kann, welche DVP betroffen sein könnte.  

_Daten:_ <br/>

| Name | Typ  | Beschreibung |
|---|---|---|
| GPS | GPS | [GPS-Koordinaten](#gps-koordinaten) der DVP |
| dvpId | int | ID der zugehörigen DVP  |



### Event "DVP geändert"
<br/>

![DVP - Event](images/event-dvp.svg)

TODO: Payload JSON


_Subdomäne:_ <br/> Dementiell veränderte Person

_Zeitpunkt des Auftretens:_ <br/> Die Daten einer dementiell veränderten Personen haben sich geändert.

_Auswirkung auf Subdomäne UV:_ <br/> Beziehen sich die Datenänderung auf die Tracker-Id oder die BildUrl muss die in der Subdomäne UV vorgehaltene DVP Instanz dementsprechend angepasst werden.

_Payload:_ <br/>

| Name | Typ  | Beschreibung |
|---|---|---|
| vorname | vorname | Vorname der DVP |
| nachname | nachname | Nachname der DVP |
| alter | alter | Alter der DVP |
| geschlecht | string | Geschlecht der DVP |
| id | string | ID der DVP |
| version | int | Version |
| einwilligung | einwilligung | Einwilligung der DVP |
| bild | bild | Bild der DVP |
| tracker | tracker | Tracker der DVP |
| aggregateName | string | Name des Aggregates |


### Datenmodelle

#### GPS Koordinaten

| Name | Typ | Beschreibung |
| --- | --- | --- |
| latitude | double | Längengrad der GPS-Koordinaten |
| longitude | double | Breitengrad der GPS-Koordinaten |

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

#### Bild

| Name | Typ | Beschreibung |
| --- | --- | --- |
| pfad | string | Pfad zum Bild der DVP |

#### Tracker

| Name | Typ | Beschreibung |
| --- | --- | --- |
| key | string | Tracker-Id der DVP |


