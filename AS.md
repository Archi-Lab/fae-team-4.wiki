**Aktuell nur die kurze Zusammenfassung in Stichpuntken, wird noch ausformuliert**

- Verwaltet alle Anlaufstellen (AS) wie z.B lokale Bäckerein.
  - Anlaufstellen sind Teil des Systems und ermöglichen es ihren Mitarbeitern auffällie Personen, bei denen es sich um DVPs handeln könnte, zu melden.
- Verwaltet die Mitareiter der Anlaufstellen (MAS), z.B. Bäckereifachangestellte
  - Hat ein techisches Gerät um ein Ungewöhnliches Verhalten zu melden
  - MAS kann anhand von Bildern (falls vorhanden) DVP auswählen
  - MAS kann Sprachnachricht aufnehmen
  - Bekommen nach dem Beheben der Notlage eine Dankenachricht
- Postgres DB

## Kommunikation

_Grafik wird noch erstellt_

- CRUD für AS und MAS

### Eingehend
 - UV_Ereignis wird auf Statusänderung "Abgeschlossen" überwacht um Dankenachricht zu verschicken (Änderungen werden über Kafka abonniert)

### Ausgehend
 - Meldet ein Ungewöhnliches Verhalten an den UVE Service
