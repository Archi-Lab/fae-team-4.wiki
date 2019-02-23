## Resilience

Die größte Belastung für Software sind Veränderungen. Fehler sind dabei unvermeindlich.

Beim Resilience Engineering wird versucht, bestmöglich zu scheitern, d.h. mit so wenigen Auswirkungen für das aktive System wie möglich.

## Failures, safety measures and good practices

### Fehler
* einfachste Definition: Ein Service ist down.
* Es gibt verschiedene Arten von Fehlern:
  * Netzwerkfehler
  * Datenbank ist ausgefallen oder überlastet
  * Legacy Systeme sind nicht mehr verfügbar.
  * Service-to-Service Kommunikation schlägt aufgrund einer Änderung fehl
  * ...

### Maßnahmen

#### first class citizens
-> Grundvoraussetzung für die Gewährleistung von Belastbarkeit
* continous delivery pipeline aufsetzen
* Monitoring, Logging und Tracing
* Testen: Unit tests, integration tests, functional tests, performance test
* alles im Code einschließen (auch infrastructure und continous delivery pipelines)

#### Methoden zur Steigerung der Resilience
* Skalierung von Services
* feature toggle
* circuit breaker
* Isolation: Entkopplung von Services
* Caching
* ...

#### Auf Fehler vorbereiten
* Backups regelmäßig duchführen und testen
* preproduction environment einführen
<br/> -> muss so nah am Produktionssystem sein, wie möglich
* so viel wie möglich automatisieren
* Versionierung von application docker images

## Observability

Es ist sehr wichtig zu wissen, was in seiner Anwendung passiert. Wenn ein Fehler aufgetreten ist, ist es zu spät, um in die Log Dateien zu schauen.
<br/> Deswegen: Monitoring und Logging frühzeitig in sein System integrieren

### Möglichkeiten der Überwachung:
* Logging
  * Logging von Errors, Events, etc.
  * Namenskonventionen verwenden
  * Log Daten auf einem zentralen Dashboard sichtbar machen (z.B. auf einem Monitor im Teamraum)
  * Tools: ELK Stack, Splunk, etc.
* Monitoring
  * Basic Monitoring: überprüfen, ob die Anwendung "is up and running"
  * System-, Anwendungs- und Datenbankmetriken definieren
    <br/> -> Achtung: Metriken beinhalten keine genauen Daten, da die Daten über einen längeren Zeitraum aggregiert werden.
  * Daten auf einem zentralen Dashboard sichtbar machen
* APM and Tracing
  * Ganzheitliche Betrachtung der Anwendungsleistung
  * Verfolgung der aus einem Request resultierenden Aktivität an eine Anwendung

**Aufmerksam machen auf kritische Zustände:** Alerting
  * Tools unterstützen Alerting auf verschiedenen Kanälen
    * Email
    * Slack
    * Telefon
    * ...
  * Wichtig: angemessene Bedingungen und Schwellenwerte definieren
  <br/> -> bei zu vielen unkritischen Miteilungen, besteht die Gefahr, dass die Wichtigen schließlich ignoriert werden

## Disaster recovery strategies

### 1. Informiert sein über Aktivsystem
* Monitoring
  * real-time Monitoring von Anwendungs- und Systemlogs
  * Metriken
  * zentrales Dashboard mit den interessantesten Ereignissen im Aktivsystem
    * Anzahl der 4xx Fehler
    * Anzahl der 500 Fehler
    * ...
* Alerting

### 2. Vorbereitet sein
Nach dem Motto "Stuff happens, deal with it", sollten Maßnahmen definiert sein, die ausgeführt werden, wenn es zu einem bestimmten Fehlerfall kommt.

Folgende Strategien sind möglich:
1. Rollback
   * zurück zu einer früheren Version, die fehlerfrei gewesen ist
   <br/> -> Idealerweise ist dies mit nur einem "Klick" umsetzbar
   * Möglichkeiten: Blue-Green Deployment, Kubernetes Deployment, custom automated Deployment
2. Forward Fix
   * Wie schnell ist der Weg bis zur Production
3. Eskalation
   * bei zum Beispiel einem Hacker-Angriff muss in dem disaster recovery plan genau festgehalten sein, welche Schritte nach einander durchgeführt werden müssen
   * = letzter Plan
