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

## Jak dodać nowy materiał

1. Utwórz katalog `klasa-N/przedmiot/material/` i wrzuć do niego pliki.
2. Dopisz materiał w `index.html` (nowy blok `<details class="material">`) i w tym README.
3. Wszystkie pliki działają samodzielnie (bez zewnętrznych bibliotek), więc można je też otworzyć lokalnie.
