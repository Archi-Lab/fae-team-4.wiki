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


Fragen:
Wie wird DVP identifiziert? Welcher DVP ist gemeint, wenn MAS auf den Knopf drückt?
oder über Standort: Welche DVP ist gerade in der Nähe der Anlaufstelle?
evtl. zusätzlich über eingetragenen Anlaufstellen
AS muss DVPs nicht kennen! Unser System muss selber herausfinden welche DVP gemeint ist
Was passiert, wenn 2 DVPs zur gleichen Zeit bei AS sind?
→  evtl. über ungewöhnliche Route abgleichen
Wirklich nur ein Knopf? Ohne Auswahl der DVP?
Schwierigkeit bzw Fehleranfälligkeit, wenn gemeinte DVP weiter weg läuft und eine andere DVP aber gerade näher an Anlaufstelle ist.
→ evtl. alle benachrichtigen, lieber eine Falschmeldung als eine gar nicht melden
ODER: Macht das die andere Gruppe? Gehört das zu einer anderen Subdomain?
Oder bezieht sich das nur auf die Nachricht an die BP
→ Am Freitag klären
Verwaltet eine Anlaufstelle ALLE DVPs im Dorf oder nur bestimmte, also eingetragene? → Muss evtl mit AOK Fachbereich abgeklärt werden, aber vielleicht auch nicht relevant, weil AS DVPs nicht unbedingt registriert (kennen) haben muss.
In unserer Subdomain sind Nachrichten auch enthalten
 Behebung einer Notlage kümmert sich um Nachricht.
Was sind die “Kümmer-Services”? → generisch! Irgendein Service, der darauf anspringt
