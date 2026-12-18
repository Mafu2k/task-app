# task-app

Lista zadań zbudowana na laboratorium z pracy zespołowej na GitHubie. Projekt powstał
w dwuosobowym zespole: ja odpowiadałem za frontend, druga osoba za backend. Każdy pracował na swojej gałęzi (`frontend`,
`Backend`), a zmiany trafiały do `main` przez pull requesty z code review. Notatki z tego,
jak dzieliliśmy pracę, są w [NOTATKI.md](NOTATKI.md).

Backend to Spring Boot z REST API i bazą H2 w pamięci. Frontend to HTML, CSS i JavaScript
bez frameworka, serwowane przez Springa z `src/main/resources/static`. Zadania można dodawać,
oznaczać jako wykonane, usuwać, wyszukiwać i filtrować po statusie.

## Uruchomienie

Potrzebna jest Java 17+.

```bash
./mvnw spring-boot:run
```

Aplikacja działa pod http://localhost:8080. Konsola bazy jest pod `/h2-console`
(JDBC URL `jdbc:h2:mem:tododb`, użytkownik `sa`, bez hasła). Dane znikają po restarcie.

## API

| Metoda | Ścieżka | Opis |
|--------|---------|------|
| GET | `/api/todos` | wszystkie zadania |
| GET | `/api/todos/{id}` | jedno zadanie |
| GET | `/api/todos/completed` | wykonane |
| GET | `/api/todos/incomplete` | do zrobienia |
| GET | `/api/todos/search?keyword=...` | szukanie w tytule i opisie |
| POST | `/api/todos` | nowe zadanie |
| PUT | `/api/todos/{id}` | edycja |
| PATCH | `/api/todos/{id}/toggle` | zmiana statusu |
| DELETE | `/api/todos/{id}` | usunięcie |

## Licencja

MIT
