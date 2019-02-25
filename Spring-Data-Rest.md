Die bestehenden Microservices wurden um Spring Data Rest erweitert, weshalb den Services die entsprechenden Controller hinzugefügt wurden. Grundlage dazu waren die konzeptuell entwickelten Rest API Definitionen.

Im folgenden wird zunächst das REST Maturity Model (RMM) und der HAL Browser erläutert, danach wird die Umsetzung von Spring Data Rest in den verschiedenen Projekten erklärt.

## REST Maturity Model
Leonard Richardson analysierte hundert verschiedene Webservice-Designs und unterteilte sie in vier Kategorien. Die Kategorien entschieden, wie sehr die Webservice-Designs REST-konform sind. Dieses Modell der Aufteilung von REST-Diensten zur Identifizierung ihres Reifegrads wird **Richardson Maturity Model** genannt.

Implementiert wird die Subdomäne "Ungewöhnliches Verhalten" nach REST Maturity Model Level 2. Die dritte Stufe (HATEOAS) bietet den Vorteil eine flexiblere Implementation zu ermöglichen, setzt dafür jedoch auch eine komplexere Integration der API voraus. Da unsere Schnittstellen lediglich von der eigenen Subdomäne verwendet werden und daher mögliche Änderungen schnell und unkompliziert auch in den Client übertragen werden können, ist die Nutzung von RMM Level 2 für uns ausreichend, sodass wir auf eine Integration nach Level 3 verzichten.

Im nachfolgenden werden die einzelnen Levels des Maturity Models kurz vorgestellt.

### Level 0 - Using HTTP 1.1
Level 0 des REST Maturity Models beschreibt, dass das HTTP-Protokoll als Transport-System für Remote-Interaktionen nutzt. Es existiert nur ein einziger Endpunkte für alle Aktionen. Die Anfragen haben entsprechend unterschiedlichen Payload.

Beispiel:
```
CREATE : POST /api/user
READ :   POST /api/user
UPDATE : POST /api/user
DELETE : POST /api/user
```

### Level 1 - Resources
Der erste Schritt im REST Maturity Model ist die Verwendung von Ressourcen. Es existieren verschiedene Endpunkte für verschiedene Anfragen/Interaktionen. Jede Ressource besitzt weiterhin keinen Status (ist also _Stateless_).  

