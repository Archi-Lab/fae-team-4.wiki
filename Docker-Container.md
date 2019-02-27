## 0. Vorbereitung
[Docker for Windows](https://docs.docker.com/docker-for-windows/) installieren.

## 1. Jar erstellen
Die einzelnen Projekte müssen als jars kompiliert werden. Dazu werden die entsprechenden Befehle für Gradle und Maven ausgeführt.

Maven: `mvn package`

Gradle: `gradle build`

## 2. Dockerfile
Dockerfiles dienen dazu, die Anwendung in DockerImages zu integrieren.

Im Folgenden wird das Dockerfile für den DVP-Service dargestellt. Die Dockerfiles für die anderen Services sind identisch aufgebaut.
```
FROM java:8
EXPOSE 80
ADD target/DVP-0.0.1-SNAPSHOT.jar DVP.jar
ENTRYPOINT ["java", "-jar", "DVP.jar"]
```
**FROM** = Basisimage, in unserem Fall mit Java<br/>
**EXPOSE** = Port, auf dem der Container kommuniziert. (Intern, Mapping auf einen externen Port in Docker-Compose)<br/>
**ADD** = Die Jar Datei wird in das Image kopiert.<br/>
**ENTRYPOINT** = Command um das jar mit java auszuführen.

Im Detail können die Befehle [hier](https://docs.docker.com/engine/reference/builder) eingesehen werden.

## 3. Docker Image erstellen
Mit dem folgenden Befehl wird das Image erstellt. Der Befehl muss im Verzeichnis des Dockerfiles ausgeführt werden.
```
docker build -t dvp .
```
**-t dvp** = Name des Images<br/>
**.** = aktuelles Verzeichnis

## 4. Docker starten
Nachdem das Image erstellt wurde, kann der Container gestartet werden.<br/>
```
docker run -p 8080:80 dvp
```

**-p 8080:80** = Port Mapping auf den internen Port<br/>
**dvp** = Name des Images<br/>

## Docker Compose
Um alle Services gleichzeitig zu starten, kann Docker-Compose verwendet werden. Dazu ist es erforderlich, dass alle Services als .jar kompiliert sind. Anschließend kann der Befehl `docker-compose up` im Startverzeichnis (hier liegt die Datei docker-compose.yml) ausgeführt werden.

Die Datei 'docker-compose.yaml':

```yaml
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
<br/>
Die Datei beinhaltet alle drei Services.<br/>
**ports** = Port Mapping, wie auch beim manuellen Starten<br/>
**context** = Startverzeichnis der einzelnen Services<br/>
<br/>
Nach Umstellung von der H2 Datenbank auf Postgres hat jeder Microservice ein eigenes Docker Compose File erhalten, um den jeweiligen Service und die zugehörige Datenbank (eigener Docker Container, siehe [Kapitel Postgres](https://github.com/Archi-Lab/fae-team-4/wiki/Postgres-Datenbank)) zu starten.

