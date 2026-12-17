# Zadanie 9: metryki usługi log, log w pipeline, cache

## 1. Metryki usługi log

Wynik `docker compose exec prometheus wget -qO- http://log:5001/metrics` (fragment z licznikiem prób):

```
# HELP log_attempts_total Liczba zarejestrowanych prób sprawdzenia
# TYPE log_attempts_total counter
log_attempts_total{found="true"} 2.0
log_attempts_total{found="false"} 2.0
# HELP log_attempts_created Liczba zarejestrowanych prób sprawdzenia
# TYPE log_attempts_created gauge
log_attempts_created{found="true"} 1.7975182350526512e+09
log_attempts_created{found="false"} 1.7975182408691168e+09
```

Cel `log` w Prometheusie (Status → Target health) ma stan UP.

Wartości z panelu w Grafanie (Table view, `log_attempts_total`):

- `found="true"`: 2
- `found="false"`: 2

Wynik `wget` po `docker compose up -d --build log`:

```
PS C:\Users\Antek\projekt-metody\breach-checker> docker compose exec prometheus wget -qO- http://log:5001/metrics | Select-String "log_attempts"

# HELP log_attempts_total Liczba zarejestrowanych pr├│b sprawdz
enia
# TYPE log_attempts_total counter
log_attempts_total{found="true"} 4.0
log_attempts_total{found="false"} 4.0
# HELP log_attempts_created Liczba zarejestrowanych pr├│b spraw
dzenia
# TYPE log_attempts_created gauge
log_attempts_created{found="true"} 1.7975182350526512e+09
log_attempts_created{found="false"} 1.7975182408691168e+09
```

**Dlaczego etykietą licznika jest tylko `found`, a nie `hash_prefix`?** Po pierwsze, prywatność: metryki są dostępne w Prometheusie i Grafanie, a `hash_prefix` to dane z konkretnych sprawdzeń, które celowo ograniczamy do minimum. Po drugie, liczba szeregów czasowych: każda unikalna wartość etykiety tworzy osobny szereg, a pięć znaków hex daje do 16^5, czyli ponad milion możliwych szeregów, co zużywałoby pamięć i dysk Prometheusa. Etykieta `found` ma tylko dwie wartości, więc daje dwa szeregi. Po `docker compose up -d --build log` licznik zaczyna od zera, bo wartość jest trzymana w pamięci procesu usługi, a przebudowa tworzy nowy kontener z nowym procesem. Prometheus traktuje taki spadek jako reset licznika, a funkcje takie jak `rate()` sobie z tym radzą.

## 2. Usługa log w pipeline

Zielone uruchomienie workflow z jobem `build-log`:
https://github.com/a-iwinski/breach-checker/actions/runs/50081900091

Wynik kroku „Usługa log zapisała próbę" z logu joba `verify`:

```
Run docker compose logs log | grep "'hash_prefix': '7c4a8'"
time="2026-12-17T14:59:01Z" level=warning msg="The \"GRAFANA_PASSWORD\" variable is not set. Defaulting to a blank string."
log-1  | log: {'time': '2026-12-17T14:59:01+00:00', 'hash_prefix': '7c4a8', 'found': True}
```

**Dlaczego test dymny sprawdza log usługi `log`, skoro odpowiedź i tak przychodzi z backendu?** Backend celowo ignoruje awarie usługi `log` (limit czasu i obsługa wyjątku), więc użytkownik dostaje poprawną odpowiedź także wtedy, gdy `log` nie działa lub nie jest osiągalna. Sprawdzenie samej odpowiedzi backendu nie wykryłoby więc zepsutej usługi `log` ani obrazu z rejestru, który jej nie obsługuje. Dopiero wpis w logu `log` dowodzi, że backend dotarł do tej usługi i że ona zapisała próbę.

## 3. Cache: szybko, ale nieaktualnie

Przebieg (PowerShell, skrót `bc45408273d7e1914b741c3407b0b559764f7876` hasła Kot-w-Kapeluszu-2026):

```
PS> '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -s -w " czas: %{time_total}s\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{
  "found": false
}
 czas: 0.071061s

PS> docker compose exec db psql -U breach -d breachdb -c "INSERT INTO leaked_hashes VALUES ('bc45408273d7e1914b741c3407b0b559764f7876');"
INSERT 0 1

PS> (to samo zapytanie curl, zaraz po dodaniu do bazy)
{
  "found": false
}
 czas: 0.010139s

PS> docker compose exec redis redis-cli TTL bc45408273d7e1914b741c3407b0b559764f7876
(integer) 282

PS> docker compose exec redis redis-cli DEL bc45408273d7e1914b741c3407b0b559764f7876
(integer) 1

PS> (to samo zapytanie curl, po DEL)
{
  "found": true
}
 czas: 0.018117s

PS> docker compose stop redis
 ✔ Container breach-checker-redis-1 Stopped                 0.4s

PS> (to samo zapytanie curl, przy zatrzymanym Redisie)
{
  "found": true
}
 czas: 3.991605s
```

