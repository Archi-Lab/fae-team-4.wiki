# DVP Microservice 

Der DVP Microservice dient dazu die DVP Daten (DVP, Bild, Position) zu speichern, damit diese im Falle eines ungehwöhnlichen Verhaltens direkt verfügbar sind.

<br/>

![DVP Microservice](images/DVP-Microservice.png)


## Daten
Für jede DVP (ID) wird ein Bild (URI) gespeichert, falls vorhanden und die zugeordnete Tracker-ID. Zusätzlich werden die letzten Aufenthaltsorte jeder DVP gespeichert

## Daten
### DVP
Für jede DVP wird ein Bild (URI) gespeichert (falls vorhanden), die der DVP zugeordnete Tracker ID und die letzten Aufenthaltsorte.

## Kommunikation
### Eingehend
 - DVP (ID und Bild (optional)): von der DVP Gruppe (Änderungen werden über Kafka abonniert)
 - Tracker: von Draußen Ortung, Positionsänderungen einer DVP (Änderungen werden über Kafka abonniert)

### Ausgehend
 - Eine Get Methode mit den optionalen Parameter Longitude, Latitude und Radius: Gibt die Liste aller DVPs zurück, die sich im angegebenen Bereich befinden
