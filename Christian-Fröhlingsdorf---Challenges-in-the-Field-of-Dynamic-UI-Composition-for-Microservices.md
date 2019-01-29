# Challenges in the Field of Dynamic UI Composition for Microservices - Christian Fröhlingsdorf

## Monolith zu Microservices bei REWE Digital
  - Tribes aufgeteilt in Teams
  - Teams mit T Shape Entwicklern, jedes Team kann so möglichst viel abdecken

### Problem
  - Wie kann man das Frontend skalieren?
  - Monolith mit vielen Entwicklern funktioniet nicht gut
  - Microservices funktionieren gut im Backend
  - Kann man Frontend genauso skalieren?

### Solutions
  - Einzelne Single Page App
    - Weiterhin nur ein Repo, skaliert nicht
    - Nicht dynamisch, keine kundenspezifischen Anpassungen bei Auslieferung
  - Jeder Microservice hat eigene Micropages
    - keine wirkliche Entkopplung (Warenkorb ist z.B. überall)
    - konsistente Gestaltung schwierig


```
Services do not share code
Services do not share databases
```

-> Lösung: Frontend besteht aus Templates (Grundrezept) und dynamischem Content (Fragments)

## Challenges bei UI Composition

## Dynamic UI Composition

![REWE DUC](images/REWE_DUC.jpg)

### Ablauf
1. Request kommt rein
2. Route rausfinden und "Hauptrezept finden" (Route matcht auf Microservice)
3. Rezept (HTML) kommt zurück, wird geparsed und Fragment-Tags (Veweise auf
   andere µS) werden genauso verarbeitet
4. Antwort wird an den Browser zurückgeschickt

  - Fast jeder Teil der Webseite besteht aus einem eigenen Call, der vom zugehörigen µS verarbeitet wird
  - Ein Team stellt alle ihre Funktionen bereit (z.B. Warenkorb und zugehörige Buttons)


## Herausforderungen 
### Simplicity & Maintainability
  - von Grund auf Entkoppeln und dies mit allen Services unterstützen
  - Soweit wie möglich an HTML Standards halten, nicht alles neu erfinden
  - Vereinfacht viele Probleme und schafft gemeinsame Basis

### Routes

  - Dynamische Routen
  - immer volle URLs (Performance, URLs müssen nicht zusammengebaut werden,
    müssen nicht mehr interpretiert werden)
  - Parameter in dynamischen Routen
  - parraleles Auflösen von includes, rendern muss aber seriell sein

### Templates & Includes

  - CSS und JS müssen scoped werden, um ungewünschte Vermischung beim Design zu vermeiden
  - mit HTTP2 ist es gut möglich viele assets effizient zu liefern

## Migration
  - Alten Monolithen so lange wie nötig als Fallback behalten
  - Wenn im neuen Shop eine URL nicht aufgelöst werden kann, wird die URL an den alten Shop weitergeleitet

## Performance
  - "Time to first bite" ist wichtigste Metric
  - Leidet unter dynamischem Zusammenbau, gerade bei hohem Load
  - Event Lag in NodeJS
  - Fragments einzeln cachen (sub fragments können sich ändern)


## Key results

  - Gute Entkopplung kann erreicht werden
  - Skaliert gut
  - Gateway erlaubt zentrales Tracking, Logging, etc.
  
  - Granularität entscheidet über Aufwand
  - Teams sind extrem autonom
  - Ausliefern wird etwas schwerer
  - Fragments lassen sich leicht testen, Gesamtlandschaft schwerer
