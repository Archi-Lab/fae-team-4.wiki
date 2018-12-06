## UV-Event
Das Event, welches ausgelöst wird, sobald eine MAS ein UV-Ereignis absendet. D.h. sie hat aus den Bildern der potentiellen DVPs ausgewählt, ggf. eine Sprachnachricht aufgenommen und das UV-Ereignis bestätigt.
Pro potentieller DVP wird ein UV-Ereignis als Event gesendet. Die Subdomäne "Behebung einer Notlage" hört auf dieses Event. 

## NB-Event
Sobald die Notlage behoben ist, wird ein NB-Event von der BN-Subdomäne geworfen. Unser Service hört auf dieses Event und erstellt nach Entgegennahme eine generische Danke-Nachricht, die an die entsprechende AS zugestellt wird. Zudem wird der Zustand des UV-Ereignisses auf "geschlossen" gesetzt.

## TL;DR

Notlage &lt;> UVE
- UVE schickt Event an Notlage (1 Event pro DVP!)
- Notlage schickt Event wenn erzeugt und erledigt