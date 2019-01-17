# Willkommen im FAE-Team-4-WIKI!

Unser Team ist für die Subdomäne "Ungewöhnliches Verhalten" verantwortlich. Unsere Aufgabe ist es, eine Möglichkeit zu schaffen, ungewöhnliches Verhalten von DVPs schnellstmöglich der entsprechenden Bezugsperson zu melden. Um diese schnelle Meldung möglich zu machen, wird ein Stadtteil-Netzwerk aus Anlaufstellen (z.B. Bäckereien oder Supermärkten) und deren Mitarbeitern aufgebaut. Wenn ein Mitarbeiter ein ungewöhnliches Verhalten einer DVP bemerkt, kann dieses entsprechend gemeldet werden.

**Mitglieder der Gruppe UV “Ungewöhnliches Verhalten”**

* David
* Florian
* Franzi
* Jann
* Sebastian
* Selina

## Beschreibung

### Diese Subdomäne hat folgende Mission:

Die DVP scheint sich ungewöhnlich zu verhalten. Dies wird als Event versandt, so dass die zuständigen Bezugspersonen handeln können.
Der Fokus liegt darauf, durch ein Stadtteil-Netzwerk (z.B. Bäckerei-Verkäuferin) eine schnelle Meldung zu ermöglichen.

### Leitfragen:
* Wirkt eine Person verwirrt und hilfsbedürftig? (Ich kann gerade selbst nicht helfen, aber ich kann mit kurzer Sprachnachricht Bescheid geben.)
* An welchem Ort ist das ungewöhnliche Verhalten aufgefallen?

### Use Cases
* Anlaufstellen verwalten (CRUD)
* Mitarbeiter/in einer Anlaufstelle (MAS) kann durch einfachen Knopfdruck melden „verwirrte / hilfsbedürftige Person“
* MAS kann zusätzlich mit einem Tastendruck Sprachnachricht übermitteln (I2_UC17)
* Letzten Aufenthaltsort und Kontaktdaten einer Anlaufstelle (AS) anfragen (durch BP, zur direkten Nachfrage)
* Sprachnachricht der MAS abhören (durch BP)
* MAS Dankeschön-Nachricht senden
* Ggfs. Kommunikationskanal für MAS konfigurieren (fachl. Admin)

## Szenario:

### Fachliche Sicht
* MAS drückt Button in einer Handy-App, weil sich eine ältere Person in der Nähe der AS merkwürdig verhält. System prüft anhand der von „Draußen-Ortung“ empfangenen Location-Events und der Position der AS, ob sich eine DVP in den letzten Minuten in der Nähe der AS aufgehalten hat. Wenn das auf eine oder mehrere DVPs zutrifft, dann werden Bilder oder Standard-MW-Bilder auf der Handy-App darstellt.
* Die MAS wählt die Bilder (ein oder mehrere) der DVPs aus, um welche es sich nach Meinung der MAS halten kann
* Die MAS kann zusätzlich (optional) noch eine Sprachnachricht mit relevanten Informationen aufnehmen.
* Bestätigt die MAS die Eingaben, wird vom System ein Ereignis „Ungewöhnliches Verhalten“ mit den/der DVPs ausgelöst.
* Es wird daraufhin ein Event pro DVP geworfen.
* (Die Subdomäne "Behebung einer Notlage" wird aktiv.)
* Nach Behebung der Notlage wird auf dem Handy eine generische Dankenachricht an die MAS angezeigt.

### Technische Sicht
1. Die MAS drückt den Button auf ihrer Handy-App
2. Eine Liste aller DVPs, die sich innerhalb der letzten Minute im Umkreis der Anlaufstelle befunden haben, wird zusammengestellt (Potentielle DVPs)
3.	Die Bilder der potentiellen DVPs werden von der Subdomäne “DVP” angefordert
4. 	Der MAS werden die Bilder der potentiellen DVPs wenn vorhanden angezeigt, sonst gibt es ein Standard-Benutzerbild, welches über das Geschlecht der DVP informiert. Die MAS wählt die Bilder (0 bis n) aus, die augenscheinlich die verwirrte DVP darstellen könnte(n)
5.	Ausgewählte DVPs werden in einer Liste zusammengefasst (hilfsbedürftigen DVPs).
6.	Eine Sprachnachricht kann optional von der MAS aufgenommen werden. MAS bestätigt die Auswahl und versendet somit das UV-Ereignis.
7.	Pro hilfsbedürftigen DVPs wird gemeinsam mit der Sprachnachricht ein DVP_UVE (Event) an die Subdomäne “Behebung einer Notlage” versandt.
8.	Die Subdomäne "Behebung einer Notlage" schickt ein Notlage-behoben-Event (NB-Event), sobald die entsprechende(n) Bezugsperson(en) informiert wurde(n).
9.	Daraufhin wird eine generische Danke-Nachricht an die MAS gesendet.
