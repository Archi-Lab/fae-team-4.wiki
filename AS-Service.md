# AS Microservice
Bei dem Microservice "Anlaufstellen" handelt es sich um einen CRUD Microservice für Anlaufstellen (AS) und die Mitarbeiter einer Anlaufstelle (MAS). Die Mitarbeiter sollen das ungewöhnliche Verhalten einer DVP melden.

<br/>

![AS Microservice](images/AS-Microservice.png)

## Daten
### AS
Jede Anlaufstelle hat einen Namen, eine Adresse (Straße, Hausnummer, PLZ, Ort und GPS Position) und eine Liste von Mitarbeitern.

## MAS
Jeder Mitarbeiter einer Anlaufstelle hat einen Vornamen und Nachnamen.

## Kommunikation
- Rest Controller zur Abbildung der CRUD Funktionen für AS und MAS
