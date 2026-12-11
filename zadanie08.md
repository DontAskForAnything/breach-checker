# Zadanie 8 - rejestry obrazów i CI/CD

## 1. Frontend w pipeline

Nowy job `build-frontend` buduje produkcyjny obraz frontendu (z etapem lint `htmlhint`) i publikuje go jako `ghcr.io/dontaskforanything/breach-checker-frontend:<skrót-commita>`. `docker-compose.ci.yml` podaje obraz z rejestru zarówno backendowi, jak i frontendowi, a `verify` czeka na oba joby budujące i dodatkowo sprawdza stronę główną (`curl --fail http://localhost:8080/`).

Uruchomienie, w którym `build-frontend` się nie powiódł (usunięte `</h1>` z `index.html`):
https://github.com/DontAskForAnything/breach-checker/actions/runs/48784656810

Linia błędu htmlhint z logu:

```
L14 |        <h1>Breach Checker
                   ^ Tag must be paired, missing: [ </h1> ], start tag match failed [ <h1> ] on line 14. (tag-pair)
```

Następne, zielone uruchomienie:
https://github.com/DontAskForAnything/breach-checker/actions/runs/48786163889

Uwaga: uruchomienie pomiędzy nimi (przywrócenie `</h1>`, run 48785513196) też jest czerwone, ale z innego powodu. `build-frontend` w nim przeszedł, a padł `verify`, bo w `backend/Dockerfile` zostało jeszcze `127.0.0.1` z kroku 4 zajęć. Poprawka `0.0.0.0` jest w commicie `cf80b96`, z którego pochodzi powyższe zielone uruchomienie.

**Dlaczego weryfikacja sprawdza obrazy produkcyjne:**
w zielonym uruchomieniu `verify` pobiera z rejestru oba obrazy zbudowane z tego commita, czyli dokładnie te, które trafią na produkcję. We wcześniejszej wersji pipeline'u z rejestru pochodził tylko backend. Frontend Compose budował na runnerze z `./frontend`, więc sprawdzany był obraz, którego nikt nigdzie nie opublikował.

## 2. `latest` tylko po weryfikacji

Joby budujące publikują już tylko tag skrótu commita. Nowy job `promote` (`needs: verify`) nadaje `latest` obu obrazom poleceniem `docker buildx imagetools create --prefer-index=false -t <obraz>:latest <obraz>:<sha>`. Dopisuje ono w rejestrze tag `latest` do istniejącego manifestu, bez pobierania warstw na runner. `--prefer-index=false` sprawia, że `latest` dostaje dokładnie ten sam manifest (ten sam digest), a nie nową listę manifestów, która go opakowuje.

Uruchomienie z nieudanym `verify` i pominiętym (skipped) `promote` (`127.0.0.1` w CMD):
https://github.com/DontAskForAnything/breach-checker/actions/runs/48787175144

Następne, zielone uruchomienie:
https://github.com/DontAskForAnything/breach-checker/actions/runs/48787441731

**Na co wskazywał `latest`:**
po nieudanym uruchomieniu `latest` backendu nadal wskazywał ostatni obraz, który przeszedł weryfikację. Zepsuty obraz trafił do rejestru tylko z tagiem swojego commita. Kto robi `docker pull` bez tagu, dostaje właśnie `latest`, a przy starym pipeline dostałby zepsuty obraz, nie wiedząc o tym. Teraz `latest` zawsze oznacza wersję, która przeszła cały pipeline.

## 3. Publiczny pakiet: odczyt bez tokenu, zapis z tokenem

Oba pakiety zmienione na publiczne. Polecenia wykonane po `docker logout ghcr.io`:

