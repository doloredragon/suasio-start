# Pakiet startowy suasio-start

Pakiet do Claude Code dla uczestników pilotażu w Suasio. W środku jest skill `porzadek-projektu` i szablon `CLAUDE.md` dla folderu roboczego. Skill porządkuje projekt klienta: rozkłada pliki do `01_zrodla`, `02_praca`, `03_finalne` i `04_komunikacja`, a potem buduje trzy pliki: `00_KONTEKST` (stan), `00_WIEDZA` (kim jest klient, cele, co wiemy) i `00_HISTORIA` (log).

Działa na Macu i na Windowsie, w terminalu i w zakładce Code w aplikacji Claude.

## Instalacja

1. Otwórz Claude Code (terminal albo zakładka Code w aplikacji Claude) i wklej to zdanie:

   ```
   Zainstaluj pakiet suasio-start: pobierz archiwum https://github.com/doloredragon/suasio-start/archive/refs/heads/main.zip, rozpakuj je w folderze tymczasowym i skopiuj folder skills/porzadek-projektu do mojego katalogu skilli (~/.claude/skills na Macu, %USERPROFILE%\.claude\skills na Windowsie; załóż go, jeśli go nie ma), zastępując starą wersję, jeśli jest. Usuń archiwum i folder tymczasowy, a na koniec pokaż listę plików w zainstalowanym folderze skilla. Jeśli coś nie zadziała, sprawdź przyczynę i spróbuj innego sposobu, a mnie wytłumacz po polsku, prostymi słowami, co się stało i co mam kliknąć. Gdy po dwóch próbach dalej nie działa, napisz trzy zdania do wysłania Piotrowi: co robiłeś, jaki był komunikat, co sprawdziłeś.
   ```

   Claude zapyta o zgodę na pobranie i kopiowanie plików - zgódź się.

2. Zamknij Claude Code i otwórz go jeszcze raz. W nowej rozmowie wpisz `/` - na liście powinien być `porzadek-projektu`. Nie ma go - wyślij Piotrowi zrzut ekranu z ostatnim komunikatem.

## Pierwsze uruchomienie

1. Uruchom Claude Code w folderze roboczym na Dysku Google (w terminalu: przejdź do folderu i wpisz `claude`; w aplikacji: wybierz ten folder).
2. Napisz np. `uporządkuj projekt Izodom`.
3. Za pierwszym razem skill zapyta o ścieżkę folderu roboczego i Twoje imię, a potem wstawi tam `CLAUDE.md` z zasadami pracy. Od tej pory uruchamiaj Claude'a z tego folderu, bo tylko wtedy wczyta te zasady.
4. Skill pokaże, co znalazł w folderze projektu i w konektorach (poczta, Fireflies, Slack, Asana), i zapyta, co bierze. Potem zaproponuje, gdzie przenieść pliki, i przeniesie je dopiero po Twojej zgodzie.
5. Na końcu w folderze projektu są trzy pliki `00_`. Następnym razem wystarczy `zaktualizuj kontekst Izodom`.

## Aktualizacje

Gdy Piotr poprawi pakiet, da znać. Wklejasz to samo zdanie z instalacji, a stara wersja zostaje zastąpiona.

## Problem

Skill mówi, czego mu brakuje (konektora, dostępu, folderu). Gdy utknie, wyślij Piotrowi zrzut ekranu z ostatnim komunikatem.
