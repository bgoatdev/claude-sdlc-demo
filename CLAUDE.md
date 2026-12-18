# Standardy kodu i struktura repozytorium

Repozytorium zawiera strony demo budowane na podstawie work itemów Jira (projekt BSN). Każda zmiana to osobna wersja strony w katalogu nazwanym kluczem work itemu.

## 1. Repozytorium

| Element | Wartość |
|---|---|
| Repozytorium | bgoatdev/claude-sdlc-demo |
| Gałąź główna | main |
| Publikacja | Każdy merge do main publikuje stronę pod adresem https://bgoatdev.github.io/claude-sdlc-demo/ |
| Strona bazowa | https://bgoatdev.github.io/claude-sdlc-demo/base/ |

## 2. Struktura katalogów

```
claude-sdlc-demo/
├── README.md
├── CLAUDE.md
├── .github/workflows/   workflowy GitHub Actions – nie są zmieniane w ramach work itemu
├── base/
│   └── index.html       wersja bazowa – nigdy nie jest zmieniana
└── [KLUCZ]/
    └── index.html       wersja po zmianie dla jednego work itemu
```

- Każda zmiana powstaje w nowym katalogu nazwanym kluczem work itemu (np. BSN-1/).
- Nowy plik jest kopią base/index.html, w której wprowadza się zmiany.
- Jedna zmiana = jeden katalog = jeden plik index.html.
- Nie zmienia się base/, README.md, CLAUDE.md, .github/ ani katalogów innych work itemów.

## 3. HTML

- Jeden samodzielny plik HTML5 z lang="pl" i meta viewport.
- Tytuł strony (znacznik title): „Formularz kontaktowy – [KLUCZ]”.
- Etykieta wersji na stronie: „Wersja po zmianie – [KLUCZ]”.
- Każde pole formularza ma etykietę (label powiązany z polem przez for i id).
- Pola wymagane oznacza się atrybutem required; walidacja przez atrybuty HTML, bez JavaScriptu.
- Wszystkie teksty widoczne dla użytkownika są po polsku.

## 4. CSS

- Style w znaczniku style w sekcji head; bez zewnętrznych plików, bibliotek i CDN.
- Zachowuje się istniejący układ: wyśrodkowana karta (klasa card) na jasnym tle, czcionka Arial.
- Nowe klasy nazywa się w stylu kebab-case (np. info-note, consent-field).
- Kolory wyłącznie z palety poniżej.

## 5. Paleta kolorów

| Zastosowanie | Kolor |
|---|---|
| Tekst podstawowy | #172b4d |
| Tekst pomocniczy (szary) | #6b778c |
| Tło strony | #f4f5f7 |
| Tło karty | #ffffff |
| Przyciski w wersji bazowej (czerwony) | #de350b |
| Akcent niebieski | #0052cc |
| Akcent zielony | #36b37e |
| Ramka informacyjna – tło | #fffae6 |
| Ramka informacyjna – obramowanie | #ffab00 |

## 6. Dostępność

- Kontrast tekstu do tła co najmniej taki jak w wersji bazowej.
- Elementy interaktywne (pola, przyciski, linki) są dostępne z klawiatury.
- Linki e-mail mają postać mailto.

## 7. Branch, commit i pull request

- Nazwa gałęzi: [KLUCZ]-[skrót tytułu work itemu], małe litery, słowa oddzielone myślnikami, bez polskich znaków.
- Opis commita i tytuł pull requesta: „[KLUCZ] [tytuł work itemu]”. Tytuł work itemu przepisuje się dosłownie: bez zmiany wielkości liter, słów, interpunkcji i kolejności.
- Pull request obejmuje tylko plik [KLUCZ]/index.html.
- Opis pull requesta:
  - jedno zdanie, co zmieniono;
  - kryteria akceptacji z work itemu jako lista kontrolna „- [ ]”;
  - link do strony po publikacji: https://bgoatdev.github.io/claude-sdlc-demo/[KLUCZ]/

## 8. Przegląd kodu

Przy przeglądzie pull requesta sprawdź kolejno:

1. Czy każde kryterium akceptacji z opisu pull requesta jest spełnione. Podaj wynik w formacie „x/y kryteriów akceptacji spełnionych”.
2. Czy pull request obejmuje tylko plik [KLUCZ]/index.html.
3. Czy kod spełnia standardy z sekcji 3–6, w tym paletę kolorów.
