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

Eine DVP scheint sich ungewöhnlich zu verhalten. Dies wird als Event versandt, so dass die zuständigen Bezugspersonen handeln können.
Der Fokus liegt darauf, durch ein Stadtteil-Netzwerk (z.B. Bäckerei-Verkäuferin) eine schnelle Meldung zu ermöglichen.

### Leitfragen:
* Wirkt eine Person verwirrt und hilfsbedürftig? (Ich kann gerade selbst nicht helfen, aber ich kann mit kurzer Sprachnachricht Bescheid geben.)
* An welchem Ort ist das ungewöhnliche Verhalten aufgefallen?

### Use Cases
1. Anlaufstellen (AS) verwalten (CRUD): <br/>
Der Administrator (Admin) möchte Anlaufstellen hinzufügen, bearbeiten und löschen können, um das Stadtteil-Netzwerk aktuell zu halten.
2. AS-Daten inklusive MAS verwalten (CRUD): <br/>
AS-Admin möchte Mitarbeiter und Daten der AS hinzufügen, bearbeiten und löschen können, um die Daten der AS aktuell zu halten.
3. Ungewöhnliches Verhalten (UV) melden: <br/>
Mitarbeiter/in einer Anlaufstelle (MAS) kann durch einfachen Knopfdruck melden, dass sich eine „verwirrte / hilfsbedürftige Person“ in der Nähe befindet.
4. Dementiell Veränderte Person(en) (DVPs) auswählen: <br/>
MAS kann auswählen, um welche DVP(s) es sich beim UV (ihrer Meinung nach) handeln kann, um diese Information dem UVE hinzuzufügen.
5. Sprachnachricht übermitteln (I2_UC17): <br/>
MAS kann beim Melden eines UVEs per Tastendruck eine Sprachnachricht aufnehmen, um wichtige Informationen zum Zustand der betroffenen DVP mitzusenden.
6. Kontaktdaten einer AS anfragen: <br/>
BP (Bezugsperson) möchte nach Empfang des UVEs die Kontaktdaten der AS abrufen, um dort hinzufahren/weitere Informationen telefonisch zu erfragen.
7. Sprachnachricht (SN) der MAS abhören: <br/>
BP möchte nach Empfang des UVEs die SN der MAS abhören, um Informationen zum UV der DVP zu bekommen.
8. MAS Danke-Nachricht (DN) senden: <br/>
BP möchte der MAS eine DN an die MAS senden, um sich bei ihr für das melden des UVs zu bedanken.
9. DN abrufen: <br/>
MAS möchte Dankenachricht abrufen, um Informationen zum Erfolg ihrer Meldung zu bekommen.

## Szenario:

### Fachliche Sicht
* MAS drückt Button in einer Handy-App, weil sich eine ältere Person in der Nähe der AS merkwürdig verhält. System prüft anhand der von „Draußen-Ortung“ empfangenen Location-Events und der Position der AS, ob sich eine DVP in den letzten Minuten in der Nähe der AS aufgehalten hat. Wenn das auf eine oder mehrere DVPs zutrifft, dann werden Bilder oder Standard-Bilder (männlich/weiblich) auf der Handy-App darstellt.
* Die MAS wählt die Bilder (ein oder mehrere) der DVPs aus, um welche es sich nach Meinung der MAS halten kann
* Die MAS kann zusätzlich (optional) noch eine Sprachnachricht mit relevanten Informationen aufnehmen.
* Bestätigt die MAS die Eingaben, wird vom System ein Ereignis „Ungewöhnliches Verhalten“ mit den/der DVPs ausgelöst.
* Nach Behebung der Notlage wird auf dem Handy eine generische Dankenachricht an die MAS angezeigt.

### Technische Sicht
1. Die MAS drückt den Button auf ihrer Handy-App
2. Eine Liste aller DVPs, die sich innerhalb der letzten Minute im Umkreis der Anlaufstelle befunden haben, wird zusammengestellt (Potentielle DVPs)
2. a Wenn die p-DVP Liste leer ist, bekommt die MAS eine Mitteilung angezeigt, dass sich zurzeit keine DVP in der Nähe der AS aufhält.
3.	Die Bilder der potentiellen DVPs werden von der Subdomäne “DVP” angefordert
4. 	Der MAS werden die Bilder der potentiellen DVPs wenn vorhanden angezeigt, sonst gibt es ein Standard-Benutzerbild, welches über das Geschlecht der DVP informiert. Die MAS wählt die Bilder (0 bis n) aus, die augenscheinlich die verwirrte DVP darstellen könnte(n)
5.	Eine Sprachnachricht kann optional von der MAS aufgenommen werden.
6.	Ausgewählte DVPs werden in einer Liste zusammengefasst (hilfsbedürftigen DVPs). Für die p-DVPs und die h-DVPs werden DVP_UVEs (ValueObjects) im UVE angelegt bzw wieder gelöscht.
7.	MAS bestätigt die Auswahl und versendet somit das UV-Ereignis.
8.	Pro hilfsbedürftigen DVP, also pro DVP-UVE, wird gemeinsam mit der Sprachnachricht ein DVP_UVE (Event) an die Subdomäne “Behebung einer Notlage” versandt.
9.	Die Subdomäne "Behebung einer Notlage" schickt ein Notlage-behoben-Event (NB-Event), sobald die entsprechende(n) Bezugsperson(en) informiert wurde(n).
10. Daraufhin wird eine generische Danke-Nachricht an die MAS gesendet.
