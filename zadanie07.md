# Zadanie 7 - optymalizacja i bezpieczeństwo obrazu

## 1. Raport podatności (SECURITY.md)

Obrazy przebudowane na najświeższych obrazach bazowych:

```
$ docker build --pull -t breach-checker-frontend:prod frontend
$ docker build --pull -t breach-checker-backend:prod backend
```

Skany Trivy 0.76.0, `--severity HIGH,CRITICAL`:

```
$ docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v trivy-cache:/root/.cache/ aquasec/trivy:0.76.0 image --severity HIGH,CRITICAL breach-checker-backend:prod 2>/dev/null | grep '^Total'
Total: 54 (HIGH: 54, CRITICAL: 0)

$ docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v trivy-cache:/root/.cache/ aquasec/trivy:0.76.0 image --severity HIGH,CRITICAL --ignore-unfixed breach-checker-backend:prod 2>/dev/null | grep '^Total'
Total: 1 (HIGH: 1, CRITICAL: 0)

$ docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v trivy-cache:/root/.cache/ aquasec/trivy:0.76.0 image --severity HIGH,CRITICAL breach-checker-frontend:prod 2>/dev/null | grep '^Total'
Total: 13 (HIGH: 13, CRITICAL: 0)

$ docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v trivy-cache:/root/.cache/ aquasec/trivy:0.76.0 image --severity HIGH,CRITICAL --ignore-unfixed breach-checker-frontend:prod 2>/dev/null | grep '^Total'
Total: 13 (HIGH: 13, CRITICAL: 0)
```

**Czy `--pull` zmienił wynik:**
dla frontendu tak - przed `--pull` obraz `:prod` miał 24 podatności, po przebudowie na nowszym `nginx:alpine` ma 13, bo w nowszej wersji obrazu bazowego część pakietów była już poprawiona, a wszystkie pozostałe podatności alpine mają poprawkę. Dla backendu nie (54 przed i po) - `python:3.12-slim` nie dostał w tym czasie nowej wersji, a 53 z 54 podatności Debiana nie mają jeszcze poprawki, więc przebudowa nie ma czego zmienić.

## 2. Utwardzenie kontenera w działaniu

Dodane do usługi `backend` w `docker-compose.yml`: `read_only: true`, `cap_drop: [ALL]`, `security_opt: [no-new-privileges:true]`, a po diagnozie `tmpfs: [/tmp]`.

Ostatnia linia błędu z logów backendu przed dodaniem `tmpfs`:

```
$ docker compose logs backend | tail -3
breach-checker-backend-1  |   File "/usr/local/lib/python3.12/tempfile.py", line 224, in _get_default_tempdir
breach-checker-backend-1  |     raise FileNotFoundError(_errno.ENOENT,
breach-checker-backend-1  | FileNotFoundError: [Errno 2] No usable temporary directory found in ['/tmp', '/var/tmp', '/usr/tmp', '/app']
```

Po dodaniu `tmpfs: /tmp`:

```
$ docker compose exec backend touch /etc/test
touch: cannot touch '/etc/test': Read-only file system

$ docker compose exec backend touch /tmp/test

$ docker compose exec backend grep CapEff /proc/1/status
CapEff: 0000000000000000
```

(`touch /tmp/test` nie zwrócił błędu - zapis do `/tmp` działa.)

Konfiguracja deweloperska:

```
$ docker compose exec backend pytest
============================= test session starts ==============================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0
rootdir: /app
collected 8 items

tests/test_check.py ........                                             [100%]

============================== 8 passed in 0.16s ===============================
```

**Przed czym chronią ustawienia:**
`read_only` - atakujący, który przejmie aplikację, nie zapisze niczego w systemie plików kontenera (nie podmieni plików, nie zostawi własnych narzędzi), zapis jest możliwy tylko w `/tmp` w pamięci. `cap_drop: ALL` - proces nie ma żadnych uprawnień jądra (np. zmiany właściciela plików czy surowych gniazd sieciowych), a `no-new-privileges` - nie może ich zdobyć, np. przez program z bitem setuid. `USER appuser` blokuje zapis tylko tam, gdzie użytkownik `appuser` nie ma uprawnień, a `read_only` blokuje zapis w całym systemie plików, niezależnie od użytkownika - także dla roota.

## 3. Sekret w usuniętym pliku

```
$ docker run --rm sekret-demo:plik ls /tmp

$ docker history sekret-demo:plik
IMAGE          CREATED        CREATED BY                                      SIZE      COMMENT
c925d4cf1ae7   13 hours ago   RUN /bin/sh -c rm /tmp/klucz.txt # buildkit     0B        buildkit.dockerfile.v0
<missing>      13 hours ago   RUN /bin/sh -c test -s /tmp/klucz.txt && ech…   0B        buildkit.dockerfile.v0
<missing>      13 hours ago   COPY klucz.txt /tmp/klucz.txt # buildkit        19B       buildkit.dockerfile.v0
<missing>      4 weeks ago    CMD ["/bin/sh"]                                 0B        buildkit.dockerfile.v0
<missing>      4 weeks ago    ADD alpine-minirootfs-3.22.8-aarch64.tar.gz …   8.54MB    buildkit.dockerfile.v0
```

Odzyskanie pliku z warstw obrazu (Docker 24 zapisuje warstwy jako `<id>/layer.tar`, dlatego pętla przeszukuje wszystkie pliki archiwum zamiast `blobs/sha256/*`):

```
$ docker save -o obraz.tar sekret-demo:plik
$ mkdir obraz && tar -xf obraz.tar -C obraz
$ for f in $(find obraz -type f); do tar -tf "$f" 2>/dev/null | grep -qx 'tmp/klucz.txt' && tar -xOf "$f" tmp/klucz.txt; done
tajny-klucz-michal
```

**Dlaczego `RUN rm` nie usunął sekretu:**
każda instrukcja tworzy osobną warstwę, a `RUN rm` dodaje tylko nową warstwę z informacją "plik usunięty" - warstwa z `COPY` (19B) nadal zawiera plik i jest częścią obrazu. Klucz należało przekazać przez `docker build --secret` i `RUN --mount=type=secret`, wtedy jest dostępny tylko podczas jednego `RUN` i nie trafia do żadnej warstwy ani do historii.
