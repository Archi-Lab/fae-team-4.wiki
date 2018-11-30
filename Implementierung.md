# Implementierung des Konzepts

## Version 3: Erweiterung um Docker Container
-> TBD Florian und Jann 

## Version 2: Erweiterung um Spring Data Rest
Im zweiten Schritt wurden die Services um Spring Data Rest erweitert. Grundlage dazu waren die im Konzept entwickelten Rest API Definitionen. Zusätzlich wurde das Projekt "DVP" hinzugefügt, um die Historie der GPS-Positionen zu erstellen.

### Projekt DVP
Enthält einen eigenen Controller, um die beiden GET Methoden abzudecken. (GetAll und GetFilter) 
-> TBD Florian

**Implementierung Filterung**
-> TBD Franzi

### Projekt AS
Enthält die generierte API.
-> TBD Sebastian

### Projekt Ungewoenliches Verhalten
Die meisten in der spezifizierten Methoden können durch die von Spring Data Rest autogenerierten Methoden abgedeckt werden. Eventuell müssen diese im weiteren Verlauf noch überarbeitet werden.
-> TBD Selina

## Version 1: Implementierung Aggregates
In der ersten Version haben wir die Aggregates Anlaufstelle und Ungewoehnliches Verhalten mit den zugehörigen Models implementiert. Zusätzlich dazu kamen die entsprechenden Repositories und Tests.