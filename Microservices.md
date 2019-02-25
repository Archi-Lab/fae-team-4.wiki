### Microservices

Entsprechend der Vorgabe, für jedes Aggregate-Root einen Microservice zu erstellen, gingen drei Microservices aus unserer Subdomäne hervor:

## 1) [DVP-Service](DVP-Service)

Der Microservice "DVP" speichert die aktuellen GPS Positionen zu allen DVPs, um diese bei einem Ungewöhnlichen Verhalten sofort verfügbar zu haben. Zu einer gegebenen Position können alle DVPs im Umkreis ermittelt werden.

Zusätzlich hält der Microservice DVP-Instazen vor. Diese gespeicherten Daten werden mit den Daten der Subdomäne "DVP" aktuell gehalten.  

## 2) [AS-Service](AS-Service)

Der Microservice "Anlauftselle" verwaltet (CRUD) die Anlaufstellen (AS) und Mitarbeiter der Anlaufstellen (MAS). 

## 3) [UVE-Service](UVE-Service)

Der Microservice "UVE" ist für die Verwaltung der UV-Ereignisse zuständig. Wird von einem Mitarbeiter einer Anlaufstelle ein Ungewönliches Verhalten gemeldet, fragt der Service den DVP Service nach den potentiellen DVPs an und erstellt anschließend das UV Ereignis, welches über Kafka veröffentlich wird.
