# Wymagania wersji 1.1

Kolejność: F09 przed F10, ponieważ F09 wykorzystuje istniejącą trasę
anulowania i wymaga przede wszystkim dodania akcji do ekranu aktywności,
natomiast F10 rozszerzy obsługę zapytania i odczyt historii. Funkcje są
niezależne.

## F09 - Anulowanie rezerwacji z widoku aktywności

- **Osoba odpowiedzialna za kartę:** Damian.
- **Potrzeba i źródło:** Podczas przejścia aplikacji 9 grudnia 2026 r.
  zalogowano konto demonstracyjne, zarezerwowano pojazd R-001 i otwarto ekran
  „Mój pojazd”. Karta rezerwacji zawierała link „Szczegóły pojazdu”, ale nie
  zawierała akcji anulowania. Anulowanie jest dostępne w szczegółach pojazdu.
  To obserwacja interfejsu; przypuszczenie, że dodatkowe przejście jest
  niedogodne, wymaga potwierdzenia przez użytkowników.
- **Użytkownik:** jako zalogowany użytkownik chcę anulować własną aktywną
  rezerwację z ekranu aktywności, aby szybciej zwolnić pojazd.
- **W zakresie:** akcja anulowania przy każdej własnej aktywnej rezerwacji na
  ekranie `/activity`; użycie istniejącej trasy anulowania i istniejącej
  reguły modelu.
- **Poza zakresem:** anulowanie przejazdu, anulowanie rezerwacji innej osoby,
  zmiana czasu wygaśnięcia i zmiana schematu bazy.
- **Powiązanie z architekturą:** `templates/activity.html`, trasa w
  `app.py`, `controllers/vehicles.py::cancel_reservation`,
  `models/vehicles.py::cancel_reservation`, tabela `reservations` i status
  pojazdu w `vehicles`.
- **Zależność od drugiej funkcji:** brak; F09 nie wymaga F10.

| Kryterium | Stan początkowy | Działanie | Oczekiwany wynik |
|---|---|---|---|
| F09-K1 typowy | Zalogowany użytkownik ma jedną aktywną rezerwację pojazdu o statusie `RESERVED`; brak otwartych usterek blokujących pojazd. | Użytkownik wybiera „Anuluj rezerwację” przy tej rezerwacji na ekranie aktywności. | Aplikacja pokazuje potwierdzenie; rezerwacja przestaje być aktywna, jej karta znika z aktywności, a pojazd otrzymuje status `AVAILABLE`. |
| F09-K2 błędny | Użytkownik A ma aktywną rezerwację pojazdu; użytkownik B jest zalogowany na własnym koncie. | Użytkownik B wysyła żądanie anulowania identyfikatora rezerwacji użytkownika A. | Aplikacja odrzuca żądanie i pokazuje komunikat „Nie znaleziono aktywnej rezerwacji.”; rezerwacja A pozostaje aktywna, a pojazd pozostaje `RESERVED`. |
| F09-K3 brzegowy | Użytkownik ma dwie aktywne rezerwacje na dwa różne pojazdy o statusie `RESERVED`; oba pojazdy nie mają otwartych usterek blokujących ich zwolnienie. | Użytkownik anuluje jedną, wskazaną rezerwację. | Anulowana zostaje tylko wskazana rezerwacja i jej pojazd otrzymuje status `AVAILABLE`; druga rezerwacja nadal jest aktywna, a jej pojazd pozostaje `RESERVED`. |

## F10 - Filtrowanie historii przejazdów po dacie

- **Osoba odpowiedzialna za kartę:** Adrian.
- **Potrzeba i źródło:** Podczas sprawdzenia ekranu „Historia przejazdów”
  aplikacja pokazała stan pusty dla świeżej bazy testowej; ekran nie zawierał
  kontrolki filtra. Kod widoku wyświetla wszystkie zakończone przejazdy, a
  model sortuje je od najnowszego. Brak filtra jest obserwacją; przypuszczenie,
  że znalezienie przejazdu w długiej historii jest trudne, wymaga
  potwierdzenia przez użytkowników.
- **Użytkownik:** jako zalogowany użytkownik chcę filtrować historię po dniu
  zakończenia przejazdu, aby szybciej znaleźć przejazdy z wybranego dnia.
- **W zakresie:** filtrowanie własnych zakończonych przejazdów po jednej
  dacie kalendarzowej; suma opłat uwzględnia wyłącznie widoczne wyniki.
- **Poza zakresem:** zakres dat, filtrowanie po typie pojazdu, eksport,
  zmiana zapisanych przejazdów i zmiany schematu bazy.
- **Powiązanie z architekturą:** widok `templates/history.html`, trasa
  `/history` w `app.py`, `controllers/rides.py::history`,
  `models/rides.py::completed_for_user` oraz pole `rides.ended_at`.
- **Zależność od drugiej funkcji:** brak; F10 nie wymaga F09.

| Kryterium | Stan początkowy | Działanie | Oczekiwany wynik |
|---|---|---|---|
| F10-K1 typowy | Historia użytkownika zawiera zakończone przejazdy z 2026-12-08 i 2026-12-09; co najmniej jeden inny użytkownik ma przejazd z 2026-12-09. | Zalogowany użytkownik wybiera 2026-12-09 i zatwierdza filtr. | Lista pokazuje wyłącznie własne przejazdy zakończone 2026-12-09; suma opłat odpowiada tylko pokazanym przejazdom. |
| F10-K2 błędny | Historia użytkownika zawiera co najmniej jeden zakończony przejazd. | Użytkownik wysyła niepoprawną datę, np. `2026-02-30`. | Aplikacja pokazuje komunikat „Podaj prawidłową datę”, nie zwraca błędu serwera, nie stosuje filtra i pokazuje pełną historię zalogowanego użytkownika. |
| F10-K3 brzegowy | Historia użytkownika zawiera przejazdy, ale nie ma żadnego zakończonego w wybranym dniu. | Użytkownik wybiera poprawną datę bez przejazdów i zatwierdza filtr. | Lista jest pusta, pokazuje informację „Brak przejazdów w wybranym dniu.”, a suma widocznych opłat wynosi `0,00 zł`. |

## Wybrane kryteria i sposób ich sprawdzenia

- **Damian — F09-K1:** na testowej bazie przygotować konto z jedną aktywną
  rezerwacją pojazdu `RESERVED`, bez otwartej usterki. Zalogować się, otworzyć
  `/activity` i anulować tę rezerwację. Sprawdzić komunikat, brak rezerwacji
  na ekranie po odświeżeniu oraz w bazie status rezerwacji `CANCELLED` i
  status pojazdu `AVAILABLE`.
- **Adrian — F10-K1:** na testowej bazie przygotować dla zalogowanego
  użytkownika zakończone przejazdy z 2026-12-08 i 2026-12-09 oraz dla innego
  użytkownika przejazd z 2026-12-09. Wybrać 2026-12-09 w historii. Sprawdzić,
  że widoczne są tylko przejazdy pierwszego użytkownika z tego dnia i że
  suma opłat jest równa sumie kosztów widocznych rekordów.
