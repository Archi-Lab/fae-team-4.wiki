# Microservice Migration in a Brownfield - Ansgar Brauner
Im Folgenden werden die für unser Projekt wichtigsten Kernaspekte des Vortrags zusammengefasst.

## Richtungsweisung für enwickelnde Teams

### Design Goals
Designentscheidungen sollten dezentralisiert werden, sodass Teams möglichst unabhängig entscheiden können. Teams sollten dabei aus fachlichen Grenzen resultieren, wobei die gewünschte Architektur Organisationsstrukturen bestimmen sollte. 
Bei der Teamzusammenstellung sollte darauf geachtet werden, dass möglichst jeder Entwickler des Teams grundlegende Verständnisse in allen Bereichen (Bsp: Frontend, Backend, Datenbanken, Deployment) aufweist. Darüber hinaus sollte jedes Teammitglied ein besonderes Verständnis für eines der Gebiete aufweisen (T-Shape Developer), damit jenes Teammitglied den anderen Entwicklern als Wegweiser bei Architekturentscheidungen dienen kann und alle neues Wissen aneignen können.

### Architekturkonzepte
#### Autonomy
Services müssen möglichst autark sein und unabhängig voneinander deployed werden. Dazu zählt unter anderem Fehlerisolierung.
#### Automation
Services müssen horizontal skaliert werden können. Von Beginn an sollten mindestens zwei Instanzen des Services zum Testen genutzt werden, um Skalierbarkeit zu gewährleisten. Tests und Deployment passieren dabei vollautomatisch, um wichtige Zeit einsparen zu können.
#### Communication
Services müssen REST-Paradigmen einhalten und standardisierte Kommunikation nutzen. Asynchrone Interservice-Kommunikation sollte bevorzugt verwendet werden, um eine erhöhte Fehlertoleranz zu gewährleisten. Außerdem kann ein Service mehr als eine REST-API implementieren, um beispielsweise UI-Elemente für Dynamic Frontend Composition zur Verfügung zu stellen.

### Guides
Um eine gewisse Softwarequalität sicherzustellen, müssen gewisse Rahmenbedingungen in Form von Regeln gegeben sein. Diese Regeln werden mittels MUST, SHOULD, COULD (RPC 2119) formuliert. Eine Regel könnte beispielsweise lauten: REST-Services müssen mindestens REST-Maturity-Level 2 entsprechen.

## Dynamic Frontend Composition
Im Gegensatz zum Frontend-Monolithen kann das Frontend in einer Microservice-Landschaft mittels Dynamic UI Composition mithilfe von beispielsweise DUC zusammengebaut werden. Jeder Microservice stellt dabei ein UI-Element zur Verfügung, welches in den Gesamtkontext integriert wird.


## Quellen/Links:
Ansgar Brauner Präsentationsfolien <br />
https://speakerdeck.com/rattakresch/a-competitive-food-retail-architecture-with-microservices <br />
Github Beispielprojekt <br />
https://github.com/rewe-digital/integration-patterns <br />
