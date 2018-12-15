# Sebastian Gauder - Eventing mit Apache Kafka/Transactions Between Microservices

[Git Repo mit Referenzimplementierung von REWE digital](git.io/vA2MY)

* Eventing ist eine Lösung um asynchron zwischen Services zu kommunizieren
* Nötig, weil synchrone Kommunikation nicht resilient bei Teilausfällen ist und
  durch Kettenbildung unperformant werden kann

Mögliche Mitigations für fehlende Ausfallsicherheit:
* Retries
* sinnvoll gewählte Timeouts (sehr kurze Intervalle)
* Fallbacks, wenn der Timeout eintritt
* Circuit Breaker der durch Monitoring o.Ä. Ausfälle frühzeitig mitbekommt und diese temporär als inaktiv markiert

Kettenbildung
* Parallelisierung der Dienste, horizontale Struktur
* Caches

## Eventing bei REWE digital

* Eventing wird genutzt um die Datenhaltung von Services in anderen Services zu replizieren.
  * Im Bereich der Microservices sind Datenredundanzen okay oder sogar erwünscht.
  * Bei der Replikation können die Ziele die Daten herauspicken, die für sie relevant sind und müssen nicht das gesamte Objekt replizieren.
* Ein Event stellt immer ein Fakt aus der Vergangenheit dar.
* Darstellungsform frei wählbar, REWE nutzt JSON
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

* Events können nur GET Operationen ersetzen
* Client Kommunikation kann nicht mit Events stattfinden (haben keinen Zugriff auf die Kanäle)
* Zeitkritische Operationen können Konsistenzprobleme verursachen, z.B. UIs für Kaufabwicklung

## Events als Teil der API

* Apache Kafka
* ...
* TODO* 
