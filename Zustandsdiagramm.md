## Zustandsdiagramm UV-Ereignis
Das Diagramm zeigt den Status des UV-Ereignisses in den verschiedenen Phasen an, die während der Meldung eines UV durchlaufen werden.  

| Aktion | Zu Zustand | Beschreibung |
|---|---|---|
| MAS drückt Button | UVE erstellt | Wenn der MAS den Button in der App klickt, um ein UV zu melden, wird ein UVE erstellt. Das UVE fragt nun die PDVP-Liste an. |
| PDVP-Liste wurde erstellt | PDVP-Liste  aufgenommen | Sobald die PDVP-Liste vom UVE empfangen wird, wird diese im UVE gespeichert, damit diese im weiteren Verlauf gefiltert werden kann. Die PDVPs werden nun dem MAS auf dem Smartphone angezeigt |
| MAS wählt 0..n Bilder aus | HDVP-L herausgefiltert | Der MAS wählt 0 bis n Bilder der DVPs aus, welche sich möglicherweise ungewöhnlich Verhalten. Dadurch wird die PDVP-L zur HDVP-L gefiltert.  |
| *Optional:* Sprachnachricht aufnehmen | Sprachnachricht aufgenommen | Der MAS kann optional eine Sprachnachricht aufnehmen, die an die Angehörigen der HDVPs mitgesendet werden soll. |
| UVE senden | UVE versendet | Der MAS sendet das UVE ab, dieses wird an den Microservice zur *Behebung einer Notlage* zugestellt. |
| DN empfangen | DN aufgenommen | Das UVE lauscht auf den Empfang einer DN für das UVE, die an die AS zugestellt werden soll. Die DN wird im UVE gespeichert. |
| DN zustellen | **ENDE** | Nachdem die DN eingetroffen ist, wird diese durch den UVE an die AS zugestellt. Der Verlauf des UVE ist damit beendet. |

![Zustandsdiagramm](images/zustandsdiagramm.svg)

## Zustandsdiagramm (REST)
| Aktion | CRUD-Operation | URI | Beschreibung |
|---|---|---|---|
| UVE  erstellen | POST | /uvereignisse | Neues UVE erstellen, es wird die Position übermittelt um eine PDVP-L zu erstellen |
| PDVP-L abrufen | GET | /dvps | Es wird eine PDVP-L auf Basis von GPS-Koordinaten und Radius erstellt, die das UVE erhält |
| DVP abrufen | GET | /dvps/{dvpid} | Es werden Informationen über eine DVP abgerufen (inkl. Bild), die dem MAS auf dem Smartphone angezeigt werden |
| HDVP-L erstellen | PATCH | /uvereignisse/{uveId} | Eine Liste mit den ausgewählten DVP (Bilderauswahl) wird an das UVE gesendet, die HDVP-L wird daraufhin aus der PDVP-L erstellt (nicht gewählte PDVDPs werden gelöscht) |
| SN aufnehmen | POST | /uvereignisse/{uveId}/sprachnachricht | Der MAS kann optional eine SN aufnehmen. Diese wird an das UVE angehangen. |
| UVE absenden | PUT | /uvereignisse/{uveId}/senden | Der MAS markiert das UVE zum Senden. Das UVE wird an den Microservice zur *Behebung einer Notlage* übermittelt |
| DN empfangen / zustellen | - | - | Die DN wird über einen Listener empfangen und per Push-Nachricht an die AS zugestellt.  |  

![Zustandsdiagramm (REST)](images/zustandsdiagramm_rest.png)