```
$ docker pull ghcr.io/dontaskforanything/breach-checker-backend:latest
latest: Pulling from dontaskforanything/breach-checker-backend
Digest: sha256:cd4d8082493812e44a26dbb9ef0d8a3a03184a021cc254f714a60c7b351014d8
Status: Image is up to date for ghcr.io/dontaskforanything/breach-checker-backend:latest
ghcr.io/dontaskforanything/breach-checker-backend:latest

$ docker pull ghcr.io/dontaskforanything/breach-checker-backend:10edacacc54edf0cf0fbd54609ac3c975a325585
10edacacc54edf0cf0fbd54609ac3c975a325585: Pulling from dontaskforanything/breach-checker-backend
Digest: sha256:cd4d8082493812e44a26dbb9ef0d8a3a03184a021cc254f714a60c7b351014d8
Status: Downloaded newer image for ghcr.io/dontaskforanything/breach-checker-backend:10edacacc54edf0cf0fbd54609ac3c975a325585
ghcr.io/dontaskforanything/breach-checker-backend:10edacacc54edf0cf0fbd54609ac3c975a325585

$ docker images --digests ghcr.io/dontaskforanything/breach-checker-backend
REPOSITORY                                          TAG                                        DIGEST                                                                    IMAGE ID       CREATED         SIZE
ghcr.io/dontaskforanything/breach-checker-backend   10edacacc54edf0cf0fbd54609ac3c975a325585   sha256:cd4d8082493812e44a26dbb9ef0d8a3a03184a021cc254f714a60c7b351014d8   aa254ca93c0d   4 minutes ago   142MB
ghcr.io/dontaskforanything/breach-checker-backend   latest                                     sha256:cd4d8082493812e44a26dbb9ef0d8a3a03184a021cc254f714a60c7b351014d8   aa254ca93c0d   4 minutes ago   142MB

$ docker push ghcr.io/dontaskforanything/breach-checker-backend:latest
The push refers to repository [ghcr.io/dontaskforanything/breach-checker-backend]
b3f6610cfcff: Preparing
4625ab851503: Preparing
e446cf3c7604: Preparing
8b6fea0d2d8c: Preparing
8873dffa616f: Preparing
7283aa262939: Preparing
e1beed03d15a: Preparing
dc8af65e94dc: Preparing
54ae9782e24f: Preparing
7283aa262939: Waiting
e1beed03d15a: Waiting
dc8af65e94dc: Waiting
54ae9782e24f: Waiting
e446cf3c7604: Layer already exists
8b6fea0d2d8c: Layer already exists
b3f6610cfcff: Layer already exists
8873dffa616f: Layer already exists
4625ab851503: Layer already exists
7283aa262939: Layer already exists
e1beed03d15a: Layer already exists
dc8af65e94dc: Layer already exists
54ae9782e24f: Layer already exists
unauthorized: unauthenticated: User cannot be authenticated with the token provided.
```

Pierwsza wersja `promote` (bez `--prefer-index=false`) zapisywała `latest` jako listę manifestów z jednym wpisem (linux/amd64). Zawartość była ta sama, ale digest `latest` był inny niż tagu commita, a `docker pull ...:latest` na Macu z arm64 kończył się błędem `no matching manifest for linux/arm64/v8`. Po poprawce (commit `10edaca`) `latest` wskazuje dokładnie ten sam manifest, co widać wyżej.

**Wnioski:**
oba tagi mają ten sam digest, więc to jeden i ten sam obraz: `promote` przypiął `latest` do obrazu z ostatniego commita, który przeszedł weryfikację. `pull` zadziałał bez logowania, bo pakiet jest publiczny, a pobranie publicznego obrazu nie wymaga uwierzytelnienia. `push` został odrzucony, bo publikacja zawsze wymaga tokenu z prawem zapisu. Token z zakresem `write:packages` z kroku 1 służył do ręcznej publikacji obrazu (i do pobrania go, póki pakiet był prywatny). W pipeline tę rolę przejął `GITHUB_TOKEN`.

## Zadanie dodatkowe: skan podatności jako bramka

W jobie `build-and-push`, między `docker build` a `docker push`, jest krok:

```
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:0.76.0 \
  image --exit-code 1 --severity CRITICAL --ignore-unfixed "$IMAGE:$GITHUB_SHA"
```

- skan musi być w tym samym jobie co budowanie, bo joby nie współdzielą obrazów,
- obraz skanera przypięty wersją zamiast gotowej akcji: akcja to cudzy kod z dostępem do repozytorium i tokenu (akcję Trivy przejęto w marcu 2026),
- `--exit-code 1` kończy krok błędem, gdy coś zostanie znalezione, więc `docker push` się nie wykona,
- `--severity CRITICAL --ignore-unfixed` blokuje tylko krytyczne podatności, które da się naprawić. Większość HIGH w obrazie Debiana nie ma jeszcze poprawki i blokowałaby każdą publikację.

Uruchomienie z bramką (skan: 0 podatności CRITICAL z poprawką, obraz opublikowany):
https://github.com/DontAskForAnything/breach-checker/actions/runs/48789937428

**Obraz opublikowany przed odkryciem podatności:**
bramka sprawdza obraz tylko w chwili publikacji, według bazy podatności z tego dnia. Podatności odkrytej tydzień później nie zobaczy, bo obraz nie przechodzi już przez pipeline. Opublikowane obrazy trzeba więc skanować cyklicznie (np. workflow z `on: schedule` skanujący `latest`), a po wykryciu podatności przebudować obraz na poprawionym obrazie bazowym, przepuścić go przez pipeline i przenieść na niego `latest`. Starą wersję trzeba oznaczyć jako podatną albo usunąć z rejestru.

