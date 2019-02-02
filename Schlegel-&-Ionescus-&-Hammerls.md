# 8 things a developer sould know about microservices

## Wie groß ist ein Microservice?

## Kommunikation zwischen Services

## No Big Bang Releases

## Choreography over Orchestration
### Orchestration
Eine Komponente kontrolliert alles und dadurch entsteht eine starke Abhängigkeit
### Choreography 
Die einzelnen Microservices sind unabhängig und lose gekoppelt. Besonders gut für asynchrone Kommunikation

## Microservice Templates
Viele Microservices benötigen die gleichen Komponenten, wie z.B. Logging, Monitoring, Persistence. Es kann sinnvoll sein ein Template für Microservices zu erstellen, das diese Komponenten bereits beinhaltet. Bei neuen Services muss, vereinfacht gesagt, nur noch das Modell, bzw. Business Logic eingesetzt werden.

## Security
Auch Microservices benötigen geheime Daten (Geheimnisse wie z.B. Zugrangsdaten). Diese sollten an einer zentralen Stelle verschlüsselt gespeichert werden. Dabei kann es sich um einen Container handeln. Alle Services können sich beim Start einmalig mit einem Token autentisieren und die benötigten Geheimnisse von diesem Container erfragen. Anschließend werden sie im Speicher des Services gehalten.

## Component Security
(Externe) Komponenten können verwendet werden, um das Rad nicht immer neu erfinden zu müssen. Dabei muss aber bedacht werden, das sich diese Komponenten nicht unter der eigenen Kontrolle befinden. Diese Komponenten sollte mit Vorsicht behandlet werden, denn sie werden mit den selben Rechten ausgeführt wie die eigene Anwendung. Zusätzlich sollte darauf geachtetet werden, diese auf einem aktuellen Stand zu halten.

## Consumer driven contracts
Consumer driven contracts sind high level Integration Tests, um die Auswirkungen von API Änderungen zu überprüfen. 
Wenn Service A von Service B abhängig ist, erstellt Team A Tests, um zu überprüfen ob Service B allen Anforderungen von A genügt. Team B kann nun die Tests von Team A immer ausführen und damit sicherstellen, das Änderungen keine negativen Folgen für Service A haben.

