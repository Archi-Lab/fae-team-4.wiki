## Vorgehen
Um die REST APIs zu konzipieren, haben wir unsere Aggregates und Services einzeln betrachtet. Für jedes Aggregate bzw. jeden Service haben wir die dazugehörigen Geschäftsprozesse betrachtet und die passenden Aufrufe schriftlich festgehalten.

## Anlaufstellen
Die Anlaufstellen müssen mit ihren Mitarbeitern verwaltet werden. Daher muss es möglich sein, eine Anlaufstelle zu erstellen, zu bearbeiten und zu löschen. Alle Anlaufstellen bzw. eine spezielle Anlaufstelle ist abrufbar.

Zu einer Anlaufstelle müssen zusätzlich die Mitarbeiter gepflegt werden. Das bedeutet, dass ein Mitarbeiter zu der Anlaufstelle hinzugefügt oder gelöscht werden kann. Außerdem kann ein bestehender Mitarbeiter bearbeitet werden. Alle Mitarbeiter einer Anlaufstelle bzw. ein spezieller Mitarbeiter ist abrufbar.   

| Method | URI                                    | Action                                      | Response           |
|--------|----------------------------------------|---------------------------------------------|--------------------|
| GET    | /anlaufstellen                         | Rufe alle Anlaufstellen ab                  | List&lt;Anlaufstelle> |
| GET    | /anlaufstellen/{aId}                   | Rufe Anlaufstelle ab                        | Anlaufstelle        |
| POST   | /anlaufstellen                         | Erstelle Anlaufstelle                       |                    |
| PUT    | /anlaufstellen/{aId}                   | Bearbeite Anlaufstelle                      |                    |
| DELETE | /anlaufstellen/{aId}                   | Lösche Anlaufstelle                         | Status 204         |
| GET    | /anlaufstellen/{aId}/mitarbeiter       | Rufe alle Mitarbeiter einer Anlaufstelle ab | List&lt;Mitarbeiter>  |
| GET    | /anlaufstellen/{aId}/mitarbeiter/{mId} | Rufe Mitarbeiter einer Anlaufstelle ab      | Mitarbeiter        |
| POST   | /anlaufstellen/{aId}/mitarbeiter       | Erstelle Mitarbeiter für eine Anlaufstelle  |                    |
| PUT    | /anlaufstellen/{aId}/mitarbeiter/{mId} | Bearbeite Mitarbeiter einer Anlaufstelle    |                    |
| DELETE | /anlaufstellen/{aId}/mitarbeiter/{mId} | Lösche Mitarbeiter einer Anlaufstelle       | Status 204         |

## DVP
Die Aufgabe des DVP-Services ist es, die GPS-Positionen der DVPs von der Draussen-Ortung entgegenzunehmen und daraus pro DVP eine Queue der x letzten Positionen aller DVPs zu erstellen. Ausserdem generiert er bei einem UV-Ereignis eine Liste von potentiellen DVPs (,die sich in den letzten x Minuten im Umkreis von x Meter um die AS bewegt haben).

| Method | URI                                    | Action                                      | Response           |
|--------|----------------------------------------|---------------------------------------------|--------------------|
| GET    | /dvps                                  | Rufe alle DVPs ab (opt. Filter)                          | List&lt;DVP>          |

#### Filter
Optional kann ein Filter verwendet werden, durch welchen nur DVPs an der übergebene Koordinate angezeigt werden. Zusätzlich wird durch den Parameter _radius_ angegeben, in welchem Umkreis die Suche durchgeführt wird. Der Filter wird nur angewandt wenn alle drei Parameter übergeben werden.

| Parameter | Typ | Beschreibung |
|---|---|---|
| lat | double | GPS-Koordinate (lat) |
| lon | double | GPS-Korrdinate (lon) |
| radius | long | Umkreis |

## UV-Ereignis
Die UV-Ereignisse müssen verwaltet werden. Daher muss es möglich sein, ein UV-Ereignis zu erstellen, zu bearbeiten und zu löschen, sowie eine Sprachnachricht hinzuzufügen und das Event zum Senden zu markieren. Alle UV-Ereignisse bzw. ein spezielles UV-Ereignis ist abrufbar.

