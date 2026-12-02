# Wymagania wersji 1.1

Kolejność: F09 przed F10, ponieważ filtrowanie korzysta z istniejących statusów i nie wymaga zmian w bazie danych. Odbiór zamówienia wymaga dodania nowego statusu.

## F09 – Filtrowanie zamówień w kuchni

- **Potrzeba i źródło:** Założenie projektowe: przy większej liczbie zamówień kucharzowi trudniej znaleźć zamówienia o wybranym statusie.
- **Użytkownik:** Jako kucharz chcę filtrować zamówienia według statusu, aby szybciej znaleźć te, którymi mam się zająć.
- **W zakresie:** Filtry „Wszystkie”, „Oczekujące”, „W trakcie” i „Gotowe”. Lista „Wszystkie” obejmuje zamówienia nieodebrane.
- **Poza zakresem:** Wyszukiwanie po numerze zamówienia i filtrowanie według daty.
- **Powiązanie z architekturą:** `templates/index.html` i `static/script.js`. Bez zmian w bazie danych.
- **Zależność od drugiej funkcji:** Brak.

| Kryterium | Stan początkowy | Działanie | Oczekiwany wynik |
|---|---|---|---|
| F09-K1 typowy | Lista zawiera zamówienia „Oczekujące”, „W trakcie” i „Gotowe”. | Wybieram „Gotowe”. | Widoczne są tylko zamówienia ze statusem „Gotowe”. |
| F09-K2 błędny | Lista zamówień jest widoczna. | Do filtra trafia nieobsługiwana wartość. | Lista pozostaje bez zmian i pojawia się komunikat „Nieznany status”. |
| F09-K3 brzegowy | Nie ma zamówień ze statusem „Gotowe”. | Wybieram „Gotowe”. | Pojawia się komunikat „Brak zamówień”. |

## F10 – Odbiór zamówienia

- **Potrzeba i źródło:** Założenie projektowe: gotowe i wydane zamówienia pozostają na liście kuchni, przez co utrudniają przegląd aktywnych zamówień.
- **Użytkownik:** Jako kucharz chcę oznaczyć gotowe zamówienie jako odebrane, aby usunąć je z listy aktywnych zamówień.
- **W zakresie:** Przycisk „Odebrano” przy zamówieniu ze statusem „Gotowe”, zapisanie statusu „Odebrane” i ukrycie zamówienia na aktywnej liście kuchni.
- **Poza zakresem:** Usuwanie zamówień z bazy danych, płatności i obsługa zwrotów.
- **Powiązanie z architekturą:** `templates/index.html`, `static/script.js`, `controllers/api.py`, `models/wirgo.py` oraz tabela zamówień w SQLite.
- **Zależność od drugiej funkcji:** Brak. Odbiór działa również bez filtrowania.

| Kryterium | Stan początkowy | Działanie | Oczekiwany wynik |
|---|---|---|---|
| F10-K1 typowy | Zamówienie nr 12 ma status „Gotowe”. | Naciskam przy nim „Odebrano”. | Status zmienia się na „Odebrane”, a zamówienie znika z aktywnej listy kuchni. |
| F10-K2 błędny | Zamówienie nr 12 ma status „W trakcie”. | Próbuję oznaczyć je jako odebrane. | Operacja zostaje odrzucona, a status zamówienia się nie zmienia. |
| F10-K3 brzegowy | Na aktywnej liście jest tylko jedno zamówienie, o statusie „Gotowe”. | Oznaczam je jako odebrane i odświeżam stronę. | Lista pokazuje „Brak zamówień”, a odebrane zamówienie nie wraca na listę. |
