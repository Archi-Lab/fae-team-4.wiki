# Eventing mit Apache Kafka/Transactions Between Microservices - Sebastian Gauder


* Eventing ist eine Lösung um asynchron zwischen Services zu kommunizieren
* Nötig, weil synchrone Kommunikation nicht resilient bei Teilausfällen ist und
  durch Kettenbildung unperformant werden kann
* "Having data is better than fetching data"
  * Zuverlässigkeit und Geschwindigkeit erhöhen, indem benötigte Daten lokal
    gehalten werden

**Mögliche Mitigations für fehlende Ausfallsicherheit**
* Retries
* sinnvoll gewählte Timeouts (sehr kurze Intervalle)
* Fallbacks, wenn der Timeout eintritt
* Circuit Breaker, der durch Monitoring o.Ä. Ausfälle frühzeitig mitbekommt und diese temporär als inaktiv markiert

**Kettenbildung**
* Parallelisierung der Dienste, horizontale Struktur
* Caches

## Eventing bei REWE digital

* Eventing wird genutzt, um die Datenhaltung von Services in anderen Services zu replizieren.
  * Im Bereich der Microservices sind Datenredundanzen in Ordnung oder sogar erwünscht.
  * Bei der Replikation können die Ziele die Daten auswählen, die für sie relevant sind. Es muss nicht das gesamte Objekt repliziert werden.
* Ein Event stellt immer ein Fakt aus der Vergangenheit dar.
* Darstellungsform frei wählbar: REWE nutzt JSON
* Payload eines Events ist eine komplette Entity

* Eventstorming (analog zum Brainstorming) als Stategie bei der Entwicklung 

## Regeln für das Eventing

1) Events müssen self-contained sein:
  * jedes Event stellt allein einen konsistenten Zustand dar
  * Transaktionale Vollständigkeit
  * teilweise umdenken beim Event-Design erforderlich, um transaktionale Vollständigkeit zu gewährleisten (Zip-Code Beispiel?)
2) only publish facts
  * Reihenfolge einhalten: Es passiert etwas, speichern, publishen
3) Events sind immer mit einer root entity assoziiert.
  * Events enthalten die vollständige Aggregate 
  * Hilft bei Log Compaction

## Gründe gegen Eventing

* Events können nur GET Operationen ersetzen -> Events sind keine Commands
* Client Kommunikation kann nicht mit Events stattfinden (haben keinen Zugriff auf die Kanäle)
* Zeitkritische Operationen können Konsistenzprobleme verursachen, z.B. UIs für Kaufabwicklung

## Events als Teil der API

### Apache Kafka
* Opensource Stream-Processor
* sehr performant, kurze Latenzen
* 4 APIs:
  * Producer 
  * Consumer
  * Stream
  * Connect (Speziell zur DB Replikation)
* REWE nutzt Producer & Consumer, da Connect noch nicht fertig entwickelt war

### Topics

* Domänen-Events werden bei Kafka über Topics bereitgestellt
* Topics bestehen aus Partitionen
* Gleiche Keys auf gleicher Partition
* Innerhalb der Partition ist die Reihenfolge garantiert, aber nicht innerhalb
  des Topics

### Consumer Groups
* Consumer bilden Consumer Groups
* ZooKeeper teilt jeder Group gleich viele Partitionen zu.
* ZooKeeper verteilt bei Ausfällen um.
* Consumer Groups können on the fly und automatisch neu organisiert werden.
* Replication factors, mehrere Broker und Partitionen erhöhen die
  Ausfallsicherheit
* Log Compaction: Nur der aktuellste Eintrag einer Entity wird behalten. =>
  weniger Speicherbedarf und schnelles Neulesen


### Producer
* Jeder Service mit einer Resource veröffentlicht dessen Entities auf einem
  Topic
* Nur ein Kontext erzeugt Topics
* Producer müssen alle Entities republishen können
* Producer sorgt für eine korrekte Behandlung von Transaktionen

Drei Datenbanken, zwei Transaktionen:
* Entity Repo: Datenhaltung des Producers
* Event Repo: Speichert Entity solange bis es erfolgreich veröffentlicht wurde,
  danach Löschung
* Published Version Repo: Speichert die veröffentlichte Version

* Transaktion 1: Upsert in Entity und Event Repo
* Transaktion 2: Veröffentlichen, Löschen aus Event Repo, Speichern in
  Published Version Repo

### Consumer
* Können jedes Topic lesen und sollten konsumieren, was für sie relevant ist
* Wichtig: Idempotenz, Events können mehr als einmal konsumiert werden und
  sollen zum gleichen Zustand führen
* Consumer sollen zur Wiederherstellung das gesamte Topic neu einlesen können
* Datenbanken für Entities, Processed Events und ein Errorstore
  * Error Store hält unbekannte/nicht verarbeitbare Events
  * Wird der Fehler behoben oder das neue Event implementiert, kann der
    Errorstore nachträglich eingelesen werden. Nichts geht verloren.




## Sonstiges

* In einer Microservicelandschaft ist es in Ordnung und sinnvoll Code zu kopieren statt
  gemeinsam genutzte Libraries zu entwickeln, um die Unabhänigkeit zu erhöhen.
* [Git Repo mit Referenzimplementierung von REWE digital](http://git.io/vA2MY)
* [Kafka Tool](http://www.kafkatool.com/)

