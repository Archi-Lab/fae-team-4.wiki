## Events der Subdomäne "Umgewöhnliches Verhalten"

### Event "Ungewöhnliches Verhalten"

![DVP - Event](images/event-uve.svg)

_abonnierende Subdomäne:_ <br/> Behebung einer Notlage

_Zeitpunkt des Auftretens:_ <br/> Sobald ein MAS ein Ereignis meldet (optional Bilder ausgewählt und eine Sprachnachricht aufgenommen hat), wird das Event versendet. Es wird dabei ein Event pro potentieller DVP erstellt.

_Daten:_ <br/>

| Name | Typ  | Beschreibung |
|---|---|---|
| UVEventId | int | ID des UV-Ereignisses |
| DVP | DVP  | potentielle DVP, die sich ungewöhnlich verhält |
| GPS | GPS | GPS-Koordinaten unter welchen das Ereignis gemeldet wurde (AS GPS) |

(Das Event, welches ausgelöst wird, sobald eine MAS ein UV-Ereignis absendet. D.h. sie hat aus den Bildern der potentiellen DVPs ausgewählt, ggf. eine Sprachnachricht aufgenommen und das UV-Ereignis bestätigt.
Pro potentieller DVP wird ein UV-Ereignis als Event gesendet. Die Subdomäne "Behebung einer Notlage" hört auf dieses Event.)

## Events anderer Subdomänen, die die Subdomäne UV abonniert

### Event "Notlage geändert"

![DVP - Event](images/event-dn.svg)


_Subdomäne:_ <br/> Behebung einer Notlage

_Zeitpunkt des Auftretens:_ <br/> Sobald sich der Status der Notlage verändert (Notlage wird bearbeitet, Notlage wurde behoben etc.)

_Auswirkung auf Subdomäne UV:_ <br/> Wurde die Notlage behoben, wir dem MAS der AS mittels einer generischen Danke-Nachricht mitgeteilt, dass die Notlage behoben wurde.

_Daten:_ <br/>

| Name | Typ  | Beschreibung |
|---|---|---|
| UVEventId | int | ID des UV-Ereignisses |
| status | TBD  | Status der Notlage (open, pending, closed, rejected, ...) |

(Sobald die Notlage behoben ist, wird ein NB-Event von der BN-Subdomäne geworfen. Unser Service hört auf dieses Event und erstellt nach Entgegennahme eine generische Danke-Nachricht, die an die entsprechende AS zugestellt wird. Zudem wird der Zustand des UV-Ereignisses auf "geschlossen" gesetzt.)

### Event "Tracker tracked"

![Tracker - Event](images/event-tracker.svg)


_Subdomäne:_ <br/> Draußen Ortung

_Zeitpunkt des Auftretens:_ <br/> In regelmäßigen Abständen übermittelt die Subdomäne _Draußen-Ortung_  GPS-Koordinaten, welche den aktuellen Standort einer DVP angeben.

_Auswirkung auf Subdomäne UV:_ <br/> Die GPS-Koordinaten werden für einen definierten Zeitraum (t = 300s) in einer Datenbank gespeichert, damit im Falle eines UV-Ereignisses auf diese Zugegriffen werden kann und gefiltert werden kann, welche DVP betroffen sein könnte.  

_Daten:_ <br/>

| Name | Typ  | Beschreibung |
|---|---|---|
| GPS | GPS | GPS-Koordinaten der DVP |
| dvpId | int | ID der zugehörigen DVP  |



### Event "DVP geändert"
<br/>

![DVP - Event](images/event-dvp.svg)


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


## TL;DR

Notlage &lt;> UVE
--> Überarbeiten: TBD David
- UVE schickt Event an Notlage (1 Event pro DVP!)
- Notlage schickt Event wenn erzeugt und erledigt
