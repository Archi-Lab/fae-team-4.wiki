## Vorgehen
Um die REST APIs zu konzipieren, erfolgte eine Betrachtung der Aggregates und Microservices unserer Subdomäne. Für jedes Aggregate bzw. jeden Service haben wir die dazugehörigen Geschäftsprozesse untersucht und die passenden Aufrufe schriftlich festgehalten.

## Microservice "Anlaufstellen"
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

## Mircoservice "DVP"
Die Aufgabe des Microservice "DVP" ist es, die GPS-Positionen der DVPs von der Draußen-Ortung entgegenzunehmen und daraus pro DVP eine Queue der x letzten Positionen aller DVPs zu erstellen.

Außerdem generiert er bei einem UV-Ereignis eine Liste von potentiellen DVPs (,die sich in den letzten x Minuten im Umkreis von x Meter um die AS bewegt haben).

| Method | URI                                    | Action                                      | Response           |
|--------|----------------------------------------|---------------------------------------------|--------------------|
| GET    | /dvps                                  | Rufe alle DVPs ab (opt. Filter)                          | List&lt;DVP>          |

#### Filter
Optional kann ein Filter verwendet werden. Dieser schränkt die zurückgegebenen DVPs anhand von einer Koordinate (Parameter _lat_ und _lon_) und einem Umkreis (Parameter _radius_) ein. Der Filter wird nur angewandt, wenn alle drei Parameter übergeben werden.

| Parameter | Typ | Beschreibung |
|---|---|---|
| lat | double | GPS-Koordinate (lat) |
| lon | double | GPS-Korrdinate (lon) |
| radius | long | Umkreis |

## Microservice "UV-Ereignis"
Die UV-Ereignisse müssen verwaltet werden. Daher muss es möglich sein, ein UV-Ereignis zu erstellen, zu bearbeiten und zu löschen sowie den Status zu aktualisieren. Alle UV-Ereignisse bzw. ein spezielles UV-Ereignis ist abrufbar.

Die zu einem UVE zugehörigen DVPs werden jeweils in einem DvpUve gespeichert. Es ist möglich zu einem UVE ein neues DvpUve hinzuzufügen sowie Bestehende zu löschen. Alle DvpUve eines UV-Ereignisse bzw. ein DvpUve eines UVEs ist abrufbar.

| Method 	| URI                                 	      | Action                                  | Request                       	| Response                                          |
|--------	|-------------------------------------------	|---------------------------------------	|-------------------------------	|---------------------------------------------------|
| GET    	| /uvereignisse                             	| Rufe UV-Ereignisse ab                   |                               	| List&lt;UVEreignis>                              	|
| POST   	| /uvereignisse                             	| Erstelle UV-Ereignis                    | Anlaufstelle 	                  |                                                   |
| GET    	| /uvereignisse/{eId}                       	| Rufe UV-Ereignis ab                    	|                               	| UVEreignis { Anlaufstelle, Sprachnachricht, Status, List&lt;DvpUve> } 	|
| PATCH/PUT  | /uvereignisse/{eId}                    	| Bearbeite UV-Ereignis                   | List&lt;DvpUve>                 |                                                   |
| DELETE 	| /uvereignisse/{eId}                       	| Lösche UV-Ereignis                     	|                               	|                                                  	|
| GET    	| /uvereignisse/{eId}/dvpuve                	| Rufe DvpUves ab                       	|                               	| List&lt;DvpUve>                                 	|
| POST   	| /uvereignisse/{eId}/dvpuve                	| Erstelle DvpUves                       	| DVPId, Sprachnachricht (Optional)                              	|                                                 	|
| GET    	| /uvereignisse/{eId}/dvpuve/{dId}            | Rufe DvpUve ab                        	|                               	| DvpUve { dvPerson, Sprachnachricht, Status }     	|
