Wolf Schlegel & Niko Hellwig (ThoughtWorks)

## Micro frontends over UI monoliths

* Monolithen besitzen schlechte Skalierbarkeit
* Microservices in autonomen Teams, unabhängig austauschbar und aktualisierbar

#### Headless vs. Headfull Microservices
* Headless
  * Alle Microservices werden unter einer (oder mehrerer bei _Little frontends_) UIs vereint (4 Teams)
    * _Big UI monolith_: **alle** Microservices teilen sich eine UI  
    ![Big UI monolith](images/ui_big_ui_monolith.svg)
    * _Little frontends_: **mehrere** Microservices teilen sich eine UI (aber nicht alle)  
    ![Little frontends](images/ui_little_frontends.svg)
  * Abhängigkeiten zwischen Teams
  * Teams müssen aufeinander _warten_
* Headfull
  * Alle Microservices besitzen ihre eigene UI (durch techn. Schicht vereint, 3 Teams)
  * Einigkeit in techn. Wahl
  * Teams können unabhängig voneinander arbeiten
    * _Decomposed UI_: jeder Microservice besitzt seine **eigene, unabhängige** UI (A, B, C)  
    ![Decomposed UI](images/ui_decomposed_ui.svg)
    * _Shared UI_: teile der UI einzelner Microservices werden in **anderen UIs** verwendet (z.B.: Warenkorb-Widget)  
    ![Decomposed UI](images/ui_shared_ui.svg)
      * A und B nutzen Komponenten aus A, B und C
      * C, D und E nutzen Komponenten aus C, D, E und A

#### Auswahl? Three layer of architecture prinicples
* Time to markent + user experience (UX)
* autonomous teams + macro/micro architecture
* Stateless serices + share nothing + RESTful

**&rarr; which flavor provides more business value?**

**APIs over BFFs**
* Backend for frontends
* Self-contained systems

**&rarr; Service APIs are mandatory and BFFs are optional**

### Implementierung von Micro-Frontends
* Einfache Integration
    * iFrames als Micro-Frameworks
      * Frameset (veraltet in HTML5)
   * SSI (Server Side Includes)
   * Portal Page (Alternative zu Shared-Header)
   * Reverse-Proxy mit Shared-Header
* Tiefergehende Integration
   * Single-Page-App mit Komponenten (Geteiltes oder als Extra Team)
     * Small Components (Slices)
       * invoice.js, order.js, customer.js -> app.js -> automatisierte Tests -> deploy
     * Large Components (Views)
     * Runtime Module Loading
       * SOFE Library
       * Manifest
     * Integration - Frontend only
       * Beispiel: React Properties
     * Kommunikation zwischen iFrames
     * postMessge / eventListener
     * EventBus
 * Backend direct
    * geringerer Payload
    * keine Business-Logik (!)

### Sonstige
* nginx SSI
* ngx_pagespeed, kombiniert Header-Elemente wie JS and CSS
* Shared SCSS als Abhängigkeiten nutzen
* Getrennte GIT-Repositories (einzelenes GIT-Repository ist Worst-Case)
* little frontends (50% Zeitersparnis)
  * _navigation service_ für gemeinsame Navigation (mit API)
  * gehört einem Team (statisch/wenig dynamisch)
* microservices envy
  * Abwägung ob microservices / micro frontends sinnvoll?

**&rarr; What is the business value?**
