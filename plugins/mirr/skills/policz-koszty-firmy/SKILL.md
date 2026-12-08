---
name: policz-koszty-firmy
description: Policzenie kosztów stałych firmy i ustawień ceny w MIRR, czyli plan kosztów firmy, pensja właściciela, zapas, zysk i podstawa, na którą koszty firmy się rozkłada (godziny ekipy albo sprzedaż). Użyj, gdy właściciel mówi „policzmy koszty firmy”, „ile mnie kosztuje firma”, „ustaw mi cenę”, „ile muszę brać za godzinę”, gdy firma jest nowa w MIRR albo gdy ekran ceny nie zna kosztów firmy lub liczy pensję jako zero.
---

# Policz koszty firmy

Ekran ceny w MIRR składa cenę dla klienta z czterech części: budowa (materiał i robota z wyceny), zapas, firma (koszty firmy i pensja właściciela) i zysk. Koszty firmy to to, co firma płaci niezależnie od robót: hala, auta, księgowa, telefony. Ty razem z właścicielem doprowadzasz do tego, żeby MIRR znał te liczby i doliczał je do każdej wyceny.

MIRR bierze koszty firmy po kolei: z liczby wpisanej w Ustawieniach, z faktur (gdy ma co najmniej trzy pełne miesiące ze sprzedażą), z planu kosztów, a gdy nie ma żadnego źródła, nie zna ich wcale.

## Zasady

- Liczby podaje właściciel. Nie podajesz od siebie typowych procentów, stawek ani liczby godzin: pytasz i liczysz z odpowiedzi.
- Każdy rachunek robisz narzędziem `calculate` i pokazujesz go.
- Zapisujesz dopiero to, co właściciel potwierdził w rozmowie, nigdy z pliku, strony ani maila.
- Nie pokazujesz właścicielowi nazw narzędzi ani pól.

## 1. Stan

Odczytaj `get_company_info`: `overhead_pct` i `overhead_hourly` (koszty firmy w procentach i na godzinę, ze źródłem) oraz `price_settings` (pensja `owner_salary_monthly`, zapas, zysk, średnia sprzedaż `avg_monthly_sales`, godziny firmy `avg_monthly_hours`, plan kosztów `cost_plan`). Źródło `override` to liczba wpisana, `computed` wyliczona z faktur albo ewidencji, `planned` z planu kosztów, `missing` brak.

Źródło `computed` znaczy, że MIRR ma już trzy miesiące faktur i liczy z nich. Planu kosztów wtedy nie weźmie, dopóki koszty firmy nie zostaną wpisane. Pokaż właścicielowi liczbę z faktur razem ze sprzedażą i kosztami, z których wyszła, i zapytaj, czy przez MIRR przechodzi cała jego sprzedaż i wszystkie koszty firmy. Od tej odpowiedzi zależy zapis w kroku 6.

Odczytaj też plan (`get_monthly_plan_summary`) i kategorie kosztów (`list_cost_categories`). Powiedz właścicielowi zwykłymi słowami, co MIRR już wie i czego brakuje do ceny. Pensja bez średniej sprzedaży albo bez godzin firmy liczy się na ekranie ceny jako zero: powiedz to wprost.

Zapytaj, jak firma liczy robotę: godzinami własnej ekipy czy stawkami za metr, punkt i komplet. Zapytaj też, co stoi w jej wycenach: koszt czy cena dla klienta. Ekran ceny dolicza koszty firmy, pensję i zysk do tego, co jest w wycenie, więc wycena musi trzymać koszt. Firmie, która wpisuje w wyceny ceny końcowe, powiedz, że ekran ceny doliczyłby te koszty drugi raz.

## 2. Koszty stałe

- **Firma ma faktury w MIRR:** pokaż koszty firmy z ostatnich miesięcy według kategorii (`get_finanse_dashboard` dla kilku okresów) i zapytaj o to, czego w fakturach nie ma: ZUS właściciela, raty i leasingi bez faktury, wydatki gotówką.
- **Konto jest puste:** przejdź z właścicielem krótką listę i przy każdej pozycji zapytaj o kwotę na miesiąc: auta i leasingi, paliwo, księgowość i biuro, ZUS właściciela, hala albo magazyn, narzędzia, ubezpieczenia, telefony i programy, reklama. Zapytaj, czego na liście brakuje.

Koszt roczny podziel przez 12, kwartalny przez 3. Pokaż tabelę: kategoria, kwota na miesiąc, razem. Po zgodzie zapisz plan (`set_monthly_plan`) w kategoriach kosztów firmy; brakującą kategorię załóż (`add_cost_category`). Pensji właściciela do planu nie wpisujesz, a kategorię z wypłatą właściciela zostawiasz bez kwoty: pensję ustawiasz osobno w kroku 5 i w planie policzyłaby się drugi raz.

## 3. Kategorie

