Die bestehenden Microservices wurden um Eventing erweitert. Dafür kommt Apache Kafka zum Einsatz. Grundlage dazu waren die konzeptuell entwickelten Event Definitionen, die zuvor mit den dazugehörigen Subdomänen abgesprochen wurden.

## Apache Kafka
Kafka stellt den Message Broker zwischen den einzelnen Microservices dar. Alle Services veröffentlichen dort ihre Daten (Producer) und abonnieren die für sie relevanten Topics, um neue Daten von anderen Services zu erhalten.  Jeder Service sammelt alle Daten, die er für die Bearbeitung von Anfragen benötigt (Consumer), um diese nicht erst bei den anderen Microservices anfragen zu müssen. Für uns ist z.B. wichtig, welche DVPs es gibt und welche TrackerID diesen zugeordnet sind. Sollte eine neue DVP angelegt werden, wird unser Microservice darüber informiert und wir können unsere DVP-Liste um den neuen Eintrag erweitern.

## Implementierung Event-Consumer und -Producer

### Allgemein

Um Kafka in der Anwendung verwenden zu können, muss die spring-kafka Dependency in der build.gradle Datei hinzugefügt werden.

Auszug aus build.gradle:
```
dependencies {
  implementation('org.springframework.kafka:spring-kafka')
}
```
### Consumer
*1. Consumer Configuration*

Damit Nachrichten konsumiert werden können, müssen zunächst eine ConsumerFactory und eine KafkaListenerContainerFactory konfiguriert werden.

Die Konfigurationsklasse muss dabei mit der ```@EnableKafka```-Annotation gekennzeichnet werden.

Beispiel: Konfiguration des DVP-Consumers
```
@Configuration
@EnableKafka
public class DVPConsumerConfig extends KafkaConsumerConfig {

    @Bean
    @ConditionalOnMissingBean(name = "dvpConsumerContainerFactory")
    public ConsumerFactory<String, DvpEventMessage> dvpConsumerFactory() {
        return new DefaultKafkaConsumerFactory<>(
                getConsumerConfig(),
                new StringDeserializer(),
                new JsonDeserializer<>(DvpEventMessage.class)
        );
    }

    @Bean(name = "dvpConsumerContainerFactory")
    public ConcurrentKafkaListenerContainerFactory<String, DvpEventMessage> dvpConsumerContainerFactory() {
        ConcurrentKafkaListenerContainerFactory<String, DvpEventMessage> factory = new ConcurrentKafkaListenerContainerFactory<>();
        factory.setConsumerFactory(dvpConsumerFactory());
        return factory;
    }

}
```

Jeweils eine Bean der ConsumerFactory und der KafkaListenerContainerFactory müssen in der Spring bean factory zur Verfügung stehen.

*2. Consuming Messages*

Der Consumer wird mit der ```@KafkaListener```-Annotation konfiguriert. Dabei wird mit ```topics``` angegeben, von welchen Topic der Consumer die Nachrichten liest.

Beispiel: Consumer des DVP-Topics
```
@KafkaListener(topics = "${kafka.topics.dvp}", containerFactory = "dvpConsumerContainerFactory")
    public void receive(@Payload DvpEventMessage dvpDaten) {

        switch (dvpDaten.type) {
            case "dvp-created":
                ...
                break;

            case "dvp-updated":
                ...
                break;

            case "dvp-deleted":
                ...
                break;

            default:
                ...
                break;
        }
    }
```

Je nach Event-Typ wird auf die eingegangene Nachricht anders reagiert

*3. Custom Message Converters*

Der Consumer soll nicht nur einen String erhalten, sondern ein benutzerdefiniertes Java-Object.</br> Dazu muss ein entsprechender Deserializer in ConsumerFactory konfiguriert werden.

Beispiel: benutzerdefinierte DVP-Message
```
@JsonIgnoreProperties(ignoreUnknown = true)
public class DvpEventMessage {


    public UUID id;

    public String type;

    public Long version;

    public UUID key;

    public String time;

    public DvpPayload payload;
}
```

Diese Klasse wurde bei der Konfiguration (siehe 1. Consumer Configuration) sowohl bei der ConsumerFactory als auch bei der ConcurrentKafkaListenerContainerFactory angegeben. Zusätzlich wurde ein entsprechender  ```JsonDeserializer<>(DvpEventMessage.class)``` konfiguriert.

In der Consumer-Methode (siehe 2. Consuming Messages) wird ein Object dieser Klasse als Übergabeparameter erwartet.

### Producer

Nachdem ungewöhnliches Verhalten festgestellt und die Menge an hilfsbedürftigen DVPs ermittelt wurde, werden die individuellen DvpUves (Ungewöhnliches Verhalten bezogen auf eine DVP) in Events umgewandelt. Sowohl für die ID, als auch für den Key des Events wird dabei eine zufällige UUID erzeugt. Dies reicht aus, da ein DvpUve nur einmal erstellt wird und danach nicht mehr geupdated werden soll. Somit müssen also auch keine Events verschickt werden, nachdem CRUD Operationen auf einem DvpUve ausgeführt wurden. Schlussendlich werden diese DvpUveEvents unter dem Topic "dvpuve" über die Kafka Queue verteilt. Ein verschicktes Event weist folgende Struktur auf:

-> Todo Jann: Anpassen 
--> Text gehört unter Konzept Events
--> hier wirklich Implementierung beschreiben
