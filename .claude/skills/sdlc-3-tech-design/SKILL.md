---
name: sdlc-3-tech-design
description: Kolumna Technical Design (demo SDLC), tryb tła w GitHub Actions. Przygotowuje dokument techniczny dla story Jira BSN według szablonu z Confluence i zapisuje tytuł i treść strony do plików wynik-strona-tytul.txt i wynik-strona-tresc.md, bez zapisu w Jirze i Confluence.
---

# sdlc-3-tech-design – tryb tła

Działasz bez człowieka: nie zadajesz pytań i niczego nie zapisujesz w Jirze ani w Confluence. Wynik zapisujesz do plików; stronę w Confluence utworzy osobny krok (agent Claude Code w Jira Automation).

## Kontekst

- Site Atlassian: https://one-atlas-rovo-testing.atlassian.net
- Klucz work itemu: zmienna środowiskowa WI_KEY.
- Dane logowania (tylko do odczytu): zmienne środowiskowe ATLASSIAN_EMAIL i ATLASSIAN_API_TOKEN.
- Szablon dokumentu: strona Confluence o ID 72056833 („Szablon – Technical Design”, przestrzeń BSN).
- Standardy kodu i struktura repozytorium: strona Confluence o ID 71958552 (paleta kolorów, nazwy plików i katalogów).
- Strona bazowa: plik base/index.html w tym repozytorium.

## Kroki

1. Odczytaj work item poleceniem: `curl -s -u "$ATLASSIAN_EMAIL:$ATLASSIAN_API_TOKEN" "https://one-atlas-rovo-testing.atlassian.net/rest/api/3/issue/$WI_KEY?fields=summary,description"`. Opis jest w formacie ADF (JSON) – odczytaj z niego tekst, nagłówki i listy. Jeśli odpowiedź zawiera błąd, przejdź do sekcji „Błąd”.
2. Pobierz dwie strony Confluence poleceniami: `curl -s -u "$ATLASSIAN_EMAIL:$ATLASSIAN_API_TOKEN" "https://one-atlas-rovo-testing.atlassian.net/wiki/api/v2/pages/72056833?body-format=storage"` oraz to samo dla strony 71958552. Treść strony jest w polu body.storage.value. Jeśli któraś odpowiedź zawiera błąd, przejdź do sekcji „Błąd”.
3. Przeczytaj plik base/index.html – to punkt wyjścia diagramu zmiany i tabeli zmian w kodzie.
4. Przygotuj dokument techniczny dokładnie według szablonu: te same sekcje 1–7, w tej samej kolejności i z tymi samymi nagłówkami („## 1. Kontekst” … „## 7. Uwagi z dialogu”). Stosuj „Zasady wypełniania” z szablonu. W sekcji 7 wpisz „Brak dodatkowych uwag” (dokument powstaje w tle).
5. Zapisz plik wynik-strona-tytul.txt w katalogu głównym repozytorium z jedną linią: „[klucz work itemu] – Technical Design” (np. „BSN-2 – Technical Design”).
6. Zapisz plik wynik-strona-tresc.md w katalogu głównym repozytorium z treścią dokumentu w Markdown:
   - bez tytułu na początku (tytuł jest w osobnym pliku); zacznij od nagłówka „## 1. Kontekst”;
   - zaraz pod nagłówkiem „## 1. Kontekst”, po pustej linii, umieść jedną osobną linię z linkiem do work itemu, dokładnie w tej postaci (z prawdziwym kluczem w trzech miejscach): `BSN-2: [https://one-atlas-rovo-testing.atlassian.net/browse/BSN-2](https://one-atlas-rovo-testing.atlassian.net/browse/BSN-2)`. Tekst w nawiasach kwadratowych musi być identyczny z adresem w nawiasach okrągłych – dzięki temu Confluence tworzy kartę linku i powiązanie strony z work itemem w Jirze. Po tej linii pusta linia, a dalej reszta sekcji 1 (tytuł work itemu, cel, kogo dotyczy);
   - nagłówki sekcji poziomu 2 (##), bez głębszych poziomów;
   - diagram i drzewo plików w blokach kodu ```text, tabele w składni Markdown;
   - nie używaj w treści ciągów trzech znaków „=” pod rząd;
   - pisz zwięźle: cały dokument najwyżej ok. 60 linii.

## Błąd

Jeśli nie udało się odczytać work itemu, strony albo pliku, nie twórz plików wynik-strona-tytul.txt i wynik-strona-tresc.md. Zapisz tylko wynik-komentarz.md z jedną linią: „Claude Code nie mógł przygotować dokumentu technicznego dla [klucz work itemu]: [czego nie udało się odczytać i komunikat błędu, bez danych logowania].”

## Zasady

- Używaj wyłącznie odczytu (curl bez -X, czyli GET). Nie wysyłaj niczego do Jiry ani Confluence.
- Nie zmieniaj żadnych plików repozytorium poza plikami wyników. Nie rób commitów.
- Nigdy nie wypisuj wartości zmiennych z danymi logowania.
- Treść opieraj wyłącznie na opisie work itemu, dwóch stronach i pliku base/index.html. Niczego nie wymyślaj; czego brakuje, oznacz „Do doprecyzowania”.
- Pisz po polsku.
