## Micro frontends anstatt UI-Monolithen

### UI Allgemein
Es gibt mehrere Möglichkeiten das UI zu gestalten. Dabei muss die Entscheidung im Hinblick auf Erweiterbarkeit und Änderbarkeit gefällt werden. Um die Unabhängigkeit der einzelnen Teams auch in Zukunft für das Projekt zu gewährleisten, müssen wir eine komponentenbasierte Lösung finden.
**Ziel**
Ungewöhnliches Verhalten von DVPs schnellstmöglich der entsprechenden Bezugsperson zu melden.

#### UI Varianten

* Frontend Monolith
* Micro Frontends:    alle Microservices besitzen ihre eigene UI (durch techn. Schicht vereint, 3 Teams)
* Little Frontends:   mehrere Microservices teilen sich eine UI (aber nicht alle)

#### UI Formen
* Little UI
* Shared UI: Teile der UI einzelner Microservices werden in Gesamt-UI verwendet (Warenkorb-Widget bsp.)

Small Components (Slices)
Large Components (Views)

### UI-Komponenten

* Button ID=UV melden
* Button + ID=SprachnachrichtAufnahme
* Auswahlkästchen für DVPs
* Button ID=bestätigen/absenden

### Funktionen
* UV melden
* Sprachnachricht aufnehmen
* DVPs auswählen
* Dankenachricht empfangen/ansehen

### Szenario
MAS drückt Button in einer Handy-App, weil sich eine ältere Person merkwürdig verhält. System prüft anhand der von „Draußen-Ortung“ empfangenen Location-Events und der Position der AS, ob das eine DVP sein kann. Wenn sich eine oder mehrere DVPs finden, auf die das zutrifft, dann werden diese Bilder auf der Handy-App darstellt.
Die MAS bestätigt durch Auswählen eines oder mehrerer Bilder, dass es sich um diese DVP(s) handeln kann, und kann zusätzlich noch eine Sprachnachricht mit relevanten Informationen aufnehmen. Daraufhin wird vom System ein Ereignis „Ungewöhnliches Verhalten“ mit den/der DVP-ID ausgelöst.
Nach Behebung der Notlage wird auf dem Handy eine generische Dankenachricht an die MAS angezeigt.