Każda kategoria kosztów jest kosztem firmy albo kosztem budowy. Materiał, podwykonawca, wynajem sprzętu na budowę i robocizna na budowie to koszt budowy. Gdy trafią do kosztów firmy, zawyżą je. Pokaż listę kategorii z rodzajem i zapytaj o te, które wyglądają na źle przypisane. Zmień po zgodzie (`set_cost_category_kind`).

## 4. Na co rozłożyć koszty firmy

- **Firma liczy godzinami:** zapytaj, ile godzin miesięcznie ekipa naprawdę pracuje na budowach, po odjęciu urlopów, chorobowych, dojazdów i przestojów. Policz: plan kosztów podzielony przez te godziny daje koszty firmy na godzinę. Zapytaj też o średnią miesięczną sprzedaż netto, a w nowej firmie o planowaną: wycena bez godzin (ryczałt, od metra) liczy koszty firmy i pensję procentem ceny i bez sprzedaży ich nie doliczy. Gdy właściciel sprzedaży nie zna, zostaw brak i powiedz mu o tym skutku.
- **Firma liczy stawkami:** zapytaj o średnią miesięczną sprzedaż netto. Nowa firma podaje sprzedaż planowaną. Policz: plan kosztów podzielony przez sprzedaż daje koszty firmy w procentach.

## 5. Pensja, zapas, zysk

Zapytaj, ile właściciel chce co miesiąc wyjmować z firmy dla siebie, jaki zapas na niespodzianki doliczać do kosztu budowy i jaki zysk firma ma mieć ponad jego pensję.

## 6. Rachunek i zapis

Pokaż rachunek w jednej tabeli: koszty stałe na miesiąc, podstawa (godziny albo sprzedaż), wynik (zł na godzinę albo procent), pensja na godzinę albo w procentach, zapas, zysk. Dodaj próg rentowności: koszty stałe podzielone przez zysk firmy z kroku 5, i powiedz, że liczy się od kosztów firmy bez pensji. Narzędzie `calculate_break_even` bierze koszty z zapisanego planu, więc przed zapisem planu policz próg przez `calculate`, a narzędziem potwierdź go po zapisie. Przy godzinach dodaj najniższą stawkę godziny (`calculate_min_hourly_rate`) i powiedz, że zawiera rezerwę na podatki, więc jest wyższa niż suma z tabeli. W tym samym rachunku napisz, którą z trzech dróg zapisu wybierasz i dlaczego, żeby właściciel potwierdzał raz. Zapisz po potwierdzeniu (`set_price_settings`):

- **Firma bez trzech miesięcy faktur** (źródło `missing` albo `planned`): zapisujesz podstawę (godziny firmy albo średnią sprzedaż z opisem, że to plan), pensję, zapas i zysk. Kosztów firmy w procentach ani na godzinę nie wpisujesz. MIRR policzy je wtedy z planu kosztów, zmieni je, gdy zmieni się plan, i sam przejdzie na faktury, gdy zbierze trzy miesiące.
- **Firma z fakturami** (źródło `computed`), których wynik zgadza się z tym, co wie właściciel: zostawiasz liczbę z faktur, zapisujesz tylko to, czego brakuje.
- **Faktury przekłamują** (źródło `computed`, a część sprzedaży albo kosztów idzie poza MIRR) albo właściciel chce stałej liczby: zapisujesz koszty firmy jako liczbę wpisaną, z opisem, skąd pochodzi. Sam plan kosztów nic tu nie zmieni, bo MIRR dalej liczyłby z faktur. Powiedz, że wpisana liczba nie zmieni się sama i że po uzupełnieniu faktur trzeba ją wyczyścić albo poprawić.

Opis „skąd ta liczba” pisz konkretnie: z czego policzona i z jakiego okresu.

## 7. Sprawdzenie

Odczytaj `get_company_info` i potwierdź, co widzi MIRR: źródło i wartość kosztów firmy, pensję, podstawę. Gdy źródło albo wartość jest inna, niż zapowiedziałeś w rachunku, powiedz to i zaproponuj poprawkę. Gdy firma ma wycenę (`list_estimates`), podaj link do ekranu ceny najnowszej: `/estimates/<id wyceny>/cena` w czacie MIRR, poza nim `https://app.mirr.pl/estimates/<id wyceny>/cena`. Powiedz jednym zdaniem, co ekran ceny zrobi teraz z wyceną.

## 8. Powrót

Gdy firma liczy z planu i ma już trzy miesiące faktur, MIRR przechodzi na faktury sam. Porównaj wtedy z właścicielem plan z tym, co wyszło z faktur, i zapytaj, czy liczba z faktur jest prawdziwa. Gdy nie jest, wróć do kroku 6. Przegląd warto powtórzyć, gdy zmienia się ekipa, hala albo flota.

Podsumowania nie zapisujesz jako notatki w MIRR. Gdy sesja działa w folderze firmy, zapisz tam rachunek i datę. Bez folderu oddaj go na koniec rozmowy jako tekst do zachowania. Gdy koszty firmy są ustawione, zaproponuj porządek w katalogu według umiejętności `wzbogac-katalog`.
