## Little Frontends anstatt UI-Monolith

### UI Allgemein
Es gibt mehrere Möglichkeiten das UI zu gestalten. Dabei muss die Entscheidung im Hinblick auf Erweiterbarkeit und Änderbarkeit gefällt werden. Um die Unabhängigkeit der einzelnen Teams auch in Zukunft für das Projekt zu gewährleisten, müssen wir eine komponentenbasierte Lösung finden.

#### UI Varianten

**Frontend Monolith**
<br/>
Es gibt nur ein UI für alle Mircoservices. Jeder Microservice nutzt Teile des Frontends.

**Micro Frontends**
<br/>
Für jede UI-Komponente gibt es ein Micro-Frontend. Die UI-Komponenten werden dann durch eine technische Schnittstelle vereint. So kann jeder Microservice "zusammengebaut" werden.
<br/>
Decomposed UI: Jeder MS hat seine eigene UI &rarr; Redundanz + Höhere Komplexität, aber intelligente Komponenten + besser an User Journey anpassbar

**Little Frontends**
<br/>
Es gibt mehrere UIs, aber weniger als es Microservices gibt.
<br/>
Shared UI: Teile der UI einzelner Microservices werden in Gesamt-UI verwendet (z.B.:Warenkorb-Widget).

&rarr; **Re-use vs Decomposition**

## Das DUAL-UV-UI

In unserer Subdomäne müssen wir für den Administrator einer Anlaufstelle (z.B. Filialleiter) verwaltende Funktionen zur Verfügung stellen, während wir für die MAS lediglich problemspezifische Funktionen anbieten müssen (Problem = UV tritt auf).
<br/><br/>
Das bedeutet, dass wir aufgrund der initialen Anforderungen für die MAS eine Handy-App zur Verfügung stellen müssen, damit diese Mitarbeiter ein UV melden können. Außerdem brauchen wir ein UI für die AS-Administratoren, damit diese ihre eigene AS mit ihren MAS verwalten können.
* **Ziel A**: Ungewöhnliches Verhalten von DVPs schnellstmöglich der entsprechenden Bezugsperson melden.
* **Ziel B**: AS mit MAS verwalten
<br/>
Eine Menüstruktur und Login Verfahren könnten in beiden Fällen wiederverwendet werden. Ein Rollensystem ist denkbar, welches durchaus auch für die anderen Subdomänen funktionieren würde. Dabei könnten sich eine MAS, ein Admin oder eine BP mit Nutzerkennung und Passwort einloggen und je nach "Rolle" würden unterschiedliche Funktionalitäten zur Verfügung gestellt werden. <br/>
&rarr; Fachliche Klärung notwendig!

### Umsetzung

Die MAS-App, also die Anwendung für das Melden eines UVs durch eine MAS, steht mit ihren [Funktionen](#funktionen) für sich alleine. Sie hat weder in unserer Subdomäne noch in den anderen Subdomänen Überschneidungen bzgl. des UIs. Lediglich das Login Verfahren könnte für andere Microservices wiederverwendet werden.
<br/>Somit muss für diesen Microservice eine eigene UI gebaut werden (eigenes Micro-Frontend). UI-Komponenten könnten jedoch in der späteren Entwicklung von DUAL weiterverwendet und ausgebaut werden (Little UIs), wenn z.B. auch Anwohner/Nachbarn o.Ä. in das Stadtteil-Netzwerk aufgenommen werden würden. <br/>
&rarr; Das heißt die MAS-App hat in erster Instanz ein eigenes UI, jedoch wäre es im Hinblick auf die weitere Entwicklung sinnvoll je nach Fachlichkeit auch ein Little-Frontend (Shared UI) anzubieten, damit diese für andere Microservices wiederverwendbar wären.

Die AS-Admin-Anwendung, um AS und MAS zu verwalten, könnte durchaus als Shared UI realisiert werden, da auch Microservices anderer Subdomänen Admin-Funktionen benötigen. Hier könnte man verschiedene verwaltende UI-Komponenten zur Verfügung stellen. Für die Administrator-Funktionen wäre außerdem eine Web-App z.B. als SPA (Single Page Application) sinnvoll, da Dateneingaben dort einfacher zu realisieren sind. Diese kann jedoch auch responsive für ein Smartphone designed werden und wäre auch für andere Microservices der anderen Subdomänen nutzbar.<br/>

Wichtig hierbei ist, dass beide Anwendungen eine Login-Funktion benötigen. Hierfür wäre ein übergreifendes "Micro-Frontend" denkbar. Das bedeutet, dass auch andere Subdomänen dieses Login-UI wiederverwenden könnten. Die Funktionen würden dann entsprechend der Rolle des Accounts, mit dem sich der Nutzer einloggt, zur Verfügung gestellt werden. Beispiel: Der Filialleiter einer Bäckerei möchte die Bäckerei (AS) verwalten. Gleichzeitig möchte er aber während seiner Schicht ein UV melden können (als MAS). Entsprechend müssten seinem Account die Rolle des AS-Admins und die einer MAS zugeordnet werden, damit ihm diese Funktionen zur Verfügung gestellt werden könnten. <br/>
Diesen Rollensystem könnte auch für weitere Admin-Rollen oder z.B. für die Rolle der Bezugsperson sinnvoll sein.


### Funktionen

#### MAS
* UV melden
* DVPs auswählen
* Sprachnachricht aufnehmen
* Abbrechen bzw. Zurück-Funktion
* Verschicktes UVE/Sendungsbestätigung ansehen (ähnlich wie Bestellbestätigung)
* Empfangsbestätigung ansehen
* ggf. versendetes UVE widerrufen
* Dankenachricht empfangen/ansehen

#### AS-Admin
* AS Daten bearbeiten
* MAS hinzufügen
* MAS bearbeiten
* MAS löschen
* ggf. MAS sperren
* ggf. Administrator-Rollen zuteilen (zB bei Übernahme durch Sohn)

**AS Daten**
* Name
* Gewerbeart/Branche (evtl. wichtig für BP, um AS zu finden)
* Adresse &rarr; bei Umzug schon vorher neue Adresse für das Umzugsdatum definieren

**MAS Daten**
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
MAS drückt Button in einer Handy-App, weil sich eine ältere Person merkwürdig verhält. System prüft anhand der von „Draußen-Ortung“ empfangenen Location-Events und der Position der AS, ob es sich bei der verwirrten Person um eine registrierte DVP handelt. Wenn sich eine oder mehrere DVPs im Umkreis der Anlaufstelle befinden, werden die Bilder dieser DVPs auf der Handy-App dargestellt.

Die MAS bestätigt durch Auswählen eines oder mehrerer Bilder, dass es sich um diese DVP(s) handeln kann. Zusätzlich kann eine Sprachnachricht mit relevanten Informationen aufgenommen werden. Daraufhin wird vom System ein Ereignis „Ungewöhnliches Verhalten“ mit den/der DVP ausgelöst.<br/>
Nach Behebung der Notlage wird auf dem Handy der MAS eine generische Dankenachricht angezeigt.

#### MAS-"App" UI-Komponenten
* Menü, Login/Logout
* Infobereich/Bedienungsanleitung
* Button = UV melden
* Auswahlkästchen für DVPs
* Button = Sprachnachricht-Aufnahme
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
