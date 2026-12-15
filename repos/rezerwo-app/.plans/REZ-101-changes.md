# REZ-101: Lista zmian w plikach

Ścieżki są podane względem katalogu głównego klonu warsztatowego.

## Zmień `repos/rezerwo-app/api/src/Rezerwo.Api/Rooms/RoomsController.cs`

Wstrzyknij `TimeProvider` do `RoomsController`. Pobierz strefę czasową biura przez projekcję `RoomRow`. Dla każdego biura wyznacz lokalną datę przez `FinanceWeek.LocalDay(now.AddHours(-6), zone)` (sygnatura: `DateOnly LocalDay(DateTimeOffset, TimeZoneInfo)`), cofnij ją do poniedziałku i zbuduj początek (poniedziałek 06:00 lokalnie) oraz koniec (+7 dni, 06:00 lokalnie) przez `TimeZoneInfo.ConvertTimeToUtc`. Porównaj granice UTC bezpośrednio z `starts_at_utc` (początek włącznie, koniec wyłącznie). Nie używaj `FollowingMidnightUtc` (północ). Źródło reguły: OpenWiki, `openwiki/week-policy.md`, sekcja `finance-week`. Zaktualizuj istniejący typ odpowiedzi `Room` zwracany przez `List`.

## Zmień `repos/rezerwo-app/api/src/Rezerwo.Api/Rooms/RoomModels.cs`

Dodaj `weekly_booking_count` do `Room`. Nie zmieniaj typów używanych przez pozostałe trasy.

## Dodaj `repos/rezerwo-app/api/tests/Rezerwo.Api.Tests/WeeklyRoomCountTests.cs`

Użyj stałego zegara dla Warszawy i Lizbony. Sprawdź obie granice tygodnia (poniedziałek 06:00 czasu lokalnego, w tym 05:59 jako poprzedni tydzień), anulowane rezerwacje, liczniki zerowe i oba filtry sal.
