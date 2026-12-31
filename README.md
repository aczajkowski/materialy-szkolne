# Materiały szkolne

Materiały do nauki dla szkoły podstawowej: ściągi, sprawdziany do ćwiczeń, animacje i gry.

Strona ze spisem: https://aczajkowski.github.io/materialy-szkolne/

## Układ repozytorium

Katalogi idą według drzewa **klasa → przedmiot → materiał**, tak samo jak spis na stronie (`index.html`).
Każdy materiał to osobny katalog z plikami docelowymi.

```
index.html                      spis materiałów (zwijane drzewo)
klasa-6/
  geografia/
    ruchy-ziemi/                Ruchy Ziemi
    mapa-europy/                Mapa fizyczna Europy (gra)
  polski/
    fantazja/                   Rozdział I „Fantazja” (ściągi, sprawdzian)
    dociekliwosc/               Rozdział II „Dociekliwość” (ściągi, sprawdzian)
    czytanie-ze-zrozumieniem/   Czytanie ze zrozumieniem (poradnik, testy)
    orzeczenie/                 Orzeczenie imienne i czasownikowe (gra)
    strona-czynna-i-bierna/     Strona czynna i bierna (pigułka, ściąga, kartkówka, gra)
    aspekt-czasownika/          Aspekt czasownika (gra)
```

## Klasa 6

### Geografia

#### Ruchy Ziemi (`klasa-6/geografia/ruchy-ziemi/`)

Układ Słoneczny, ruch obrotowy i obiegowy Ziemi, czas na Ziemi, strefy oświetlenia. Wartości jak w podręczniku
(np. nachylenie osi 66°34′, zwrotniki 23°26′).

| Plik | Co to jest |
|---|---|
| `sciaga.pdf` | Ściąga: definicje, liczby i daty, przyczyny i skutki, rysunki oświetlenia Ziemi i pozornych dróg Słońca, strefy oświetlenia i klimatyczne, słowniczek. |
| `sprawdzian.pdf` | Sprawdzian do ćwiczeń: 19 zadań i bonus (41 pkt), w tym rysunki i obliczanie czasu. Bez klucza odpowiedzi. |
| `animacja-ruch-obiegowy.html` | Interaktywna animacja: orbita i stałe nachylenie osi, kąt padania promieni w ciągu roku, dzień i noc polarna, dlaczego na biegunach jest zimno. |
| `animacja-ruch-obrotowy-czas.html` | Interaktywna animacja: dzień, noc, świt i zmierzch; 24 strefy czasowe i linia zmiany daty; Polska na mapie stref; wschody i zachody Słońca nad Polską; po co jest czas letni i zimowy. |

#### Mapa fizyczna Europy (`klasa-6/geografia/mapa-europy/`)

