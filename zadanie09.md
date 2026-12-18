# Zadanie 9 - od monolitu do mikrousług

## 1. Metryki usługi log

Usługa `log` ma endpoint `GET /metrics` z licznikiem `log_attempts_total{found=...}`, a Prometheus pobiera go jako cel `log` (`log:5001`).

Wynik `docker compose exec prometheus wget -qO- http://log:5001/metrics` (linie licznika):

```
log_attempts_total{found="true"} 23.0
log_attempts_total{found="false"} 13.0
```

Wartości odczytane z panelu w Grafanie (Table view):

- `found="true"`: 23
- `found="false"`: 13

**Dlaczego etykietą jest tylko `found`, a nie `hash_prefix`, i co dzieje się z licznikiem po przebudowie:**
po pierwsze prywatność: `hash_prefix` to fragment skrótu sprawdzanego hasła. Jako etykieta trafiłby do Prometheusa i byłby tam przechowywany w historii, dostępny dla każdego, kto widzi Prometheusa lub Grafanę. Po drugie liczba szeregów: każda nowa wartość etykiety tworzy osobny szereg czasowy, a pięć znaków hex to ponad milion możliwych wartości, podczas gdy `found` ma tylko dwie. Po `docker compose up -d --build log` ze zmienionym kodem licznik zaczyna od zera, bo istnieje tylko w pamięci procesu, a Compose zastępuje kontener nowym. Jeśli obraz się nie zmienił, kontener zostaje i licznik też. Starsze wartości są nadal w Prometheusie, a funkcje `rate()` i `increase()` rozpoznają takie wyzerowanie.

## 2. Usługa log w pipeline

Nowy job `build-log` publikuje obraz `ghcr.io/dontaskforanything/breach-checker-log:<skrót-commita>`. `verify` pobiera z rejestru trzy obrazy, a `promote` nadaje `latest` także obrazowi `log`.

Zielone uruchomienie z jobem `build-log`:
https://github.com/DontAskForAnything/breach-checker/actions/runs/50300917366

Krok „Usługa log zapisała próbę” z logu joba `verify`:

```
log-1  | log: {'time': '2026-12-18T13:21:14+00:00', 'hash_prefix': '7c4a8', 'found': True}
```

**Dlaczego test dymny sprawdza log usługi `log`:**
odpowiedź dla użytkownika przychodzi z backendu także wtedy, gdy `log` w ogóle nie działa, bo `send_to_log` łapie wyjątek. Zielone zapytania `curl` nie dowodzą więc, że opublikowany obraz `log` działa i dostaje dane. Pokazuje to dopiero wpis w jego logu.

## 3. Cache - szybko, ale nieaktualnie

Wyniki `curl`, `TTL` i `DEL` w kolejności wykonania:

```
$ chk                       # skrót nie jest jeszcze w bazie
{  "found": false} czas: 0.030256s
$ INSERT INTO leaked_hashes ...
INSERT 0 1
$ chk                       # nadal false, odpowiada cache
{  "found": false} czas: 0.006003s
$ redis-cli TTL <klucz>
300
$ redis-cli DEL <klucz>
1
$ chk
{  "found": true} czas: 0.017415s
$ docker compose stop redis; chk
{  "found": true} czas: 0.034284s
```

Uwaga: ćwiczenie wykonałem już z dodatkowym HMAC, więc `<klucz>` to `HMAC-SHA256(CACHE_KEY, skrót)` (64 znaki), a nie sam skrót SHA-1. Bez HMAC byłby to po prostu skrót `bc45408273d7e1914b741c3407b0b559764f7876`.

Linie `check: hash=...` z logów backendu:

```
breach-checker-backend-1  | check: hash=bc454... cache=miss
breach-checker-backend-1  | check: hash=bc454... cache=hit
breach-checker-backend-1  | check: hash=bc454... cache=miss
breach-checker-backend-1  | check: hash=bc454... cache=niedostępny
```

(pierwsza linia `cache=miss` to sprawdzenie sprzed `INSERT`, `cache=hit` to drugie, nadal `false`; kolejne `miss` to sprawdzenie po `DEL`, a `niedostępny` przy zatrzymanym Redisie.)

**Dlaczego `false`, choć skrót był w bazie:**
pierwsze sprawdzenie zapisało w Redisie `"0"` z czasem życia 300 s, a `INSERT` do bazy w żaden sposób nie unieważnia tego wpisu, więc backend do końca TTL nie pytał bazy. Można to naprawić, usuwając klucz (albo czyszcząc cache) przy każdej zmianie danych w bazie, albo nie zapamiętując wyników negatywnych (lub dając im dużo krótszy TTL). Bez `except redis.RedisError` przy zatrzymanym Redisie wyjątek połączenia przerwałby obsługę żądania i każde sprawdzenie kończyłoby się błędem 500, choć baza działa. Cache stałby się elementem koniecznym do działania.

## Zadanie dodatkowe: HMAC jako klucz w cache

Kluczem w Redisie jest `HMAC-SHA256(CACHE_KEY, skrót)`. `CACHE_KEY` zna tylko backend (z `.env`, w CI z sekcji `env:`), a bez niego backend nie wystartuje.

Klucze w Redisie (64 znaki zamiast 40) i działający cache:

```
$ docker compose exec redis redis-cli KEYS '*'
ba101c9b31b4e639c71d56feae196da408241fdec9665ebf9ee68651aef3caea

$ docker compose logs backend --tail 6 | grep check:
breach-checker-backend-1  | check: hash=7c4a8... cache=miss
breach-checker-backend-1  | check: hash=7c4a8... cache=hit
```

**Dlaczego zwykłe `sha256(h)` by nie wystarczyło:**
nie ma w nim żadnego sekretu. Kto zrzuci Redisa, policzy `sha256(sha1(hasło))` dla całego słownika i porówna z kluczami tak samo jak przy SHA-1. Przy HMAC bez `CACHE_KEY` nie da się policzyć kluczy. Ochrona kończy się jednak, jeśli atakujący zdobędzie też sam klucz (np. przejmie backend).

**Co po zmianie tajnego klucza:**
stare wpisy przestają być odnajdywane, bo dla tego samego skrótu powstaje inny klucz. Zostają w Redisie do końca TTL (najwyżej 300 s) i znikają same. To nie jest problem: przez chwilę jest więcej chybień i zapytań do bazy, ale odpowiedzi są poprawne, bo cache nie jest źródłem danych.
