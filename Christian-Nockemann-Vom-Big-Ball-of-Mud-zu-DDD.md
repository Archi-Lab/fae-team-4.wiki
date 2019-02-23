## Big Ball of Mud (BBM)
**= Riesiger Software Monolith, Legacy System mit vielen Abhängigkeiten**

* Zirkuläre Abhängigkeiten werden umgangen, anstatt hinterfragt
* Langsame Builds + schlechte Skalierbarkeit
  * Release klappt nicht, erst mit Fix-build
  &rarr; Zeit und Geld geht verloren!
* Fragil (durch Abhängigkeits"salat") &rarr; Jede Änderung ist kritisch

## Was wollen wir erreichen?

* Robustheit + Änderbarkeit <br />&rarr; Software wird **immer** geändert, ist nie "fertig"!
  <br />&rarr; Wettbewerbsvorteil!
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
3) Application Services: Keine Business Logik, sondern Verschaltung, um Use Cases abzubilden (auch frei von techn. Details)
4) Letzte Schicht: UI, ... greifen alle von außen drauf zu

### Inversion of Control (IoC)

* kein 'autowired' in Beans, sondern per constructor-injection (post-construct)
* nicht im Kern, sondern alles auf der oberen Ebene, in Infrastruktur

### API & Impl

Zirkuläre Abhängigkeiten entstehen aus Unwissenheit und Ignoranz
</br> &rarr; DRY (Don't repeat yourself) vs "WET" (Write everything twice) Aber nur innerhalb der Domäne!

## Wie? - Zwischenziel #2
NEUE LAUFZEITUMGEBUNG UND GETRENNTE DOMÄNEN

Big Picture - die strategische Sicht: </br>
Was ist unser neuer Technologie-Stack? (Betrieb weiterhin nicht beeinträchtigt!)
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
*	Microservices müssen nicht alle denselben Technologiestack nutzen &rarr; Entwickler müssen nicht alle dasselbe Knowhow besitzen
*	Technische Schulden: Die Wahrscheinlichkeit, dass der Monolith so gut strukturiert bleibt und technische Schulden nicht wieder entstehen, ist relativ gering.
* Änderbar- und Erweiterbarkeit: Microservices sind einfacher und schneller änderbar und können leicht erweitert werden. Beim Monolithen kann jede Änderung ein Risiko bedeuten (fragil vs. stabil). <br/>
&rarr; Wettbewerbsvorteil!
* Schnelle Builds: Durch die "Spaltung" ist jeder MS (in unserem Fall) klein gehalten und kann schneller kompiliert werden.
*	Skalierbarkeit und Verteilbarkeit: System muss mit Lastspitzen gut umgehen können &rarr; beim Monolithen 1. schwieriger 2. teuer  


### gegen Microservices:
* Transaktionen: fehlende Transaktionalität von Microservices ist ein Risiko
* Kommunikationsherausforderung: Durch Aufteilung des Teams ist eine "Abkapslung" möglich &rarr; Erhöhter Kommunikationsaufwand! Teams müssen sich gegenseitig austauschen. (Problem bei Monolith ebenfalls vorhanden, jedoch ist hier eine ständige Absprache notwendig, wegen der Abhängigkeiten.)
* Tests: Es entsteht ein erheblicher Mehraufwand durch die Koordination von Tests zwischen den Mircoservices. 

Gesetz des Falles, dass wir nicht die Aufgabe bekommen hätten Microservices zu bauen, hätten wir vermutlich einen Monolithen gebaut. Dies jedoch nicht, weil wir überzeugt davon sind, dass dies die bessere Lösung ist, sondern vielmehr, weil wir es so kennen, es also "gewohnt sind".
Wenn wir uns bereits mit Microservices ausgekannt hätten, hätten wir Microservices implementiert, da wir den Ablauf und die Vorteile erkannt und gekannt hätten.

_2. Ist dies eine Frage strategischer oder taktischer Architektur? D.h. ist eine übergreifende
Entscheidung für die gesamte Applikationsdomäne (strategisch) nötig, oder kann jede
Subdomäne ihre Entscheidung unabhängig für sich selbst treffen (taktisch)?_

* Strategie = langfristige und grundsätzliche Ausrichtung: Das große Ganze, der Big Plan
* Taktik = Mittel, um strategische Ziele zu erreichen: mittelfristig, weniger detailliert

Die Entscheidung, ob das gesamte Projekt "GPS Schuhsohle" als gemeinsamer Monotlith implementiert werden soll, ist eine strategische Entscheidung. Alle Teams müssen diese Entscheidung gemeinsam für die gesamte Applikationsdomäne treffen.
Fällt die strategische Entscheidung auf Mircoservices, kann jedes Team für die eigene Subdomäne entscheiden, ob es diese als Monolithen oder als Microservice umsetzen möchte. Dies ist eine taktische Entscheidung.

Generell kann also jede Subdomäne für sich selbst entscheiden (taktisch). Allerdings kann es bei Überschneidungspunkten komplizierter werden Daten, Schnittstellen usw. entsprechend zur Verfügung zu stellen, wenn ein oder mehrere Teams auf Basis eines Monolithen arbeiten. Auf dem heutigen Stand des Projektes sollte dies allerdings noch kein Problem darstellen . <br/>
&rarr; Ja, jede Subdomäne kann rein theoretisch für sich selbst entscheiden. Sinnvoll ist jedoch eine gemeinsame Entscheidung für Microservices, um deren Vorteile voll ausschöpfen zu können. <br/>
&rarr; Ein gemeinsamer Monolith wäre extrem schwer umsetzbar gewesen, da Abhängikeiten und Transaktionalität sehr viel Abstimmung und Kommunikation erfordert hätten (was vor allem im Kontext der Hochschule kaum möglich gewesen wäre).<br/>
&rarr; Auf lange Sicht (strategisch) ist ein Monolith (innerhalb einer Subdomäne) weniger geeignet, da durch das Hinzukommen neuer Anforderungen und Funktionen immer mehr Abhängigkeiten entstehen. Dadurch läuft der Monolith Gefahr unübersichtlicher zu werden. Die Erweiterbarkeit und Änderbarkeit wäre dadurch gefährdet.
<br/>
Für das gesamte Projekt bieten Microservices daher eindeutig mehr Vorteile (siehe oben) als ein "gut strukturierter" Software-Monolith. Generell gilt, je komplexer die Anforderungen und je mehr hinzu kommen, desto schwieriger wird es die "gute Strukturiertheit" des Monolithen zu erhalten. Das bedeutet: desto eher lohnen sich Microservices bzw. ist eine Aufteilung in Microservices sinnvoll.
