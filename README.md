# Pakiet startowy suasio-start

Pakiet do Claude Code dla uczestników pilotażu w Suasio. W środku jest skill `porzadek-projektu` i szablon `CLAUDE.md` dla folderu roboczego. Skill porządkuje projekt klienta: rozkłada pliki do `01_zrodla`, `02_praca`, `03_finalne` i `04_komunikacja`, a potem buduje trzy pliki: `00_KONTEKST` (stan), `00_WIEDZA` (kim jest klient, cele, co wiemy) i `00_HISTORIA` (log).

Działa na Macu i na Windowsie, w terminalu i w zakładce Code w aplikacji Claude.

## Instalacja

Piotr wysyła Ci polecenie z kluczem dostępu. Klucz pozwala tylko czytać to jedno repo. Nie przekazuj go dalej.

1. Otwórz Claude Code (terminal albo zakładka Code) i wklej polecenie od Piotra. Wygląda tak, tylko z kluczem w miejscu `[KLUCZ]`:

   ```
   Zainstaluj pakiet suasio-start. Pobierz archiwum https://api.github.com/repos/doloredragon/suasio-start/zipball/main z nagłówkiem "Authorization: Bearer [KLUCZ]", rozpakuj je w folderze tymczasowym i skopiuj folder skills/porzadek-projektu do mojego katalogu skilli (~/.claude/skills na Macu, %USERPROFILE%\.claude\skills na Windowsie), zastępując starą wersję, jeśli jest. Usuń archiwum i folder tymczasowy, a na koniec pokaż listę plików w zainstalowanym folderze skilla.
   ```

2. Zamknij Claude Code i otwórz go jeszcze raz. W nowej rozmowie wpisz `/` - na liście powinien być `porzadek-projektu`.

Klucz działa krótko i służy tylko do instalacji. Zainstalowany skill działa dalej po jego wygaśnięciu.

## Pierwsze uruchomienie

1. Uruchom Claude Code w folderze roboczym na Dysku Google (w terminalu: przejdź do folderu i wpisz `claude`; w aplikacji: wybierz ten folder).
2. Napisz np. `uporządkuj projekt Izodom`.
3. Za pierwszym razem skill zapyta o ścieżkę folderu roboczego i Twoje imię, a potem wstawi tam `CLAUDE.md` z zasadami pracy. Od tej pory uruchamiaj Claude'a z tego folderu, bo tylko wtedy wczyta te zasady.
4. Skill pokaże, co znalazł w folderze projektu i w konektorach (poczta, Fireflies, Slack, Asana), i zapyta, co bierze. Potem zaproponuje, gdzie przenieść pliki, i przeniesie je dopiero po Twojej zgodzie.
5. Na końcu w folderze projektu są trzy pliki `00_`. Następnym razem wystarczy `zaktualizuj kontekst Izodom`.

## Aktualizacje

Gdy Piotr poprawi pakiet, wyśle nowe polecenie z nowym kluczem. Wklejasz je tak samo, a stara wersja zostaje zastąpiona.

## Problem

Skill mówi, czego mu brakuje (konektora, dostępu, folderu). Gdy utknie, wyślij Piotrowi zrzut ekranu z ostatnim komunikatem.
