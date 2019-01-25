TBD
**Aktuell nur die kurze Zusammenfassung in Stichpuntken, wird noch ausformuliert**

- Dient zur Unterstützung des UVE Microservices
  - Damit für uns relevante Daten direkt verfügbar sind
- Sammelt die Trackerdaten von Draußen Ortung
- Speichert die letzten x Minuten zur jeder DVP
- Postgres DB

## Kommunikation

_Grafik wird noch erstellt_

### Eingehend
 - DVP (ID und Bild (optional)): von der DVP Gruppe (Änderungen werden über Kafka abonniert)
 - Trackingdaten: von Draußen Ortung  (Änderungen werden über Kafka abonniert)

### Ausgehend
 - Eine Get Methode mit den optionalen Parameter Longitude, Latitude und Radius: Gibt die Liste aller DVPs zurück, die sich im angegebenen Bereich befinden
