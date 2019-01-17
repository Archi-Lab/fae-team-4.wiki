## Big Ball of Mud (BBM)
**= Riesiger Software Monolith, Legacy System mit vielen Abhängigkeiten**

* Zirkuläre Abhängigkeiten werden umgangen, anstatt hinterfragt
* Langsame Builds + schlechte Skalierbarkeit
  * Release klappt nicht, erst mit Fix-build
  &rarr; Zeit und Geld geht verloren!
* Fragil (durch Abhängigkeits"salat") &rarr; Jede Änderung ist kritisch

## Was wollen wir erreichen?

* Robustheit + Änderbarkeit &rarr; Software wird **immer** geändert, ist nie "fertig"!
  &rarr; Wettbewerbsvorteil!
  * Open-Closed-Prinzip: geschlossen gegenüber Modifikationen, aber offen gegenüber Erweiterungen
* Unabhängige cross-functional Teams
  * Agile Methoden &rarr; Unternehmenskultur!
  * Technische Basis, um agil zu bearbeiten

**&rarr; Agilität!**

## Wie? - Zwischenziel #1
WOHL-STRUKTURIERTER MONOLITH

#### 1. Vorbedingung: Dependency Disziplin: Ist-Zustand übernehmen
Ist-Zustand = gewachsene Architektur
<br/>&rarr; Es wird schnell unglaublich unübersichtlich
<br/>**&rarr;** Dependency Disziplin, um zu verhindern, dass man wieder beim BBM landet

#### 2.  Vorbedingung: Zwischenziel definieren
Von jetzt auf nachher geht nicht!
Zwischenziel: Viele Komponenten, die einen Shared Kernel haben

#### 3. Vorbedingung: Sicherung des Betriebs
* Integration Tests: End-to-End-Tests
* Atomare Schritte: wieder rückgängig machbar
* Änderungen müssen in alter und in neuer Welt laufen

### Änderungsfähiger Zustand erreicht - Was jetzt?

#### 1. API implementieren: Was darf auf was zugreifen?
**Onion Pattern**
  * frei von jeglicher Framework Logik
  * überall ausführbar, lauffähig in alt und neu
  * plain old Java
  &rarr; Onion: Es wird drum herum gebaut

#### 2. Strangler-Pattern
  * Übergang ohne "Big Bang"<br/>
  * Mit jedem Release ein kleiner Schritt

#### 3. Domänen definieren
  * Was sind die Domänen?
  * Neuer Technologie-Stack
  * Jeder Teil darf sich nur mit einem ganz speziellen Concern beschäftigen

#### 4. Ist-Zustand dokumentieren
  * arc<sup>42</sup>
  * Enterprise Integration Patterns Notation
    * gröber als kleinteilige UML
    * kann Außengrenzen und innere Grenzen eines Systems darstellen
  * UML (aber nur für Teilbereiche)

#### &rarr; Zwischenziel #1 erreicht: Abhängigkeiten sind gekapselt
Es gibt einzelne Maven Artefakte, die aber immer noch gemeinsam deployed werden &rarr; immer noch Monolith!

### Onion-Pattern
1) Domain Model: Keine Frameworks! &rarr; Vendor Lock-In
2) Domain Services: Bestenfalls auch frei von technischen Details &rarr; Fachliche Business Logik in Value Objects (zustandslos!)
3) Application Services: Keine Business Logik, sonder Verschaltung, um Use Cases abzubilden (auch frei von techn. Details)
4) Letzte Schicht: UI, ... greifen alle von außen drauf zu

### Inversion of Control (IoC)

* kein 'autowired' in Beans, sondern per constructor-injection (post-construct)
* nicht im Kern, sondern alles auf der oberen Ebene, in Infrastruktur

### API & Impl

