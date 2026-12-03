# Zadanie 7

## Ćwiczenie 1: skany obrazów :prod po --pull

Data: 2026-12-03, Trivy 0.76.0, filtr `--severity HIGH,CRITICAL`.

```
backend :prod, wszystkie:
Total: 54 (HIGH: 54, CRITICAL: 0)

backend :prod, z --ignore-unfixed:
Total: 1 (HIGH: 1, CRITICAL: 0)

frontend :prod, wszystkie:
Total: 13 (HIGH: 13, CRITICAL: 0)

frontend :prod, z --ignore-unfixed:
Total: 13 (HIGH: 13, CRITICAL: 0)
```

Czy --pull zmienił wynik: Wynik obrazów :prod po `--pull` jest taki sam jak obrazów :dev i :przed zbudowanych wcześniej tego samego dnia (backend 54 / 1, frontend 13 / 13), więc pobranie świeżych baz nie zmieniło liczby podatności: bazy (Debian 13.8 i Alpine 3.24.4) były już aktualne. Różnią się obrazy: w backendzie 53 z 54 podatności nie ma poprawki (zostaną do czasu wydania poprawek przez Debiana), a we frontendzie wszystkie 13 mają poprawkę, która nie jest jeszcze w obrazie nginx:alpine; usunie je nowy obraz bazowy albo `apk upgrade`.

## Ćwiczenie 2: utwardzenie kontenera

Ostatnia linia błędu z logów backendu przed dodaniem tmpfs:

```
backend-1  | FileNotFoundError: [Errno 2] No usable temporary directory found in ['/tmp', '/var/tmp', '/usr/tmp', '/app']
```

Wyniki po dodaniu `tmpfs: - /tmp`:

```
PS> docker compose exec backend touch /etc/test
touch: cannot touch '/etc/test': Read-only file system

PS> docker compose exec backend touch /tmp/test
(brak wyjścia - zapis się udał)

PS> docker compose exec backend grep CapEff /proc/1/status
CapEff: 0000000000000000
```

Testy w konfiguracji deweloperskiej:

```
PS> docker compose exec backend pytest
===================== test session starts ======================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0
rootdir: /app
collected 7 items

tests/test_check.py .......                              [100%]

====================== 7 passed in 0.13s =======================
```

`read_only: true` chroni przed zmianą systemu plików kontenera (podmiana plików, doinstalowanie narzędzi, zapis złośliwego kodu). `cap_drop: ALL` odbiera uprawnienia jądra, więc nawet proces z dużymi uprawnieniami nie może np. zmieniać właścicieli plików ani otwierać gniazd raw. `no-new-privileges` blokuje zdobycie wyższych uprawnień przez setuid/setgid. `USER appuser` ogranicza, jako kto działa proces, a `read_only` ogranicza, gdzie w ogóle można zapisywać, niezależnie od użytkownika: nawet root nie zmieni plików na systemie tylko do odczytu.

## Ćwiczenie 3: sekret w usuniętym pliku

Sprawdzenie, że w kontenerze pliku nie ma:

```
PS> docker run --rm sekret-demo:plik ls /tmp
(brak wyjścia - katalog pusty)
```

Historia obrazu:

```
PS> docker history sekret-demo:plik
IMAGE          CREATED         CREATED BY                                      SIZE      COMMENT
b45a27209058   5 seconds ago   RUN /bin/sh -c rm /tmp/klucz.txt # buildkit     8.19kB    buildkit.dockerfile.v0
<missing>      5 seconds ago   RUN /bin/sh -c test -s /tmp/klucz.txt && ech…   4.1kB     buildkit.dockerfile.v0
<missing>      5 seconds ago   COPY klucz.txt /tmp/klucz.txt # buildkit        12.3kB    buildkit.dockerfile.v0
<missing>      3 weeks ago     CMD ["/bin/sh"]                                 0B        buildkit.dockerfile.v0
<missing>      3 weeks ago     ADD alpine-minirootfs-3.22.8-x86_64.tar.gz /…   8.97MB    buildkit.dockerfile.v0
```

Odzyskana zawartość usuniętego pliku (z warstw obrazu po `docker save`):

```
tajny-klucz-antoni
```

`RUN rm` nie usunął sekretu z obrazu, bo każda instrukcja tworzy nową warstwę: `rm` dodał tylko informację "ten plik jest usunięty", a oryginał został w warstwie utworzonej przez `COPY`, skąd można go wyciągnąć z archiwum `docker save`. Klucz należało przekazać przez `docker build --secret id=api_key,src=klucz.txt` i `RUN --mount=type=secret,id=api_key`, wtedy jest dostępny tylko podczas jednej instrukcji i nie trafia ani do warstwy, ani do historii.
