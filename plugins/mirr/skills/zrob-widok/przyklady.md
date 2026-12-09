# Przykłady widoków

Punkty wyjścia, nie gotowe projekty: każdy widok zaczyna się od przepytania właściciela.

## Tablica budów

Po co: rano zobaczyć, co się dzieje na budowach i która wymaga uwagi.

- Dane: `list_projects` z tablicy produkcji (`board: production`), czytane do końca. Dla każdej budowy w realizacji wynik z `get_project_profitability`.
- Ekran: kolumny jak etapy na tablicy w MIRR; na karcie budowy nazwa, miasto, planowany koniec, poślizg (`days_overdue`) i marża teraz wobec planu.
- Wyróżnienia: budowa po terminie, budowa z kosztami ponad plan, budowa bez zmian od dawna.
- Po kliknięciu: ostatnie notatki i najbliższe wydarzenia z `get_project`.

## Przegląd finansów na piątek

Po co: w piątek zobaczyć, kto zalega z płatnością, ile ma do zapłacenia i do odebrania w najbliższych tygodniach i jak idzie miesiąc.

- Dane: `get_finanse_dashboard` dla bieżącego miesiąca, `list_overdue_invoices` osobno dla przychodów i kosztów (zaległości klientów i wobec dostawców), `get_cashflow_forecast`. Prognoza liczy wpływy i wydatki od zera, bez stanu konta, którego MIRR nie zna; faktury już po terminie są w niej osobno, nie w tygodniach.
- Ekran: u góry przychody, koszty i wynik miesiąca wobec planu; pod spodem lista zaległych płatności od najstarszej, z kwotą i liczbą dni po terminie; na dole wpływy i wydatki na kolejne tygodnie.
- Wyróżnienia: płatność po terminie ponad dwa tygodnie, tydzień, w którym wydatki przewyższają wpływy.
