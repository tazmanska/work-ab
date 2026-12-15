# REZ-101: Lista zmian w plikach

Ścieżki są podane względem katalogu głównego klonu warsztatowego.

## Zmień `repos/rezerwo-app/api/src/Rezerwo.Api/Rooms/RoomsController.cs`

Wstrzyknij `TimeProvider` do `RoomsController`. Pobierz strefę czasową biura przez projekcję `RoomRow`. Dla każdego biura zamień `now` na czas lokalny przez `TimeZoneInfo`, znajdź ostatni poniedziałek 06:00 czasu lokalnego (reguła z OpenWiki: `openwiki/week-policy.md`, sekcja `finance-week`) i dodaj 7 dni czasu lokalnego jako koniec. Zamień oba momenty na UTC i porównaj je bezpośrednio z `starts_at_utc` (początek włącznie, koniec wyłącznie). Nie używaj `FinanceWeek.LocalDay`, dopóki jego zachowanie nie zostanie zweryfikowane (patrz `.plans/REZ-101.md`, sekcja „Uwagi i sprzeczności”). Zaktualizuj istniejący typ odpowiedzi `Room` zwracany przez `List`.

## Zmień `repos/rezerwo-app/api/src/Rezerwo.Api/Rooms/RoomModels.cs`

Dodaj `weekly_booking_count` do `Room`. Nie zmieniaj typów używanych przez pozostałe trasy.

## Dodaj `repos/rezerwo-app/api/tests/Rezerwo.Api.Tests/WeeklyRoomCountTests.cs`

Użyj stałego zegara dla Warszawy i Lizbony. Sprawdź obie granice tygodnia (poniedziałek 06:00 czasu lokalnego, w tym 05:59 jako poprzedni tydzień), anulowane rezerwacje, liczniki zerowe i oba filtry sal.
