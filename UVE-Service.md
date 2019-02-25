# UVE Microservice

Der Microservice "_Ungewöhnlichs Verhalten Ereignis_ (UVE)" hat die Aufgabe die gemeldeten UVEs zu verwalten. Wird von einem Mitarbeiter einer Anlaufstelle ein Ungewönliches Verhalten gemeldet, fragt der Service beim DVP Service die potentiellen DVPs an und erstellt anschließend das UV Ereignis, welches über Kafka veröffentlich wird. Zusätzlich wird auf eine Statusänderung des Ereignisses geachtet, um nach Behebung des Vorfalls eine Dankenachricht zu verschicken.

<br/>

![AS Microservice](images/UVE-Microservice.png)

## Daten
### UVE
Jedes _Ungewöhnlichs Verhalten Ereignis_ besteht aus einer Position, der zugeordneten DVP, einer Sprachnachricht, dem Mitarbeiter einer Anlaufstelle, der das Ereignis ausgelöst hat und dem aktuellen Status des Ereignisses.

## Kommunikation

### Eingehend
 - UV melden: Vom einer MAS kann ein ungewöhnliches Verhalten gemeldet werden.
 - Notlage: Auf Statusänderungen von Notlagen achten, um für behobene Notlagen eine Dankenachricht verschicken zu können 
<br/> -> Änderungen werden über Kafka abonniert
 - UVE: Rest Controller zur Abbildung der CRUD Funktionen für UVE

### Ausgehend
 - UVE: Meldet ein Ungewöhnliches Verhalten an den 'Behebung einer Notlage'-Service. 
<br/> -> wird über Kafka veröffentlicht
