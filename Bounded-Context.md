## Version 6
In vorherigen Versionen war der Tracker einer DVP, welcher dazu genutzt wird, eine DVP zu orten nicht im Bounded Context enthalten. Aus diesem Grund wurde dieser in Form eines Value Objects zu einer DVP hinzugefügt.

**Entities:**
* Anlaufstelle
* MAS
* UV-Ereignis
* DVP

**Value Objects:**
* DVP-UVE-Liste
* DVP-Position
* AS-Position
* DVP-Bild
* Sprachnachricht
* Danke-Nachricht
* Positionsliste
* Tracker

**Aggregates:** (_root_)
* _Anlaufstelle (AS)_ mit MAS, AS-Position
* _UV-Ereignis_ mit Sprachnachricht, Danke-Nachricht, DVP-UVE-Liste, DVP, DVP-Position, DVP-Bild
* _DVP_ mit Positionsliste

![Context Map](images/ContextMap_200219.png)

## Version 5
Bei den vorherigen Versionen wurde angenommen, dass ein UV-Ereignis 1..n DVPs beinhaltet und mitsamt diesen auch verschickt wird, da nicht immer eindeutig bestimmbar ist, welche DVP genau Hilfe benötigt. Schlussendlich soll für jede DVP, welche eventuell Hilfe benötigt, ein gesondertes Ereignis erstellt werden. Diese Ereignis wird "DVP-UVE" genannt und beinhaltet unter anderem die hilfsbedürftige DVP. Jedes UV-Ereignis enthält für jede potenziell hilfsbedürftige DVP ein DVP-UVE. Dieses kann im weiteren Verlauf wieder verworfen werden, wenn sich herausstellen sollte, dass eine DVP doch keine Hilfe benötigt. Infolgedessen wird ein DVP-UVE als Value Object betrachtet. Auch die Subdomäne "Behebung einer Notlage" erhält im Event kein UV-Ereignis, sondern ein DVP-UVE für jede hilfsbedürftige DVP. Zugleich enthält nun das DVP-UVE die benötigte Sprachnachricht, welche schlussendlich von der Subdomäne "Behebung einer Notlage" den Bezugspersonen zugestellt werden soll.

**Entities:**
* Anlaufstelle
* MAS
* UV-Ereignis
* DVP

**Value Objects:**
* DVP-UVE-Liste
* DVP-Position
* AS-Position
* DVP-Bild
* Sprachnachricht
* Danke-Nachricht
* Positionsliste

**Aggregates:** (_root_)
* _Anlaufstelle (AS)_ mit MAS, AS-Position
* _UV-Ereignis_ mit Sprachnachricht, Danke-Nachricht, DVP-UVE-Liste, DVP, DVP-Position, DVP-Bild
* _DVP_ mit Positionsliste

![Context Map](images/ContextMap_121218.png)

## Version 4
Bei den vorherigen Versionen wurde angenommen, dass die Subdomäne "Draußen-Ortung" die Positionen aller DVPs nachhält und diese dort angefragt werden können. Jedoch verteilt die Subdomäne die Positionen der DVPs in Form von Events. Das bedeutet, dass die "Draußen-Ortung" bei jeder Positionsänderung eines DVPs ein Event feuert.
Aus diesem Grund musste ein neues Aggregat "DVP" hinzugefügt werden. Aus diesem Aggregat wird ein Service resultieren, welcher die einkommenden Events verarbeitet und für jede DVP eine Positionsliste pflegt. Eine Positionsliste enthält dabei historisierte Positionsangaben einer DVP über einen Zeitraum, welcher einige Minuten umfasst. Historisierte Positionsangaben werden aus dem Grund benötigt, dass sich auffällig verhaltende DVPs wieder von einer Anlaufstelle wegbewegen könnten, bis eine MAS ein UV-Ereignis auslöst. Diese könnten ohne Historisieren nicht korrekt identifiziert werden. Auch die Funktionalität der Filterung anhand von Positionen wurde in diesen neuen Service integriert, sodass der bisher existierende Service "Hilfsbedürftige DVP herausfinden" irrelevant geworden ist.

**Entities:**
* Anlaufstelle
* MAS
* UV-Ereignis
* DVP

**Value Objects:**
* DVP-Liste
* DVP-Position
* AS-Position
* DVP-Bild
* Sprachnachricht
* Danke-Nachricht
* Positionsliste

**Aggregates:** (_root_)
* _Anlaufstelle (AS)_ mit MAS, AS-Position
* _UV-Ereignis_ mit Sprachnachricht, Danke-Nachricht, DVP-Liste, DVP-Position, DVP-Bild
* _DVP_ mit Positionsliste

![Context Map](images/ContextMap_111218.png)

## Version 3
Um technische Begriffe zu vermeiden, wird das UV-Event zum UV-Ereignis umbenannt.

Außerdem wurden die beiden identifizierten Aggregates, welche sich um die Aggregate-Roots „UV-Ereignis“ und „AS“ bilden, in der Abbildung kenntlich gemacht.

Zusätzlich wurde ein Service neu identifiziert. Der Filterprozess, welcher hilfsbedürftige Personen filtert, wird in den Service „Hilfsbedürftige DVP herausfinden“ ausgelagert. Die unterschiedlichen Zustände der DVP-Liste (potentiellen DVPs und hilfsbedürftigen DVPs) wurde in diesem Schritt aus der Abbildung entfernt und werden nun nur noch in Form einer DVP Liste im Zusammenspiel mit dem Service abgebildet. Die Differenzierung der Listen hilft zwar dabei, die fachlichen Vorgänge zu beschreiben, kann kann den Betrachter jedoch verwirren. Daher wird von der Unterscheidung abgesehen.

