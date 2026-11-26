# Zadanie 6

## ZADANIE 1

```
PS C:\Users\Antek\projekt-metody\breach-checker> docker compose exec backend pytest -v
===================== test session starts ======================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0 -- /usr/local/bin/python3.12
cachedir: .pytest_cache
rootdir: /app
collected 7 items

tests/test_check.py::test_leaked_hash_is_found PASSED    [ 14%]
tests/test_check.py::test_unknown_hash_is_not_found PASSED [ 28%]
tests/test_check.py::test_missing_hash_field PASSED      [ 42%]
tests/test_check.py::test_plaintext_password_is_rejected PASSED [ 57%]
tests/test_check.py::test_uppercase_hash_is_found PASSED [ 71%]
tests/test_check.py::test_short_hash_rejected PASSED     [ 85%]
tests/test_check.py::test_non_hex_hash_rejected PASSED   [100%]

====================== 7 passed in 0.39s =======================
```

Wynik bez `.lower()`:

```
PS C:\Users\Antek\projekt-metody\breach-checker> docker compose exec backend pytest
===================== test session starts ======================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0
rootdir: /app
collected 7 items

tests/test_check.py ....F..                              [100%]

=========================== FAILURES ===========================
_________________ test_uppercase_hash_is_found _________________

client = <FlaskClient <Flask 'app'>>

    def test_uppercase_hash_is_found(client):
        response = client.post("/check", json={"hash": LEAKED.upper()})
>       assert response.status_code == 200
E       assert 400 == 200
E        +  where 400 = <WrapperTestResponse streamed [400 BAD REQUEST]>.status_code

tests/test_check.py:27: AssertionError
=================== short test summary info ====================
FAILED tests/test_check.py::test_uppercase_hash_is_found - assert 400 == 200
================= 1 failed, 6 passed in 0.55s ==================


```

Dlaczego testy z zajęć nie wykryły usunięcia `.lower()`: wszystkie używały skrótów zapisanych małymi literami, więc usunięcie `.lower()` nie zmieniało ich wyniku. Dopiero test ze skrótem pisanym wielkimi literami (`test_uppercase_hash_is_found`) sprawdza to zachowanie.

## ZADANIE 2

```
PS C:\Users\Antek\projekt-metody\breach-checker> '{"hash":"7c4a8d09ca3762af61e59520943dc26494f8941b"}' | curl.exe -s -o blad.html -w "HTTP %{http_code}\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
HTTP 500
```

```
PS C:\Users\Antek\projekt-metody\breach-checker> docker compose ps -a
NAME                        IMAGE                     COMMAND                  SERVICE    CREATED          STATUS                     PORTS
breach-checker-backend-1    breach-checker-backend    "flask --app app run…"   backend    23 minutes ago   Exited (1) 2 seconds ago
breach-checker-db-1         postgres:16-alpine        "docker-entrypoint.s…"   db         23 minutes ago   Exited (0) 3 minutes ago
breach-checker-frontend-1   breach-checker-frontend   "/docker-entrypoint.…"   frontend   23 minutes ago   Up 23 minutes              0.0.0.0:8080->80/tcp, [::]:8080->80/tcp
```

```
PS C:\Users\Antek\projekt-metody\breach-checker> docker inspect --format '{{.State.Status}} {{.State.ExitCode}}' breach-checker-backend-1
exited 1
```

| | Awaria (baza zatrzymana) | Blokada (krok 4) |
|---|---|---|
| Status w `docker compose ps` | `Exited (1)` | `Up ... (healthy)` |
| CPU w `docker stats` | brak odczytu (kontener nie działa) | ok. 0% |
| Ostatnie linie logów | traceback `psycopg2.OperationalError: could not translate host name "db"` | `check: hash=7c4a8...` bez linii `POST /check ... 200`, `GET /health` nadal 200 |
| Co dostał klient | `HTTP 500` i strona błędu (`blad.html`) | brak odpowiedzi, potem błąd 504 z nginx |
| Po jakim czasie | od razu | po ok. 60 s |

`blad.html` zawierał stronę błędu Flaska z pełnym śladem stosu: ścieżkami plików na serwerze (np. `/app/app.py`), fragmentami kodu źródłowego i komunikatem o błędzie połączenia z bazą. Na serwerze produkcyjnym ujawniłoby to atakującemu budowę aplikacji, użyte biblioteki i nazwę usługi bazy. Dodatkowo debugger Flaska pozwala wykonywać kod Pythona na serwerze (chroni go tylko kod PIN).

## ZADANIE 3

Przed poprawką (cały katalog zamontowany):

```
PS C:\Users\Antek\projekt-metody\breach-checker> curl.exe http://localhost:8080/nginx.conf
server {
    listen 80;

    # Pliki strony (index.html, style.css, script.js)
    location / {
        root /usr/share/nginx/html;
        index index.html;
    }

    # Wszystko pod /api/ nginx przekazuje do usługi backend w sieci Compose
    location /api/ {
        proxy_pass http://backend:5000/;
    }
}

```

Po poprawce (zamontowane tylko 3 pliki):

```
PS C:\Users\Antek\projekt-metody\breach-checker> curl.exe -I http://localhost:8080/nginx.conf
HTTP/1.1 404 Not Found
Server: nginx/1.31.10
Date: Thu, 26 Nov 2026 15:18:48 GMT
Content-Type: text/html
Content-Length: 154
Connection: keep-alive
```

Obraz produkcyjny frontendu nie ma tego problemu, bo `frontend/Dockerfile` kopiuje (`COPY`) do obrazu tylko pliki strony, więc `nginx.conf` i `Dockerfile` nie trafiają do katalogu serwowanego przez nginx. Montowanie całego katalogu projektu do katalogu serwowanego przez serwer WWW jest ryzykowne, bo każdy plik z projektu (konfiguracja, Dockerfile, a przy pomyłce nawet `.env` z hasłami) staje się publicznie dostępny pod adresem URL.