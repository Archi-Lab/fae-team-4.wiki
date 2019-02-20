# 8 things a developer sould know about microservices

## Wie groß ist ein Microservice?
Es ist nicht immer einfach, die Größe eines Microservices festzulegen. Wenn er zu groß wird, ähnelt er einem Monolithen. Dies bringt eine hohe time-to-market mit sich. Wird er zu feingranular, entsteht ein großer Kommunikationsoverhead aufgrund von zu vielen Microservices.

## Kommunikation zwischen Services
### Pull vor push bevorzugen
Pulling macht es für den Producer einfacher als Pushing, sich zu merken 
	- welcher Consumer neu ist
	- welcher Consumer welches Event konsumiert hat
	- welcher Consumer nicht verfügbar ist
	- welcher Consumer welches Feedback zurückgegeben hat
###Zerlegung von Event und Resource
Bei der Zerlegung von Event und Resource beinhaltet das Event eine id und Referenz zur Resource. Daraus resultieren folgende Vorteile:
	- Beim Verändern der Struktur der Resource ändert sich nicht die Form des Events, sodass diese zu jeder Zeit interpretiert werden können, auch wenn sich die Resource ändert.
	- Ein Status Attribut im Event kann unter anderem dazu genutzt werden, um zu entscheiden, ob die Resource neu gelesen werden muss oder nicht.
	- Wenn der Consumer offline war und alle verlorenen Events empfängt, kann er lediglich das neuste lesen. Somit wird Kommunikationsoverhead eingespart
###Pushing kann auch gerechtfertigt sein
	- bspw. Logging

## No Big Bang Releases
Inkrementale Releases sollten bevorzugt werden, sodass der Impact eines Releases sofort evaluiert werden kann.

## Choreography over Orchestration
### Orchestration
Eine Komponente kontrolliert alles und dadurch entsteht eine starke Abhängigkeit
### Choreography 
Die einzelnen Microservices sind unabhängig und lose gekoppelt. Besonders gut für asynchrone Kommunikation. Dazu kommt eine einfache Verständlichkeit. Dieses Konzept ist allerdings schwer zu testen und zu debuggen.
### Orchestration + Choreography 
Bei diesem Konzept wird eine Resource von einem Service verwaltet. Dieser verschickt Events bezüglich dieser Resourse. Andere Services konsumieren die Events dieser Resource.

## Microservice Templates
Viele Microservices benötigen die gleichen Komponenten, wie z.B. Logging, Monitoring, Persistence. Es kann sinnvoll sein ein Template für Microservices zu erstellen, das diese Komponenten bereits beinhaltet. Bei neuen Services muss, vereinfacht gesagt, nur noch das Modell, bzw. Business Logic eingesetzt werden.

## Security
Auch Microservices benötigen geheime Daten (Geheimnisse wie z.B. Zugrangsdaten). Diese sollten an einer zentralen Stelle verschlüsselt gespeichert werden. Dabei kann es sich um einen Container handeln. Alle Services können sich beim Start einmalig mit einem Token autentisieren und die benötigten Geheimnisse von diesem Container erfragen. Anschließend werden sie im Speicher des Services gehalten.

## Component Security
(Externe) Komponenten können verwendet werden, um das Rad nicht immer neu erfinden zu müssen. Dabei muss aber bedacht werden, das sich diese Komponenten nicht unter der eigenen Kontrolle befinden. Diese Komponenten sollte mit Vorsicht behandlet werden, denn sie werden mit den selben Rechten ausgeführt wie die eigene Anwendung. Zusätzlich sollte darauf geachtetet werden, diese auf einem aktuellen Stand zu halten.

## Consumer driven contracts
Consumer driven contracts sind high level Integration Tests, um die Auswirkungen von API Änderungen zu überprüfen. 
Wenn Service A von Service B abhängig ist, erstellt Team A Tests, um zu überprüfen ob Service B allen Anforderungen von A genügt. Team B kann nun die Tests von Team A immer ausführen und damit sicherstellen, das Änderungen keine negativen Folgen für Service A haben.

