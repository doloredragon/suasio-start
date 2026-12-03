# Układ folderu projektu - zasady przydziału

Wczytaj przed propozycją rozłożenia plików (krok 2). Pytanie przy każdym pliku: skąd się wziął i dla kogo jest.

## Poziom główny projektu

- `00_KONTEKST.md`, `00_WIEDZA.md`, `00_HISTORIA.md` - zawsze na górze.
- Świeże transkrypcje spotkań mogą zostać na górze do czasu przetworzenia; potem idą do `01_zrodla/`.

## 01_zrodla - co przyszło z zewnątrz

Materiały, których nie zrobiliśmy sami albo które są zapisem tego, co ktoś powiedział:
- informacje od sprzedaży i z taska startowego, podsumowanie spotkania handlowego;
- brief wypełniony przez klienta, pliki od klienta (cenniki, prezentacje, eksporty, dostępy opisane w pliku);
- transkrypcje spotkań i ich surowe pliki;
- dane do analiz (eksporty z GA4, Ads, CRM) - w podfolderze `dane/`.

## 02_praca - robocze

Wszystko w trakcie: analizy, szkice, wersje robocze, notatki z researchu. Grupuj w podfolderach tematycznych (np. `seo/`, `kampanie-ads/`, `landing-page/`), gdy plików z jednego tematu jest więcej niż 2-3.

## 03_finalne - oddane

Wersje, które wyszły do klienta albo do zespołu: oferta wysłana, brief dla zespołu, raport, prezentacja, dokument strategiczny. Para `.md` + `.gdoc` tego samego dokumentu leży razem; wiążąca jest zwykle wersja w Google Docs (klient i zespół mogli ją edytować).

## 04_komunikacja - zapis rozmów pisanych

Maile, wiadomości ze Slacka i podsumowania statusów zapisane jako pliki, nazwane `RRRR-MM-DD_mail_temat.md`, `RRRR-MM-DD_slack_temat.md`. Samych maili nie trzeba kopiować z poczty - tu trafia tylko to, co ktoś zapisał jako plik.

## _archiwum

Pliki nieaktualne (stare wersje, zastąpione oferty), których szkoda usunąć. Skill nie usuwa plików - najwyżej proponuje przeniesienie do `_archiwum/`.

## Przypadki graniczne

- Podsumowanie spotkania zrobione przez nas: dla klienta wysłane = `03_finalne/`, notatka dla siebie = `02_praca/`.
- Plik od klienta z naszymi komentarzami: `01_zrodla/`, jeśli to jego materiał; `02_praca/`, jeśli to nasza analiza na jego materiale.
- Plik współdzielony od innej osoby (nie jesteśmy właścicielem): nie przenosimy, zostaje na miejscu, w raporcie jedna linia.
- Nie wiadomo, czy wersja wyszła do klienta: pytasz, nie zgadujesz.
