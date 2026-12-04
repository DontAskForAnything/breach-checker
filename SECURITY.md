# Bezpieczeństwo obrazów

Skan: 2026-12-04, Trivy 0.76.0 (`aquasec/trivy:0.76.0`), poziomy HIGH i CRITICAL.
Obrazy `:prod` zbudowane z `docker build --pull` (najświeższe obrazy bazowe w dniu skanu).

| Obraz | Rozmiar | HIGH/CRITICAL - wszystkie | HIGH/CRITICAL - z poprawką |
|---|---|---|---|
| `breach-checker-backend:dev` (python:3.12-slim, Dockerfile.dev) | 179 MB | 54 (54 / 0) | 1 (1 / 0) |
| `breach-checker-backend:prod` (python:3.12-slim, gunicorn, non-root) | 169 MB | 54 (54 / 0) | 1 (1 / 0) |
| `breach-checker-frontend:przed` (nginx:alpine + Node.js i htmlhint) | 148 MB | 31 (30 / 1) | 31 (30 / 1) |
| `breach-checker-frontend:prod` (multi-stage, sam nginx:alpine) | 68.5 MB | 13 (13 / 0) | 13 (13 / 0) |

## Decyzje

- Frontend budujemy w dwóch etapach: Node.js, npm i htmlhint zostają w etapie `lint`, więc obraz końcowy jest ponad dwa razy mniejszy i nie zawiera żadnych pakietów `node-pkg`. Przebudowa z `--pull` na świeżym `nginx:alpine` zmniejszyła liczbę podatności alpine z 31 do 13; wszystkie pozostałe mają poprawkę i znikną po kolejnej aktualizacji obrazu `nginx:alpine`.
- Backend działa jako `appuser` pod gunicornem, z kodem tylko do odczytu. Wszystkie 54 podatności pochodzą z obrazu bazowego `python:3.12-slim` (Debian 13), nie z naszego kodu ani bibliotek Pythona. 53 z nich nie mają dziś poprawki w Debianie, więc przebudowa obrazu ich nie usunie; jedyna z poprawką (`libzstd1`, CVE-2026-124851) zniknie, gdy opublikowany zostanie nowy `python:3.12-slim`.
- Podatności bez poprawki oceniamy jako akceptowalne do czasu wydania poprawek: backend nie jest wystawiony na hosta (dostęp tylko przez reverse proxy) i działa bez uprawnień root. Alternatywą jest obraz distroless.
- Skan powtarzamy co tydzień oraz po każdej zmianie Dockerfile lub `requirements.txt`, przebudowując obrazy z `--pull`.
