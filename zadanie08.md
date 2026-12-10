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

## Ćwiczenie 3: Publiczny pakiet - odczyt bez tokenu, zapis z tokenem

Oba pakiety (`breach-checker-backend` i `breach-checker-frontend`) mają widoczność Public. Polecenia wykonane po `docker logout ghcr.io`:

```
PS C:\Users\Antek\projekt-metody\breach-checker> docker pull ghcr.io/a-iwinski/breach-checker-backend:latest
latest: Pulling from a-iwinski/breach-checker-backend
50763a95220a: Pull complete
33ea49738d5c: Pull complete
6b19bc889664: Pull complete
7db949245392: Pull complete
9b965e045ca3: Pull complete
Digest: sha256:dea46543f84f90e93436d024f1943fe3b40709b68477a2782780724193f69902
Status: Downloaded newer image for ghcr.io/a-iwinski/breach-checker-backend:latest
ghcr.io/a-iwinski/breach-checker-backend:latest
PS C:\Users\Antek\projekt-metody\breach-checker> docker pull ghcr.io/a-iwinski/breach-checker-backend:935e86e5521870f85f221fc718fa00fd14a78f1b
935e86e5521870f85f221fc718fa00fd14a78f1b: Pulling from a-iwinski/breach-checker-backend
Digest: sha256:e25c64aa417122ff1c9201fc95c03f2b2184486b0df7023eab01a0edb1f14f0b
Status: Downloaded newer image for ghcr.io/a-iwinski/breach-checker-backend:935e86e5521870f85f221fc718fa00fd14a78f1b
ghcr.io/a-iwinski/breach-checker-backend:935e86e5521870f85f221fc718fa00fd14a78f1b
PS C:\Users\Antek\projekt-metody\breach-checker> docker images --digests ghcr.io/a-iwinski/breach-checker-backend
REPOSITORY                                 TAG                                        DIGEST                                                                    IMAGE ID       CREATED          SIZE
ghcr.io/a-iwinski/breach-checker-backend   935e86e5521870f85f221fc718fa00fd14a78f1b   sha256:e25c64aa417122ff1c9201fc95c03f2b2184486b0df7023eab01a0edb1f14f0b   e25c64aa4171   45 minutes ago   211MB
ghcr.io/a-iwinski/breach-checker-backend   latest                                     sha256:dea46543f84f90e93436d024f1943fe3b40709b68477a2782780724193f69902   dea46543f84f   45 minutes ago   211MB
PS C:\Users\Antek\projekt-metody\breach-checker> docker push ghcr.io/a-iwinski/breach-checker-backend:latest
The push refers to repository [ghcr.io/a-iwinski/breach-checker-backend]
286d8c291daa: Layer already exists
30cf67d7101c: Layer already exists
e3e428093f5e: Layer already exists
40748add9f4f: Layer already exists
50763a95220a: Layer already exists
9b965e045ca3: Layer already exists
7db949245392: Layer already exists
6b19bc889664: Layer already exists
33ea49738d5c: Layer already exists
latest: digest: sha256:dea46543f84f90e93436d024f1943fe3b40709b68477a2782780724193f69902 size: 403
```

**Co pokazują digesty, dlaczego pull zadziałał, a push nie, i do czego służył token:**
Tagi `latest` i skrót commita mają różne digesty (`dea465...` i `e25c64...`), ale ten sam IMAGE ID i rozmiar 211 MB. Job `promote` nadaje `latest` poleceniem `docker buildx imagetools create`, które tworzy nowy manifest wskazujący na ten sam obraz, więc zawartość jest ta sama, a różni się tylko digest manifestu. Pull zadziałał bez logowania, bo pakiet jest publiczny, a odczyt publicznego obrazu nie wymaga uwierzytelnienia. W moim przypadku push nie został odrzucony: zakończył się komunikatem `Layer already exists` dla wszystkich warstw i digestem identycznym z już opublikowanym, czyli rejestr nic nie zapisał, bo ten obraz już w nim był. Nie sprawdziłem tego publikacją nowego tagu, więc to wyjaśnienie jest wnioskiem z wyniku, a nie potwierdzonym faktem. Zgodnie z teorią (3.1) zapis nowej zawartości wymaga tokenu z prawem zapisu. Token z zakresem `write:packages` w kroku 1 służył do ręcznej publikacji obrazu w prywatnym pakiecie, a później publikuje pipeline własnym, krótkożyjącym `GITHUB_TOKEN`.


## Zadanie dodatkowe: bramka Trivy

**Nieudane uruchomienie (Trivy zatrzymał publikację):** https://github.com/a-iwinski/breach-checker/actions/runs/48570800215

