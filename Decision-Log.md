## 01.02.2019
### Überlegung: Umsetzung Danke-Nachricht
Sind alle DvpUve eines UV-Ereignisses als _gelöst_ markiert, soll der Client über eine generische Nachricht über den neuen Status informiert werden.

Das Senden der Dankenachricht wird über eine Push-Mitteilung wie beispielsweise Firebase Cloud Messaging durchgeführt. Entweder enthält die Nachricht bereits die relevanten Informationen, oder diese informiert den Client darüber, dass neue Informationen zur Verfügung steht und dieser ruft dann aktiv die neuen Daten ab.

### Entscheidung: Speicherung Sprachnachricht
Um eine gute Usabilty zu gewährleisten, ist die Entscheidung darauf gefallen die Sprachnachricht lokal auf dem Gerät zu speichern bis die MAS das UVE letztendlich absendet. So wird die SN dann in jedem DvpUve gespeichert und im Event mitgesendet, sodass die BP diese anhören kann.

Die Überlegungen zu dieser Entscheidungen können [hier](https://github.com/Archi-Lab/fae-team-4/wiki/Spring-Data-Rest#fachliches-problem---redundanz-sprachnachricht) eingesehen werden.

## 25.01.2019
### 2. Iteration Konzept UI
Der Vortrag von Christian Fröhlingsdorf hat viele neue Erkenntnisse bzgl. der UI ergeben ([Vortragszusammenfassung einsehen](Christian-Fröhlingsdorf-Challenges-in-the-Field-of-Dynamic-UI-Composition-for-Microservices)).
<br/> Das Konzept unserer UI bleibt dennoch bestehen.
 <br/><br/>[Hier](Konzept-UI#das-dual-uv-ui) kann das UI-Konzept unserer Subdomäne eingesehen werden.

## 18.01.2019
### 1. Iteration Konzept UI
Die einzelnen UI-Komponenten wurden anhand von verschiedenen Szenarios herausgestellt.
<br/>Diese Darstellung ergänzt nun die bereits erstellten Wireframes.    
<br/>Das UI-Konzept der Subdomäne "Ungewöhnliches Verhalten" kann [hier](Konzept-UI#das-dual-uv-ui) eingesehen werden.

### 5. Iteration: Bounded Context
Der Bounded Context wurde überarbeitet ([Version 6](Bounded-Context#version-6)):
* Value Object "Tracker" wurde hinzugefügt

### 5. Iteration: Implementierung
IDs werden als UUIDs umgesetzt.


## 11.01.2019
### Überlegung: gut strukturierter Monolith vs Mircoservices
Die Subdomäne "Ungewöhnliches Verhalten" ist zu dem Ergebnis gekommen, dass der Einsatz von Microservices für das Hochschulmodul besser geeignet ist als ein Monolith.
<br/> Microservices bieten viele Vorteile. Das Modul "Fachspezifischer Architekturentwurf" bietet eine gute Möglichkeit die Umsetzung von Microservices einmal auszuprobieren, da die Studierenden bis jetzt im Hochschulalltag nur Erfahrungen mit Monolithen sammeln konnten.
<br/><br/>
Die Entscheidung, ob das gesamte Projekt "GPS Schuhsohle" als Monotlith implementiert werden soll, ist eine strategische Entscheidung. Alle Teams müssen dies gemeinsam entscheiden.
<br/> Fällt die strategische Entscheidung auf Mircoservices, kann jedes Team für die eigene Subdomäne entscheiden, ob es diese als Monolithen oder als Microservice umsetzen möchte. Dies ist eine taktische Entscheidung.
<br/><br/>Die ausführliche Begründung für diese Entscheidungen kann [hier](Christian-Nockemann-Vom-Big-Ball-of-Mud-zu-DDD#strukturierter-monolith-oder-microservices) eingesehen werden.

## 21.12.2018
### 0. Iteration Konzept UI
Die Subdomäne "Ungewöhnliches Verhalten" hat sich für den Einsatz von Micro-Frontends entschieden.
<br/><br/>Die Begründung für diese Entscheidung kann [hier](Konzept-UI#das-dual-uv-ui) nachgelesen werden.

## 14.12.2018
### 0. Iteration: Fachliche Änderungen
Der Workshop mit den Studierenden des Bachelorstudiengang "Soziale Arbeit" ergab viele neue Erkenntnisse in der Fachlichkeit.

Zu den folgenden Themen der Subdomäne "Ungewöhnliches Verhalten" wurden Anmerkungen geäußert:
* Bilder in App von Anlaufstellen
<br/> Das Anzeigen der Bilder der sich in der Nähe befindenden DVPs ist ethisch und datenschutzrechtlich nicht akzeptabel. Durch das Anzeigen der Bilder wird die Demenzerkrankung der dargestellten Personen offenbart.
<br/> **Lösung:** Angabe der Bilder für DVP nicht verpflichtend
* Feedback-Schleife
<br/> Das Feedback an die MAS ist nicht genau genug. Es kann sein, dass die MAS bereits die Danke-Nachricht erhalten hat, sich aber an der Situation vor Ort noch nichts geändert hat.
<br/> **Lösung:** Ausbau der Feedback-Schleife
* Feedback bei einem UV-Ereignis mit mehreren ausgewählten DVPs
<br/> Es gibt verschiedene Möglichkeiten der MAS Feedback zu geben, wenn einem UV-Ereignis mehrere DVPs zugeordnet sind.
<br/> **Lösung:** Fachliche Klärung mit AOK
* Falsche Eingabe durch MAS
<br/> Im Stress kann es passieren, dass die MAS falsche Eingaben macht. Es gibt verschiedene Möglichkeiten mit diesem bestehenden UV-Ereignis umzugehen.
<br/> **Lösung:** Fachliche Klärung mit AOK
* Doppelte Meldung desselben UV-Ereignisses
<br/> Wenn eine DVP verwirrt eine Straße hoch und wieder runter läuft, kann es passieren, dass Mitarbeiter verschiedener Anlaufstellen dieses UV-Ereignis melden.
<br/> **Lösung:** Fachliche Klärung mit AOK
* Entscheidung, ob UV vorliegt
<br/> Für die MAS kann es schwierig sein, festzustellen, ob es sich gerade um UV handelt oder nicht
<br/> **Lösung:** Fachliche Klärung mit AOK

Die detaillierten Erkenntnisse auf dem Workshop können [hier](Workshop) eingesehen werden.

## 07.12.2018
### Entscheidung
Events enthalten bestenfalls in ihrer Payload die komplette Instanz. Dabei unterscheidet sich die versendete Instanz nicht von der in der Datenbank gespeicherten Instanz.

Das UVEreignis enthält eine Liste mit allen möglicherweise hilfsbedürftigen DVPS. Das dazugehörige UVE-Event soll jedoch für jeden enthaltenen DVP einzeln versendet werden. Das UVEreignis müsste also, um in der Payload mitgeschickt werden zu können, in seiner Struktur angepasst werden. Die versendete Instanz und die in der Datenbank gespeicherte Instanz wären in diesem Fall nicht identisch.

Außerdem erweist sich diese Struktur für das Reagieren auf das Notlage-Event von der Subdomäne "Behebung einer Notlage" als problematisch. Wenn ein UVEreignis mehrere DVPs beinhaltet, kann der Status des Ereignisses nicht auf "behoben" gesetzt werden, wenn nicht bereits für alle versendeten UVE-Events ein Notlage-Event gefangen wurde. Dem DVP kann jedoch kein Status zugewiesen werden, da ein DVP fachlich nicht "behoben" sein kann.

Aus diesen Gründen wurde die Änderung der Struktur des UVEreignisses beschlossen. Neben dem UVEreignis wird es ein DVP_UVEreignis geben.

Mit dem Drücken des Button durch einen Mitarbeiter einer Anlaufstelle wird ein UVEreignis erstellt. Aus den berechneten potentiellen DVPs werden für jeden DVP DVP_UVEreignisse erstellt. Nachdem der MAS die Bildauswahl getätigt hat, werden die DVP_UVEreignisse gelöscht, deren DVP nicht unter den hilfsbedürftigen DVPs ist. Mit Bestätigung des Absende-Buttons wird für jedes DVP_UVEreignis ein Event versendet.

Das DVP_UVEreignis besitzt einen Status, der auf behoben gesetzt wird, wenn das dazugehörige Notlage-Event gefangen wird. Der Status UV-Ereignis wird erst auf "behoben" gesetzt, wenn alle DVP_UVEreignisse den Status "behoben" angenommen haben.

Dieser Entscheidung ergab Änderungen, die unter anderem in den folgenden Iterationen festgehalten werden.

### Irrtümliche Annahme
Fälschlicherweise wurde angenommen, dass die Events der Draußen-Ortung neben der neuen Position der DVP auch die DVP-Id beinhalten. Jedoch beinhalten die Events nur die Tracker-Id, nicht die DVP-Id. Anhand der Tracker-Id muss daher der passende DVP ausgewählt werden.

Dieser Erkenntnis ergab Änderungen, die unter anderem in den folgenden Iterationen festgehalten werden.

### 2. Iteration: Konzept Events
**Event: DVP**

Neben den bereits herausgearbeiteten Events, muss die Subdomäne "Ungewöhnliches Verhalten" auch auf das Event "DVP" hören, welches immer dann von der Subdomäne "dementiell veränderte Person" geworfen wird, wenn sich Daten einer DVP geändert haben bzw. eine DVP hinzugefügt oder gelöscht wird. Dabei interessiert sich unsere Subdomäne für das Hinzufügen und Löschen einer DVP, sowie für Änderungen der Attribute TrackerId und BildUrl.

**Event: Ungewöhnliches Verhalten**

Das Event "UV entdeckt" wurde in "Ungewöhnliches Verhalten" umbenannt. Die Payload des UVEreignis-Events beinhaltet eine Instanz von DVP_UVEreignis und nicht mehr von UVEreignis.

**Event: Notlage**

Die Events "Notlage angelegt" und "Notlage behoben" werden nun mit im Notlage-Event behandelt. Dieses Event wird immer dann geworfen, sobald sich der Status der Notlage verändert.

[Hier](Konzept-Events) kann die aktuellste Version der Events eingesehen werden.

### 4. Iteration: Bounded Context
Der Bounded Context wurde überarbeitet ([Version 5](Bounded-Context#version-5)):
* Änderung der Struktur des Aggregates UV-Ereignis: DVP-UVE Liste mit DVP und Sprachnachricht, nicht mehr DVP Liste
* Schnittstelle zur Subdomäne "Behebung einer Notlage": nun über DVP-UVE und nicht mehr über UVE

### 2. Iteration: Szenario  
Aufgrund der Anpassungen am UVEreignis musste das Szenario angepasst werden.
<br/> Die Speicherung der hilfbedürftigen DVPs in DVP_UVEreignisse wurde hinzugefügt.
<br/>
[Hier](https://github.com/Archi-Lab/fae-team-4/wiki#technische-sicht) kann die aktuellste Version des Szenarios eingesehen werden.

### 3. Iteration: Konzept REST API
Aufgrund der Anpassungen am UVEreignis musste das Konzept der REST API angepasst werden.

Es ist möglich ein UV-Ereignis zu erstellen, zu bearbeiten und zu löschen. Alle UV-Ereignisse bzw. ein spezielles UV-Ereignis ist abrufbar.

Die zu einem UVE zugehörigen DVPs werden jeweils in einem DvpUve gespeichert. Es ist möglich zu einem UVE ein neues DvpUve hinzuzufügen sowie Bestehende zu löschen. Alle DvpUves eines UVEs bzw. ein spezielles DvpUve eines UVEs ist abrufbar.

[Hier](Konzept-REST-APIs) kann die aktuellste Version des REST API Konzepts eingesehen werden.

### 4. Iteration: Implementierung
**Änderung an Model "UVEreignis" und Erweiterung um Model "DVP_ UVEreignis":**

Das Model "UVEreignis" muss angepasst werden. Zusätzlich wird das Model "DVP_ UVEreignis" erstellt. Im folgenden werden die beiden Modelle mit ihren Attributen aufgelistet:
1. Model "UVEreignis"
     * Id
     * Liste DVP_UVEreignis
     * Sprachnachricht
     * Zeitstempel
     * Status (erstellt, abgeschickt, behoben)
2. Model "DVP_UVEreignis"
     * DVP
     * Status (existiert, behoben)
     * Sprachnachricht

**Änderung an Model "DVP":**

Das DVP-Model erhält zusätzlich die folgenden zwei Attribute:
* TrackerId
* BildUrl

**Wechsel der Datenbank: Von H2 zu Postgres**
<br/>Jeder Microservice wurde um einen Postgres Container erweitert, um von H2 (In-Memory) auf eine persistente Datenbank zu wechseln.
<br/>Das Vorgehen dabei (aktuellste Version) kann [hier](Postgres-Datenbank) eingesehen werden.


**Kafka Implementierung***
<br/>Die Umsetzung des Eventings im Code wurde begonnen. Implementiert werden die entsprechenden Comsumer und Producer mithilfe von Apache Kafka.
<br/>[Hier](Implementierung-eventing) kann die Beschreibung (aktuellste Version) der Implementierung der Event-Schnittstelle eingesehen werden.


## 30.11.2018
### 3. Iteration: Implementierung
Die Microservices wurden um je einen Docker-Container erweitert. Das Vorgehen dabei (aktuellste Version) kann [hier](Docker-container) eingesehen werden.

Zusätzlich wurde die Umsetzung der API Konzepte vollendet. [Hier](Spring-data-rest) kann die Beschreibung (aktuellste Version) der Implementierung der REST API eingesehen werden.

### 2. Iteration: Konzept REST API
Der Microservice "DVP" benötigt nur die Get-Methode getDVPs (URI: /dvps) mit der Filterung um Latitude, Longitude und Radius. Die GET-Methode getDVP mit Angabe der Id konnte entfernt werden.

[Hier](Konzept-REST-APIs) kann die aktuellste Version des REST API Konzepts eingesehen werden.

### 1. Iteration: Konzept Events
Die Event-Schnittstelle zwischen unserer Subdomäne und der Subdomäne "Behebung einer Notlage" wurde mit Anwesenheit beider Teams definiert. Dabei ist eine Customer-Supplier-Beziehung mit starker fachlicher Trennung entstanden.

![Events](images/Events.png)

Wenn ein Ungewöhnliches Verhalten mehreren DVPs zugeordnet wird, wird das Event "UV entdeckt" für alle DVPs einzeln versendet. Das Event enthält **alle** Informationen zum Ungewöhnlichen Verhalten. Bevor die Danke-Nachricht an die Anlaufstelle versendet werden kann, muss die Subdomäne "UV" warten, bis sie von der Subdomäne "Behebung einer Notlage" zu allen versendeten Events das Event "Notlage gelöst" erhalten hat.   

[Hier](Konzept-Events) kann die genaue Beschreibung (aktuellste Version) der Events eingesehen werden.

### 1. Iteration: Szenario  
Die Änderungen im Eventing wurden im Szenario eingebaut.

[Hier](https://github.com/Archi-Lab/fae-team-4/wiki#szenario) kann das aktuellste Szenario eingesehen werden.

## 16.11.2018
### 0. Iteration: Konzept Events
Die folgenden Events wurden für unsere Subdomäne erörtert:
- Subdomäne "UV" hört auf Positions-Events der Draußen-Ortung. Daraufhin wird die Positionsänderung für den entsprechenden DVP in der Historie gespeichert.
- Subdomäne "UV" schmeißt UVE-Event
- Subdomäne "UV" hört auf Event "Notlage behoben". Das bedeutet, dass die Notlage in der Subdomäne "Behebung einer Notlage" behoben wurde. Die Danke-Nachricht wird von der Subdomäne "UV" generiert und an die Anlaufstelle weitergereicht.

Die Events müssen jedoch noch mit der Subdomäne “Behebung einer Notlage” abgesprochen werden.

Die Kommunikation mit der Subdomäne "DVP" erfolgt nicht über Events, sondern über eine REST-Schnittstelle. Über eine solche holt sich die Subdomäne "UV" synchron die Bilder der entsprechenden DVPs.

### Überlegung: Microservices zusammenlegen
Während der Implementierung kam der Gedanke auf, die Microservices wieder zusammenzulegen. Da unsere Code Basis sehr klein ist, stellt die Unterteilung in Microservices Overhead dar.

Jedoch hat sich das Team dazu entschieden, zunächst die Unterteilung der Microservices bestehen zu lassen, da so der Lerneffekt größer ist. Im Modul "Fachspezifischer Architekturentwurf" sollen wir den Umgang mit Microservices erlernen. Dies können wir besser, wenn unsere Subdomäne aus mehr als nur einem Microservice besteht.

### Überlegung: UI API
Nach dem Vortrag von Ansgar Brauner hat sich unser Team über UI relevante API Gedanken gemacht. Dabei wurden die folgenden APIs als nötig herausgestellt:
- Mobile UI API (MAS meldet UV, erhält DN)
- Web UI API (AS verwalten)

## 9.11.2018
### Irrtümliche Annahme
Fälschlicherweise wurde angenommen, dass die Subdomäne "Draußen-Ortung" die Positionen aller DVPs nachhält, sodass diese dort angefragt werden können. Die Subdomäne verschickt jedoch Events, sobald sich die Position einer DVP ändert. Das Speichern der Positionsdaten der DVPs muss also von unserer Subdomäne selbst übernommen werden.

Dieser Erkenntnis ergab Änderungen, die unter anderem in den folgenden Iterationen festgehalten werden.

### 3. Iteration: Bounded Context
Der Bounded Context wurde überarbeitet ([Version 4](Bounded-Context#version-4)):
* Aggregate "DVP" zur Speicherung der letzten Positionen aller DVPs hinzugefügt
* Service "Hilfebedürftige DVP herausfinden" aufgrund des neuen Aggregates irrelevant. Daher wurde der Service aus dem Bounded Context entfernt.

### 1. Iteration: Konzept REST API
  - Neuen Microservice, der eine Historie der DVP Positionen beinhaltet, in REST Konzept integriert
  - Service "Hilfebedürftige DVP herausfinden" aus API Konzept herausgenommen
  - Zustandsdiagramm basierend auf einem Szenario erstellt ([aktuelles Zustandsdiagramm einsehen](Zustandsdiagramm))

### 1. Iteration: Implementierung
**Implementierung Aggregates:**

Der Microservice DVP für die Positions-Historie der DVPs wurde hinzugefügt. Zudem wurde das Prinzip der expliziten Attribute umgesetzt.

[Hier](Implementierung-aggregates) kann die Beschreibung (aktuellste Version) der Implementierung der Aggregates eingesehen werden.

**Spring Data REST:**

Die Umsetzung der API Konzepte im Code wurde begonnen. Dafür wurde Spring Data Rest in alle Projekte eingebaut. Jeder Service erhielt einen Controller. Zudem wurden die Services in die build.gradle Datei um Bibliotheken erweitert.

[Hier](Spring-data-rest) kann die Beschreibung (aktuellste Version) der Implementierung der REST API eingesehen werden.

### Überlegung: Mono- vs Multirepository
Unsere Subdomäne musste die Entscheidung treffen, wie es seine Services aufteilt. Die folgenden Möglichkeiten waren denkbar:
- **alle** Microservices in **einem** Repository (Monorepository). Dies wird zum Beispiel von Google oder Facebook verwendet.
- **jeder** Microsercive in einem **eigenen** Repository (Multirepository). Dies wird zum Beispiel von Netflix verwendet.  

Unsere Subdomäne hat sich für ein Monorepository entschieden. Die Code Basis unserer Subdomäne wird nicht so groß werden, dass sich dies als Nachteil rausstellen wird. Einzelne Repositiories für die drei Microservices empfanden wir aufgrund der Größe jedes Einzelnen als zu großen Overhead.

Das gesamte Projekt (Subdomänen-übergreifend) besteht nicht aus einem Monorepository. Jede Subdomäne hat mindestens ein eigenes Repository.

## 02.11.2018
### 2. Iteration: Bounded Context
Der Bounded Context wurde überarbeitet ([Version 3](Bounded-Context#version-3)):
* Umbennenung des „Ungewöhnliches Verhalten Event“ in „Ungewöhnliches Verhalten Ereignis" zur Vermeidung von technischen Begriffen
* Einzeichnung der identifizierten Aggregates in den Bounded Context
* Service "Hilfsbedürftige DVP herausfinden" hinzugefügt

### 1. Iteration: Implementierung

Wechsel der Sprache im Code:

Um keinen Zwiespalt zwischen Ubiquitous Language und dem Code zu haben, erfolgte ein Wechsel der Sprache vom Englischen ins Deutsche.

### 0. Iteration Konzept REST API

Um die REST APIs zu konzipieren, erfolgte eine Betrachtung der Aggregates und Microservices unserer Subdomäne mit ihren Geschäftsprozessen. Die Dokumentation der REST API geschah in tabellarischer Form.

Im folgenden werden die API Konzepte kurz beschrieben:
1. Konzept für Service "Anlaufstelle":

Für die "Anlaufstellen" werden mit der REST API die nötigen CRUD-Operationen zur Verfügung gestellt. Das bedeutet, Anlaufstellen können angelegt, eingesehen, bearbeitet und gelöscht werden. Zudem können neue Mitarbeiter hinzugefügt, sowie bestehende Mitarbeiter eingesehen, bearbeitet und gelöscht werden.  

2. Konzept für Service "UV-Ereignis":

Für das "UV-Ereignis" werden mit der REST API die nötigen CRUD-Operationen zur Verfügung gestellt. Das bedeutet, UV-Ereignisse können erstellt, eingesehen, bearbeitet und gelöscht werden. Zudem kann eine Sprachnachricht hinzuzufügen und das Event zum Senden markiert werden. Danke-Nachrichten können dem UV-Ereignis hinzugefügt und wieder abgerufen werden.

Außerdem enthält das UVE eine Liste (Potentielle DVP Liste) mit den potentiell hilfsbedürftigen DVPs. Diese Liste wird durch den MAS gefiltert, indem dieser die Bilder auswählt (0 bis n Bilder), die die hilfsbedürftige Person darstellen könnte. Durch die Filterung wird die Hilfsbeduerftige DVP Liste erstellt. Die Filterung wird von der Rest API abgebildet.

3. Konzept für Service "Hilfsbedürftige DVP herausfinden":

Von der Subdomäne "Draußen-Ortung" bekommt unsere Subdomäne alle DVPs mit ihren dazugehörigen GSP-Daten der letzten x-Minuten. Die Filterung dieser Liste nach den DVPs, die sich in den letzten x Minutem im Umkreis der Anlaufstelle befunden haben (Potentielle DVPs), wird durch die REST API abgebildet.

[Hier](Konzept-REST-APIs) kann die aktuellste Version der REST API eingesehen werden.

## 26.10.2018
### 1. Iteration: Bounded Context
Der Bounded Context wurde überarbeitet ([Version 2](Bounded-Context#version-2)):
* Umbennenung des Events in „Ungewöhnliches Verhalten Event“ und Trennung von Sprachnachricht
* Identifizierung von zwei Aggregates: „UV-Ereignis“ und „AS“
* Abbildung der verschiedenen Zustände der DVP Listen
* Farbgebung zur besseren Unterscheidung von Enities und Value Objects

### 0. Iteration: Implementierung
Mit der Implementierung der Mircoservices (Anlaufstelle und UV-Event) wurde begonnen. Auf Basis des Bounded Context wurde eine erste Version des Domain-Layers erstellt. Die Microservices werden in Spring Boot implementiert. Eine Persisitierung der Domänenklassen erfolgt mit JPA Notationen. Implementiert wird in englisch.

[Hier](Implementierung-aggregates) kann die Beschreibung (aktuellste Version) der Implementierung der Aggregates eingesehen werden.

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

[Hier](https://github.com/Archi-Lab/fae-team-4/wiki#szenario) kann das aktuellste Szenario eingesehen werden.

## 19.10.2018
### 0. Iteration: Bounded Context
Bounded Context wurde erstellt ([Version 1](Bounded-Context#version-1))
