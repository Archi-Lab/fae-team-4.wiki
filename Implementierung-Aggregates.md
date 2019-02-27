Für jedes Aggregate (Anlaufstelle, DVP und UV-Ereignis) wurde mittels [Spring Initializr](https://start.spring.io) ein Gradle Projekt mit Java und Spring Boot angelegt (Abhängigkeiten: H2, JPA, Web). Als Datenbankmanagementsystem wird die H2 Database Engine verwendet. Diese wurde schlussendlich durch eine Postgress Datenbank ausgetauscht (siehe [Postgres Datenbank](https://github.com/Archi-Lab/fae-team-4/wiki/Postgres-Datenbank)). Das Datenmodell wird mit JPA (Java Persistence API) erstellt, indem Klassen und Beziehungen (also nach MVC die Models) auf ein Datenmodell überführt werden.
Neben den Models beinhalten die Projekte die entsprechenden Repositories sowie Tests.

Zur Implementierung wurde noch die Java-Bibliothek Lombok eingebunden. Diese ermöglicht es über Annotationen Code einzusparen. Zum Beispiel werden über die Annotation @Setter überhalb der Klassendeklaration für alle nicht statischen Variablen automatisch Setter-Methoden erzeugt. So muss man als Entwickler nicht nur weniger Code schreiben, sondern die Klasse bleibt auch besser lesbar.   

## Microservice DVP
Der Microservice DVP speichert die letzten Positionen sowie TrackerId und BildUrl von den demenziell Veränderten.

Die Positionen der DVPs erhält der Service über Events von der Subdomäne "Draußen-Ortung". Jede Positionsänderung wird von der Subdomäne Draußen-Ortung per Event verschickt.

Die restlichen Informationen über die DVP erhält der Service über Events von der Subdomäne "DVP". Für jede Änderung an den Stammdaten des DVPs verschickt die Subdomäne DVP ein entsprechendes Event mit den notwendigen Informationen.

DVPs in einem Radius (in km) um eine bestimmte Position (Latitude, Longitude) können abgefragt werden.

### Models:
* DVP (@Entity)
* Bild (@Embeddable)
* Aufenthaltsort (@Entity)
* Position (@Embeddable)
  * Latitude (@Embeddable)
  * Longitude (@Embeddable)
  * Altitude (@Embeddable)

### Repositories:
* AufenthaltsorteRepository (@Repository): erbt von CrudRepository<Aufenthaltsort, Long>
* DvpRepository (@Repository): erbt von CrudRepository<DVP, Long>
* CustomDvpRepository (Interface): wird implementiert von CustomDvpRepositoryImpl (@Repository)

## Microservice Anlaufstellen
Der Micorserice Anlaufstellen bietet die Möglichkeit Anlaufstellen mit ihren Mitarbeitern zu pflegen.

### Models:
* Anlaufstelle (@Entity)
  * AnlaufstellenName (@Embeddable)
* Mitarbeiter (@Entity)
  * Vorname (@Embeddable)
  * Nachname (@Embeddable)
* Adresse (@Embeddable)
  * Hausnummer (@Embeddable)
  * Straße (@Embeddable)
  * Postleitzahl (@Embeddable)
  * Stadt (@Embeddable)
  * Position (@Embeddable)
    * Latitude (@Embeddable)
    * Longitude (@Embeddable)
 

### Repositories:
* AnlaufstelleRepository (@Repository): erbt von CrudRepository<Anlaufstelle, Long>
* MitarbeiterRepository (@Repository): erbt von CrudRepository<Mitarbeiter, Long>

## Microservice UvEreignis
Der Micorserice erlaubt es Mitarbeitern von Anlaufstellen ungewöhnliches Verhalten von demenziell Veränderten zu melden. Per Event wird die Subdomäne "Behebung einer Notlage" über das ungewöhnliche Verhalten informiert. Diese sind dann dafür zuständig, die Notlage zu beheben, indem die Bezugsperson der DVP über das ungewöhnliche Verhalten benachrichtigt wird.

### Models:
* UVEreignis (@Entity)
* DvpUve (@Embeddable)
* Status (Enum)
* Dankenachricht (@Embeddable)
* Sprachnachricht (@Embeddable)
* DVPerson (@Embeddable)
* Bild (@Embeddable)
* Position (@Embeddable)
  * Latitude (@Embeddable)
  * Longitude (@Embeddable)


### Repositories:
* UVEreignisRepository (@Repository): erbt von CrudRepository<UVEreignis, Long>
