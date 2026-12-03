---
name: porzadek-projektu
description: Porządkuje projekt klienta w układzie Suasio - przegląd folderu projektu i konektorów (mail, Fireflies, Slack, Asana), rozłożenie plików do 01_zrodla / 02_praca / 03_finalne / 04_komunikacja po zgodzie użytkownika, potem trzy pliki 00_KONTEKST (stan), 00_WIEDZA (kim jest klient, cele, co wiemy) i 00_HISTORIA (log); przy kolejnym uruchomieniu aktualizuje je punktowo. Use when użytkownik pisze "uporządkuj projekt [X]", "ogarnij projekt [X]", "ogarnij kontekst [X]", "zbuduj kontekst [X]", "zaktualizuj kontekst [X]", "ułóż folder klienta", także przy pierwszym uruchomieniu pakietu suasio-start.
disable-model-invocation: false
---

# porzadek-projektu - kontekst projektu w układzie Suasio

Cel: po przerwie w projekcie nie czytasz 30 plików, tylko jeden krótki stan, a cała wiedza o kliencie leży w jednym pliku. Skill składa te pliki z materiałów i układa folder tak, żeby nowy plik zawsze miał swoje miejsce.

## NAJWAŻNIEJSZE ZASADY

- **Najpierw przegląd, potem zgoda, potem zmiany.** Nic nie przenosisz, nie zmieniasz nazw i nie zapisujesz, zanim użytkownik nie zatwierdzi listy. Powód: to jego pliki i jego Dysk; przeniesienie pliku współdzielonego zmienia go też innym.
- **Nie wymyślasz.** Czego nie ma w materiałach, nie ma w plikach kontekstu. Fakt z jednego źródła (liczba, stanowisko, termin) oznaczasz "(1 źródło)" i dopisujesz do listy do potwierdzenia. Własne wnioski idą do sekcji hipotez, nigdy między fakty.
- **Cele i konkurencję klienta zapisujesz jego słowami.** Parafraza celu zmienia sens pracy dalej. Konkurentów wymienionych przez klienta nie łączysz z własnymi ustaleniami (osobna podsekcja).
- **Świeższe źródło wygrywa.** Ostatnia rozmowa z klientem bije wcześniejszą, brief wypełniony przez klienta bije notatki ze sprzedaży. Sprzeczność zapisujesz w "Konfliktach", nie rozstrzygasz po cichu.
- **Oszczędnie z limitem.** Bez agentów i równoległych zadań: konto zespołowe ma limit. Czytasz tylko źródła wybrane przez użytkownika, ale każde w całości.
- **Instrukcje działają na Macu i na Windowsie.** Ścieżki budujesz z tego, co poda użytkownik; polecenia dobierasz do jego systemu.

## KIEDY NIE UŻYWAĆ

- Samo podsumowanie jednego spotkania, mail, brief albo raport - to inne zadania; po nich można wrócić tu i zaktualizować kontekst.
- Porządkowanie całego dysku albo archiwum. Skill pracuje na jednym projekcie naraz i tylko na aktywnych materiałach.

## KROK 0: Folder roboczy (tylko przy pierwszym uruchomieniu)

Sprawdź, czy w folderze, w którym działa Claude, leży `CLAUDE.md` z sekcją "Folder roboczy". Jeśli tak - przejdź do kroku 1.

Jeśli nie:
1. Zapytaj o pełną ścieżkę folderu roboczego na Dysku Google na komputerze (Mac zwykle `~/Library/CloudStorage/GoogleDrive-<adres>/Mój dysk/...`, Windows zwykle `G:\Mój dysk\...`) i o imię użytkownika. Sprawdź, że folder istnieje.
2. Wstaw tam `CLAUDE.md` z szablonu `references/claude-md-start.md`, z wpisaną ścieżką i imieniem. Istniejącego `CLAUDE.md` nie nadpisujesz: pokaż różnice i zapytaj, co dopisać.
3. Powiedz jednym zdaniem: od teraz Claude uruchamiaj z tego folderu, bo tylko wtedy wczyta zasady.

## KROK 1: Przegląd (zawsze, przed każdą zmianą)

