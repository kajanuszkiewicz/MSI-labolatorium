[Repozytorium MSI-labolatorium](https://github.com/kajanuszkiewicz/MSI-labolatorium)

# Sprawozdanie z laboratorium 1

**Aplikacja:** Codex  
**Model:** GPT-6.2 Sol  
**Poziom rozumowania:** Low  
**Środowisko:** macOS, Python 3.14.4

## 1. Co zleciłam agentowi?

Poprosiłam agenta o uruchomienie skryptu `describe_data.py` i stworzenie raportu na podstawie pliku `exercise.csv`.

Na początku agent nie mógł zmieniać kodu, danych ani testów. Dopiero w drugim etapie mógł zmienić jedną etykietę wiadomości.

Poprosiłam też o pokazanie wykonanych poleceń, wyników i wyjaśnienie raportu.

## 2. Jak powstał raport?

Agent uruchomił skrypt za pomocą terminala Codexa w folderze project na moim MacBooku. Korzystał z Pythona 3.14.4, którego wcześniej ustawiłam w PyCharmie.
Użyte polecenie:

`/opt/miniconda3/envs/py314/bin/python describe_data.py --data data/exercise.csv --out results/exercise-summary.json`

Program zakończył się bez błędów (kod wyjścia 0). W pierwszym raporcie wyszło 5 wiadomości ham i 3 spam, czyli łącznie 8 wiadomości. Po zmianie etykiety wyszło 4 ham i 4 spam.

[Końcowy raport](./exercise-summary.json)

## 3. Wyjaśnienie fragmentu kodu

Omówiliśmy linię 15 w pliku `describe_data.py`, w której używany jest `csv.DictReader`.

Agent wyjaśnił mi, że program liczy wiadomości, a nie linie tekstu.

Zapytał mnie, co się stanie, jeśli dodamy pustą linię do treści wiadomości. Odpowiedziałam, że liczba wiadomości się nie zmieni, bo nie dodajemy nowej wiadomości, tylko zmieniamy jej treść. Agent sprawdził to w kodzie i potwierdził moją odpowiedź.

## 4. Uruchomienie testu

Agent uruchomił test zgodnie z README za pomocą polecenia:

`PYTHONDONTWRITEBYTECODE=1 /opt/miniconda3/envs/py314/bin/python -m unittest discover -s tests -v`

Test zakończył się wynikiem `OK` i kodem wyjścia 0.

Sprawdzał on, czy program poprawnie policzy 3 przykładowe wiadomości (2 ham i 1 spam). Test nie sprawdzał naszego raportu, ponieważ korzystał z innych danych.

## 5. Zmiana etykiety

Agent zmienił etykietę wiadomości `exercise-001` z ham na spam.

Przewidywanie podał agent, ponieważ pozwoliłam mu samodzielnie kontynuować zadanie.

Liczba ham zmniejszyła się o 1, a liczba spam zwiększyła się o 1. Wszystkich wiadomości nadal było 8.

Trzeba było ponownie uruchomić skrypt, ponieważ raport nie zmienia się sam po zmianie danych.

| Dane | Przed zmianą | Po zmianie |
|---|---:|---:|
| Ham | 5 | 4 |
| Spam | 3 | 4 |
| Razem | 8 | 8 |

Wynik zgadzał się z przewidywaniem. Zmieniła się też suma kontrolna SHA-256, ponieważ zmieniliśmy dane w pliku. Kod i testy pozostały bez zmian.