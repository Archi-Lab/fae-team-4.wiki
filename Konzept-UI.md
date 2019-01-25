## Little Frontends anstatt UI-Monolith

### UI Allgemein
Es gibt mehrere Möglichkeiten das UI zu gestalten. Dabei muss die Entscheidung im Hinblick auf Erweiterbarkeit und Änderbarkeit gefällt werden. Um die Unabhängigkeit der einzelnen Teams auch in Zukunft für das Projekt zu gewährleisten, müssen wir eine komponentenbasierte Lösung finden.

#### UI Varianten

**Frontend Monolith**
Es gibt nur ein UI für alle Mircoservices. Decomposed UI: Jeder Microservice nutzt einen Teil des Frontends.

**Micro Frontends**
Für jede UI-Komponente gibt es ein Micro-Frontend. Die UI-Komponenten werden dann durch eine technische Schnittstelle vereint. So kann jeder Microservice"zusammengebaut" werden. 

**Little Frontends**
Es gibt mehrere UIs, aber weniger als es Microservices gibt. Shared UI: Teile der UI einzelner Microservices werden in Gesamt-UI verwendet (Warenkorb-Widget bspw.).

--> **Re-use vs Decomposition**

## Das DUAL-UV-UI
**Ziel**: Ungewöhnliches Verhalten von DVPs schnellstmöglich der entsprechenden Bezugsperson zu melden.

### Umsetzung

Für unsere Subdomäne ist ein Micro-Frontend sinnvoll, da wir für den Administrator einer Anlaufstelle (z.B. Filialleiter) verwaltende Funktionen zur Verfügung stellen müssen, während wir für die MAS lediglich problemspezifische Funktionen anbieten müssen (Problem = UV tritt auf). Allerdings könnten Menüstruktur und Login Verfahren wiederverwendet werden (evtl. doch little UI?). Dabei wäre ein Rollensystem denkbar, welches durchaus auch für die anderen Subdomänen funktionieren würde. Dabei könnten sich eine MAS, ein Admin oder eine BP mit Nutzerkennung und Passwort einloggen und je nach "Rolle" würden verschiedene Funktionalitäten zur Verfügung gestellt werden. </br>
&rarr; Fachliche Klärung notwendig!!!

Aufgrund der initialen Anforderungen, werden wir für die MAS eine Handy-App zur Verfügung stellen ("Micro-Frontend"). Für die Administrator-Funktionen wäre jedoch eine Web-App z.B. als SPA (Single Page Application) denkbar, da Dateneingaben dort einfacher zu realisieren sind. Diese kann jedoch auch responsive für ein Smartphone designed werden und wäre auch für andere Microservices der anderen Subdomänen nutzbar.

### Funktionen

**MAS**
* UV melden
* DVPs auswählen
* Sprachnachricht aufnehmen
* Abbrechen bzw. Zurück-Funktion
* Verschicktes UVE/Sendungsbestätigung ansehen (ähnlich wie Bestellbestätigung)
* Empfangsbestätigung ansehen
* Versendetes UVE widerrufen???
* Dankenachricht empfangen/ansehen

**AS-Admin**
* AS Daten bearbeiten
* MAS hinzufügen
* MAS bearbeiten
* MAS löschen
* MAS sperren?
* Administrator-Rollen zuteilen? (zB bei Übernahme durch Sohn)

AS Daten
* Name
* Gewerbeart/Branche (evtl. wichtig für BP, um AS zu finden)
* Adresse

MAS Daten
* Vorname
* Nachname
* beschäftigt von-bis (um Zugang zur App für diese Zeit zu ermöglichen)

### Szenario - AS-Admin verwaltet AS
Der Filialleiter der Bäckerei XY möchte die Adresse der AS ändern, da sie (am 15.03.2019) in eine andere Straße umzieht. Im Zuge dessen hat der Filialleiter eine neue Mitarbeiterin angestellt. Diese möchte er neu anlegen, damit sie Zugriff und Login Daten für die MAS-App bekommt.

#### AS-Admin-"Service" UI-Komponenten
* Übersichtsmodus
* Bearbeitungsmodus


![Admin Komponenten](images/Admin-Komponenten.png) <br/>


### Szenario - MAS meldet UV
MAS drückt Button in einer Handy-App, weil sich eine ältere Person merkwürdig verhält. System prüft anhand der von „Draußen-Ortung“ empfangenen Location-Events und der Position der AS, ob das eine DVP sein kann. Wenn sich eine oder mehrere DVPs finden, auf die das zutrifft, dann werden diese Bilder auf der Handy-App darstellt.
Die MAS bestätigt durch Auswählen eines oder mehrerer Bilder, dass es sich um diese DVP(s) handeln kann, und kann zusätzlich noch eine Sprachnachricht mit relevanten Informationen aufnehmen. Daraufhin wird vom System ein Ereignis „Ungewöhnliches Verhalten“ mit den/der DVP-ID ausgelöst.
Nach Behebung der Notlage wird auf dem Handy eine generische Dankenachricht an die MAS angezeigt.

#### MAS-"App" UI-Komponenten
* Menü, Login/Logout
* Infobereich/Bedienungsanleitung
* Button = UV melden
* Auswahlkästchen für DVPs
* Button = SprachnachrichtAufnahme
* Button = Sprachnachricht löschen/Neuer Versuch
* Abbrechen Button/Zurück-Button
* Button = bestätigen/absenden
* Bestätigungsansicht
* Dankenachricht-Anzeige

**Menü**
![Menü Komponenten](images/Menue-Komponenten.png) <br/>

**UV melden**
![UV melden Komponenten](images/UV-melden-Komponenten.png) <br/>

**Dankenachricht**
![Dankenachricht Komponenten](images/DN-Komponenten.png) <br/>

#### Wireframes

**UI Aufteilung**<br/>

![UI Aufteilung](images/UI-Aufteilung.png)<br/>


**Startbildschirm**<br/>

![Standard Screen](images/StandardScreen.png)

**DVPs auswählen**<br/>
![DVPs auswählen und Sprachnachricht aufnehmen](images/selectDVPs.png)

**Sendungsbestätigung**<br/>
![UVE wurde versendet](images/MessageSend.png)

**Dankenachricht**<br/>
![Dankenachrichten ansehen](images/Dankenachricht.png)
