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
