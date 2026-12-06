# Spotify Lyrics HUD (Fabric 1.21.4) - wersja bez API Spotify

Pokazuje w grze aktualną piosenkę ze Spotify i **zsynchronizowany tekst** w zaokrąglonym okienku.
**Nie potrzeba** konta deweloperskiego, Client ID ani Premium: mod czyta tytuł okna
aplikacji Spotify na komputerze ("Wykonawca - Tytuł"). **Tylko Windows + aplikacja Spotify (nie przeglądarka).**

## Budowanie
GitHub: wrzuć repo -> *Actions* -> workflow `build` -> pobierz `.jar` z artefaktów.
Lokalnie: Java 21 + Gradle 8.11 -> `gradle build` -> `build/libs/`.

## Instalacja
Fabric Loader 0.16+, Fabric API dla 1.21.4, jar do `mods/`.

## Użycie
- **K** - ustawienia (motywy, rozmiar, pozycja przeciąganiem, przesunięcie tekstu).
- **J** - "piosenka zaczęła się od nowa": zeruje pozycję tekstu.

## Ograniczenia
Okno Spotify nie podaje pozycji w utworze, więc mod liczy ją od chwili wykrycia nowej piosenki.
Jeśli włączysz grę w środku piosenki, przewinąłeś utwór albo piosenka leci drugi raz z rzędu, naciśnij J
w momencie startu piosenki lub popraw "Synchro" w GUI. Pauza jest wykrywana.
Teksty pochodzą z https://lrclib.net (nie każdy utwór je ma).

## Edycja
`config/spotifylyrics.json` (m.in. kolory motywu "Własny"), nowe motywy w `Theme.java`,
wygląd okienka w `Hud.java`.
