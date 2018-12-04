## 30.11.2018
- Docker-Container pro Service
- Eigene Datenbank pro Service (multiple Instanzen?)
  - h2 database / mongodb?
- [Events](Events)

## 16.11.2018
- API:
  - Synchron Bilder von DVP abrufen (von Team 2 - DVP)
  - Asynchrone Messages (DVP mit Position, UVE absenden, DN erhalten)
  - Hypermedia-API nicht sinnvoll. Integration techn. Details in API
- Eventuell Microservices (wieder) zusammenlegen
- UI relevante API:
  - Mobile UI API (MAS meldet UV, erhält DN)
  - Web UI API (AS verwalten)

## 9.11.2018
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

## 02.11.2018
### 2. Iteration: Bounded Context 
Der Bounded Context wurde überarbeitet ([Version 3](2.1-Bounded-Context#version-3))
### 1. Iteration: Implementierung

**Wechsel der Sprache im Code**

Um keinen Zwiespalt zwischen Ubiquitous Language und dem Code zu haben, erfolgte ein Wechsel der Sprache vom Englischen ins Deutsche.

**Konzept REST API erstellt**

Die bisher angedachten Geschäftsprozesse wurden skizziert. Die Dokumentation der Entwürfe für "Anlaufstelle", "UV-Ereignis" und "Hilfebedürftige DVP herausfinden" geschah in tabellarischer Form.
Im folgenden werden die API Konzepte kurz beschrieben:
1. Konzept für "Anlaufstelle":

Für die "Anlaufstellen" werden mit der REST API die nötigen CRUD-Operationen zur Verfügung gestellt. Das bedeutet, Anlaufstellen können angelegt, eingesehen, bearbeitet und gelöscht werden. Zudem können neue Mitarbeiter hinzugefügt, sowie bestehende Mitarbeiter eingesehen, bearbeitet und gelöscht werden.  

2. Konzept für "UV-Ereignis":

Für das "UV-Ereignis" werden mit der REST API die nötigen CRUD-Operationen zur Verfügung gestellt. Das bedeutet, UV-Ereignisse können erstellt, eingesehen, bearbeitet und gelöscht werden. Zudem kann eine Sprachnachricht hinzuzufügen und das Event zum Senden markiert werden. Danke-Nachrichten können dem UV-Ereignis hinzugefügt und wieder abgerufen werden.

Außerdem enthält das UVE eine Liste (Potentielle DVP Liste) mit den potentiell hilfsbedürftigen DVPs. Diese Liste wird durch den MAS gefiltert, indem dieser die Bilder auswählt (0 bis n Bilder), die die hilfsbedürftige Person darstellen könnte. Durch die Filterung wird die Hilfsbeduerftige DVP Liste erstellt. Die Filterung wird von der Rest API abgebildet.

3. Konzept für "Hilfbedürftige DVP herausfinden":

Von der Subdomäne "Draußen-Ortung" bekommt unsere Subdomäne alle DVPs mit ihren dazugehörigen GSP-Daten der letzten x-Minuten. Die Filterung dieser Liste nach den DVPs, die sich in den letzten x Minutem im Umkreis der Anlaufstelle befunden haben (Potentielle DVPs), wird durch die REST API abgebildet.

[Hier](Konzept-APIs) kann die aktuelle Version der REST API eingesehen werden. 

## 26.10.2018
### 1. Iteration: Bounded Context 
Der Bounded Context wurde überarbeitet ([Version 2](2.1-Bounded-Context#version-2))
### 0. Iteration: Implementierung
Mit der Implementierung der Mircoservices (Anlaufstelle und UV-Event) wurde begonnen. Auf Basis des Bounded Context wurde eine erste Version des Domain-Layers erstellt. Die Microservices werden in Spring Boot implementiert. Eine Persisitierung der Domänenklassen erfolgt mit JPA Notationen. Implementiert wird in englisch. 

[Hier](Implementierung#implementierung-aggregates) kann die Beschreibung (aktuelle Version) der Implementierung der Aggregates eingesehen werden. 
### 0. Iteration: Szenario    
Das Szenario, für welches unser Team "Ungewöhnliches Verhalten" zuständig ist, haben wir in einer Schritt-für-Schritt Anleitung schriftlich festgehalten:
- Die MAS drückt den Button auf ihrer Handy-App
- Eine Liste aller DVPs, die sich innerhalb der letzten Minute im Umkreis der Anlaufstelle befunden haben, wird zusammengestellt (Potentielle DVPs)
- Die Bilder der potentiellen DVPs werden von der Subdomäne “DVP” angefordert
- Der MAS werden die Bilder der potentiellen DVPs angezeigt. Diese wählt die Bilder (0 bis n) aus, die augenscheinlich die verwirrte DVP darstellen könnte(n)
- Ausgewählte DVPs werden in einer Liste zusammengefasst (hilfsbedürftigen DVPs)
- Eine Sprachnachricht kann optional von der MAS aufgenommen werden. MAS bestätigt die Auswahl und versendet somit das UV-Ereignis.
- Die Liste der hilfsbedürftigen DVPs wird gemeinsam mit der Sprachnachricht (UV-Event) an die Subdomäne “Behebung einer Notlage” versandt.
- Die generische Danke-Nachricht von der Subdomäne "Behebung einer Notlage" wird an die MAS gesendet.

[Hier](https://github.com/Archi-Lab/fae-team-4/wiki#szenario)    kann das aktuelle Szenario eingesehen werden. 

## 19.10.2018
### 0. Iteration: Bounded Context 
Bounded Context wurde erstellt ([Version 1](2.1-Bounded-Context#version-1))