Linie `check: hash=...` z logów backendu (`docker compose logs backend | Select-String "check: hash=bc454"`), w kolejności zapytań:

```
backend-1  | check: hash=bc454... cache=miss
backend-1  | check: hash=bc454... cache=hit
backend-1  | check: hash=bc454... cache=miss
backend-1  | check: hash=bc454... cache=niedostępny
```

**Dlaczego backend odpowiadał `false`, choć skrót był w bazie?** Pierwsze sprawdzenie zapisało w Redisie wynik `0` z czasem życia 300 s. Po dodaniu skrótu do bazy backend przy kolejnym zapytaniu znalazł klucz w cache (`cache=hit`) i zwrócił zapamiętany stary wynik, nie pytając bazy. Dopiero po usunięciu klucza (`DEL`) backend poszedł do bazy (`cache=miss`) i zwrócił `true`. Można to naprawić na dwa sposoby: unieważniać cache przy zapisie do bazy (po `INSERT` usuwać klucz albo od razu zapisywać nowy wynik) albo skrócić TTL, żeby nieaktualny wynik żył krócej, kosztem mniejszej liczby trafień. Gdyby w `find_cached` nie było `except redis.RedisError`, przy zatrzymanym Redisie wyjątek połączenia wyciekłby z funkcji, endpoint `/check` zwróciłby błąd 500 i użytkownik nie dostałby wyniku mimo sprawnej bazy, czyli cache stałby się elementem koniecznym do działania. Odpowiedź przy zatrzymanym Redisie trwała prawie 4 s, bo limity `socket_timeout` i `socket_connect_timeout` nie obejmują wyszukiwania adresu po nazwie `redis`, a Docker nie rozwiązuje już nazwy zatrzymanej usługi (tak samo jak w kroku 3 instrukcji).

## 4. Zadanie dodatkowe: klucze HMAC w Redisie

Zamiast surowego skrótu SHA-1 backend używa teraz jako klucza w Redisie wartości `HMAC-SHA256` wyliczanej z tajnego klucza przekazywanego zmienną środowiskową `CACHE_HMAC_KEY` (dopisanej do `.env`, `.env.example`, `docker-compose.yml` oraz sekcji `env:` w `.github/workflows/ci.yml`).

Weryfikacja działania cache'a oraz formatu kluczy w Redisie:

```
PS> '{"hash":"7c4a8d09ca3762af61e59520943dc26494f8941b"}' | curl.exe -X POST -H "Content-Type: application/json" --data-binary "@-" http://localhost:8080/api/check
{
  "found": true
}

PS> '{"hash":"7c4a8d09ca3762af61e59520943dc26494f8941b"}' | curl.exe -X POST -H "Content-Type: application/json" --data-binary "@-" http://localhost:8080/api/check
{
  "found": true
}

PS> docker compose logs --tail=10 backend
backend-1  | check: hash=7c4a8... cache=hit
backend-1  | 172.18.0.7 - - [17/Dec/2026 15:17:36] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=7c4a8... cache=hit
backend-1  | 172.18.0.7 - - [17/Dec/2026 15:17:38] "POST /check HTTP/1.1" 200 -

PS> docker compose exec redis redis-cli KEYS '*'
1) "da89ccde6020219e0cd900bb0a59af1f6f208b6ae3c13f8038d5f6c797622267"
```

Klucz zapisany w Redisie ma 64 znaki hex (wynik HMAC-SHA256) zamiast 40-znakowego skrótu SHA-1 (`7c4a8d...`), a logi backendu potwierdzają, że cache nadal działa (`cache=hit`).

**Dlaczego zwykłe `sha256(h)` zamiast HMAC nie chroniłoby przed tym atakiem?** `SHA-256` jest funkcją bezkluczową i deterministyczną — dla tego samego wejścia każdy zawsze otrzyma taki sam wynik. Atakujący, który zrzuci pamięć Redisa, mógłby więc policzyć dla każdego hasła ze słownika `SHA-256(SHA-1(hasło))` i porównać wyniki z kluczami z Redisa, dokładnie tak samo jak wcześniej dla samego `SHA-1`. Dopiero `HMAC` wprowadza tajny klucz znany wyłącznie backendowi — bez niego nie da się wygenerować pasujących kluczy dla słownika offline.

**Co się stanie z wpisami w cache po zmianie tajnego klucza — i czy to problem?** Po zmianie `CACHE_HMAC_KEY` backend zacznie wyliczać inne klucze dla tych samych skrótów, więc dla istniejących wcześniej wpisów początkowo wystąpi `cache=miss`, a stare wpisy wygasną same po upływie `CACHE_TTL` (300 s). Nie jest to problemem, ponieważ Redis pełni wyłącznie rolę krótkotrwałej pamięci podręcznej, a źródłem prawdy pozostaje baza PostgreSQL — jedynym efektem jest chwilowo większa liczba zapytań do bazy do czasu ponownego wypełnienia cache'a, więc klucz można bezpiecznie rotować.