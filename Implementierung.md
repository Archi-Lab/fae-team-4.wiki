# Implementierung des Konzepts

## Version 3: Erweiterung um Docker Container

### 0. Vorbereitung
[Docker for Windows](https://docs.docker.com/docker-for-windows/) installieren

### 1. Jar erstellen
`mvn package`
`gradle build`

### 2. Dockerfile
<code>FROM java:8
EXPOSE 80
ADD target/DVP-0.0.1-SNAPSHOT.jar DVP.jar
ENTRYPOINT ["java", "-jar", "DVP.jar"]</code>

### 3. Docker Image erstellen
`docker build -t dvp .`

### 4. Docker starten
`docker run -p 8080:80 dvp`

### Docker Compose
Um alle Services zu starten, kann Docker-Compose verwendet werden.
Dazu ist es erforderlich, dass alle Services als .jar kompiliert sind.
Anschließend kann der Befehlt `docker-compose up` im Startverzeichnis (dort liegt auf die Datei docker-compose.yml) ausgeführt werden.






-> TBD Jann, Florian Ergänzen
### Virtual Box & Docker Toolbox installieren
- Docker & Virtual Box wird genutzt, um Container zu verwalten
- Hardwarebeschleunigung im BIOS für die VM aktivieren

### Uber jar für Microservice erstellen
- Uber jar = jar mit allen Dependencies
- Gradle Build Command: ./gradlew build && java -jar build/libs/gs-spring-boot-docker-0.1.0.jar

### Dockerfile erstellen
FROM java:8 
EXPOSE 8082
ADD build/libs/AnlaufstellenService-0.0.1-SNAPSHOT.jar AnlaufstellenService.jar 
ENTRYPOINT ["java", "-jar", "AnlaufstellenService.jar"]

### Docker Image / Container erstellen und Container starten
- Image erstellen: docker image build -t fae-anlaufstellen-image -f Dockerfile .
- Container erstellen: docker create -p 8082:8082 --name fae-anlaufstellen fae-anlaufstellen-image
- Container gestartet: docker start fae-anlaufstellen

## Version 2: Erweiterung um Spring Data Rest
Im zweiten Schritt wurden die Services um Spring Data Rest erweitert. Grundlage dazu waren die im Konzept entwickelten Rest API Definitionen. Zusätzlich wurde das Projekt "DVP" hinzugefügt, um die Historie der GPS-Positionen zu erstellen.

### Projekt DVP
Enthält einen eigenen Controller, um die beiden GET Methoden abzudecken. (GetAll und GetFilter) 
-> TBD Florian

**Implementierung Filterung**
-> TBD Franzi

### Projekt AS
Enthält die generierte API.
-> TBD Sebastian

### Projekt Ungewoenliches Verhalten
Die meisten in der spezifizierten Methoden können durch die von Spring Data Rest autogenerierten Methoden abgedeckt werden. Eventuell müssen diese im weiteren Verlauf noch überarbeitet werden.
-> TBD Selina

## Version 1: Implementierung Aggregates
In der ersten Version haben wir die Aggregates Anlaufstelle und Ungewoehnliches Verhalten mit den zugehörigen Models implementiert. Zusätzlich dazu kamen die entsprechenden Repositories und Tests.