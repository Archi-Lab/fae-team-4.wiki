# REST - Oliver Drotbohm 
Im Folgenden werden die für unser Projekt wichtigsten Kernaspekte des Vortrags zusammengefasst.
### Idempotenz
Eine Anfrage ist Idempotent, wenn mehrere aufeinanderfolgende Anfragen zum selben Ergebnis zuführen, dass auch eine einzelne Abfrage erzielen würde. Dies ist z.B. wichtig, wenn beim Update einer Ressource die Verbindung unterbrochen wird. Der Client erhält keine Rückmeldung, ob die Ressource auf dem Server aktualisiert wurde. Wenn die Methode aber Idempotent ist, kann der Client ohne Bedenken das Update erneut ausführen.

_Get_ (und Head) sollte keine Repräsentation einer Ressource verändern und ist deshalb Idempotent.

_Post_ ist nicht Idempotent, da bei jedem Aufruf eine neue Ressource erzeugt wird.

_Put_ ist (normalerweise) Idempotent, da Put verwendet wird um eine Ressource upzudaten. Nach dem ersten Aufruf dieses Updates haben alle folgenden (mit identischem Inhalt) keinen Einfluss mehr.
## Hypermedia
### Business Logik im Server
Das Ziel ist es, Business Logik möglichst im Server zu behalten und nur das absolut nötigste in den Clients selbst zu implementieren. Dadurch sollen der Arbeitsaufwand und die Anpassbarkeit erhöht werden. Im Idealfall müssen Funktionsänderungen oder neue Features nur im Server implementiert werden. Dies kann z.B. mittels HATEOS umgesetzt werden.
### HATEOAS
HATEOAS (Hypermedia As The Engine Of Application State) beschreibt ein Designpattern. Dieses beschreibt einen Ansatz, um möglichst viel Logik im Server zu behalten und nicht in die Clients replizieren zu müssen. 
Der Client fragt beim Server an, welche Aktionen für seinen aktuellen Zustand gültig sind. Abhängig von der Antwort des Servers werden die entsprechenden Buttons in der UI angezeigt und mit der hinterlegten Aktion verknüpft. Zur Umsetzung kann HAL verwendet werden.
### HAL
HAL (Hypertext Application Language) ist ein Format, um dem Client den Zugriff auf Ressourcen zu erleichtern. Dabei erhält der Client eine JSON Liste mit Links (ID: href) worüber er die Ressourcen abfragen kann. Dadurch müssen die URIs nicht fest im Client hinterlegt sein, sondern können nach Bedarf beim Server angefragt werden. Dadurch ist es auch möglich die URIs auf dem Server zu ändern, ohne das dies Auswirkungen auf die Clients hat.

## Sonstige Weisheiten
### DDD sollte explizit und nicht implizit sein.
Beispiel: Für die Darstellung einer PLZ sollte ein eigenes Objekt erstellt werden und diese nicht einfach als Integer gespeichert werden. Dadurch kann davon ausgegangen werden, dass das PLZ-Objekt immer eine gültige PLZ darstellt.

### Verlinkung by ID und nicht Reference
Aggregates sollten über den Bounded Context hinweg nur über ihre ID verlinkt werden und keinen direkten Objektverweis enthalten, um unnötig große Strukturen bei der Umwandlung in z.B. JSON zu vermeiden.

## Quellen/Links:
Oliver Drotbohm (früher Gierke) <br />
Präsentationsfolien <br />
https://speakerdeck.com/olivergierke <br />
https://speakerdeck.com/olivergierke/rest-beyond-the-obvious-api-design-for-ever-evolving-systems <br />
https://speakerdeck.com/olivergierke/ddd-and-rest-domain-driven-apis-for-the-web-5 <br />

Github Projekte <br />
https://github.com/odrotbohm/ <br />
https://github.com/odrotbohm/spring-hateoas-sample <br />
https://github.com/odrotbohm/spring-restbucks