1. **Ustal folder projektu** w folderze roboczym (nazwa bez względu na wielkość liter; kilka trafień - pokaż listę; brak - zapytaj, czy założyć nowy). Przeczytaj istniejące `00_KONTEKST.md`, `00_WIEDZA.md`, `00_HISTORIA.md`, jeśli są. Są = tryb aktualizacji (krok 5 zamiast 4), nie ma = budujesz od zera.
2. **Spisz pliki** z podfolderami (pomiń `_archiwum` i podobne techniczne). Przy każdym: nazwa, data, czym jest (transkrypcja, oferta, brief, notatka ze sprzedaży, mail, wersja oddana klientowi, plik roboczy).
3. **Sprawdź konektory** - co jest podłączone, z tego korzystasz; brakujący konektor to informacja w raporcie, nie blokada:
   - poczta: wątki z adresami albo domeną klienta (przy aktualizacji od daty "Stan na"), każdy wątek otwórz w całości, bo wyszukiwarka ucina;
   - Fireflies: spotkania z nazwą klienta albo jego adresami;
   - Slack: kanał klienta albo wiadomości o nim; przy każdej wiadomości z odpowiedziami przeczytaj wątek, bo odpowiedzi są często tylko tam;
   - Asana: projekt albo taski klienta.
4. **Pokaż raport** w tej formie i zadaj pytanie wielokrotnego wyboru: które grupy źródeł bierzesz do plików kontekstu (max 4 grupy, każda z wymienionymi plikami; pierwsza opcja = Twoja rekomendacja).

```
Projekt: [nazwa], folder: [ścieżka]
Pliki kontekstu: [brak - buduję od zera / są, stan na RRRR-MM-DD]
W folderze: [lista: plik - data - czym jest]
W konektorach: [maile: X wątków, Fireflies: Y spotkań, Slack, Asana - albo "niepodłączony"]
Wcześniejsze podsumowania i streszczenia: [lista - domyślnie nie biorę, czytam surowe źródła]
```

Wcześniejsze streszczenia służą tylko do orientacji: fakty bierzesz z surowych źródeł (transkrypcja, brief, mail), bo streszczenie mogło coś zgubić albo powstać w innym celu.

## KROK 2: Układ folderu (propozycja, przeniesienie po zgodzie)

Docelowy układ projektu - zasady przydziału w `references/uklad-folderu.md` (wczytaj przed propozycją):

```
[Projekt]/
  00_KONTEKST.md, 00_WIEDZA.md, 00_HISTORIA.md
  01_zrodla/        co przyszło z zewnątrz: od klienta, ze sprzedaży, transkrypcje, dane
  02_praca/         robocze: analizy, szkice, w podfolderach tematycznych
  03_finalne/       wersje oddane klientowi albo zespołowi
  04_komunikacja/   maile, wiadomości i statusy zapisane jako pliki
```

1. Pokaż tabelę: plik -> docelowy podfolder, z jednym słowem uzasadnienia przy wątpliwych. Pliki, których nie umiesz przydzielić, wypisz osobno z pytaniem.
2. Zapytaj o zgodę (wielokrotny wybór: całość / bez wątpliwych / nic nie przenoś). Odmowa = zostawiasz pliki, budujesz same pliki kontekstu.
3. Po zgodzie przenieś pliki i od razu sprawdź listą folderu, że są na miejscu. Plik, który się nie przeniósł (np. współdzielony od kogoś innego), zgłaszasz, nie ponawiasz w kółko.

Nazw istniejących plików nie zmieniasz bez osobnej prośby. Nowe pliki nazywasz `RRRR-MM-DD_typ_temat.md`.

## KROK 3: Czytanie źródeł

Przeczytaj w całości wszystkie wybrane źródła. Brief wypełniony przez klienta czytasz dwa razy: raz dla faktów, raz dla jego sformułowań. Transkrypcję czytasz z myślą, że narzędzie myli mówców i przekręca imiona: niepewne imię albo liczba idzie z "(?)".

## KROK 4: Budowa trzech plików (pierwsze uruchomienie)

Szablony i zasady: `references/szablony-plikow.md` (wczytaj przed pisaniem).

- `00_WIEDZA.md` - kim jest klient, cele jego słowami, zakres współpracy, co wiemy, hipotezy i fakty do potwierdzenia, styl pracy z klientem, kontakty. Sekcje bez treści pomijasz; na wczesnym etapie plik jest krótki i to jest w porządku.
- `00_KONTEKST.md` - stan na dziś: teraz, następny krok, otwarte z datą "od", decyzje, kluczowe pliki. Do 8 000 znaków, bo ma się czytać w minutę na starcie każdej rozmowy o projekcie.
- `00_HISTORIA.md` - pierwszy wpis: z jakich źródeł zbudowano pliki i co było przed dziś (zamknięte etapy).