Beispiel:
```
CREATE : POST /api/users/create
READ   : GET /api/users, GET /api/user/read
UPDATE : POST /api/users/update
DELETE : POST /api/users/delete
````

### Level 2 - HTTP verbs
Die Dienste der Stufe 2 enthalten zahlreiche URI-adressierbare Ressourcen und nutzen nur URIs und HTTP (nicht HATEOAS). Solche Dienste unterstützen mehrere der HTTP-Verben auf jeder exponierten Ressource - CRUD-Dienste. Hier kann der Zustand der Ressourcen, die typischerweise Geschäftseinheiten darstellen, über das Netzwerk manipuliert werden.  

Beispiel Anfragen:
```
CREATE : PUT /api/users
READ   : GET /api/users/42
UPDATE : POST /api/users/42
DELETE : DEL /api/users/42
```

Beispiel Antworten:
```
GET /api/users
{
  "users": [
    {
      "id": 42,
      "name": "Max Mustermann"
    },
    {
      "id": 43,
      "name": "Peter Müller"
    }
  ]
}
```

### Level 3 - Hypermedia controls
Die dritte Stufe nutzt alle drei, d.h. URIs und HTTP und HATEOAS. Dieses Level bietet eine leichte Auffindbarkeit fördert und es den Antworten mit HATEOAS leicht macht, selbsterklärend zu sein. Der Dienst führt die Verbraucher durch eine Reihe von Ressourcen und verursacht dadurch Übergänge des Anwendungszustands. Antworten enthalten also die direkten Links zu den entsprechenden Ressourcen, was eine Implementation der API sehr viel flexibler macht. Der Client muss nicht spezifische Ressourcen implementieren, sondern muss lediglich die Ressourcen bzw. deren übergebene Verweise analysieren und diesen folgen um die entsprechende Ressource aufzurufen oder zu manipulieren. Änderungen an der API müssen bei einer strikten Implementation von RMM Level 3 nur an der Schnittstelle selbst - nicht jedoch am Client - durchgeführt werden.

Beispiel Anfragen:
```
CREATE : PUT /api/users
READ   : GET /api/users/42
UPDATE : POST /api/users/42
DELETE : DEL /api/users/42
```

Beispiel Antworten:
```
GET /api/users
{
  "_embedded" : {
    "users": [
      {
        "id": 42,
        "name": "Max Mustermann",
        "_links" : {
          "self" : { "href" : "http://example.com/api/users/42" },
          "user" : { "href" : "http://example.com/api/users/42" }
        }
      },
      {
        "id": 43,
        "name": "Peter Müller",
        "_links" : {
          "self" : { "href" : "http://example.com/api/users/43" },
          "user" : { "href" : "http://example.com/api/users/43" }
        }
      }
    ]
  }
}
```

## HAL Browser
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

## Implementierung Spring Data Rest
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

### Projekt DVP
Der Service DVP bietet die Möglichkeit über die HTTP-Methode GET mit Filtern (Latitude, Longitude, Radius) alle DVPs zu erhalten, die sich im angegebenen Umkreis um die übergeben Position (GPS-Koordinaten) befinden.

#### Implementierung Filterung  
Für die Filterung werden die gespeicherten Koordinaten einer einzelnen DVP mit den übergebene Koordinaten verglichen. Hierfür wird die [Haversine-Formel](https://en.wikipedia.org/wiki/Haversine_formula) angewandt, mit welcher es möglich ist, den Abstand zwischen zwei Punkten einer Kugel im Hinblick auf ihre Längen- und Breitengrade zu bestimmen. Die Formel wird direkt in der Datenbankabfrage verwendet. Mittels Joins werden alle notwendigen Tabellen verknüpft, um über die gespeicherten Koordinaten der letzten X Minuten die DVP zu ermitteln.

### Projekt Anlaufstellenservice

Der Anlaufstellenservice bietet REST Methoden an, um die bestehenden Anlaufstellen inklusive ihrer Mitarbeiter zu verwalten.
Da abseits der CRUD-Operationen keine weiteren REST-Methoden benötigt werden, reichen die automatisch Bereitgestellten aus.

### Projekt UVEreignis
Die spezifizierten Methoden können durch die von Spring Data Rest autogenerierten Methoden abgedeckt werden.

#### Implementierung UVEreignis und DvpUve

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
**&rarr;Lösung** Um eine gute Usabilty zu gewährleisten (wichtig, weil MAS möglichst schnell und einfach ein UV melden soll), ist die Entscheidung darauf gefallen die Sprachnachricht lokal auf dem Gerät zu speichern bis die MAS das UVE letztendlich absendet. So wird die SN dann in jedem DvpUve gespeichert und im Event mitgesendet, sodass die BP diese anhören kann.

#### Implementierung des REST-Controllers
Einige Methoden, welche dazu dienen UV-Ereignisse anzulegen und zu bearbeiten, werden automatisch von dem Spring-Framework erzeugt. Dies geschieht über die Annotation @RepositoryRestController:
```java
@RepositoryRestController
public class UVEreignisController {
    private final UVEreignisRepository uvEreignisRepository;
	...
}
```
Nachdem ein UV-Ereignis über den Prozess der Meldung eines ungewöhnlichen Verhaltens erstellt wurde, muss dieses über eine Message-Queue zu anderen Subdomänen geladen. Um diesen Prozess anzustoßen, wurde eine Methode implementiert, welche das UV-Ereignis über einen Service verschickt:
```java
@RepositoryRestController
public class UVEreignisController {

    private static final Logger LOGGER = LoggerFactory.getLogger(UVEreignisController.class);
    private final UVEreignisRepository uvEreignisRepository;

    @Autowired
    private final DvpUvePublisher dvpUvePublisher;


    @Autowired
    public UVEreignisController(UVEreignisRepository uvEreignisRepository, DvpUvePublisher dvpUvePublisher){
        this.uvEreignisRepository = uvEreignisRepository;
        this.dvpUvePublisher = dvpUvePublisher;
    }

    @PutMapping("/uvereignisse/{id}/senden")
    ResponseEntity<?> setUVEreignisSenden(@PathVariable Long id) {

        final Optional<UVEreignis> optUVEreignis = this.uvEreignisRepository.findById(id);

        if(optUVEreignis.isPresent())
        {
            UVEreignis uvEreignis = optUVEreignis.get();

            if(uvEreignis.getStatus() == Status.ERSTELLT)
            {
                Resource<UVEreignis> resource = new Resource<>(uvEreignis);
                resource.add(linkTo(methodOn(UVEreignisController.class).setUVEreignisSenden(id)).withSelfRel());
                dvpUvePublisher.sendeUVEreignis(uvEreignis);
                return ResponseEntity.ok(resource);
            }
            LOGGER.info("UVEreignis wurde schon versendet.");
            return new ResponseEntity<>(HttpStatus.CONFLICT);
        } else {
            LOGGER.info("UVEreignis<+"+ id+"> wurde nicht gefunden");
            return new ResponseEntity<>(HttpStatus.NOT_FOUND);
        }
    }
}
```
