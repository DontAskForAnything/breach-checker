# Zadanie 6 - testy, awaria a blokada, frontend dev

## 1. Własne testy

Nowe testy w `backend/tests/test_check.py`:

- `test_uppercase_hash_is_found` - skrót wielkimi literami (`LEAKED.upper()`) jest rozpoznawany jako wyciek,
- `test_too_short_hash_is_rejected` - skrót o długości 39 znaków jest odrzucany (400),
- `test_non_hex_hash_is_rejected` - 40 znaków spoza zakresu hex (`"g" * 40`) jest odrzucane (400),
- `test_non_json_body_is_rejected` - treść żądania, która nie jest JSON-em (`data="abc"`), jest odrzucana (400).

**Wszystkie testy zaliczone:**

```
$ docker compose exec backend pytest -v
============================= test session starts ==============================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0 -- /usr/local/bin/python3.12
cachedir: .pytest_cache
rootdir: /app
collecting ... collected 8 items

tests/test_check.py::test_leaked_hash_is_found PASSED                    [ 12%]
tests/test_check.py::test_unknown_hash_is_not_found PASSED               [ 25%]
tests/test_check.py::test_missing_hash_field PASSED                      [ 37%]
tests/test_check.py::test_plaintext_password_is_rejected PASSED          [ 50%]
tests/test_check.py::test_uppercase_hash_is_found PASSED                 [ 62%]
tests/test_check.py::test_too_short_hash_is_rejected PASSED              [ 75%]
tests/test_check.py::test_non_hex_hash_is_rejected PASSED                [ 87%]
tests/test_check.py::test_non_json_body_is_rejected PASSED               [100%]

============================== 8 passed in 0.07s ===============================
```

**Po usunięciu `.lower()` z `backend/app.py`** (`h = str(data["hash"])`):

```
$ docker compose exec backend pytest
============================= test session starts ==============================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0
rootdir: /app
collected 8 items

tests/test_check.py ....F...                                             [100%]

=================================== FAILURES ===================================
_________________________ test_uppercase_hash_is_found _________________________

client = <FlaskClient <Flask 'app'>>

    def test_uppercase_hash_is_found(client):
        # Skrót wielkimi literami to ten sam skrót
        response = client.post("/check", json={"hash": LEAKED.upper()})
>       assert response.status_code == 200
E       assert 400 == 200
E        +  where 400 = <WrapperTestResponse streamed [400 BAD REQUEST]>.status_code

tests/test_check.py:28: AssertionError
=========================== short test summary info ============================
FAILED tests/test_check.py::test_uppercase_hash_is_found - assert 400 == 200
========================= 1 failed, 7 passed in 0.07s ==========================
```

Nie przeszedł `test_uppercase_hash_is_found`. Po przywróceniu `.lower()` znów jest `8 passed`.

**Dlaczego testy z zajęć tego nie wykryły:**
wszystkie testy z zajęć wysyłały skróty zapisane już małymi literami, więc `.lower()` niczego w nich nie zmieniał - zachowanie API było takie samo z nim i bez niego. Dopiero test ze skrótem wielkimi literami sprawdza przypadek, za który odpowiada `.lower()`.

## 2. Awaria a blokada

```
$ docker compose stop db
$ curl -s -o blad.html -w "HTTP %{http_code} po %{time_total}s\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '{"hash":"7c4a8d09ca3762af61e59520943dc26494f8941b"}'
HTTP 500 po 0.023374s
```

```
$ docker compose logs --tail 20 backend
breach-checker-backend-1  |   File "/usr/local/lib/python3.12/site-packages/flask/app.py", line 919, in full_dispatch_request
breach-checker-backend-1  |     rv = self.handle_user_exception(e)
breach-checker-backend-1  |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
breach-checker-backend-1  |   File "/usr/local/lib/python3.12/site-packages/flask/app.py", line 917, in full_dispatch_request
breach-checker-backend-1  |     rv = self.dispatch_request()
breach-checker-backend-1  |          ^^^^^^^^^^^^^^^^^^^^^^^
breach-checker-backend-1  |   File "/usr/local/lib/python3.12/site-packages/flask/app.py", line 902, in dispatch_request
breach-checker-backend-1  |     return self.ensure_sync(self.view_functions[rule.endpoint])(**view_args)  # type: ignore[no-any-return]
breach-checker-backend-1  |            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
breach-checker-backend-1  |   File "/app/app.py", line 39, in check
breach-checker-backend-1  |     conn = connect()
breach-checker-backend-1  |            ^^^^^^^^^
breach-checker-backend-1  |   File "/app/app.py", line 11, in connect
breach-checker-backend-1  |     return psycopg2.connect(
breach-checker-backend-1  |            ^^^^^^^^^^^^^^^^^
breach-checker-backend-1  |   File "/usr/local/lib/python3.12/site-packages/psycopg2/__init__.py", line 122, in connect
breach-checker-backend-1  |     conn = _connect(dsn, connection_factory=connection_factory, **kwasync)
breach-checker-backend-1  |            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
breach-checker-backend-1  | psycopg2.OperationalError: could not translate host name "db" to address: Name or service not known
breach-checker-backend-1  | 
```

