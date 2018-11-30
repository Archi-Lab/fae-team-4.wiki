## Architecture Decision Log

### 30.11.2018
- Docker-Container pro Service
- Eigene Datenbank pro Service (multiple Instanzen?)
  - h2 database / mongodb?
- [Events](Events)

### 16.11.2018
- API:
  - Synchron Bilder von DVP abrufen (von Team 2 - DVP)
  - Asynchrone Messages (DVP mit Position, UVE absenden, DN erhalten)
  - Hypermedia-API nicht sinnvoll. Integration techn. Details in API
- Eventuell Microservices (wieder) zusammenlegen
- UI relevante API:
  - Mobile UI API (MAS meldet UV, erhält DN)
  - Web UI API (AS verwalten)

### 9.11.2018
- Bounded Context überarbeitet ([Version 4](2.1-Bounded-Context#version-4))
  - Aggregate zur Speicherung der letzten Positionen aller DVPs hinzugefügt (DVP-Positions-Historie)
  - Service "Hilfebedürftige DVP herausfinden" aufgrund des neuen Aggregates irrelevant. Daher wurde der Service aus dem Bounded Context entfernt.
- Konzept REST API überarbeitet ([Konzept API](2.2-Konzept-APIs))
  - Neuen Microservice, der eine Historie der DVP Positionen beinhaltet, in REST Konzept integriert
  - Service "Hilfebedürftige DVP herausfinden" aus Konzept herausgenommen
  - Zustandsdiagramm basierend auf einem Szenario erstellt ([Zustandsdiagramm einsehen](2.3-Zustandsdiagramm))
- Umsetzung des API Konzepts im Code
  - Neues Projekt für die Positions Historie der DVPs hinzugefügt
  - Spring Data Rest in alle Projekte eingebaut

### 02.11.2018
- Bounded Context überarbeitet ([Version 3](2.1-Bounded-Context#version-3))
- Wechsel der Sprache im Code     
Um keinen Zwiespalt zwischen Ubiquitous Language und unserem Code zu haben, erfolgte ein Wechsel der Sprache vom Englischen ins Deutsche.
- Konzept REST API erstellt   
Die bisher angedachten Geschäftsprozesse wurden skizziert. Die Dokumentation der Entwürfe für "Anlaufstelle", "UV-Ereignis" und "Hilfebedürftige DVP herausfinden" geschah in tabellarischer Form.

### 26.10.2018
- Bounded Context überarbeitet ([Version 2](2.1-Bounded-Context#version-2))
- Beginn Implementierung der Mircoservices: Anlaufstelle und UV-Event   
Auf Basis unseres Bounded Context haben wir eine erste Version unseres Domain-Layers erstellt. Die Microservices werden in Spring Boot implementiert. Eine Persisitierung der Domänenklassen erfolgt mit JPA Notationen. Die Implementierung erfolgt in englisch.
- Szenario erstellt ([Szenario einsehen](https://github.com/Archi-Lab/fae-team-4/wiki#szenario))      
Das Szenario, für welches unser Team "Ungewöhnliches Verhalten" zuständig ist, haben wir in einer Schritt-für-Schritt Anleitung schriftlich festgehalten.  

### 19.10.2018
- Bounded Context erstellt ([Version 1](2.1-Bounded-Context#version-1))
