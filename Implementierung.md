# Implementierung des Konzepts

## Version 2
Im zweiten Schritt wurden die Services um Spring Data Rest erweitert. Grundlage dazu waren die im Konzept entwickelten Rest API definitionen. Zusätzlich wurde das Projekt "DVP" hinzugefügt, um die Historie der GPS-Positionen zu erstellen.

**Projekt DVP**: Enthällt einen eigenen Controller um die beiden GET Methoden abzudecken. (GetAll und GetFilter) 

**Projekt AS**: Kompiliert in dieser Version nicht. Benötigt Hilfe und Überarbeitung.

**Projekt Ungewoenliches Verhalte**n: Die meisten in der spezifizierten Methoden können durch die von Spring Data Rest autogenerierten Methoden abgedeckt werden. Eventuell müssen diese im weiteren noch überarbeitet werden.


## Version 1
In der ersten Version haben wir die Aggregates Anlaufstelle und UngewoehnlichesVerhalten mit den zugehörigen models implementiert. Zusätzlich dazu kamen die entsprechenden Repositories und Tests.