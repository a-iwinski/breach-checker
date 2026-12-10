# Zadanie 8

## Ćwiczenie 1: Frontend w pipeline

**Nieudane uruchomienie (build-frontend zatrzymany przez htmlhint):**
https://github.com/a-iwinski/breach-checker/actions/runs/48556295533

Linia błędu z logu:

```
#13 [lint 5/5] RUN htmlhint index.html
#13 0.157    /site/index.html
#13 0.157       L14 |        <h1>Breach Checker-zmiana
#13 0.157                    ^ Tag must be paired, missing: [ </h1> ], start tag match failed [ <h1> ] on line 14. (tag-pair)
```

**Następne, zielone uruchomienie:**
https://github.com/a-iwinski/breach-checker/actions/runs/48556779773

**Dlaczego weryfikacja sprawdza teraz obrazy, które trafią na produkcję:**
W zielonym uruchomieniu job `verify` pobiera z rejestru oba obrazy (backend i frontend) z tagiem skrótu commita, czyli dokładnie te, które zostały opublikowane. We wcześniejszej wersji pipeline'u z rejestru pochodził tylko backend, a frontend był budowany od nowa z repozytorium na runnerze, więc test dymny nie sprawdzał opublikowanego obrazu frontendu.

## Ćwiczenie 2: `latest` tylko po weryfikacji

**Uruchomienie z nieudanym `verify` i pominiętym (skipped) `promote`:**
https://github.com/a-iwinski/breach-checker/actions/runs/48558236704

**Następne, zielone uruchomienie:**
https://github.com/a-iwinski/breach-checker/actions/runs/48558734961

**Digest, na który wskazywał `latest` backendu po nieudanym uruchomieniu:**

```
sha256:d35541b4d9492891e6c90ac8c3b1d68119bc3e730cc6401da4bddf6e0adc679c
```

**Na co wskazywał `latest` i dlaczego to ważne:**
Po nieudanym uruchomieniu `latest` backendu nadal wskazywał poprzedni, zweryfikowany obraz (digest powyżej), a nie zepsuty obraz z nasłuchiwaniem na 127.0.0.1. Zepsuty obraz trafił do rejestru tylko pod tagiem skrótu commita, bo job `promote` został pominięty i nie przesunął `latest`. Ma to znaczenie dla kogoś, kto pobiera obraz bez podawania tagu: `docker pull` bierze wtedy `latest`, więc dzięki temu dostaje ostatnią wersję, która przeszła test dymny, a nie obraz, który uruchomi się, ale nie będzie osiągalny.