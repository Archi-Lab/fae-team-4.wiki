# Implementierung des Konzepts

## Version 3: Erweiterung um Docker Container

### 0. Vorbereitung
[Docker for Windows](https://docs.docker.com/docker-for-windows/) installieren

### 1. Jar erstellen
`mvn package`

### 2. Dockerfile
<code>FROM java:8
EXPOSE 80
ADD target/DVP-0.0.1-SNAPSHOT.jar DVP.jar
ENTRYPOINT ["java", "-jar", "DVP.jar"]</code>

### 3. Docker Image erstellen
`docker build -t dvp .`

### 4. Docker starten
`docker run -p 8080:80 dvp`






-> TBD Jann, Florian Ergänzen
### Virtual Box & Docker Toolbox installieren
- Docker & Virtual Box wird genutzt, um Container zu verwalten
- Hardwarebeschleunigung im BIOS für die VM aktivieren

### Uber jar für Microservice erstellen
- Uber jar = jar mit allen Dependencies
- Gradle Build Command: ./gradlew build && java -jar build/libs/gs-spring-boot-docker-0.1.0.jar

### Dockerfile erstellen
FROM openjdk:8-jdk-alpine
VOLUME /tmp
ARG JAR_FILE
COPY ${JAR_FILE} AnlaufstellenService-0.0.1-SNAPSHOT.jar
ENTRYPOINT ["java","-Djava.security.egd=file:/dev/./urandom","-jar","/AnlaufstellenService-0.0.1-SNAPSHOT.jar"]

### Docker Image / Container erstellen und Container starten
- Image erstellen: docker image build -t fae-anlaufstellen-image -f Dockerfile .
- Container erstellen: docker create --name fae-anlaufstellen fae-anlaufstellen-image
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