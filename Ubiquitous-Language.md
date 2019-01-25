| Abkürzung | Begriff | Definition                                                                                                                                                                                      |
|---------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| DVP                                   | Dementiell veränderte Person      |  Person, bei der Demenz diagnostiziert wurde.                                                                                                                                                   |
| BP                     | Bezugsperson | Stakeholder, der sich explizit mit der DVP auseinandersetzt. Eine nahestehende Person oder PflegerIn der DVP.                                                                                                                                                |
| UV                                    | Ungewöhnliches Verhalten  | Eine DVP zeigt ungewöhnliches Verhalten, wenn sie verwirrt umher läuft, sich auffällig verhält (wirr spricht, herumschreit, laut ist), sich ihrem/seinem eigenen Verhalten nicht bewusst ist und Hilfe braucht, es sich dabei aber nicht um einen Notfall handelt.                                                                                                                                                            |
| ST-N                                    | Stadtteil-Netzwerk | Ein Netzwerk von Geschäften in einer Stadt/einem Stadtteil, die als Anlaufstelle für DVPs und deren Bezugspersonen fungieren.                                                                                                                                                                       |
| AS                                    | Anlaufstelle   | Ein fester Bestandteil des Stadtteil-Netzwerks. Ein Geschäft, das sich bereit erklärt hat ungewöhnliches Verhalten von DVPs zu melden, wenn diese von den MAS beobachtet werden.                                                                                                                                                                       |
| MAS                                   | Mitarbeiter einer Anlaufstelle   | Mitarbeiter in einer Anlaufstelle                                                                                                                                                      |
| SN                                    | Sprachnachricht                  | Eine Audioaufnahme, die von der MAS aufgenommen und mit einem UV-Ereignis mitgesendet werden kann. Diese sollte nähere Informationen zu den Beobachtungen der DVP enthalten, die UV zeigt.                                                                                                                                                     |
| DN                                    | Danke-Nachricht      | Eine automatisch generierte Nachricht, die in Schriftform an die AS gesendet wird bei der das UV gemeldet wurde. Als Dankeschön für die Mithilfe.                                                                                                                                                                  |
| AS-P                   | Anlaufstellen-Position | GPS-Position, an der sich die AS befindet.                                                                                                                                                      |
| DVP-L                     |  DVP-Liste | Liste aller DVPs mit aktueller Position bzw. Positionsverlauf der letzten x Minuten mit Timestamps.                                                                                                           |
| DVP-P                  | DVP-Position | GPS-Position, an der sich die DVP befindet oder befunden hat.                                                                                                                                   |
| P-DVP        | Potentielle DVP(s) | Eine Liste von DVP(s), die bei einem UV-Event infrage kommen. Das bedeutet, dass diese sich in den letzten x Minuten in der Nähe der AS aufgehalten haben oder sich immer noch dort aufhalten. |
| H-DVP | Hilfsbedürftige DVP(s) | Eine Liste der DVP(s), die nach der Bestätigung der MAS bei einem UV-Event für das beobachtete UV infrage kommen und deren Bezugspersonen kontaktiert werden sollen. |
| UVE                           | UV-Ereignis | Wird ausgelöst, sobald ein(e) MAS einen bestimmten Knopf drückt, um anzuzeigen, dass eine DVP UV aufweist.                                                                                      |
| DVP-UVE | DVP-UVEvent | Das Event mit der betroffenen (h-)DVP, welches an "Behebung einer Notlage" gesendet wird. (Ein UVE enthält pro h-DVP ein DVP-UVE.)
| DVP-B                      |  DVP-Bild | Ein Foto der DVP aus der Datenbank des Systems.|
| DO-Event | Draußen-Ortung-Event | Alle x Minuten wird von der Draußen-Ortung der Standort (GPS-Daten) einer DVP abgefragt und dann als Event gesendet.
| UV-Event | Ungewöhnliches-Verhalten-Event | Das Event, das ausgelöst wird sobald die MAS ihre Auswahl von einer oder mehrerer UV-DVPs bestätigt hat. UVE wird quasi abgesendet.
| UV-DVP | Ungewöhnliches Verhalten DVP | Eine dementiell veränderte Person, die ungewöhnliches Verhalten zeigt.
| NB-Event | Notlage behoben-Event | Das Event, welches anzeigt, dass eine Notlage (nach einem UVE-Event) behoben wurde.
| UVE-Service | UVE Microservice | Der Microservice, der für die UVEs und UV-Events zuständig ist.
| DVP-Service | DVP Microservice | Der Microservice, der für Änderungen an den DVPs zuständig ist.
| AS-Service | AS Microservice | Der Microservice, der für die Verwaltung der AS zuständig ist.
| MAS-App | MAS-Anwendung | Die Handy-App, mit der eine MAS ein UV melden kann.
| AS-Admin | AS Administrator | Ein Administrator einer Anlaufstelle zB der Filialleiter, der die Daten der AS inklusive MAS verwaltet.

* Events?
* Filterung? 

## Aufteilung der Tabelle in Personen, Events...etc.???????
