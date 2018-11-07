Welcome to the fae-team-4 wiki!

Our team is responsible for "Ungewoehnliches Verhalten", abnormal behavior of the DVP, a person with dementia (PD).
1. Requirements: The requirements determined to be fullfilled in the course of this project and the lecture of FAE at the Technical University of Cologne (TH Köln) .
2. Ubiquitous Language: Find words and expressions used within this project.
3. 


Gruppe UV “Ungewöhnliches Verhalten”

* Jann
* Franzi
* David
* Florian
* Selina
* Sebastian

Diese Subdomäne hat folg. Mission:
Die DVP scheint sich ungewöhnlich zu verhalten. Dies wird als Event versandt, so dass die zuständigen „Kümmer-Services“ handeln können.
Der Fokus liegt darauf, einem Stadtteil-Netzwerk (z.B. Bäckerei-Verkäuferin) eine schnelle Meldung zu ermöglichen.

Leitfragen:
Wirkt eine Person verwirrt und hilfsbedürftig?
(Ich kann gerade selbst nicht helfen, aber ich kann mit kurzer Sprachnachricht Bescheid geben.)
An welchem Ort ist das ungewöhnliche Verhalten aufgefallen?
Use Cases (rot = nicht im Lastenheft)
Anlaufstellen verwalten (CRUD)
Mitarbeiter/in einer Anlaufstelle (MAS) kann durch einfachen Knopfdruck melden „verwirrte / hilfsbedürftige Person“
MAS kann zusätzlich mit einem Tastendruck Sprachnachricht übermitteln I2_UC17
Letzten Aufenthaltsort und Kontaktdaten einer Anlaufstelle (AS) anfragen (durch BP, zur direkten Nachfrage)
Sprachnachricht der MAS abhören (durch BP) 
MAS Dankeschön-Nachricht senden
Ggfs. Kommunikationskanal für MAS konfigurieren (fachl. Admin)

Mögliche Überlappung: 
Ereignishistorie DVP

Entities:
* Anlaufstelle
* MAS
* UV-Event mit Sprachnachricht und Danke-Nachricht (hat hilfsbedürftige DVPs)

Value Object:
* DVP-Liste
* potenzielle DVPs
* hilfsbedürftige DVPs
* DVP-Position
* AS-Position
* DVP-Bild
* Sprachnachricht
* Danke-Nachricht

Aggregates? (not sure bout that)
* Anlaufstelle (AS) - MAS - AS-Position
* UV-Event - Sprachnachricht- Danke-Nachricht - DVP-Liste - potenzielle DVPs - hilfsbedürftige DVPs

Repository:
* Anlaufstellen
* Mitarbeiter
* Events (mit Sprachnachrichten)
* Danke-Nachricht

Scenario:	
1. MAS drückt Button
2. Liste aller DVPs von “Draußen Ortung” anfordern
3. Liste aller DVPs filtern anhand des Umkreises um AS und 1 Min.
		=> Potentielle DVPs
4.	Bilder der potentiellen DVPs von “DVP Service” anfordern
5. 	Bilder der potentiellen DVPs anzeigen und Auswahl durch MAS
Button: “Keine Ahnung”
Nur eine Person: Bestätigung durch ???
6.	Sprachnachricht aufnehmen
7.	Liste der hilfsbedürftigen DVPs erstellen
8.	Liste der hilfsbedürftigen DVPs (UV-Event) an “Behebung einer Notlage” senden
...
9.	Dankenachricht anzeigen. 	

Zwei Teams, ein Team pro Aggregate:
* UV-Event: Florian, Jann, Selina: Donnerstag 15 Uhr
* AS: David, Franzi, Sebastian: Mittwoch