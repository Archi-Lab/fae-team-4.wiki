# UVE Microservice

Der Microservice "_Ungewöhnlichs Verhalten Ereignis_ (UVE)" hat die Aufgabe die gemeldeten UVEs zu verwalten. Wird von einem Mitarbeiter einer Anlaufstelle ein Ungewönliches Verhalten gemeldet, fragt der Service beim DVP Service die potentiellen DVPs an und erstellt anschließend das UV Ereignis. Für jedes Ungewöhnliche Verhalten kann es mehrere DVPs geben, die infrage kommen könnten. Deshalb wird für jede DVP ein DVP_UVE erstellt, um den Status für jede DVP verfolgen zu können. Alle DVP_UVEs werden anschließend einzeln über Kafka veröffentlicht.
Nach Veröffentlichung wird auf eine Statusänderung des Ereignisses geachtet, um nach Behebung des Vorfalls eine Dankenachricht zu verschicken.

<br/>

![AS Microservice](images/UVE-Microservice.png)

## Daten
### UVE
Jedes _Ungewöhnlichs Verhalten Ereignis_ besteht aus einer Liste von DVP_UVEs, einer Sprachnachricht, dem Zeitstempel, dem Mitarbeiter einer Anlaufstelle, der das Ereignis ausgelöst hat und dem aktuellen Status des Ereignisses.

### DVP_UVE
Jedes _DVP_UVE_ beinhaltet jeweils eine DVP und den Status des UVEs für diese DVP. Damit abgebildet werden kann, wenn mehrere DVPs für ein Ungewöhnliches Verhalten infrage kommen.

## Kommunikation

### Eingehend
 - UV melden: Vom einer MAS kann ein ungewöhnliches Verhalten gemeldet werden
 - Notlage: Auf Statusänderungen von Notlagen achten, um für behobene Notlagen eine Dankenachricht verschicken zu können 
<br/> -> Änderungen werden über Kafka abonniert
 - UVE: Rest Controller zur Abbildung der CRUD Funktionen für UVE
 - DVP-UVE: Rest Controller für Create/Delete Funktionen für DVP-UVE

### Ausgehend
 - dvpuves: Meldet ein Ungewöhnliches Verhalten an den 'Behebung einer Notlage'-Service. 
<br/> -> wird über Kafka veröffentlicht
 - Get: UVE und DVP_UVE können mittels eines Get Requests angefragt werden
