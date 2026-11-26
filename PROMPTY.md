# Wydania BRICKCORD – jak publikować i prompty naprawcze

Repozytorium wydań: Test-commits-main/brickcord-releases. Aplikacje pobierają `latest/download/latest.json`.

## Wydania są automatyczne – nikt nie publikuje ręcznie

Zrób zwykły PR do `feat/ui-05-razem` w Test-commits-main/brickcord. Resztę robi system:
1. CI (`rust`, `straznik`, `klient`) sprawdza PR.
2. `automerge.yml` scala PR zaufanego autora, gdy CI jest zielone dla dokładnego SHA, a gałąź jest aktualna.
3. `wersja.yml` podbija numer wersji (patch) w trzech miejscach commitem `wydanie: X.Y.Z`.
4. Prywatne repozytorium `brickcord-signing` (dostęp tylko Kamil) buduje, podpisuje, sprawdza podpis i sumę,
   publikuje wydanie tutaj i sprawdza publiczne pobranie.

Zasady dla wszystkich (AI i ludzi):
- Nie uruchamiaj ręcznie workflow wydań, nie rób `gh release create`, nie przeciągaj instalatorów do tego repozytorium.
  Wyjątek: most dla starego kanału (AGENTS.md, Z3), robi go tylko Jerrson-jarek.
- Klucze, hasła i tokeny nie trafiają do żadnego repozytorium, czatu, commita ani logu. Sekrety są tylko w `brickcord-signing`.
- Nie zmieniaj adresu aktualizacji (`plugins.updater.endpoints`) ani klucza publicznego (`pubkey`).
- Pracuj na gałęzi od `feat/ui-05-razem`, PR do `feat/ui-05-razem` (domyślna gałąź). PR zmieniający `.github/`,
  skrypty wydań albo `tauri.conf.json` scala właściciel. Etykieta `bez-automatu` wyłącza automatyczne scalanie.
- Pełne zasady: `AGENTS.md` w Test-commits-main/brickcord.
- Wydań w tym repozytorium nie edytuj i nie usuwaj; wystarczy uprawnienie odczytu.

## Prompt 1 – rdzeń odbiorcy rośnie o 18 MB z transmisją (#35)
Przeczytaj issue #35 w Test-commits-main/brickcord. Znajdź w rdzeniu Rust miejsce, gdzie zakończony
strumień trzyma dekoder, i zwalniaj go przy końcu transmisji. Dodaj test, który robi 20 transmisji
i sprawdza, że pamięć nie rośnie. Otwórz PR.

## Prompt 2 – sesje i limity (#32)
Przeczytaj #32. Sprawdź, że odzyskiwanie sesji jest możliwe tylko dla właściciela i że połączenia
bez tokenu mają limit. Dopisz brakujące testy bezpieczeństwa. Otwórz PR.

## Prompt 3 – build Windows bez audio-io (#29)
Przeczytaj #29. Spraw, by domyślny build rdzenia na Windows nie wymagał `audio-io` ani ręcznego
CMake/Ninja; opisz wymagania w docs. Sprawdź na czystym Windowsie. Otwórz PR.

## Prompt 4 – API wideo i transmisji (#25, #26, #27)
Przeczytaj #25, #26, #27: klatki `video.frame`, lista transmisji z odmową i sprzątaniem,
`rtc_capabilities` blokujące 10 s i `screenCapture` zawsze false. Napraw po kolei, każdy w osobnym
commicie z testem. Jeden PR.

## Prompt 5 – reszta API (#13–#20, #28)
Przejdź issue #13–#20 i #28 (transmisje, FileDrop, profil, uwierzytelnianie lokalnego API,
limit payload, obecność, module_message, rozmowa). Zrób listę, co jest już zrobione w kodzie,
a co nie; zamknij zrobione z odnośnikiem do commita, resztę implementuj małymi PR-ami.