**Entities:**
* Anlaufstelle
* MAS
* UV-Ereignis

**Value Objects:**
* DVP-Liste
* DVP-Position
* AS-Position
* DVP-Bild
* Sprachnachricht
* Danke-Nachricht

**Aggregates:** (_root_)
* _Anlaufstelle (AS)_ mit MAS, AS-Position
* _UV-Event_ mit Sprachnachricht, Danke-Nachricht, DVP-Liste, DVP-Position, DVP-Bild

**Service:**
* Hilfsbedürftige DVP herausfinden

![Context Map](images/ContextMap_071118.png)

## Version 2
Das Event wurde von der Sprachnachricht getrennt und in „Ungewöhnliches Verhalten Event“ (UV-Event) umbenannt. Diese Trennung wurde dadurch begründet, dass beispielsweise Logging-Services zwar UV-Events, aber nicht unbedingt Sprachnachrichten loggen wollen.

Außerdem wurden zwei Aggregate identifiziert, welche sich um die Aggregate-Roots „UV-Ereignis“ und „AS“ bilden.
Zudem erhält auch die Anlaufstelle eine Position. Diese unterscheidet sich von der DVP Position zum Beispiel dadurch, dass diese keinen Zeitpunkt enthält.

Zusätzlich stellt die Abbildung nun auch die verschiedenen Zustände der DVP-Liste dar. Neben der DVP Liste ist nun auch die potentiellen DVP und hilfsbedürftigen DVP Liste abgebildet. Dadurch wird der fachliche Vorgang, welcher dafür verantwortlich ist, hilfsbedürftige demenziell Veränderte zu identifizieren, besser zu verdeutlichen. Bevor ein UV-Event erzeugt werden kann, wird zuerst eine Liste aller DVPs angefordert. Diese Liste wird unter Berücksichtigung der letzten Positionen der DVPs weiter eingeschränkt. Alle DVPs, die sich in der letzten Minute in der Nähe der Anlaufstelle befunden haben, werden als potentiell hilfsbedürftige DVPs eingestuft. Nun wird für jeden dieser DVPs ein Bild von der Subdomäne „DVP“ angefordert, sodass der Mitarbeiter an der Anlaufstelle diejenige Person auswählen kann, welche ein merkwürdig Verhalten aufweist. Je nach Auswahl zählen diese DVPs als hilfsbedürftig und werden in ein UV-Event integriert.

Schließlich ist über eine Farbgebung erkennbar, welches Geschäftsobjekt als Entity oder als Value Object dient. Da sämtliche Geschäftsobjekte, bis auf das UV-Event, die AS und MAS, nur zur Generierung des UV-Events genutzt werden, werden diese von der Subdomäne „Ungewöhnliches Verhalten“ als Value Objects gesehen.

**Entities:**
* Anlaufstelle
* MAS
* UV-Event

**Value Objects:**
* DVP-Liste
* potenzielle DVPs
* hilfsbedürftige DVPs
* DVP-Position
* AS-Position
* DVP-Bild
* Sprachnachricht
* Danke-Nachricht

**Aggregates:** (_root_)
* _Anlaufstelle (AS)_ mit MAS, AS-Position
* _UV-Event_ mit Sprachnachricht, Danke-Nachricht, DVP-Liste, potenzielle DVPs, hilfsbedürftige DVPs, DVP-Position, DVP-Bild

![Context Map](images/ContextMap_011118.png)

## Version 1
Mithilfe der Darstellung als „Bounded Context“ kann ein fachlicher Eindruck einer Subdomäne vermittelt werden. In der Darstellung finden sich Entities und Value Objects wieder, welche im fachlichen Zusammenhang eine Bedeutung haben.

Die Subdomäne „Ungewöhnliches Verhalten“ erlaubt es Mitarbeitern von Anlaufstellen ungewöhnliches Verhalten von dementiell Veränderten zu melden, sodass die dementsprechende Bezugspersonen im Anschluss benachrichtigt werden. Zusätzlich zur Meldung des ungewöhnlichen Verhaltens kann der Mitarbeiter eine Sprachnachricht aufnehmen. Der genaue Ablauf der Meldung kann [hier](https://github.com/Archi-Lab/fae-team-4/wiki#szenario) eingesehen werden.  

Insgesamt drei Überlappungen zu anderen Bounded Contexten wurden ermittelt. Die DVPs mit ihren Positionsdaten werden von der Subdomäne „Draußen-Ortung“ bezogen. Hier wird die Überlappung nach dem Customer/Supplier Prinzip geregelt. Der Bounded Context der Subdomäne „Draußen-Ortung“ stellt dabei den Supplier. Unsere Subdomäne stellt somit nur Anforderungen über Änderungen und Erweiterungen.

Wenn zusätzliche Daten bezüglich der DVP benötigt werden, kann die Subdomäne „DVP“ angefragt werden.

Nach Erstellung des UV-Events wird dieses an die Subdomäne „Behebung einer Notlage“ gesendet. Diese Subdomäne wird die Sprachnachricht der entsprechenden Bezugspersonen zustellen und anschließend deren Danke-Nachricht an unsere Subdomäne „Ungewöhnliches Verhalten“ zurücksenden. Auch hier wird die Überlappung nach dem Customer/Supplier Prinzip geregelt. Jedoch stellt diesmal der Bounded Context unserer Subdomäne "Ungewöhnliches Verhalten" den Supplier. Das bedeutet, dass unsere Subdomäne das Ownership über die Datenmodellierung hat.

**Entities:**
* Anlaufstelle
* MAS
* DVP
* Event (mit Sprachnachricht)
* Danke-Nachricht

**Value Object:**
* Position

![Context Map](images/ContextMap_261018.png)
