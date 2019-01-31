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

TODO: Payload JSON


_Subdomäne:_ <br/> Behebung einer Notlage

_Zeitpunkt des Auftretens:_ <br/> Sobald sich der Status der Notlage verändert (Notlage wird bearbeitet, Notlage wurde behoben etc.), wird dieses Event versendet.

_Auswirkung auf Subdomäne UV:_ <br/> Wurde die Notlage behoben, wir dem MAS der AS mittels einer generischen Danke-Nachricht mitgeteilt, dass die Notlage behoben ist. Zudem wird der Zustand des UV-Ereignisses auf "geschlossen" gesetzt.

_Daten:_ <br/>

| Name | Typ  | Beschreibung |
|---|---|---|
| UVEventId | int | ID des UV-Ereignisses |
| status | TBD  | Status der Notlage (open, pending, closed, rejected, ...) |

### Event "Tracker tracked"

![Tracker - Event](images/event-tracker.svg?)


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

_Daten:_ <br/> TBD Franzi


### Datenmodelle

#### GPS Koordinaten

| Name | Typ | Beschreibung |
| --- | --- | --- |
| latitude | double | Längengrad der GPS-Koordinaten |
| longitude | double | Breitengrad der GPS-Koordinaten |