Zirkuläre Abhängigkeiten entstehen aus Unwissenheit und Ignoranz
&rarr; DRY (Don't repeat yourself) vs "WET" (Write everything twice) Aber nur innerhalb der Domäne!

## Wie? - Zwischenziel #2
NEUE LAUFZEITUMGEBUNG UND GETRENNTE DOMÄNEN

Big Picture - die strategische Sicht: </br>
Was ist unser neuer Technologie-Stack? (Betrieb weiterhin nicht beeinträgtigt!)
* Domänenexperten befragen
* Builds unabhängig voneinander machen <br/>
&rarr; Bounded Context wird nicht ganz erreicht, lediglich Annäherung

## Strangler Pattern (nach Fowler)
Beispiel Ist-Zustand: A, B, C, D greifen gegenseitig aufeinander zu
* Schritt 1: Bringe Monolithen in neue Umgebung (lauffähig): Repo = Bean &rarr; C* = Bean
* Schritt 2: "Extrahiere" Microservices aus Monolithen
![Strangler Pattern](images/strangler.png)


___________________________________________________________________________

# Strukturierter Monolith oder Microservices?

_1. Herr Nockemann hat ein Zielbild eines „gut strukturierten Monolithen“ beschrieben._
_Wenn wir Ihnen den MS-Architekturstil nicht vorgegeben hätten, was wäre dann Ihre Wahl für Ihre Subdomäne gewesen? Gut strukturierter Monolith oder Zusammenspiel mehrerer Microservices? Begründen Sie Ihre Wahl, indem Sie die Kriterien, die insbesondere in der Schlussdiskussion genannt wurden, auf Ihre Subdomäne anwenden_

### Für Microservices:
*	Unabhängige Teams: Viele kleine Teams können unabhängig voneinander arbeiten und deployen. (MS können technische Basis bilden, um agil zu arbeiten.)
*	Wahrscheinlichkeit, dass der Monolith so gut strukturiert bleibt, ist relativ gering.
* Änderbar- und Erweiterbarkeit: Microservices sind einfacher und schneller änderbar und können leicht erweitert werden. Beim Monolithen kann jede Änderung ein Risiko bedeuten (fragil vs. stabil). <br/>
&rarr; Wettbewerbsvorteil!
* Schnelle Builds: Durch die "Spaltung" ist jeder MS (in unserem Fall) klein gehalten und kann schneller kompiliert werden.
*	Skalierbarkeit: System muss mit Lastspitzen gut umgehen können &rarr; beim Monolithen 1. schwieriger 2. teuer  
*	Microservices müssen nicht alle denselben Technologiestack nutzen &rarr; Entwickler müssen nicht alle dasselbe Knowhow besitzen

### gegen Microservices:
* Transaktionen: fehlende Transaktionalität von Microservices ist ein Risiko
* Kommunikationsherausforderung: Durch Aufteilung des Teams ist eine "Abkapslung" möglich &rarr; Erhöhter Kommunikationsaufwand! Teams müssen sich gegenseitig austauschen. (Problem bei Monolith ebenfalls vorhanden, jedoch ist hier eine ständige Absprache notwenig, wegen der (zirkulären) Abhängigkeiten.)

GdFd (Gesetz des Falles, dass) wir nicht die Aufgabe bekommen hätten Microservices zu bauen, hätten wir vermutlich einen Monolithen gebaut. Dies jedoch nicht, weil wir überzeugt davon sind, dass dies die bessere Lösung ist, sondern vielmehr, weil wir es so kennen, es also "gewohnt sind".
GdFd wir uns bereits mit Microservices ausgekannt hätten, hätten wir Microservices implementiert, da wir den Ablauf und die Vorteile erkannt und gekannt hätten.

_2. Ist dies eine Frage strategischer oder taktischer Architektur? D.h. ist eine übergreifende
Entscheidung für die gesamte Applikationsdomäne (strategisch) nötig, oder kann jede
Subdomäne ihre Entscheidung unabhängig für sich selbst treffen (taktisch)?_

Strategie = langfristige und grundsätzliche Ausrichtung: Das große Ganze, der Big Plan

Taktik = Mittel, um strategische Ziele zu erreichen: mittelfristig, weniger detailliert

Generell kann das jede Subdomäne für sich selbst entscheiden. Allerdings kann es bei Überschneidungspunkten komplizierter werden Daten, Schnittstellen und dergleichen entsprechend zur Verfügung zu stellen, wenn ein oder mehrere Teams auf Basis eines Monolithen arbeiten. Auf dem Stand, auf dem sich das Projekt im Moment befindet, sollte das allerdings kein größeres Problem darstellen und jede Subdomäne könnte für sich selbst entscheiden (taktisch). Auf lange Sicht (strategisch) ist dies jedoch schwierig, da durch das Hinzukommen neuer Anforderungen und Funktionen immer mehr Abhängigkeiten entstehen könnten und der Monolith (einer Subdomäne) dadurch Gefahr läuft unübersichtlicher zu werden. Die Erweiterbarkeit und Änderbarkeit wäre dadurch gefährdet.
Auf lange Sicht und für das gesamte Projekt bieten Microservices eindeutig mehr Vorteile (siehe oben) als ein "gut strukturierter" Software-Monolith. Generell gilt, je komplexer die Anforderungen und je mehr hinzu kommen, desto schwieriger wird es die "gute Strukturiertheit" des Monolithen zu erhalten. Ergo: desto eher lohnen sich Microservices.

Da das DDD Konzept und Microservices für die meisten neu war bzw sie vorher noch nie damit gearbeitet haben, mag es in manchen Situationen "einfacher" erschienen sein einen Monolithen zu bauen. Taktisch gesehen wäre ein Monolith (pro Subdomäne) also durchaus denkbar gewesen. Strategisch (vor allem für diejenigen, die weiter mit dem Projekt arbeiten müssen) ist die Aufteilung in Microservices aus unserer Sicht absolut sinnvoll. Vor allem auf lange Sicht vereinfacht es den gesamten Entwicklungsprozess. <br/>
Wenn allerdings alle Subdomänen an einem einzigen Monolithen gearbeitet hätten, wäre das zumindest im Kontext der Hochschule und auf der Basis eines Studenten-Teams nicht möglich gewesen, da der Kommunikationsaufwand zu hoch gewesen wäre. Hätte jedoch eine Firma mit einem Team, welches sich an einem Ort befindet, den Auftrag gehabt, wäre ein Monolith zwar in Frage gekommen (wird schließlich in der Praxis noch oft so umgesetzt), jedoch würden auch hier die Vorteile von Microservices gegenüber denen bei einem Monolithen überliegen. Auf lange Sicht (strategisch) sind Microservices die bessere Lösung.
