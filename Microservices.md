### Microservices

Entsprechend der Vorgabe, für jedes Aggregate-Root einen Microservice zu erstellen, gingen drei Microservices aus unserer Subdomäne hervor:

## 1) [DVP-Service](DVP-Service)

Speichert die aktuellen GPS Positionen zu allen DVPs, um diese bei einem Ungewöhnlichen Verhalten sofort verfügbar zu haben und kann zu einer gegebenen Position alle DVPs im Umkreis ermitteln.

## 2) [AS-Service](AS-Service)

Verwaltet (CRUD) die Anlaufstellen (AS) und Mitarbeiter der Anlaufstellen (MAS). 

## 3) [UVE-Service](UVE-Service)

Der Microservice ist für die Verwaltung der UV Ereignisse zuständig. Wird von einem Mitarbeiter einer Anlaufstelle ein Ungewönliches Verhalten gemeldet, fragt der Service den DVP Service nach den potentiellen DVPs an und erstellt anschließend das UV Ereignis, welches über Kafka veröffentlich wird. 
