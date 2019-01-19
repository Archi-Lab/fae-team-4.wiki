## Resilience

Die größte Belastung für Software sind Veränderungen. Fehler sind dabei unvermeindlich.

Beim Resilience Engineering wird versucht bestmöglich zu scheitern, d.h. mit so wenigen Auswirkungen für das aktive System wie möglich.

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
-> Schlüssel zum Gewährleisten der Belastbarkeit
* continous delivery pipeline aufsetzen
* Monitoring, Logging und Tracing
* Testen: Unit tests, integration tests, functional tests, performance test
* alles im Code einschließen (auch infrastructure und continous delivery pipelines)

#### Möglichkeiten Fehler zu behandeln
* Skalierung von Services
* feature toggle
* circuit breaker
* Isolation: Entkopplung von Services
* Caching
* ...

#### Auf Fehler vorbereitet
* Backups regelmäßig duchführen und testen
* preproduction environment einführen
<br/> -> muss so nah am Produktionssystem sein, wie möglich
* so viel wie möglich automatisieren
* Versionierung von application docker images

## Observability

Es ist sehr wichtig zu wissen, was in seiner Anwendung passiert. Wenn ein Fehler aufgetreten ist, ist es zu spät, um in die Log Dateien zu schauen.
<br/> Deswegen: Monitoring und Logging frühzeitig in sein System integrieren

Möglichkeiten der Überwachung:
* Logging
  * Logging von Errors, Events, etc.
  * Namenskonventionen verwenden
  * Log Daten auf einem zentralen Dashboard sichtbar machen (z.B. auf einem Monitor im Teamraum)
  * Tools: ELK stack, Splunk, ...
* Monitoring
  * basic Monitoring: überprüfen, ob die Anwendung "is up and running"
  * System-, Anwendungs- und Datenbankmetriken definieren
  * Daten auf einem zentralen Dashboard sichtbar machen
* APM and Tracing
  * ...

## Disaster recovery strategies
