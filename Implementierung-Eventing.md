Die bestehenden Microservices wurden um Eventing erweitert. Dafür kommt Apache Kafka zum Einsatz. Grundlage dazu waren die konzeptuell entwickelten Event Definitionen, die zuvor mit den dazugehörigen Subdomänen abgesprochen wurden.

## Apache Kafka
Kafka stellt den Message Broker zwischen den einzelnen Microservices dar. Alle Services veröffentlichen dort ihre Daten (Producer) und abonnieren die für sie relevanten Topics, um neue Daten von anderen Services zu erhalten.  Jeder Service sammelt die Daten, die er für die Bearbeitung von Anfragen benötigt (Consumer), um diese nicht erst bei den anderen Microservices anfragen zu müssen. Für unsere Subdomäne ist z.B. wichtig, welche DVPs es gibt und welche TrackerID diesen zugeordnet sind. Sollte eine neue DVP angelegt werden, wird unser Microservice darüber informiert und wir können unsere DVP-Liste um den neuen Eintrag erweitern.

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

Damit Nachrichten konsumiert werden können, muss zunächst eine ConsumerFactory und eine KafkaListenerContainerFactory konfiguriert werden.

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

Der Consumer wird mit der ```@KafkaListener```-Annotation konfiguriert. Dabei wird mittels ```topics``` angegeben, von welchen Topic der Consumer die Nachrichten liest.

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

Der Consumer soll nicht nur einen String als Message erhalten, sondern ein benutzerdefiniertes Java-Object.</br> Dazu muss ein entsprechender Deserializer in der ConsumerFactory konfiguriert werden.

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

*1. Producer Configuration*

Damit Nachrichten verschickt werden können, muss genau wie bei den Consumern eine Konfigurationsklasse erstellt werden, in welcher sämtliche Konfiguration vorgenommen wird. Hier wird unter anderem definiert, unter welcher URL der Kafka Broker zu erreichen ist.

Die Konfigurationsklasse muss dabei mit der ```@Configuration```-Annotation gekennzeichnet werden.

Beispiel: Konfiguration des DvpUve-Producers
```
@Configuration
public class KafkaProducerConfiguration {

    private final String servers;

    public KafkaProducerConfiguration(@Value("${eventing.brokers}") final String servers) {
        this.servers = servers;
    }

    @Bean
    public KafkaTemplate<String, String> kafkaTemplate() {
        return new KafkaTemplate<>(producerFactory());
    }

    private ProducerFactory<String, String> producerFactory() {
        return new DefaultKafkaProducerFactory<>(producerConfigs());
    }

    private Map<String, Object> producerConfigs() {
        final Map<String, Object> props = new HashMap<>();

        props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, servers);
        props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        props.put(ProducerConfig.REQUEST_TIMEOUT_MS_CONFIG, 500);
        props.put(ProducerConfig.RETRIES_CONFIG, 2);

        return props;
    }
}
```

*2. Event Model*

Um ein Event verschicken zu können, muss ein Model existieren, welches Meta-Informationen zu diesem Event enthält. Dazu gehören beispielsweise die Version und ein Identifier.

Beispiel: DvpUveEvent
```
public class DvpUveEvent implements DomainEvent {

    public DvpUveEvent(DvpUve dvpUve)
    {
        this.id = UUID.randomUUID();
        this.dvpUve = dvpUve;
        this.instant = Instant.now();
    }

    final UUID id;
    final DvpUve dvpUve;
    final Instant instant;

    public String getId() {
        return id.toString();
    }

    public String getKey() {
        return dvpUve.getId();
    }

    public Long getVersion() {
        return 0L;
    }

    public ZonedDateTime getTime() {
        return instant.atZone(ZoneId.systemDefault());
    }

    public byte[] getPayload(ObjectMapper objectMapper) throws JsonProcessingException {
        return objectMapper.writeValueAsBytes(dvpUve);
    }

    public Class<?> getEntityType() {
        return dvpUve.getClass();
    }

    public String getType()
    {
        return "dvpuve";
    }
}
```

*3. Kafka-Gateway*

Um ein Event nun schlussendlich verschicken zu können, muss eine Komponente namens KafkaGateway das zu verschickende Event serialisieren und über den Kafka Broker verteilen.

Das KafkaGateway stellt also den letzten Schritt dar, welcher nötig ist, um ein Event zu verschicken:

```
@Component
public class KafkaGateway {
    private static final Logger LOGGER = LoggerFactory.getLogger(KafkaGateway.class);

    private final KafkaTemplate<String, String> kafkaTemplate;
    private final ObjectMapper objectMapper;
    private final String topic;

    @Autowired
    public KafkaGateway(final KafkaTemplate<String, String> kafkaTemplate, final ObjectMapper objectMapper,
        @Value("${eventing.topic}") final String topic) {
        this.kafkaTemplate = kafkaTemplate;
        this.objectMapper = objectMapper;
        this.topic = topic;
    }

    public ListenableFuture<SendResult<String, String>> publish(final DomainEvent event) {
        LOGGER.info("publishing event {} to topic {}", event.getId(), topic);
        return kafkaTemplate.send(topic, event.getKey(), toEventMessage(event));
    }

    private String toEventMessage(final DomainEvent event) {
        try {
            final Map<String, Object> message = new HashMap<String, Object>();
            message.put("id", event.getId());
            message.put("key", event.getKey());
            message.put("time", event.getTime());
            message.put("type", event.getType());
            message.put("version", event.getVersion());
            message.put("payload", objectMapper.readValue(event.getPayload(objectMapper), event.getEntityType()));
            return objectMapper.writeValueAsString(message);
        } catch (final JsonProcessingException e) {
            LOGGER.error("Could not serialize event with id {}", event.getId(), e);
            return "";
        } catch (IOException e) {
            LOGGER.error("Could not read payload for event with id {}", event.getId(), e);
            return "";
        }
    }
}
```