Fragment logu Trivy:

```
Run docker run --rm \
Unable to find image 'aquasec/trivy:0.76.0' locally
0.76.0: Pulling from aquasec/trivy
e2de96513ba9: Already exists
404cb589430b: Pulling fs layer
2f5cf6d3a5d1: Pulling fs layer
28e25cc2c5e5: Pulling fs layer
28e25cc2c5e5: Download complete
404cb589430b: Verifying Checksum
404cb589430b: Download complete
2f5cf6d3a5d1: Verifying Checksum
2f5cf6d3a5d1: Download complete
404cb589430b: Pull complete
2f5cf6d3a5d1: Pull complete
28e25cc2c5e5: Pull complete
Digest: sha256:2416d1f74045b57274df1a340eee6b510cacd73c66a6ccb8da092b117eb7d222
Status: Downloaded newer image for aquasec/trivy:0.76.0
2026-12-10T14:42:06Z	INFO	[vulndb] Need to update DB
2026-12-10T14:42:06Z	INFO	[vulndb] Downloading vulnerability DB...
2026-12-10T14:42:06Z	INFO	[vulndb] Downloading artifact...	repo="mirror.gcr.io/aquasec/trivy-db:2"
37.02 MiB / 147.01 MiB [--------------->____________________________________________] 25.18% ? p/s ?99.74 MiB / 147.01 MiB [---------------------------------------->___________________] 67.85% ? p/s ?147.01 MiB / 147.01 MiB [--------------------------------------------------------->] 100.00% ? p/s ?147.01 MiB / 147.01 MiB [------------------------------------------->] 100.00% 183.11 MiB p/s ETA 0s147.01 MiB / 147.01 MiB [------------------------------------------->] 100.00% 183.11 MiB p/s ETA 0s147.01 MiB / 147.01 MiB [------------------------------------------->] 100.00% 183.11 MiB p/s ETA 0s147.01 MiB / 147.01 MiB [------------------------------------------->] 100.00% 171.29 MiB p/s ETA 0s147.01 MiB / 147.01 MiB [------------------------------------------->] 100.00% 171.29 MiB p/s ETA 0s147.01 MiB / 147.01 MiB [------------------------------------------->] 100.00% 171.29 MiB p/s ETA 0s147.01 MiB / 147.01 MiB [------------------------------------------->] 100.00% 160.24 MiB p/s ETA 0s147.01 MiB / 147.01 MiB [------------------------------------------->] 100.00% 160.24 MiB p/s ETA 0s147.01 MiB / 147.01 MiB [------------------------------------------->] 100.00% 160.24 MiB p/s ETA 0s147.01 MiB / 147.01 MiB [------------------------------------------->] 100.00% 149.90 MiB p/s ETA 0s147.01 MiB / 147.01 MiB [------------------------------------------->] 100.00% 149.90 MiB p/s ETA 0s147.01 MiB / 147.01 MiB [------------------------------------------->] 100.00% 149.90 MiB p/s ETA 0s147.01 MiB / 147.01 MiB [------------------------------------------->] 100.00% 140.23 MiB p/s ETA 0s147.01 MiB / 147.01 MiB [------------------------------------------->] 100.00% 140.23 MiB p/s ETA 0s147.01 MiB / 147.01 MiB [-----------------------------------------------] 100.00% 44.70 MiB p/s 3.5s2026-12-10T14:42:11Z	INFO	[vulndb] Artifact successfully downloaded	repo="mirror.gcr.io/aquasec/trivy-db:2"
2026-12-10T14:42:11Z	INFO	[vuln] Vulnerability scanning is enabled
2026-12-10T14:42:11Z	INFO	[secret] Secret scanning is enabled
2026-12-10T14:42:11Z	INFO	[secret] If your scanning is slow, please try '--scanners vuln' to disable secret scanning
2026-12-10T14:42:11Z	INFO	[secret] Please see https://trivy.dev/docs/v0.76/guide/scanner/secret#recommendation for faster secret detection
2026-12-10T14:42:19Z	INFO	[python] Licenses acquired from one or more METADATA files may be subject to additional terms. Use `--debug` flag to see all affected packages.
2026-12-10T14:42:19Z	INFO	Detected OS	family="debian" version="12.2"
2026-12-10T14:42:19Z	INFO	[debian] Detecting vulnerabilities...	os_version="12" pkg_num=106
2026-12-10T14:42:19Z	INFO	Number of language-specific files	num=1
2026-12-10T14:42:19Z	INFO	[python-pkg] Detecting vulnerabilities...
2026-12-10T14:42:19Z	WARN	Using severities from other vendors for some vulnerabilities. Read https://trivy.dev/docs/v0.76/guide/scanner/vulnerability#severity-selection for details.

Report Summary

┌──────────────────────────────────────────────────────────────────────────────────┬────────────┬─────────────────┬─────────┐
│                                      Target                                      │    Type    │ Vulnerabilities │ Secrets │

├──────────────────────────────────────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ ghcr.io/a-iwinski/breach-checker-backend:257c5528df5af9f4f019301a2db293fb30cf3c- │   debian   │       13        │    -    │
📣 Notices:
│ 1b (debian 12.2)                                                                 │            │                 │         │
  - Version 0.77.0 of Trivy is now available, current version is 0.76.0
├──────────────────────────────────────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤

│ usr/local/lib/python3.12/site-packages/blinker-1.9.0.dist-info/METADATA          │ python-pkg │        0        │    -    │
To suppress version checks, run Trivy scans with the --skip-version-check flag
├──────────────────────────────────────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤

│ usr/local/lib/python3.12/site-packages/click-8.5.1.dist-info/METADATA            │ python-pkg │        0        │    -    │
├──────────────────────────────────────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ usr/local/lib/python3.12/site-packages/flask-3.1.2.dist-info/METADATA            │ python-pkg │        0        │    -    │
├──────────────────────────────────────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ usr/local/lib/python3.12/site-packages/gunicorn-26.2.0.dist-info/METADATA        │ python-pkg │        0        │    -    │
├──────────────────────────────────────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ usr/local/lib/python3.12/site-packages/itsdangerous-2.2.0.dist-info/METADATA     │ python-pkg │        0        │    -    │
├──────────────────────────────────────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ usr/local/lib/python3.12/site-packages/jinja2-3.1.6.dist-info/METADATA           │ python-pkg │        0        │    -    │
├──────────────────────────────────────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ usr/local/lib/python3.12/site-packages/markupsafe-3.0.4.dist-info/METADATA       │ python-pkg │        0        │    -    │
├──────────────────────────────────────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ usr/local/lib/python3.12/site-packages/pip-23.2.1.dist-info/METADATA             │ python-pkg │        0        │    -    │
├──────────────────────────────────────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ usr/local/lib/python3.12/site-packages/psycopg2_binary-2.9.10.dist-info/METADATA │ python-pkg │        0        │    -    │
├──────────────────────────────────────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ usr/local/lib/python3.12/site-packages/setuptools-69.0.2.dist-info/METADATA      │ python-pkg │        0        │    -    │
├──────────────────────────────────────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ usr/local/lib/python3.12/site-packages/werkzeug-3.1.9.dist-info/METADATA         │ python-pkg │        0        │    -    │
├──────────────────────────────────────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┤
│ usr/local/lib/python3.12/site-packages/wheel-0.42.0.dist-info/METADATA           │ python-pkg │        0        │    -    │
└──────────────────────────────────────────────────────────────────────────────────┴────────────┴─────────────────┴─────────┘
Legend:
- '-': Not scanned
- '0': Clean (no security findings detected)


ghcr.io/a-iwinski/breach-checker-backend:257c5528df5af9f4f019301a2db293fb30cf3c1b (debian 12.2)
===============================================================================================
Total: 13 (CRITICAL: 13)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬──────────────────┬────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version   │                           Title                            │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼──────────────────┼────────────────────────────────────────────────────────────┤
│ libexpat1        │ CVE-2024-45491 │ CRITICAL │ fixed  │ 2.5.0-1           │ 2.5.0-1+deb12u1  │ libexpat: Integer Overflow or Wraparound                   │
│                  │                │          │        │                   │                  │ https://avd.aquasec.com/nvd/cve-2024-45491                 │
│                  ├────────────────┤          │        │                   │                  ├────────────────────────────────────────────────────────────┤
│                  │ CVE-2024-45492 │          │        │                   │                  │ libexpat: integer overflow                                 │
│                  │                │          │        │                   │                  │ https://avd.aquasec.com/nvd/cve-2024-45492                 │
├──────────────────┼────────────────┤          │        ├───────────────────┼──────────────────┼────────────────────────────────────────────────────────────┤
│ libgnutls30      │ CVE-2026-33845 │          │        │ 3.7.9-2           │ 3.7.9-2+deb12u7  │ gnutls: GnuTLS: Denial of Service via DTLS zero-length     │
│                  │                │          │        │                   │                  │ fragment                                                   │
│                  │                │          │        │                   │                  │ https://avd.aquasec.com/nvd/cve-2026-33845                 │
│                  ├────────────────┤          │        │                   │                  ├────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-42010 │          │        │                   │                  │ gnutls: gnutls: Authentication Bypass via NUL Character in │
│                  │                │          │        │                   │                  │ Username                                                   │
│                  │                │          │        │                   │                  │ https://avd.aquasec.com/nvd/cve-2026-42010                 │
├──────────────────┼────────────────┤          │        ├───────────────────┼──────────────────┼────────────────────────────────────────────────────────────┤
│ libgssapi-krb5-2 │ CVE-2024-37371 │          │        │ 1.20.1-2+deb12u1  │ 1.20.1-2+deb12u2 │ krb5: GSS message token handling                           │
│                  │                │          │        │                   │                  │ https://avd.aquasec.com/nvd/cve-2024-37371                 │
├──────────────────┤                │          │        │                   │                  │                                                            │
│ libk5crypto3     │                │          │        │                   │                  │                                                            │
│                  │                │          │        │                   │                  │                                                            │
├──────────────────┤                │          │        │                   │                  │                                                            │
│ libkrb5-3        │                │          │        │                   │                  │                                                            │
│                  │                │          │        │                   │                  │                                                            │
├──────────────────┤                │          │        │                   │                  │                                                            │
│ libkrb5support0  │                │          │        │                   │                  │                                                            │
│                  │                │          │        │                   │                  │                                                            │
├──────────────────┼────────────────┤          │        ├───────────────────┼──────────────────┼────────────────────────────────────────────────────────────┤
│ libssl3          │ CVE-2026-31789 │          │        │ 3.0.11-1~deb12u2  │ 3.0.19-1~deb12u2 │ openssl: OpenSSL: Heap buffer overflow on 32-bit systems   │
│                  │                │          │        │                   │                  │ from large X.509 certificate...                            │
│                  │                │          │        │                   │                  │ https://avd.aquasec.com/nvd/cve-2026-31789                 │
├──────────────────┤                │          │        │                   │                  │                                                            │
│ openssl          │                │          │        │                   │                  │                                                            │
│                  │                │          │        │                   │                  │                                                            │
│                  │                │          │        │                   │                  │                                                            │
├──────────────────┼────────────────┤          │        ├───────────────────┼──────────────────┼────────────────────────────────────────────────────────────┤
│ perl-base        │ CVE-2026-13221 │          │        │ 5.36.0-7          │ 5.36.0-7+deb12u4 │ perl: Perl: Incorrect regular expression processing via    │
│                  │                │          │        │                   │                  │ large regular expressions                                  │
│                  │                │          │        │                   │                  │ https://avd.aquasec.com/nvd/cve-2026-13221                 │
│                  ├────────────────┤          │        │                   │                  ├────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-42496 │          │        │                   │                  │ perl-archive-tar: perl-archive-tar: Path traversal via     │
│                  │                │          │        │                   │                  │ crafted symlinks allows arbitrary file access              │
│                  │                │          │        │                   │                  │ https://avd.aquasec.com/nvd/cve-2026-42496                 │
│                  ├────────────────┤          │        │                   │                  ├────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-8376  │          │        │                   │                  │ perl: Perl: Heap buffer overflow when compiling regular    │
│                  │                │          │        │                   │                  │ expressions on 32-bit builds...                            │
│                  │                │          │        │                   │                  │ https://avd.aquasec.com/nvd/cve-2026-8376                  │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴──────────────────┴────────────────────────────────────────────────────────────┘
Error: Process completed with exit code 1.

```

**Następne, zielone uruchomienie:** https://github.com/a-iwinski/breach-checker/actions/runs/48571790346

**Co zrobić z obrazem już opublikowanym, w którym po tygodniu odkryto podatność CRITICAL, i dlaczego bramka tego nie wykryje:**
Bramka skanuje obraz tylko w momencie budowania, na podstawie bazy podatności z tego dnia. Obraz, który przeszedł skan i trafił do rejestru, się nie zmienia, ale wiedza o podatnościach rośnie, więc po tygodniu ten sam obraz może być już podatny, a pipeline nie ruszy, dopóki nikt nie wypchnie nowego commita. Taki obraz trzeba przebudować na zaktualizowanym obrazie bazowym lub z poprawioną zależnością, przepuścić przez pipeline i wdrożyć nową wersję, a podatną wersję wycofać (przestać jej używać, a w razie potrzeby usunąć tag z rejestru). Warto też skanować opublikowane obrazy cyklicznie, np. zaplanowanym workflow (`schedule:`), a nie tylko przy push.