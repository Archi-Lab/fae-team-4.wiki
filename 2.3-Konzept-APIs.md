## Anlaufstellen

| Method | URI                                    | Action                                      | Response           |
|--------|----------------------------------------|---------------------------------------------|--------------------|
| GET    | /anlaufstellen                         | Rufe alle Anlaufstellen ab                  | List<Anlaufstelle> |
| GET    | /anlaufstellen/{aId}                   | Rufe Anlaufstelle ab                        | Anlauftelle        |
| POST   | /anlaufstellen                         | Erstelle Anlaufstelle                       |                    |
| PUT    | /anlaufstellen/{aId}                   | Bearbeite Anlaufstelle                      |                    |
| DELETE | /anlaufstellen/{aId}                   | Lösche Anlaufstelle                         | Status 204         |
| GET    | /anlaufstellen/{aId}/mitarbeiter       | Rufe alle Mitarbeiter einer Anlaufstelle ab | List<Mitarbeiter>  |
| GET    | /anlaufstellen/{aId}/mitarbeiter/{mId} | Rufe Mitarbeiter einer Anlaufstelle ab      | Mitarbeiter        |
| POST   | /anlaufstellen/{aId}/mitarbeiter       | Erstelle Mitarbeiter für eine Anlaufstelle  |                    |
| PUT    | /anlaufstellen/{aId}/mitarbeiter/{mId} | Bearbeite Mitarbeiter einer Anlaufstelle    |                    |
| DELETE | /anlaufstellen/{aId}/mitarbeiter/{mId} | Lösche Mitarbeiter einer Anlaufstelle       | Status 204         |

