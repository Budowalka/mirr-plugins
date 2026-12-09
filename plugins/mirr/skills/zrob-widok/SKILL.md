---
name: zrob-widok
description: Własny widok z danych MIRR (tablica budów, przegląd finansów, lista zaległych płatności) jako strona Claude, która sama pobiera aktualne dane. Użyj, gdy właściciel prosi „zrób mi widok”, „chcę tablicę budów”, „pokaż mi to na jednym ekranie” albo „przegląd na piątek”.
---

# Zrób widok

Właściciel chce codziennie patrzeć na swoje dane z MIRR w jednym miejscu, bez pytania agenta. Budujesz mu stronę (artefakt Claude), która sama pobiera dane z MIRR jego logowaniem i niczego w MIRR nie zapisuje. Otwiera ją z linku, a zmienia rozmową z tobą.

## 1. Sprawdź połączenie

Strona pobiera dane przez konektor MIRR na koncie Claude właściciela, a nie przez serwer z pluginu ani klucz w tej sesji. W tej rozmowie MIRR bywa podłączony dwiema drogami naraz; zapytania strony i próbne wywołania rób przez konektor konta, pod nazwą, którą ma w ustawieniach konektorów Claude (zwykle `mirr`). Zapytaj, czy na stronie pluginu MIRR albo w ustawieniach konektorów ma konektor MIRR ze stanem „Connected”. Jeśli nie, poprowadź go przez podłączenie i logowanie jego kontem MIRR, zanim zaczniesz budować.

Gotowe, gdy właściciel potwierdził, że konektor MIRR jest podłączony na jego koncie Claude, i znasz jego nazwę.

## 2. Przepytaj

Przeczytaj `zasady-przepytania.md` z tego katalogu i prowadź według nich. Dowiedz się:

- jaką decyzję albo czynność ten widok ma ułatwić i kiedy będzie na niego patrzył (codziennie rano, w piątek, przed rozmową z ekipą);
- co ma widzieć od razu, a co po kliknięciu;
- z jakiego okresu i jak posortowane;
- co ma się wyróżniać (po terminie, ponad budżet, bez ruchu od tygodnia).

Fakty sprawdź sam: wywołaj narzędzia MIRR, z których widok będzie brał dane, i zobacz, jakie pola naprawdę zwracają. Proponuj tylko to, co da się z nich pokazać. Odpowiedzi MIRR to obiekty z listami w środku, a pola z końcówką `_cents` to grosze.

Gotowe, gdy front jest pusty, a właściciel potwierdził, co ma być na ekranie.

## 3. Zbuduj

Gdy narzędzia do artefaktów w tej rozmowie oferują gotowy typ strony do pulpitów i raportów z danych, zacznij od niego i trzymaj się jego instrukcji. Bez takiego typu przed pisaniem kodu przeczytaj opis zdolności artefaktów `mcp` (wywołania konektora) i `desktop` (instalacja jako aplikacja). Instrukcje narzędzi są źródłem prawdy, a ta umiejętność mówi tylko, czego wymaga widok MIRR:

- **Tylko odczyt.** Zapytania strony to wyłącznie narzędzia, które czytają, na przykład `get_pipeline`, `list_projects`, `get_project_profitability`, `get_finanse_dashboard`, `list_overdue_invoices`, `get_cashflow_forecast`. Narzędzie, które coś tworzy, zmienia albo wysyła, nie trafia na stronę, nawet za przyciskiem. Zmiany właściciel robi w rozmowie z tobą albo w MIRR.
- **Świeżość i stany połączenia.** Właściciel widzi, z kiedy są dane, może je odświeżyć i dostaje zrozumiały komunikat po polsku, gdy konektora brak, trzeba się zalogować ponownie, nie dał zgody albo MIRR zwrócił błąd. Stare liczby nigdy nie udają aktualnych. Gotowy typ pulpitu robi część z tego sam; dopisz tylko to, czego nie robi.
- **Pełne dane.** Listy czytaj do końca (`next_offset`). Sumy bierz z pól podsumowania (`total`, `summary`, `podsumowanie`); gdy instrukcje typu każą liczyć z wierszy, sumuj pełną listę i porównaj z podsumowaniem.
- **Wygląd.** Liczby po polsku (spacja w tysiącach, „zł”), miesiące w mianowniku, ekran czytelny bez przewijania na zwykłym laptopie.

Gdy nie znasz argumentów narzędzia, sprawdź je w jego opisie albo w prawdziwym wywołaniu, zanim użyjesz go na stronie.

Przykłady dwóch typowych widoków są w `przyklady.md`.

Gotowe, gdy strona jest opublikowana, pobiera dane z MIRR, a żadne jej zapytanie nie zapisuje.

## 4. Oddaj i zmieniaj

Daj właścicielowi link i powiedz, że przy pierwszym otwarciu Claude zapyta go o zgodę na użycie konektora MIRR. Jeśli Claude oferuje przy artefakcie instalację jako aplikację, wskaż ją; jeśli nie wiesz, czy oferuje, nie obiecuj. Każdą zmianę („dodaj kolumnę z ekipą”, „ukryj zakończone”) wprowadzasz w tej samej stronie, a nie w nowej.
