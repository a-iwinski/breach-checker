# Bezpieczeństwo obrazów – breach-checker

Data skanu: 2026-12-03 | Skaner: Trivy 0.76.0 (aquasec/trivy:0.76.0) | Filtr: HIGH, CRITICAL

| Obraz | Rozmiar (disk usage) | HIGH/CRITICAL (wszystkie) | HIGH/CRITICAL (z dostępną poprawką) |
|---|---|---|---|
| backend :dev | 227 MB | 54 | 1 |
| backend :prod | 211 MB | 54 | 1 |
| frontend :przed | 234 MB | 13 | 13 |
| frontend :prod | 102 MB | 13 | 13 |

Wszystkie wykryte podatności mają poziom HIGH, CRITICAL: 0. Obrazy :prod przebudowano z `--pull`; :dev i :przed to obrazy z początku zajęć, skanowane tego samego dnia.

## Decyzja

Frontend zbudowano wieloetapowo: Node.js, npm i htmlhint zostają w etapie lint, więc obraz końcowy zawiera tylko nginx i trzy pliki strony (rozmiar spadł z 234 MB do 102 MB). Oba obrazy produkcyjne przebudowano z opcją `--pull`, żeby użyć najświeższych obrazów bazowych. W backendzie 53 z 54 podatności (pakiety Debiana 13 w python:3.12-slim) nie ma jeszcze poprawki, więc nie da się ich usunąć przebudowaniem obrazu; trzeba ocenić, czy dotyczą aplikacji, albo zmienić obraz bazowy. Podatności we frontendzie (Alpine 3.24) mają już poprawki, które trafią do obrazu po wydaniu nowego nginx:alpine albo po dodaniu `apk upgrade` w Dockerfile. Skan zostanie powtórzony co tydzień oraz przy każdej przebudowie obrazów, bo nowe podatności są publikowane codziennie.
