## Zustandsdiagramm UV-Ereignis
Das Diagramm zeigt den Status des UV-Ereignisses in den verschiedenen Phasen an, die während der Meldung eines UV durchlaufen werden.  

| Aktion | Zu Zustand | Beschreibung |
|---|---|---|
| MAS drückt Button | UVE erstellt | Wenn der MAS den Button in der App klickt, um ein UV zu melden, wird ein UVE erstellt. Der Client ruft eine Liste der potentiellen DVPs ab. |
| MAS wählt DVP aus<br />(opt.: Sprachnachricht) | UVE verteilt | Der MAS wählt 0 bis n Bilder der DVPs aus, welche sich möglicherweise ungewöhnlich Verhalten. Optional wird eine Sprachnachricht aufgenommen. Für jede DVP wird ein DVP-UVE erstellt.  |
| Alle DVP-UVEs sind erledigt | UVE erledigt | Das UVE lauscht auf den Empfang des Status für die verknüpften DVP-UVEs. Sofern alle erledigt sind, ist das UVE abgeschlossen. |
| DN zustellen | **ENDE** | Ist das UVE abgeschlossen, wird die DN an die AS zugestellt. Der Verlauf des UVE ist damit beendet. |

![Zustandsdiagramm](images/zustandsdiagramm.svg?)

## Zustandsdiagramm (REST)
| Aktion | CRUD-Operation | URI | Beschreibung |
|---|---|---|---|
| UVE  erstellen | POST | /uvereignisse | Neues UVE erstellen, welches die DVP-UVEs beinhaltet |
| UVE _absenden_ | PUT | /uvereignisse/{uveId}/senden | Der MAS markiert das UVE zum Senden. Das UVE erstellt für jede DVP ein DVP-UVE. Dieses wird (optional mit Sprachnachricht) an den Microservice zur *Behebung einer Notlage* übermittelt |
| DN zustellen | - | - | Sind alle DVP-UVEs als abgeschlossen markiert, wird die DN per Push-Nachricht an die AS zugestellt.  |  

![Zustandsdiagramm (REST)](images/zustandsdiagramm_rest.svg)
