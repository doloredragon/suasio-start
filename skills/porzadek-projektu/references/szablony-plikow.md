# Szablony trzech plików projektu

Wczytaj przed budową albo aktualizacją plików (kroki 4-5).

## Spis treści

1. Zasady wspólne
2. 00_KONTEKST.md (stan)
3. 00_WIEDZA.md (wiedza)
4. 00_HISTORIA.md (log)
5. Cytaty i oznaczenia źródeł

## 1. Zasady wspólne

| Plik | Rola | Kiedy czytany |
|---|---|---|
| `00_KONTEKST.md` | stan: co się dzieje teraz | na początku każdej rozmowy o projekcie |
| `00_WIEDZA.md` | wiedza stała: kim jest klient, cele, co wiemy | przy dokumencie, briefie, mailu z merytoryką |
| `00_HISTORIA.md` | co się działo: log, zamknięte sprawy | rzadko, przy pytaniu o przeszłość |

- **Stan do 8 000 znaków.** Jedna linia na punkt, do ok. 200 znaków, z datą "od". Dłuższy opis = osobny plik w `02_praca/`, w stanie odnośnik.
- **Przenosimy, nie streszczamy.** Zamknięty punkt idzie dosłownie do historii.
- **Bez powtórzeń między plikami.** Stan odsyła do wiedzy i historii, nie kopiuje ich.
- **Zadania tylko w stanie** (Następny krok + Otwarte).
- **Po ludzku:** punkty opisują rzecz do zrobienia, nie nazwę narzędzia.

## 2. 00_KONTEKST.md

```markdown
# 00_KONTEKST - [Nazwa projektu]

- Stan na: RRRR-MM-DD
- Status: [aktywny | uśpiony | zamknięty]
- Etap: [jedno zdanie]
- Kto: [osoby po stronie klienta; stanowiska tylko potwierdzone z 2+ źródeł, inaczej samo imię]
- Pliki obok: 00_WIEDZA.md (kim jest klient, cele, co wiemy), 00_HISTORIA.md (log, zamknięte sprawy)

## Teraz

[2-4 zdania: gdzie jesteśmy, co jest w toku - tylko to, co według źródeł się wydarzyło]

## Następny krok

1. [konkret] - done = [po czym poznać, że zrobione]

## Otwarte

**Po mojej stronie**
- [punkt] (od DD.MM)
- [rzecz robiona poza rozmową, np. wysłać maila] (od DD.MM) [sprawdź: poczta, wątek "..."]

**Czeka na klienta**
- [punkt] (od DD.MM)

**Czeka na innych**
- [osoba]: [co] (od DD.MM)

## Decyzje obowiązujące

- DD.MM.RRRR: [decyzja w 1 zdaniu] ([kto zdecydował / skąd])

## Kluczowe pliki

- [co to jest]: `ścieżka` ([np. wiąże Google Doc, nie .md])
```

## 3. 00_WIEDZA.md

```markdown
# 00_WIEDZA - [Nazwa projektu]

- Prowadzi: [imię użytkownika] (Suasio / digitalk)
- Po stronie klienta: [imiona; role tylko gdy pewne]
- Aktualizacja: [RRRR-MM-DD, z jakich źródeł]

## 1. Kim jest klient

[Jeden akapit, 5-10 zdań: co robi firma, model biznesowy, skala, lokalizacja, kluczowi ludzie.]

## 2. Cele klienta

[Słowami klienta, w cudzysłowie, z wprowadzeniem w narracji: "klient w briefie zaznaczył", "na spotkaniu 12.11 padło". Długoterminowe, na ten rok, z tej współpracy, priorytet nr 1 - jeśli klient go wskazał; jeśli nie, "do ustalenia".]

## 3. Zakres współpracy

- Wycena: [kwota netto - tylko z oferty albo umowy]
- Czas pracy: [h]
- Co oddajemy: [konkretne dokumenty i działania]
- Czego nie robimy: [jeśli wycięte]

## 4. Co wiemy o kliencie

[Podsekcje dobrane do źródeł, bez pustych: ekonomika, produkty i usługi, klient końcowy, konkurencja wg klienta (dokładnie jego lista), konkurencja - moje uzupełnienie (ze źródłem), kanały marketingowe, zespół klienta i ograniczenia, pozycja rynkowa. Synteza własnymi słowami. Na końcu sekcji jedna linia: "Źródła: ...".]

## 5. Hipotezy, fakty do potwierdzenia, konflikty, ryzyka

### Hipotezy (moje, nie z materiałów)
### Fakty z 1 źródła (do potwierdzenia)
### Konflikty między źródłami
### Ryzyka projektu

## 6. Styl pracy z klientem

[Obserwacje: jak rozmawiać, czego unikać, kto decyduje i jak szybko, preferowany kanał.]

## 7. Kontakty i dostępy

- [imię i nazwisko] - [mail], [telefon, jeśli jest]
- WWW: [adres]
- [dostępy do narzędzi, jeśli opisane w materiałach - bez haseł]
```

Sekcje bez treści pomijasz. Wiedza nie ma limitu długości, ale nie zawiera stanu ani historii.

## 4. 00_HISTORIA.md

```markdown
# 00_HISTORIA - [Nazwa projektu]

Tylko dopisywanie na dole, najnowsze na końcu.

## RRRR-MM-DD ([budowa / aktualizacja])
- Źródła: [pliki, wątki, spotkania]
- Zrobione: ...
- Zamknięte punkty (pełne brzmienie): ...
- Zmiany: [np. cele przepisane dosłownie z briefu, wcześniej z notatek sprzedaży]
```

## 5. Cytaty i oznaczenia źródeł

**Cytat dosłowny tak:** cele klienta, jego obawy i definicja sukcesu, sformułowanie, które pokazuje styl albo relację, wypowiedź niejednoznaczna.

**Cytat nie:** fakty o produkcie, ekonomice, kanałach - tu synteza własnymi słowami.

**Oznaczenia w tekście, oszczędnie:** "(1 źródło)", "(konflikt: brief vs spotkanie 12.11)", "(nowe od DD.MM)". Bez numerów pytań z briefu i bez źródła przy każdym zdaniu.

**Nie wpisujesz jako fakt:** stanowisk z jednego pliku, liczb finansowych z jednej wypowiedzi, nazwisk i terminów umów bez potwierdzenia w 2+ źródłach.
