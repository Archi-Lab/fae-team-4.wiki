## Wechsel der Datenbank: von H2 zu postgres
Jeder Microservice wurde um einen Postgres Container erweitert, um von H2 (In-Memory) auf eine persistente Datenbank zu wechseln. Dafür hat jeder Service ein eigenes Docker-Compose File erhalten, um den Service und die Datenbank zu starten.

### DNS:
Dadurch, dass beide Container über ein docker-compose gestartet werden, erstellt Docker automatisch ein Netzwerk und ermöglicht die Kommunikation der Container untereinander. Da die IP Adressen der einzelnen Container zufällig vergeben werden, bietet Docker einen DNS Service. Der in docker-compose vergebene Name (z.B. 'db') kann im Verbindungsstring (postgresql://db:5432) aufgelöst werden. 	

### Ports:
Wichtig ist hierbei auch die Unterscheidung der einzelnen Ports. In docker-compose wird z.B. das Mapping 9080:5432 vorgenommen. Damit kann über den Port 9080 von extern auf die Datanbank (5432) zugegriffen werden. Wenn die Container aber über ein docker-compose gestartet werden, befinden sie sich im selben Netzwerk und kommunizieren direkt über den Port 5432.

Zur einfacheren Entwicklung bleibt H2 im Projekt enthalten (in application.properties wird die zu verwendende Datenbank festgelegt).
