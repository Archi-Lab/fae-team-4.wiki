# Container & Execution Environment

Fokus auf Infrastruktur (bei Microservices-Architecture bzw. Verteilte Systeme)

Generell: Microservices müssen gut skalierbar sein.

&rarr; Man muss sie nach Bedarf einsetzen können.

&rarr; Benötigt entsprechende Technologien<br />
Infrastruktur in:
1)	Development (Entwicklung)
2)	Run (Betrieb): Leistung nach Bedarf
## Infrastruktur für Microservices
### Hardware
1)	Rechenleistung: CPU/Speicher
2)	OS/Betriebssystem
3)	Network: Internetverbindung, Bandwidth
4)	Storage: Festplattenspeicher
5)	Energie + Kühlung
6)	Physical Hosting + Testumgebung
### Software
1)	Software Stacks
2)	Konfiguration
3)	Sicherheit: Berechtigungen, Benutzerkonten
4)	Networking: Firewalls, Internetzugangsbeschränkung/-gewährung
5)	Monitoring + Alerting
### Operation Services (Serviceleistungen)
1)	Provisioning: Bereitstellung von Gerätschaften
2)	Change Management: Mechanismus, um zu definieren was bereitgestellt werden muss
3)	Backup/Restore (-System)
4)	(Patch) Management: Einspielen etc.
5)	Support (ggf. 24/7)
## Geschichte der Infrastruktur
Wie die Umgebungen immer schneller verfügbar wurden <br />
1-3: on-premise 4-6: on-demand
1)	Bare metal
2)	Virtual Machines: Mehr Flexibilität, aber noch sehr aufwändig
3)	IaaS, PaaS, SaaS: Cloud Migration immer noch aufwändig
4)	(Virtual) private/hybrid Cloud: Vollautomatisierung! 1. Sofort verfügbar 2. Pay as you go
5)	Container: Virtualisierungstechnik, die sich wie eine Anwendung verhält <br />
<br /> &rarr; schnelle Start- und Stoppbarkeit + wie VM, weil Abgeschlossenheit
6)	Orchestrated Clusters: System aus mehreren Containern
### Beispiel
(Empfindliche) Daten nicht in der Cloud, sondern redundant lokal gespeichert (Zugriffskontrollen)
## Containers & Docker
### What is it?
Container „funktioniert“ (nur) ohne Hypervisor
-	Verhält sich vielmehr wie eine Anwendung auf einem Host-System
-	Startet schneller, weil kein OS (wie bei VM) hochgefahren werden muss
-	Namespaces: Prozesse bekommen unterschiedliche Sicht aufs System  <br /> &rarr; Layer für Dateisystem: Union File System
-	Controlgroups: Speicher + Rechenleistung begrenzen: Ressourcen an einzelne Prozesse vergeben + beschränken
### How?
1)	Docker Hubs: Images
2)	docker run: lädt runter und startet container
3)	use: mit Container verbinden + Abfage machen
4)	docker stop: stoppt Container

-	Laufzeitumgebung + Images
&rarr; Man kann es einfach ausprobieren und wieder wegschmeißen
-	1 Container = 1 Image = 1 Prozessbaum
-	Container und Images kann man getrennt löschen
-	Docker Registry: Dort werden Images „gespeichert“
### Alternativen zu Docker:
-	Rocket (höhere Sicherheit)
-	LXD (schlanker)
-	Windows Containers
### When?
1)	Development: schnell Services, OpenSource SW etc. bekommen
2)	Production: Hängt davon ab, was und wo man es einsetzt
3)	Microservices: Extrem hilfreich oder Mischung aus Containern und VMs (Container: einschränkend, aber hocheffizient. VM: Mehr Freiheiten, aber weniger effizient)
### Why?
-	Agilität
-	DevOps
-	Cloud
-	Microservices (Architektur)
-	Docker als Produkt ist einfach zugänglich im Gegensatz zu allem anderen
Wrap up: Unterschied in Betrieb und Entwicklung
## DevOps
### What’s the Problem?
Betrieb: Sorgt dafür, dass alles läuft &rarr; Stetigkeit

in Konflikt mit

Entwicklung: An Änderungen und Optimierung interessiert

&rarr; Kulturwandel DevOps: Entwicklung und Betrieb arbeiten zusammen

### Working Model
- Plan
- Build
- Continuos Integration
- Deploy
- Operate
- Continuos Feedback

&rarr; beginnt dann wieder bei 1) Plan

* Am echten Betrieb orientiert
* Ständige Verbesserung
* Bei Microservices kritischer, weil es so viele Berührungspunkte gibt

### CI/CD Pipeline (z.B. mit Jenkins)
Pipeline = Schrittfolge/Stages

&rarr; Kann mit CI-Server laufen
* Jenkins File (git)
* Deklarative Pipeline

&rarr; Microservices laufen ggf. mit unterschiedlichen Frameworks (JDK etc.)

&rarr; Auf CI-Server müssen alle relevanten Programme laufen &rarr; Problem!

&rarr;Deshalb Docker!
* Mehrere Microservices parallel im Zusammenspiel testen
* Es müssen dieselben Tests in der EW-Umgebung/Test/Docker sein!

## Orchestration
* Viele Services nebeneinander (Microservices)
* Services in beliebiger Zahl auf verschiedenen Maschinen betreiben können.
* Viele Maschinen, viele Container (z.B. bei Ticketverkauf)

&rarr; Automatisiertes Scaling nötig!

&rarr; Deshalb Container Orchestrierung
* Docker Compose: Mehrere Services an einem Stück konfigurieren z.B. Dienste wie Kafka, Apache, Webservice etc. in YAML-Datei
* Auf mehreren Maschinen: Docker swarm oder Kubernetes, weil unabhängig von Technologien und Anwendungen. Kubernetes wird empfohlen. Es entwickelt sich aktuell zum Industriestandard. Die Weiterentwicklung von Docker swarm stockt. Zudem zeigt die Entwicklung von Docker eine Tendenz zur Zusammenarbeit mit Kubernetes.

&rarr; Container Orchestrierung wird jedoch wahrscheinlich nicht für das Projekt relevant werden.

## Empfehlung für unser Projekt
* einen Container für einen Microservice
* ggf. Ergänzung um VM, falls Software eingesetzt wird, die nicht für die Cloud entwickelt wurde (z.B. Oracle-DB)
