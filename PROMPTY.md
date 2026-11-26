# Wydania BRICKCORD – jak publikować i prompty naprawcze

Repozytorium wydań: Test-commits-main/brickcord-releases. Zapis mają Kossaren i Jerrson-jarek.
Aplikacje pobierają `latest/download/latest.json`. Wydanie jest podpisane kluczem wydań
(klucz prywatny ma tylko Kamil). Bez klucza nie wypuszczaj aktualizacji – zrób PR do kodu,
a Kamil wyda wersję.

Publikacja (Kamil): zbuduj w C:\bcw\repo (clients/scripts/release.mjs), potem
`gh release create vX.Y.Z <instalator> latest.json SUMY-SHA256.txt -R Test-commits-main/brickcord-releases`.

Zasady dla wszystkich: pracuj na gałęzi od feat/ui-05-razem, PR do Test-commits-main/brickcord,
nie zmieniaj adresu aktualizacji ani klucza publicznego, nie commituj kluczy ani haseł.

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
