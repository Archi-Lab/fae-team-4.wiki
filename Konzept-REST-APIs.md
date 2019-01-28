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

| Method 	| URI                                 	      | Action                                  | Request                       	| Response                                          |
|--------	|-------------------------------------------	|---------------------------------------	|-------------------------------	|---------------------------------------------------|
| GET    	| /uvereignisse                             	| Rufe UV-Ereignisse ab                   |                               	| List&lt;UVEreignis>                              	|
| POST   	| /uvereignisse                             	| Erstelle UV-Ereignis                    | Anlaufstelle 	                  |                                                   |
| GET    	| /uvereignisse/{eId}                       	| Rufe UV-Ereignis ab                    	|                               	| UVEreignis { Anlaufstelle, Sprachnachricht, Status, List&lt;DvpUve> } 	|
| PATCH/PUT  | /uvereignisse/{eId}                    	| Bearbeite UV-Ereignis                   | List&lt;DvpUve>                 |                                                   |
| DELETE 	| /uvereignisse/{eId}                       	| Lösche UV-Ereignis                     	|                               	|                                                  	|
| PATCH  	| /uvereignisse/{eId}/updateStatus            | Aktualisiere Status (nötig?)           	| List&lt;DvpUve>                 |                                                  	|
| GET    	| /uvereignisse/{eId}/sprachnachricht/{sId} 	| Rufe Sprachnachricht ab               	|                               	| Sprachnachricht                                 	|
| POST    | /uvereignisse/{eId}/sprachnachricht       	| Erstelle Sprachnachricht für UV-Ereignis  |                               |                                                   |
| GET    	| /uvereignisse/{eId}/dvpuve                	| Rufe DvpUves ab                       	|                               	| List&lt;DvpUve>                                 	|
| POST   	| /uvereignisse/{eId}/dvpuve                	| Erstelle DvpUves                       	|                               	|                                                 	|
| GET    	| /uvereignisse/{eId}/dvpuve/{dId}            | Rufe DvpUve ab                        	|                               	| DvpUve { dvPerson, Sprachnachricht, Status }     	|
| PATCH 	| /uvereignisse/{eId}/dvpuve/{dId}            | Füge DvpUve hinzu (nötig?)             	|                               	|                                                 	|
| PATCH  	| /uvereignisse/{eId}/dvpuve/{dId}/status    	| Aktualisiere Status (nötig?)           	|                               	| List&lt;DvpUve>                                 	|

### Welche Methoden wollen/müssen/sollten wir anbieten? &#x1F34E;

* GET für UVE(id)status -- Status abrufen extra oder einfach über ganzen Payload?
* Wo wird generische Dankenachricht erstellt? Sendet der UVE-Service ein Event, wenn Status "behoben" erreicht, auf welches der AS-Service hört, damit DN für MAS generiert wird?