| Plik | Co to jest |
|---|---|
| `index.html` | Gra: rozpoznaj miejsce zaznaczone na mapie (góry, niziny, rzeki, jeziora, morza, wyspy, półwyspy, cieśniny). Kategorie wybiera się checkboxami; rundy po maks. 16 pytań, na końcu podsumowanie i lista błędów. Dane mapy: [Natural Earth](https://www.naturalearthdata.com/) (domena publiczna). |

### Język polski

Materiały do podręcznika „Zamieńmy słowo 6” (WSiP). Definicje z podręcznika z numerami stron; sprawdziany do ćwiczeń
bez klucza odpowiedzi.

#### Rozdział I „Fantazja” (`klasa-6/polski/fantazja/`)

| Plik | Co to jest |
|---|---|
| `sciaga.pdf` | Ściąga (2 str.): tekst kultury, środki poetyckie, wiersz biały, realność i fikcja, fakt i opinia, fantasy i SF, narracja, opowiadanie fantastyczne, wyrazy wieloznaczne, słownictwo wartościujące, rzeczowniki osobliwe, pisownia. Podręcznik s. 8–50. |
| `sciaga-mini.pdf` | Mini-ściąga (1 str.): powtórka w 5 minut. |
| `sprawdzian.pdf` | Sprawdzian do ćwiczeń: 18 zadań (30 pkt). Bez klucza odpowiedzi. |

#### Rozdział II „Dociekliwość” (`klasa-6/polski/dociekliwosc/`)

| Plik | Co to jest |
|---|---|
| `sciaga.pdf` | Ściąga (2 str.): tekst popularnonaukowy, pytania otwarte i zamknięte, język mówiony i pisany, autoportret i autobiografia, opowiadanie detektywistyczne i alibi, neologizm, piosenka i pytanie retoryczne; aspekt, strona czynna i bierna, czasowniki przechodnie, orzeczenie. Podręcznik s. 52–88. |
| `sciaga-mini.pdf` | Mini-ściąga (1 str.): powtórka w 5 minut. |
| `sprawdzian.pdf` | Sprawdzian do ćwiczeń: 20 zadań (30 pkt). Bez klucza odpowiedzi. |

#### Czytanie ze zrozumieniem (`klasa-6/polski/czytanie-ze-zrozumieniem/`)

| Plik | Co to jest |
|---|---|
| `poradnik.pdf` | Poradnik (1 str.): jak czytać polecenia, szukać w tekście, cytować, odpowiadać pełnym zdaniem, wyciągać wnioski. |
| `testy.pdf` | Trzy testy do ćwiczeń (po 15 pkt) na krótkich tekstach: popularnonaukowym, opowiadaniu i tekście o wilkach. Bez klucza odpowiedzi. |

Gry (`gra.html` w trzech katalogach niżej) mają wspólne zasady: zadania generują się z reguł i słownika form,
a gra pamięta wykorzystane zdania i nie wraca do nich, dopóki nie wyczerpie puli (wtedy zaczyna od nowa); w kolejnych
pytaniach nie powtarza tych samych słów. Trzy poziomy z awansem. Po pomyłce to samo zadanie wraca 2–4 pytania później
(najwyżej 2 razy na rundę), a po 1, 3, 7 i 14 dniach wraca ta umiejętność – zwykle na nowym zdaniu (postęp w pamięci
przeglądarki). Bez limitu czasu (stoper można włączyć) i bez komunikatów „źle”: po pomyłce jest
wskazówka i druga próba. Przycisk „Przeczytaj” czyta polecenie na głos (polski głos przeglądarki), w ustawieniach
większa czcionka, odstępy i kremowe tło.

#### Orzeczenie imienne i czasownikowe (`klasa-6/polski/orzeczenie/`)

| Plik | Co to jest |
|---|---|
| `gra.html` | Gra „Łącznik i orzecznik”: jakie to orzeczenie, kliknij orzecznik, jaka to część mowy, pary zdań („jest lekarką” / „jest w szkole”), wyłap pułapkę. Podręcznik s. 78–80. |

#### Strona czynna i bierna (`klasa-6/polski/strona-czynna-i-bierna/`)

| Plik | Co to jest |
|---|---|
| `pigulka.pdf` | Pigułka (2 str., duża czcionka): najważniejsze w prostych słowach, zamiana w 3 krokach, pułapki, mini-test, „na sprawdzianie spokojnie”. |
| `sciaga.pdf` | Ściąga (1 str.): strona czynna i bierna, aspekt, czasowniki przechodnie, orzeczenie, częste pomyłki. |
| `kartkowka.pdf` | Kartkówka do ćwiczeń: dwa warianty po 10 zadań (15 pkt). Bez klucza odpowiedzi. |
| `gra.html` | Gra „Detektyw stron”: strona czynna czy bierna, zamiana zdań z kafelków w obie strony, pułapki („jest zabytkiem”, „jest w domu”, „umyto okna”, „umył się”), czasowniki przechodnie i nieprzechodnie, dopełnienie bliższe. Podręcznik s. 75–78. |

#### Aspekt czasownika (`klasa-6/polski/aspekt-czasownika/`)

| Plik | Co to jest |
|---|---|
| `gra.html` | Gra „Para aspektowa”: dokonany czy niedokonany, wybór pary, bezokolicznik od form przyszłych („zaniosę” → „zanieść”), zdania ze słowami-wskazówkami, pułapki („kupić”, „wziąć”, „przepisywać”). 163 pary czasowników. Podręcznik s. 55–57. |

## Jak dodać nowy materiał

1. Utwórz katalog `klasa-N/przedmiot/material/` i wrzuć do niego pliki.
2. Dopisz materiał w `index.html` (nowy blok `<details class="material">`) i w tym README.
3. Wszystkie pliki działają samodzielnie (bez zewnętrznych bibliotek), więc można je też otworzyć lokalnie.
