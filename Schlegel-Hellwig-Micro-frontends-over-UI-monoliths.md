## Micro frontends over UI monoliths
**21. Dezember 2018**  
Wolf Schlegel & Niko Hellwig (ThoughtWorks)

* Monolithen besitzen schlechte Skalierbarkeit
* Microservices in autonomen Teams, unabhängig austauschbar und aktualisierbar

##### Headless vs Headfull Microservices
* Headless
  * Alle Microservices werden unter einer UI vereint (4 Teams)
    * alternativ: _little frontends_: mehrere Microservices teilen sich eine UI (aber nicht alle)
  * Abhängigkeiten zwischen Teams
  * Teams müssen aufeinander _warten_
* Headfull
  * Alle Microservices besitzen ihre eigene UI (durch techn. Schicht vereint, 3 Teams)
  * Einigkeit in techn. Wahl
  * Teams können unabhängig voneinander arbeiten
    * _Shared ui_: teile der UI einzelner Microservices werden in Gesamt-UI verwendet (Warenkorb-Widget bsp.)

#### Auswahl? Three layer of architecture prinicples
* Time to markent + user experience (UX)
* autonomous teams + macro/micro architecture
* Stateless serices + share nothing + RESTful

**&rarr; which flavor provides more business value?**

**APIs over BFFs**
* Backend for frontends
* Self-contained systems

**&rarr; Service APIs are mandatory and BFFs are optional**

### Implement micro frameworks
* Einfache Integration
  * iFrames als Micro frameworks
    * Frameset (deprecated in HTML5)
 * SSI (Server Side Includes)
 * Portal Page (Alternative zu Shared-Header)
   *
 * Reverse proxy mit Shared-Header
* Tiefergehend
 * Single-Page-App mit Komponenten (Shared oder extra Team)
   * Small Components (Slices)
     * invoice.js, order.js, customer.js -> app.js -> automated tests -> deploy
   * Large Components (Views)
   * Runtime Module Loading
     * Sofe Library
     * Manifest
    * Integration - Frontend only
     * Beispiel: React Properties
    * Kommunikation zwischen iFrames
     * postMessge/eventListener
   * EventBus
 * Backend direct
   * geringerer Payload
   * keine Business-Logik (!)

### Sonstige
* nginx SSI
* ngx_pagespeed combines head elemenets, JS and CSS
* Shared SCSS included as dependencies
* single git repo (worstcase)
* little frontends (50% Zeitersparnis)
  * navigation service für gemeinsame Navigation (mit API)
  * gehört einem Team (statisch/wenig dynamisch)
* microservices envy
  * Abwägung ob microservices / micro frontends sinnvoll?

**&rarr; What is the business value?**
