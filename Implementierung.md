# Implementierung des Konzepts

## Version 3: Erweiterung um Docker Container

### 0. Vorbereitung
[Docker for Windows](https://docs.docker.com/docker-for-windows/) installieren.

### 1. Jar erstellen
Anschließend müssen die einzelnen Projekte als jars kompiliert werden. Dazu die entsprechenden Befehle für Gradle und Marven:

`mvn package`

`gradle build`

### 2. Dockerfile
Dockerfiles dienen dazu die Anwendung in DockerImages zu integrieren.
Im folgenden wird das Dockerfile für den DVP-Service dargestellt. Die Dockerfiles für die anderen Services sind identisch aufgebaut.
```
FROM java:8
EXPOSE 80
ADD target/DVP-0.0.1-SNAPSHOT.jar DVP.jar
ENTRYPOINT ["java", "-jar", "DVP.jar"]
```

Die verwendeten Befehle kurz erklärt. ([Details](https://docs.docker.com/engine/reference/builder))<br/>
**FROM** = Basisimage, in unserem Fall mit Java<br/>
**EXPOSE** = Port, auf dem der Container kommuniziert. (Intern, Mapping auf einen externen Port in Docker-Compose)<br/>
**ADD** = Die Jar Datei wird in das Image kopiert.<br/>
**ENTRYPOINT** = Command umd das jar dabei mit java auszuführen.<br/>

### 3. Docker Image erstellen
Mit dem folgenden Befehl wird das Image erstellt, der Befehl wird im Verzeichnis des Dockerfiles ausgefürt.
```
docker build -t dvp .
```
**-t dvp** = Name des Images
**.** = aktuelles Verzeichnis

### 4. Docker starten
Nachdem das Image erstellt wurde, kann der Container gestartet werden.<br/>
```
docker run -p 8080:80 dvp
```
**-p 8080:80** = Port Mapping auf den internen Port.<br/>
**dvp** = Name des Images<br/>

### Docker Compose
Um alle Services gleichzeitig zu starten, kann Docker-Compose verwendet werden.
Dazu ist es erforderlich, dass alle Services als .jar kompiliert sind.
Anschließend kann der Befehlt `docker-compose up` im Startverzeichnis (dort liegt auch die Datei docker-compose.yml) ausgeführt werden.<br/>
Die Datei 'docker-compose.yaml' 

```
version: '3.4'

services:
  ungewoehnlichesverhalten.dvp:
    ports: 
      - "8001:80"
    build:
      context: ./DVP
      dockerfile: Dockerfile
  ungewoehnlichesverhalten.as:
    ports: 
      - "8002:80"
    build:
      context: ./AnlaufstellenService
      dockerfile: Dockerfile
  ungewoehnlichesverhalten.uvereignis:
    ports: 
      - "8003:80"
    build:
      context: ./uvereignisservice
      dockerfile: Dockerfile
```
Hier werden die drei Services in einer Datei.<br/>
**ports** = Port Mapping wie auch beim manuellen Starten.<br/>
**context** = Startverzeichnis der einzelnen Services<br/>
**dockerfile** = Das Dockerfile liegt immer im Startverzeichnis (context) des Services, deshalb wird nur der Name selbst angegeben.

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
Die meisten in der spezifizierten Methoden können durch die von Spring Data Rest autogenerierten Methoden abgedeckt werden. UVE erhält einen Controller. Eventuell müssen diese im weiteren Verlauf noch überarbeitet werden.
-> TBD Selina

## Version 1: Implementierung Aggregates
In der ersten Version haben wir die Aggregates Anlaufstelle und Ungewoehnliches Verhalten mit den zugehörigen Models implementiert. Zusätzlich dazu kamen die entsprechenden Repositories und Tests.