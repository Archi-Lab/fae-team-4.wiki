## Wechsel der Datenbank: von H2 zu postgres
Jeder Microservice wurde um einen Postgres Container erweitert, um von H2 (In-Memory) auf eine persistente Datenbank zu wechseln. Dafür hat jeder Service ein eigenes Docker-Compose File erhalten, um den Service und die Datenbank zu starten.

### DNS:
Dadurch, dass beide Container über ein docker-compose gestartet werden, erstellt Docker automatisch ein Netzwerk und ermöglicht die Kommunikation der Container untereinander. Da die IP Adressen der einzelnen Container zufällig vergeben werden, bietet Docker einen DNS Service. Der in docker-compose vergebene Name (z.B. 'db') kann im Verbindungsstring (postgresql://db:5432) aufgelöst werden. 	

### Ports:
Wichtig ist hierbei auch die Unterscheidung der einzelnen Ports. In docker-compose wird z.B. das Mapping 9080:5432 vorgenommen. Damit kann über den Port 9080 von extern auf die Datanbank (5432) zugegriffen werden. Wenn die Container aber über ein docker-compose gestartet werden, befinden sie sich im selben Netzwerk und kommunizieren direkt über den Port 5432.

Zur einfacheren Entwicklung bleibt H2 im Projekt enthalten (in application.properties wird die zu verwendende Datenbank festgelegt).

## Implementierung Eventing
Die bestehenden Microservices wurden um Eventing erweitert. Dafür kommt Apache Kafka zum Einsatz. Grundlage dazu waren die konzeptuell entwickelten Event Definitionen, die zuvor mit den dazugehörigen Subdomänen abgesprochen wurden.

### Apache Kafka
Kafka stellt den Message Broker zwischen den einzelnen Microservices dar. Alle Services veröffentlichen dort ihre Daten (Producer) und abonnieren die für sie relevanten Topics, um neue Daten von anderen Services zu erhalten.  Jeder Service sammelt alle Daten, die er für die Bearbeitung von Anfragen benötigt (Consumer), um diese nicht erst bei den anderen Microservices anfragen zu müssen. Für uns ist z.B. wichtig, welche DVPs es gibt und welche TrackerID diesen zugeordnet sind. Sollte eine neue DVP angelegt werden, wird unser Microservice darüber informiert und wir können unsere DVP-Liste um den neuen Eintrag erweitern.

### Implementierung Event-Consumer und -Producer
Im Folgenden werden die implementierten Event-Consumer und -Producer näher erläutert:

#### Projekt DVP

*1. Event-Consumer: Änderung einer DVP*

Der Event-Consumer hört auf das Event -hier Name Event eintragen- der Subdomäne "DVP".

--> TBD Sebastian

*2. Event-Consumer: Änderung Position einer DVP*

Der Event-Consumer hört auf das Event -hier Name Event eintragen- der Subdomäne "Draußen Ortung".

--> TBD Franzi

#### Projekt UVEreignis
*1. Event-Producer: Ungewöhnliches Verhalten wurde festgestellt*

Nachdem ungewöhnliches Verhalten festgestellt und die Menge an hilfebedürftigen DVPs ermittelt wurde, werden die individuellen DvpUves (Ungewöhnliches Verhalten bezogen auf eine DVP) in Events umgewandelt. Sowohl für die ID, als auch für den Key des Events wird dabei eine zufällige UUID erzeugt. Dies reicht aus, da ein DvpUve nur einmal erstellt wird und danach nicht mehr geupdated werden soll. Somit müssen also auch keine Events verschickt werden, nachdem CRUD Operationen auf einem DvpUve ausgeführt wurden. Schlussendlich werden diese DvpUveEvents unter dem Topic "dvpuve" über die Kafka Queue verteilt. Ein verschicktes Event weist folgende Struktur auf:

```json
{
   "payload":{
      "dvPerson":{
         "dvpId":5,
         "bild":{
            "bild":"DVP1ImageURL.png"
         },
         "position":{
            "latitude":{
               "latitude":10.0
            },
            "longitude":{
               "longitude":20.0
            }
         }
      },
      "sprachnachricht":{
         "sprachnachricht":"AAAAAAA="
      },
      "status":"ABGESCHICKT",
      "dvpUveId":"86a3a675-e4da-42de-8b6f-7dbe21feeaeb"
   },
   "id":"f8375b48-6d14-4286-a4e7-bc82d5993da2",
   "time":"2019-01-14T14:11:48.716Z",
   "type":"dvpuve",
   "version":0,
   "key":"86a3a675-e4da-42de-8b6f-7dbe21feeaeb"
}
```

*2. Event-Consumer: Notlage behoben*

Der Event-Consumer hört auf das Event -hier Name Event eintragen- der Subdomäne "Behebung einer Notlage".

--> TBD David

#### Projekt Anlaufstellenservice
Das Projekt Anlaufstellenservice besitzt weder Event-Producer noch -Consumer.

## Docker Container

### 0. Vorbereitung
[Docker for Windows](https://docs.docker.com/docker-for-windows/) installieren.

### 1. Jar erstellen
Die einzelnen Projekte müssen als jars kompiliert werden. Dazu werden die entsprechenden Befehle für Gradle und Maven ausgeführt.

Maven: `mvn package`

Gradle: `gradle build`

### 2. Dockerfile
Dockerfiles dienen dazu, die Anwendung in DockerImages zu integrieren.

Im Folgenden wird das Dockerfile für den DVP-Service dargestellt. Die Dockerfiles für die anderen Services sind identisch aufgebaut.
```
FROM java:8
EXPOSE 80
ADD target/DVP-0.0.1-SNAPSHOT.jar DVP.jar
ENTRYPOINT ["java", "-jar", "DVP.jar"]
```
Im Folgenden werden die verwendeten Befehle kurz erklärt: <br/>
**FROM** = Basisimage, in unserem Fall mit Java<br/>
**EXPOSE** = Port, auf dem der Container kommuniziert. (Intern, Mapping auf einen externen Port in Docker-Compose)<br/>
**ADD** = Die Jar Datei wird in das Image kopiert.<br/>
**ENTRYPOINT** = Command um das jar mit java auszuführen.

Im Detail können die Befehler [hier](https://docs.docker.com/engine/reference/builder) eingesehen werden.

### 3. Docker Image erstellen
Mit dem folgenden Befehl wird das Image erstellt. Der Befehl muss im Verzeichnis des Dockerfiles ausgeführt werden.
```
docker build -t dvp .
```
**-t dvp** = Name des Images<br/>
**.** = aktuelles Verzeichnis

### 4. Docker starten
Nachdem das Image erstellt wurde, kann der Container gestartet werden.<br/>
```
docker run -p 8080:80 dvp
```

**-p 8080:80** = Port Mapping auf den internen Port<br/>
**dvp** = Name des Images<br/>

### Docker Compose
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

Die Datei beinhaltet alle drei Services.Im Folgenden werden die verwendeten Befehle kurz erklärt: <br/>
**ports** = Port Mapping, wie auch beim manuellen Starten<br/>
**context** = Startverzeichnis der einzelnen Services<br/>
**dockerfile** = Das Dockerfile liegt immer im Startverzeichnis (context) des Services, deshalb wird nur der Name selbst angegeben.

## Spring Data Rest
Die bestehenden Microservices wurden um Spring Data Rest erweitert, weshalb den Services die entsprechenden Controller hinzugefügt wurden. Grundlage dazu waren die konzeptuell entwickelten Rest API Definitionen.

Im folgenden wird zunächst das REST Maturity Model und der HAL Browser erläutert, danach wird die Umsetzung von Spring Data Rest in den verschiedenen Projekten erklärt.

### REST Maturity Model
Leonard Richardson analysierte hundert verschiedene Webservice-Designs und unterteilte sie in vier Kategorien. Die Kategorien entschieden, wie sehr die Webservice-Designs REST-konform sind. Dieses Modell der Aufteilung von REST-Diensten zur Identifizierung ihres Reifegrads wird **Richardson Maturity Model** genannt.

Implementiert wird die Subdomäne "Ungewöhnliches Verhalten" nun nach REST Maturity Model Level 3. Um zu verstehen, welche Levels für uns relevant sind und warum, sind hier die Eigenschaften der Level 2 und 3 dargestellt.

#### Level 2 - HTTP verbs
Die Dienste der Stufe 2 enthalten zahlreiche URI-adressierbare Ressourcen und nutzen nur URIs und HTTP (nicht HATEOAS). Solche Dienste unterstützen mehrere der HTTP-Verben auf jeder exponierten Ressource - CRUD-Dienste. Hier kann der Zustand der Ressourcen, die typischerweise Geschäftseinheiten darstellen, über das Netzwerk manipuliert werden.

#### Level 3 - Hypermedia controls
Die dritte Stufe nutzt alle drei, d.h. URIs und HTTP und HATEOAS. Dies ist die ausgereifteste Stufe des Richardson-Modells, die eine leichte Auffindbarkeit fördert und es den Antworten mit HATEOAS leicht macht, selbsterklärend zu sein. Der Dienst führt die Verbraucher durch eine Reihe von Ressourcen und verursacht dadurch Übergänge des Anwendungszustands.

### HAL Browser
Zusätzlich wurde der HAL Browser eingebunden. HAL steht für (JSON) Hypertext Application Language. Es ist ein einfaches Format, das einen konsistenten und einfachen Weg zur Hyperlink-Funktion zwischen den Ressourcen in unserer API bietet. Die Einbindung von HAL in die REST-API macht es für den Benutzer viel besser zugänglich und ist im Wesentlichen selbstdokumentierend.
Das HAL-Modell beruht auf zwei einfachen Konzepten:
1. Ressourcen, die
* Links zu relevanten URIs
* eingebettete Ressourcen
* und Zustände
enthalten.

2. Links, die
* eine Ziel-URI
* eine Beziehung oder Relation zum Link
* und ein paar weitere optionale Eigenschaften, die bei depreciation, content negotiation usw. helfen,
enthalten.

Der HAL-Browser bietet eine In-Browser-GUI, um die REST-API zu durchlaufen. Eingebunden wird der HAL Browsers in den gradle Dependencies über: `implementation('org.springframework.data:spring-data-rest-hal-browser')`. Sobald die Dependency eingefügt wurde, konfiguriert Spring den Browser automatisch und stellt ihn über den Standard-Endpoint zur Verfügung.

Der HAL-Browser gliedert sich in zwei Teile - den Explorer und den Inspektor. Über ihn können neue Teile der API in Bezug auf den aktuellen Endpunkt erkunden werden. Er enthält eine Suchleiste sowie Textfelder, um benutzerdefinierte Auftragsköpfe und Eigenschaften des aktuellen Endpunkts anzuzeigen. </br> Der Inspektor auf der rechten Seite des Browsers enthält die Response Header und Response Body. Diese HAL-Daten stellen die Links und eingebetteten Ressourcen dar. Somit können einfache Anfragen über den HAL-Explorer an die REST-API gesendet werden. Man bekommt den Payload direkt als JSON-Objekt im Inspektor angezeigt und kann daraufhin die Werte überprüfen.

### Implementierung Spring Data Rest

Springt Data REST generiert automatisch alle HTTP-Methoden zur Umsetzung der CRUD Funktionalität auf Basis der vom Repository genutzten `models`. Wird also keine zusätzliche Logik wie zum Beispiel Zustandsübergänge via REST-API benötigt, können die automatisch generierten Methoden verwendet werden. Dabei ist es auch möglich direkt Beziehungen zwischen verschiedenen Repositories anzugeben. Dazu müssen die `model` Klassen wie im unteren Beispiel miteinander verknüpft werden, z.B. via "one to many"-Beziehung.

```java
@Entity
public class Anlaufstelle {
    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private long id;
    @OneToMany
    @JoinColumn(name = "anlaufstelle_id")
    private List<Mitarbeiter> mitarbeiter = new ArrayList<>();
}
@Entity
public class Mitarbeiter {
    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    public long id;
    @ManyToOne(cascade = CascadeType.ALL)
    @JoinColumn(name="anlaufstelle_id")
    private Anlaufstelle anlaufstelle;
}
```
Durch die Verknüpfung der Models können für jede Anlaufstelle unter `/anlaufstellen/1/mitarbeiter` die Mitarbeiter abgerufen werden.
`/mitarbeiter/{mid}/anlaufstelle` liefert die Anlaufstelle zu der ein Mitarbeiter gehört.

#### Projekt DVP
Der Service DVP bietet die Möglichkeit über die HTTP-Methode GET mit Filtern (Latitude, Longitude, Radius) alle DVPs zu erhalten, die sich im angegebenen Umkreis um die übergeben Position (GPS-Koordinaten) befinden.

##### Implementierung Filterung  
Für die Filterung werden die gespeicherten Koordinaten einer einzelnen DVP mit den übergebene Koordinaten verglichen. Hierfür wird die [Haversine-Formel](https://en.wikipedia.org/wiki/Haversine_formula) angewandt, mit welcher es möglich ist, den Abstand zwischen zwei Punkten einer Kugel im Hinblick auf ihre Längen- und Breitengrade zu bestimmen. Die Formel wird direkt in der Datenbankabfrage verwendet. Mittels Joins werden alle notwendigen Tabellen verknüpft, um über die gespeicherten Koordinaten der letzten X Minuten die DVP zu ermitteln.

#### Projekt Anlaufstellenservice

Der Anlaufstellenservice bietet REST Methoden an, um die bestehenden Anlaufstellen inklusive ihrer Mitarbeiter zu verwalten.
Da abseits der CRUD-Operationen keine weiteren REST-Methoden benötigt werden, reichen die automatisch Bereitgestellten aus.

#### Projekt UVEreignis
Die spezifizierten Methoden können durch die von Spring Data Rest autogenerierten Methoden abgedeckt werden.

##### Implementierung UVEreignis und DvpUve

Um die Ereignisse pro DVP eindeutig zuordnen zu können fand eine fachliche Aufteilung statt. Ein UVE enthält nun eine Liste der DVPs, die UV aufweisen. Für jeden DVP mit UV wird dann ein Event, das DvpUve, gesendet. Hierbei wurde anstatt `@OneToMany` die Annotation `@ElementCollection` verwendet, da es sich um eine  Sammlung von einfachen ValueObjects handelt und keine Sammlung von Entitäten. Das bedeutet auch, dass die Elemente vollständig im Besitz der Entität sind: sie werden geändert, wenn die Entität geändert wird, gelöscht, wenn die Entität gelöscht wird, usw. Sie können keinen eigenen Lebenszyklus haben. <br/>
UVEreignis/DvpUve mit Sprachnachricht.

```java
@Entity
@Setter
@Getter
public class UVEreignis {

    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private long id;

    @ElementCollection
    private List<DvpUve> dvpuves = new ArrayList<>();

    @Embedded
    private Sprachnachricht sprachnachricht;
}
@Setter
@Getter
@Embeddable
public class DvpUve implements EventSource {
    @Embedded
    private DVPerson dvPerson;

    @Embedded
    private Sprachnachricht sprachnachricht;
}
@Embeddable
@Setter
@Getter
public class Sprachnachricht {

    private byte[] sprachnachricht;
}
```
**Fachliches Problem - Redundanz Sprachnachricht:**
Momentan wird die Sprachnachricht im UVE und im DVP_UVE gespeichert, da das DVP_UVE die Nachricht enthalten muss, damit diese im Event mitverschickt werden kann. Das ist wichtig für die zu benachrichtigenden Bezugspersonen. Somit wird die Sprachnachricht redundant gehalten. Es gibt auch keine Möglichkeit, die Sprachnachricht nur im DVP_UVE zu speichern, da die Sprachnachricht dann nicht vorhanden wäre, wenn noch kein DVP_UVE existiert. Denn das UVE wird erzeugt sobald die MAS den UVE-Button drückt. Zu diesem Zeitpunkt sind noch keine DVPs ausgewählt, also noch keine DVP_UVEs erstellt, in welchem die Sprachnachricht gespeichert werden könnte. Es müsste also immer vorausgesetzt werden, dass vor dem Aufnehmen der Sprachnachricht die DVPs ausgewählt würden. Dies würde einen zusätzlich "Klick" erfordern und somit Zeit und Geduld kosten. Die Nutzererfahrung wäre also negativ beeinträchtigt. 

##### Implementierung des REST-Controllers
TBD: Selina?

## Implementierung Aggregates
Für jedes Aggregate (Anlaufstelle, DVP und UV-Ereignis) wurde mittels [Spring Initializr](https://start.spring.io) ein Gradle Projekt mit Java und Spring Boot angelegt (Abhängigkeiten: H2, JPA, Web). Als Datenbankmanagementsystem wird die H2 Database Engine verwendet. Das Datenmodell wird mit JPA (Java Persistence API) erstellt, indem Klassen und Beziehungen (also nach MVC die Models) auf ein Datenmodell überführt werden.
Neben den Models beinhalten die Projekte die entsprechenden Repositories sowie Tests.

Zur Implementierung wurde noch die Java-Bibliothek Lombok eingebunden. Diese ermöglicht es über Annotationen Code einzusparen. Zum Beispiel werden über die Annotation @Setter überhalb der Klassendeklaration für alle nicht statischen Variablen automatisch Setter-Methoden erzeugt. So muss man als Entwickler nicht nur weniger Code schreiben, sondern die Klasse bleibt auch besser lesbar.   

### Microservice DVP
Der Microservice DVP speichert die letzten Positionen sowie TrackerId und BildUrl von den demenziell Veränderten. Die Positionen der DVPs erhält der Service über Events von der Subdomäne "Draußen-Ortung". Jede Positionsänderung wird von der Subdomäne Draußen-Ortung per Event verschickt.
Die restlichen Informationen über die DVP erhält der Service über Events von der Subdomäne "DVP". Für jede Änderung an den Stammdaten des DVPs verschickt die Subdomäne DVP ein entsprechendes Event mit den notwendigen Informationen.
DVPs in einem Radius (in km) um eine bestimmte Position (Latitude, Longitude) können abgefragt werden.

#### Models:
* Aufenthaltsort (@Entity)
* DVP (@Entity)
* Position (@Embeddable)

#### Repositories:
* AufenthaltsorteRepository (@Repository): erbt von CrudRepository<Aufenthaltsort, Long>
* DvpRepository (@Repository): erbt von CrudRepository<DVP, Long>
* CustomDvpRepository (Interface): wird implementiert von CustomDvpRepositoryImpl (@Repository)

### Microservice Anlaufstellen
Der Micorserice Anlaufstellen bietet die Möglichkeit Anlaufstellen mit ihren Mitarbeitern zu pflegen.

#### Models:
* Adresse (@Embeddable)
* Anlaufstelle (@Entity)
* Mitarbeiter (@Entity)
* Position (@Embeddable)
* Postleitzahl (@Embeddable)

#### Repositories:
* AnlaufstelleRepository (@Repository): erbt von CrudRepository<Anlaufstelle, Long>
* MitarbeiterRepository (@Repository): erbt von CrudRepository<Mitarbeiter, Long>

### Microservice UvEreignis
Der Micorserice erlaubt es Mitarbeitern von Anlaufstellen ungewöhnliches Verhalten von demenziell Veränderten zu melden. Per Event wird die Subdomäne "Behebung einer Notlage" über das ungewöhnliche Verhalten informiert. Diese sind dann dafür zuständig die Notlage zu beheben, indem die Bezugsperson der DVP mit dem ungewöhnlichen Verhalten benachrichtigt wird.

#### Models:
* Dankenachricht (@Embeddable)
* DVPerson (@Embeddable)
* DvpUve (@Embeddable)
* Position (@Embeddable)
* Sprachnachricht (@Embeddable)
* Status (Enum)
* UVEreignis (@Entity)

#### Repositories:
* UVEreignisRepository (@Repository): erbt von CrudRepository<UVEreignis, Long>