```
$ docker compose restart backend
$ docker compose ps -a
NAME                        IMAGE                     COMMAND                  SERVICE             CREATED              STATUS                      PORTS
breach-checker-backend-1    breach-checker-backend    "flask --app app run…"   backend             About a minute ago   Exited (1) 11 seconds ago   
breach-checker-db-1         postgres:16-alpine        "docker-entrypoint.s…"   db                  8 days ago           Exited (0) 15 seconds ago   
breach-checker-frontend-1   breach-checker-frontend   "/docker-entrypoint.…"   frontend            15 minutes ago       Up 15 minutes               0.0.0.0:8080->80/tcp
$ docker inspect --format '{{.State.Status}} {{.State.ExitCode}}' breach-checker-backend-1
exited 1
```

| | Awaria (baza zatrzymana) | Blokada (krok 4) |
|---|---|---|
| Status w `docker compose ps` | przed restartem `Up (healthy)`, po restarcie `Exited (1)` | `Up (healthy)` |
| CPU w `docker stats` | przed restartem 0,50%, po restarcie kontener nie działa (brak na liście) | 0,54% - proces na coś czeka |
| Ostatnie linie logów | traceback zakończony `psycopg2.OperationalError: could not translate host name "db"` | `check: hash=7c4a8...`, brak `POST /check ... 200`, dalej tylko `GET /health ... 200` |
| Co dostał klient | HTTP 500 - strona błędu debuggera Werkzeug (HTML) | HTTP 504 Gateway Time-out od nginx |
| Po jakim czasie | od razu (ok. 0,02 s) | po 60 s (timeout nginx) |

**Co zawierał `blad.html`:**
to strona debuggera Werkzeug: nazwa wyjątku, pełny ślad stosu ze ścieżkami plików (`/app/app.py`), fragmenty kodu źródłowego (m.in. funkcja `connect()` z nazwami zmiennych `DB_HOST`, `DB_PASSWORD`), nazwa hosta bazy i `SECRET` debuggera. Na serwerze produkcyjnym każdy, kto wywoła błąd, poznałby budowę aplikacji i infrastruktury, a interaktywny debugger (chroniony tylko PIN-em) pozwala wykonywać kod Pythona na serwerze.

## 3. Frontend w trybie deweloperskim

Bind mount całego katalogu `./frontend:/usr/share/nginx/html:ro` - zmiana `<h1>` widoczna od razu, bez przebudowy obrazu, ale serwer oddaje też pliki, które nie są częścią strony:

```
$ curl http://localhost:8080/nginx.conf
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

Po poprawce (osobny bind mount `:ro` tylko dla `index.html`, `style.css`, `script.js`):

```
$ curl -I http://localhost:8080/nginx.conf
HTTP/1.1 404 Not Found
Server: nginx/1.31.8
Date: Fri, 27 Nov 2026 13:11:15 GMT
Content-Type: text/html
Content-Length: 153
Connection: keep-alive
```

**Dlaczego obraz produkcyjny nie ma tego problemu:**
`frontend/Dockerfile` kopiuje do katalogu strony tylko trzy pliki wymienione z nazwy (`COPY index.html style.css script.js ...`), a `nginx.conf` trafia do `/etc/nginx/conf.d/`, poza katalog serwowany przez nginx. Montowanie całego katalogu projektu do katalogu serwera WWW udostępnia każdemu wszystko, co w nim leży albo się pojawi - konfigurację, `Dockerfile`, pliki `.env`, kopie zapasowe edytora - a więc informacje o budowie systemu, a czasem hasła.