Das UVE enthält eine Liste (Potentielle DVP Liste) mit den potentiell hilfsbedürftigen DVPs. Diese Liste wird durch den MAS gefiltert, indem dieser die Bilder auswählt (0 bis n Bilder), die die hilfsbedürftige Person darstellen könnte. Durch die Filterung wird die Hilfsbeduerftige DVP Liste erstellt. Diese Liste wird mit dem UV-Ereignis an die Subdomäne "Behebung einer Notlage" übergeben, sodass die zuständige(n) Bezugsperson(en) informiert werden können.

Zu einem UV-Ereignis müssen zusätzlich die Danke-Nachrichten gepflegt werden. Das bedeutet, dass eine Danke-Nachricht für eine Anlaufstelle zum UV-Ereignis hinzugefügt werden kann. Alle Danke-Nachrichten bzw. eine spezielle Danke-Nachricht eines UV-Ereignisses ist abrufbar.  

| Method 	| URI                             	| Action                                              	| Request                       	| Response                                                	|
|--------	|---------------------------------	|-----------------------------------------------------	|-------------------------------	|---------------------------------------------------------	|
| GET    	| /uvereignisse                   	| Rufe UV-Ereignisse ab                               	|                               	| List&lt;UVEreignis>                                        	|
| POST   	| /uvereignisse                   	| Erstelle UV-Ereignis                                	| Anlaufstelle 	|                                                         	|
| GET    	| /uvereignisse/{eId}             	| Rufe UV-Ereignis ab                                 	|                               	| UVEreignis { Anlaufstelle, Sprachnachricht, Status, List&lt;DvpUve> } 	|
| PATCH/PUT    	| /uvereignisse/{eId}             	| Bearbeite UV-Ereignis                               	| List&lt;DvpUve>                         	|                                     
| PUT    	| /uvereignisse/{eId}/senden             	| Markiere UV-Ereignis zum Senden (weg?)                              	| DVPid                         	|                                                         	|
| PUT    	| /uvereignisse/{eId}/updateStatus             	| Aktualisiere Status                              	| List&lt;DvpUve>                         	|                                                         	|
| DELETE 	| /uvereignisse/{eId}                   	| Lösche UV-Ereignis                                  	|                               	|                                                         	|
| POST    	| /uvereignisse/{eId}/sprachnachricht 	| Erstelle Sprachnachricht für UV-Ereignis  | |                                                                  	| GET    	| /uvereignisse/{eId}/sprachnachricht/{sId} 	| Rufe Sprachnachricht ab                             	|                               	|          Sprachnachricht                                	|
| POST   	| /uvereignisse/{eId}/danke       	| Erstelle Danke-Nachricht (sinnvoll?)                            	|                               	|                                                         	|
| GET    	| /uvereignisse/{eId}/danke/{dId} 	| Rufe Danke-Nachricht ab (sinnvoll?)                           	|                               	| Dankenachricht                                          	|
| GET    	| /uvereignisse/{eId}/danke       	| Rufe alle Danke-Nachrichten eines UV-Ereignisses ab (gibt nur eine?) 	|   

Welche Methoden wollen/müssen/sollten wir anbieten?

1. GET für UvEreignisse
2. GET, POST für spezielles UVE
3. PATCH/PUT für UVE(id) &rarr; Bearbeiten, aber was?
4. PATCH/PUT für UVE(id) updateStatus für Statusänderung ? Was nun? Put oder Patch? 
5. GET für UVE(id)status Status abrufen
6. GET für DvpUves in einem UVE ???
7. PUT/PATCH DvpUve in UVE ? Was nun? Put oder Patch?
8. PUT/PATCH DvpUve status ? Was nun? Put oder Patch?
9. POST Sprachnachricht hinzufügen
10. GET Sprachnachricht abrufen
11. GET Dankenachricht abrufen ?  
