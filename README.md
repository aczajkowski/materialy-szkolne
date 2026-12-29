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
    orzeczenie/                 Orzeczenie imienne i czasownikowe (gra)
    strona-czynna-i-bierna/     Strona czynna i bierna (gra)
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

Gry do podręcznika „Zamieńmy słowo 6” (rozdział II). Wspólne zasady: zadania generują się z reguł i słownika form,
więc za każdym razem są inne; trzy poziomy z awansem; pytania, które sprawiły kłopot, wracają po 1, 3, 7 i 14 dniach
(postęp w pamięci przeglądarki). Bez limitu czasu (stoper można włączyć) i bez komunikatów „źle”: po pomyłce jest
wskazówka i druga próba. Przycisk „Przeczytaj” czyta polecenie na głos (polski głos przeglądarki), w ustawieniach
większa czcionka, odstępy i kremowe tło.

#### Orzeczenie imienne i czasownikowe (`klasa-6/polski/orzeczenie/`)

| Plik | Co to jest |
|---|---|
| `gra.html` | Gra „Łącznik i orzecznik”: jakie to orzeczenie, kliknij orzecznik, jaka to część mowy, pary zdań („jest lekarką” / „jest w szkole”), wyłap pułapkę. Podręcznik s. 78–80. |

#### Strona czynna i bierna (`klasa-6/polski/strona-czynna-i-bierna/`)

| Plik | Co to jest |
|---|---|
| `gra.html` | Gra „Detektyw stron”: strona czynna czy bierna, zamiana zdań z kafelków w obie strony, pułapki („jest zabytkiem”, „jest w domu”, „umyto okna”, „umył się”), czasowniki przechodnie i nieprzechodnie, dopełnienie bliższe. Podręcznik s. 75–78. |

#### Aspekt czasownika (`klasa-6/polski/aspekt-czasownika/`)

| Plik | Co to jest |
|---|---|
| `gra.html` | Gra „Para aspektowa”: dokonany czy niedokonany, wybór pary, bezokolicznik od form przyszłych („zaniosę” → „zanieść”), zdania ze słowami-wskazówkami, pułapki („kupić”, „wziąć”, „przepisywać”). Ponad 90 par czasowników. Podręcznik s. 55–57. |

## Jak dodać nowy materiał

1. Utwórz katalog `klasa-N/przedmiot/material/` i wrzuć do niego pliki.
2. Dopisz materiał w `index.html` (nowy blok `<details class="material">`) i w tym README.
3. Wszystkie pliki działają samodzielnie (bez zewnętrznych bibliotek), więc można je też otworzyć lokalnie.
