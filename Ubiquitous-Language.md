Die Ubiquitous Language wurde am 29.01.2019 zuletzt aktualisiert.

Die Abkürzungen wurden in diesem Wiki sowie im Code verwendet - der Einfachheit wegen.

### Personen
|Abkürzung |Begriff |Definition                                                                                                                                                                                      |
|:---------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| DVP                                   | Dementiell veränderte Person      |  Person, bei der Demenz diagnostiziert wurde.                                                                                                                                                   |
| BP                     | Bezugsperson | Stakeholder, der sich explizit mit der DVP auseinandersetzt. Eine nahestehende Person oder PflegerIn der DVP.                                                                                                                                                |
| MAS                                   | Mitarbeiter einer Anlaufstelle   | Mitarbeiter in einer Anlaufstelle                                                                           |
| AS-Admin | AS Administrator | Ein Administrator einer Anlaufstelle zB der Filialleiter, der die Daten der AS inklusive MAS verwaltet.


### Objekte, Verhalten und Zustände
| Abkürzung | Begriff | Definition                                                                                                                                                                                      |
|:---------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| UV                                    | Ungewöhnliches Verhalten  | Eine DVP zeigt ungewöhnliches Verhalten, wenn sie verwirrt umher läuft, sich auffällig verhält (wirr spricht, herumschreit, laut ist), sich ihrem/seinem eigenen Verhalten nicht bewusst ist und Hilfe braucht, es sich dabei aber nicht um einen Notfall handelt.                                                                                                                                                            |
| UV-DVP | UV DVP | Eine dementiell veränderte Person, die ungewöhnliches Verhalten zeigt.
| STN                                    | Stadtteil-Netzwerk | Ein Netzwerk von Geschäften in einer Stadt/einem Stadtteil, die als Anlaufstelle für DVPs und deren Bezugspersonen fungieren.                                                                                                                                                                       |
| AS                                    | Anlaufstelle   | Ein fester Bestandteil des Stadtteil-Netzwerks. Ein Geschäft, das sich bereit erklärt hat ungewöhnliches Verhalten von DVPs zu melden, wenn diese von den MAS beobachtet werden.                                                                                                                                                                       |
| SN                                    | Sprachnachricht                  | Eine Audioaufnahme, die von der MAS aufgenommen und mit einem UV-Ereignis mitgesendet werden kann. Diese sollte nähere Informationen zu den Beobachtungen der MAS bezüglich des UVs der DVP enthalten.                                                                                                                                                     |
| DN                                    | Danke-Nachricht      | Eine automatisch generierte Nachricht, die in Schriftform an die MAS gesendet wird, die das UV gemeldet hat. Als Dankeschön für die Mithilfe.                                                                                                                                                                  |
| AS-Position                   | Anlaufstellen-Position | GPS-Position, an der sich die AS befindet.                                                                                                                                                      |
| DVP-Liste                     |  DVP-Liste | Liste von DVPs mit aktueller Position bzw. Positionsverlauf der letzten x Minuten mit Timestamps.                                                                                                           |
| DVP-Position                  | DVP-Position | GPS-Position, an der sich die DVP befindet oder befunden hat.                                                                                                                                   |
| P-DVP        | Potentielle DVP(s) | Eine Liste von DVP(s), die bei einem UV-Event infrage kommen. Das bedeutet, dass diese sich in den letzten x Minuten in der Nähe der AS aufgehalten haben oder sich immer noch dort aufhalten. |
| H-DVP | Hilfsbedürftige DVP(s) | Eine Liste der DVP(s), die nach der Bestätigung der MAS bei einem UV-Event für das beobachtete UV infrage kommen und deren Bezugspersonen kontaktiert werden sollen. |
| UVE                           | UV-Ereignis | Wird ausgelöst, sobald ein(e) MAS einen bestimmten Knopf in der MAS-App drückt, um anzuzeigen, dass eine DVP in der Nähe der AS UV aufweist.                                                                                      |
| DVP-UVE | DVP-UVEvent | Das Event mit der betroffenen (h-)DVP, welches an "Behebung einer Notlage" gesendet wird. (Ein UVE enthält pro h-DVP ein DVP-UVE.)
| DVP-Bild                      |  DVP-Bild | Ein Foto der DVP aus der Datenbank des Systems. (Existiert nur, wenn die DVP eines angegeben und eingewilligt hat, dass dieses Bild Dritten gezeigt werden darf.)|
| BEN                      |  Subdomäne "Behebung einer Notlage" | Die Subdomäne "Behebung einer Notlage" ist zuständig dafür die Bezugpersonen einer DVP bei einer Notlage (z.B. UVE) zu informieren, damit diese der DVP zur Hilfe kommen können.


### Events
| Abkürzung | Begriff | Definition                                                                                                                                                                                      |
|:---------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Tracker-Event | Tracker-Event | Alle x Minuten wird von der Draußen-Ortung der Standort (GPS-Daten) einer DVP über deren GPS-Tracker abgefragt und dann als Event gesendet.
| DVP-Event | DVP-Event | Immer, wenn eine Änderung der DVP-Daten vorgenommen wurde, d.h. eine DVP angelegt, gelöscht oder deren Daten verändert wurden, sendet der DVP-Service der Subdomäne DVP ein DVP-Event mit den entsprechenden Daten.
| UV-Event | Ungewöhnliches-Verhalten-Event | Das Event, das ausgelöst wird sobald die MAS ihre Auswahl von einer oder mehrerer UV-DVPs bestätigt hat. UVE wird quasi abgesendet, indem alle DVP-UVEs an BEN weitergegeben werden und der Status des UVEs auf "versendet" gesetzt wird.
| Notlage-Event | Notlage-Event | Das Event, welches anzeigt, ob eine Notlage (nach einem UVE-Event) behoben wurde.


### Services
| Abkürzung | Begriff | Definition                                                                                                                                                                                      |
|:---------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| UVE-Service | UVE Microservice | Der Microservice, der für die UVEs und UV-Events zuständig ist.
| DVP-Service | DVP Microservice | Der Microservice, der für Änderungen an den DVPs zuständig ist.
| AS-Service | AS Microservice | Der Microservice, der für die Verwaltung der AS zuständig ist.
| MAS-App | MAS-Anwendung | Die Handy-App, mit der eine MAS ein UV melden kann.
| AS-Admin-Service | AS-Admin-Service | Die Web-Anwendung (evtl. responsive und auch für Smartphone geeignet), mit der ein AS-Admin die AS mit ihren MAS verwalten kann.

* Events?
* Filterung?
