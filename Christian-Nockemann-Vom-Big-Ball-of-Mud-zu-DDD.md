## Big Ball of Mud (BBM)
**= Riesiger Software Monolith, Legacy System mit vielen Abhängigkeiten**

* Zirkuläre Abhängigkeiten werden umgangen anstatt hinterfragt
* Langsame Builds + schlechte Skalierbarkeit
  * Release klappt nicht, erst mit Fix-build
  &rarr; Zeit und Geld geht verloren!
* Fragil (durch Abhängigkeits"salat") &rarr; Jede Änderung ist kritisch

## Das wollen wir ändern

* Robustheit + Änderbarkeit &rarr; Software wird **immer** geändert, ist nie "fertig"!
  &rarr; Wettbewerbsvorteil!
  * Open-Closed-Prinzip: geschlossen gegenüber Modifikationen, aber offen gegenüber Erweiterungen
* Unabhängige cross-functional Teams
  * Agile Methoden &rarr; Unternehmenskultur!
  * Technische Basis, um agil zu bearbeiten

**&rarr; Agilität!**

## Wie? - Zwischenziel #1

#### 1. Dependency Disziplin: Ist-Zustand übernehmen
Ist-Zustand = gewachsende Architektur
&rarr; Es wird schnell unglaublich unübersichtlich
**&rarr;** Dependency Disziplin, um zu verhindern, dass man wieder beim BBM landet

#### 2. Zwischenziel definieren
Von jetzt auf nachher geht nicht!
Zwischenziel: Viele Komponenten, die einen Shared Kernel haben

#### 3. Sicherung des Betriebs
* Integration Tests: End-to-End-Tests
* Atomare Schritte: wieder rückgängig machbar
* Änderungen müssen in alter und in neuer Welt laufen

## Änderungsfähiger Zustand erreicht - Was jetzt?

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

## Onion-Pattern
1) Domain Model: Keine Frameworks! &rarr; Vendor Lock-In
2) Domain Services: Bestenfalls auch frei von technischen Details &rarr; Fachliche Business Logik in Value Objects (zustandslos!)
3) Application Services: Keine Business Logik, sonder Verschaltung, um Use Cases abzubilden (auch frei von techn. Details)
4) Letzte Schicht: UI, ... greifen alle von außen drauf zu

## Inversion of Control (IoC)

* kein 'autowired' in Beans, sondern per constructor-injection (post-construct)
* nicht im Kern, sondern alles auf der oberen Ebene, in Infrastruktur

## API & Impl

Zirkuläre Abhängigkeiten entstehen aus Unwissenheit und Ignoranz
&rarr; DRY (Don't repeat yourself) vs "WET" (Write everything twice) Aber nur innerhalb der Domäne!

## Zwischenziel #2
Big Picture - die strategische Sicht

Was ist unser neuer Technologie-Stack? (Betrieb weiterhin nicht beeinträgtigt!)
* Domänenexperten befragen
* Builds unabhängig voneinander machen <br/>
&rarr; Bounded Context wird nicht ganz erreicht, lediglich Annäherung

## Strangler Pattern (nach Fowler)
Beispiel Ist-Zustand: A, B, C, D greifen gegenseitig aufeinander zu
* Schritt 1: Bringe Monolithen in neue Umgebung (lauffähig): Repo = Bean &rarr; C* = Bean
* Schritt 2: "Extrahiere" Microservices aus Monolithen
![Strangler Pattern](images/strangler.png)

# Strukturierter Monolith oder Microservices?

_1. Herr Nockemann hat ein Zielbild eines „gut strukturierten Monolithen“ beschrieben.
Wenn wir Ihnen den MS-Architekturstil nicht vorgegeben hätten, was wäre dann Ihre Wahl für Ihre Subdomäne gewesen?
Gut strukturierter Monolith oder Zusammenspiel mehrerer Microservices?
* Begründen Sie Ihre Wahl, indem Sie die Kriterien, die insbesondere in der Schlussdiskussion genannt wurden, auf Ihre Subdomäne anwenden_

### Für Microservices:
*	mehrere Teams &rarr; unabhängig voneinander arbeiten und deployen
*	Wahrscheinlichkeit, dass der Monolith so gut strukturiert bleibt, ist relativ gering.
*	Skalierbarkeit: System muss mit Lastspitzen gut umgehen können &rarr; beim Monolithen 1. schwieriger 2. teuer  
*	Microservices müssen nicht alle denselben Technologiestack nutzen, Entwickler müssen nicht alle dasselbe Knowhow besitzen

### Für Monolithen:
* Transaktionen: fehlende Transaktionalität von Microserices ist ein Risiko bei Mircoservices

_2. Ist dies eine Frage strategischer oder taktischer Architektur? D.h. ist eine übergreifende
Entscheidung für die gesamte Applikationsdomäne (strategisch) nötig, oder kann jede
Subdomäne ihre Entscheidung unabhängig für sich selbst treffen (taktisch)?_
