Die Subdomäne "Ungewöhnliches Verhalten" verarbeitet verschiedene Events. Im folgenden werden alle Events erläutert.

## Events der Subdomäne "Umgewöhnliches Verhalten"

### Event "Ungewöhnliches Verhalten"
_abonierende Subdomäne:_ <br/> Behebung einer Notlage

_Zeitpunkt des Auftretens:_ <br/> TBD David

_Auswirkung auf Subdomäne BN:_ <br/> TBD David

_Daten:_ <br/> TBD David

(Das Event, welches ausgelöst wird, sobald eine MAS ein UV-Ereignis absendet. D.h. sie hat aus den Bildern der potentiellen DVPs ausgewählt, ggf. eine Sprachnachricht aufgenommen und das UV-Ereignis bestätigt.
Pro potentieller DVP wird ein UV-Ereignis als Event gesendet. Die Subdomäne "Behebung einer Notlage" hört auf dieses Event.)

## Events anderer Subdomänen, die die Subdomäne UV aboniert

### Event "Notlage behoben"
_Subdomäne:_ <br/> Behebung einer Notlage

_Zeitpunkt des Auftretens:_ <br/> TBD David

_Auswirkung auf Subdomäne UV:_ <br/> TBD David

_Daten:_ <br/> TBD David

(Sobald die Notlage behoben ist, wird ein NB-Event von der BN-Subdomäne geworfen. Unser Service hört auf dieses Event und erstellt nach Entgegennahme eine generische Danke-Nachricht, die an die entsprechende AS zugestellt wird. Zudem wird der Zustand des UV-Ereignisses auf "geschlossen" gesetzt.)

### Event "Tracker tracked"

_Subdomäne:_ <br/> Draußen Ortung

_Zeitpunkt des Auftretens:_ <br/> TBD David

_Auswirkung auf Subdomäne UV:_ <br/> TBD David

_Daten:_ <br/> TBD David

### Event "DVP geändert"
<br/>

![Event_DVP_geändert](images/Event_DVP1.png)

_Subdomäne:_ <br/> Dementiell veränderte Person 

_Zeitpunkt des Auftretens:_ <br/> Die Daten einer dementiell veränderten Personen haben sich geändert. 

_Auswirkung auf Subdomäne UV:_ <br/> Beziehen sich die Datenänderung auf die Tracker-Id oder die BildUrl muss die in der Subdomäne UV vorgehaltene DVP Instanz dementsprechend angepasst werden.

_Daten:_ <br/> TBD Franzi

## TL;DR

Notlage &lt;> UVE
--> Überarbeiten: TBD David
- UVE schickt Event an Notlage (1 Event pro DVP!)
- Notlage schickt Event wenn erzeugt und erledigt




 



