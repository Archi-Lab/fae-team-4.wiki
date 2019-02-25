# DVP Microservice

Der Microservice "DVP" dient dazu die DVP Daten (DVP, Bild, Position) zu speichern, damit diese im Falle eines ungehwöhnlichen Verhaltens direkt verfügbar sind.

<br/>

![DVP Microservice](images/DVP-Microservice.png)

## Daten
### DVP
Für jede DVP (ID) wird die zugeordnete Tracker-ID und ein Bild (URI), falls vorhanden, gespeichert. Zusätzlich werden die letzten Aufenthaltsorte jeder DVP vorgehalten.

## Kommunikation
### Eingehend
 - DVP: ID, Tracker-ID, Bild (optional)
  <br />  -> von der Subdomäne DVP
  <br />  -> Änderungen werden über Kafka abonniert
 - Tracker: Positionsänderungen einer DVP
   <br />  ->  von Draußen Ortung
  <br />  -> Änderungen werden über Kafka abonniert

### Ausgehend
 - Eine Get Methode mit den optionalen Parameter Longitude, Latitude und Radius: Gibt die Liste aller DVPs zurück, die sich im angegebenen Bereich befinden