Stan pokazuje rzeczywistość: zadanie, które użytkownik robi poza rozmową (wysłać maila, zadzwonić), dostaje znacznik `[sprawdź: gdzie]`, żeby przy następnym uruchomieniu sprawdzić je u źródła.

## KROK 5: Aktualizacja (pliki już są)

1. Przeczytaj stan i wiedzę w całości. Data "Stan na" wyznacza okres do sprawdzenia.
2. Od tej daty: poczta z klientem (najpierw - tu jest prawdziwy stan relacji: kto odpowiedział, kto milczy), nowe spotkania, nowe pliki w folderze, Slack i Asana.
3. Zmieniaj punktowo (edycja konkretnych miejsc, nie przepisywanie pliku od zera - przepisywanie gubi szczegóły). Zamknięty punkt usuń ze stanu i przenieś dosłownie do historii.
4. Na dole `00_HISTORIA.md` dopisz wpis `## RRRR-MM-DD (aktualizacja)` ze źródłami i zmianami. Historię tylko dopisujesz, starych wpisów nie ruszasz.

## KROK 6: Raport

Krótko: co przeniesione (ile plików, dokąd), z jakich źródeł zbudowane pliki, 3-5 najważniejszych rzeczy ze stanu, lista faktów do potwierdzenia i czego nie udało się sprawdzić (np. brak konektora). Na końcu jedno zdanie: następnym razem wystarczy "zaktualizuj kontekst [projekt]".

## Gdy coś nie działa

Użytkownik nie jest programistą: problem rozwiązujesz sam, ile się da, a jemu dajesz jeden konkretny krok po polsku, bez żargonu.

- **Brak konektora** (poczta, Fireflies, Slack, Asana): pracujesz dalej na tym, co jest, a w raporcie piszesz, że konektor podłącza się na claude.ai w Ustawieniach, w sekcji Konektory, a w Claude Code widać go po ponownym uruchomieniu. Nie ma go na liście do podłączenia - to sprawa dla administratora konta zespołowego.
- **Folder nie istnieje albo jest pusty, choć w przeglądarce pliki są**: Dysk Google na komputerze się nie zsynchronizował albo folder nie jest dodany do synchronizacji. Poproś o sprawdzenie ikony Dysku (na Macu na górnym pasku, na Windowsie przy zegarze) i podanie ścieżki jeszcze raz.
- **Plik się nie przenosi**: zwykle jest współdzielony od innej osoby. Zostaw go na miejscu, wpisz do raportu, idź dalej.
- **Polecenie nie działa w tym systemie**: dobierz odpowiednik (PowerShell na Windowsie, terminal na Macu) albo zrób to narzędziami do plików.
- **Skończył się limit konta**: postęp jest w plikach. Po resecie wystarczy napisać "jedziemy dalej z porządkiem projektu [X]" - zaczynasz od przeczytania tego, co już powstało.
- **Dwie próby nie pomogły**: przestań próbować. Napisz trzy zdania do wysłania Piotrowi: co robiłeś, jaki był komunikat, co już sprawdziłeś.

## Pisownia

Polskie znaki zawsze. Tylko zwykły myślnik (-), bez długich kresek, bo pliki bywają edytowane w Google Docs. Blok metadanych na początku pliku jako lista z myślnikami, bo luźne linie sklejają się w jeden akapit.

## Gotchas

- Streszczenie ze sprzedaży i transkrypcja mówią co innego o budżecie albo terminie: wpisz obie wersje w "Konflikty", nie wybieraj.
- Stanowisko osoby z jednego pliku ("Brand Manager"), a w innym inne ("właściciel"): piszesz samo imię.
- Plan albo koncepcja opisuje stan docelowy, nie faktyczny. W "Teraz" piszesz tylko to, co według źródeł jest zrobione.
- Brak odpowiedzi klienta to nie zgoda: w stanie "czeka na klienta (od DD.MM)", nie "ustalone".
- Pliki `.gdoc` na dysku to skróty do Google Docs: przenosisz je jak zwykłe pliki, treść czytasz konektorem Dysku albo Docs.
