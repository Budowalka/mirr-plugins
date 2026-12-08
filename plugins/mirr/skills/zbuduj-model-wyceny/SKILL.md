---
name: zbuduj-model-wyceny
description: Budowa i rozwijanie modelu wyceny firmy w MIRR, czyli komponentów z materiałem i robocizną oraz opisu, jak firma mierzy i wycenia dany rodzaj zleceń. Użyj, gdy właściciel mówi „zbudujmy model wyceny”, „naucz się, jak wyceniam”, „dodaj to do modelu”, „zapamiętaj, że przy takim zleceniu robimy tak”, albo gdy wycena z modelu pokazała brak komponentu.
---

# Zbuduj model wyceny firmy

Model wyceny to wiedza firmy zapisana w MIRR tak, żeby agent umiał z niej złożyć wycenę zlecenia, także takiego, które różni się od poprzednich. Składa się z trzech rzeczy:

- **komponenty**: prace z materiałem i robocizną w środku albo pozycje ze stawką za jednostkę (metr gładzi, punkt elektryczny); każdy ma opis, kiedy wchodzi, i wymiar, z którego liczy się jego ilość;
- **opisy produktów**: czym jest materiał, gdzie idzie, czym go zastąpić;
- **treść modelu**: jak firma mierzy, od jakich wyborów zależy komponent, pozycje z kwotą z oferty, o co pytać klienta i w jakiej kolejności.

Ceny zostają w katalogu i cenniku MIRR. Do treści modelu ich nie wpisujesz.

## Zanim zaczniesz

1. Zapytaj, jak firma liczy robotę: godzinami własnej ekipy czy stawkami za jednostkę (metr, punkt, komplet), także płaconymi podwykonawcom. Zapytaj też, co stoi w cenniku i w dotychczasowych ofertach: koszt firmy (to, co płaci ekipie i za materiał) czy cena dla klienta. Poznasz to po narzucie w wycenach (`get_estimate`): narzut zero przy cenach wyższych niż cennik znaczy zwykle, że w ofertach są ceny dla klienta. Model i cennik trzymają koszt, a cenę dla klienta ustala ekran ceny, który dolicza koszty firmy, pensję i zysk. Stawki, która jest ceną dla klienta, nie wpisujesz do cennika jako kosztu: zapytaj o koszt albo o narzut, z którego go policzysz. Potem sprawdź katalog: `get_company_info` (pola `overhead_hourly`, `overhead_pct`, `price_settings`), `list_products`, `list_resources` z `limit: 500` i `list_pricing_items`. Przy godzinach potrzebny jest produkt robocizny w godzinach z ceną (zasób typu robocizna w h, godz, godz., rbh albo r-g, w produkcie) i koszty firmy na godzinę. Przy stawkach potrzebne są stawki z ceną (pozycje cennika albo produkty robocizny w jednostce roboty) i koszty firmy w procentach. Gdy brakuje kosztów firmy albo pensji właściciela, zaproponuj najpierw umiejętność `policz-koszty-firmy`. Gdy brakuje robocizny, stawek albo materiałów do pierwszej pracy, zaproponuj porządek w katalogu według umiejętności `wzbogac-katalog`.
2. Sprawdź, co już jest: `list_estimating_models`, a dla istniejącego modelu `get_estimating_model`. Rozwijasz istniejący model, nie zakładasz drugiego na to samo.
3. Ustal z właścicielem jeden rodzaj zleceń na jeden model (np. dom szkieletowy, wykończenia, dachy). Firma może mieć kilka modeli.
4. Poproś o dwie albo trzy prawdziwe realizacje tego rodzaju: wyceny, kalkulacje albo budowy z fakturami w MIRR. Model budujesz na nich, a nie z ogólnej wiedzy.

## Kolejność

1. **Jak firma mierzy.** Wypisz wymiary, z których właściciel liczy prace (powierzchnia ścian, obwód, metry rynien, sztuki). Przy każdym zapisz jego definicję słowami właściciela: od czego do czego, z otworami czy bez. Ten sam wymiar ma mieć w całym modelu jedną nazwę.
2. **Prace.** Rozpisz zlecenie na prace w kolejności robót. Jedna praca to jeden komponent liczony z jednego wymiaru. Gdy praca ma odmiany (inny materiał, inna grubość, inny sposób), każda odmiana jest osobnym komponentem z opisem, kiedy wchodzi. Nie rób jednego dużego komponentu z wyborami w środku.
3. **Skład albo stawka.** Praca, w której firma kupuje materiał, dostaje skład: materiały z katalogu firmy (`list_products`, `list_product_resources`) z normą na jednostkę pracy i robociznę. Robocizna to składnik z produktem robocizny: w godzinach na jednostkę, gdy firma liczy godzinami, albo stawka za jednostkę roboty z normą 1, gdy liczy stawkami. Praca bez materiału, którą firma liczy stawką, jest komponentem ze stawką (`unit_cost`), bez składu. Materiał, który zależy od drugiej wielkości (grubość, liczba warstw), zrób osobnym komponentem, a w wymiarze napisz wprost, przez co mnożyć, z przykładem.
   Gdy firma ma już cennik (`list_pricing_items`), nie zakładasz prac od nowa: istniejącą pozycję podpinasz do modelu po jej id, z opisem, kiedy wchodzi, wymiarem i kategorią. Jej cena i skład zostają. Skład dokładasz jej dopiero wtedy, gdy właściciel chce liczyć w niej materiał z faktur; stawka wtedy znika, a koszt liczy się ze składników.
   Sprawdź przy tym pozycje, które mają skład: MIRR liczy ich koszt ze składników, nawet gdy pozycja ma też wpisaną stawkę. Gdy koszt ze składu jest dużo niższy od stawki (np. skład z zerowymi godzinami), pokaż właścicielowi listę takich pozycji i zapytaj, co ma się liczyć. Gdy stawka, zapisz ją w `unit_cost` razem z pustym składem (`parts: []`).
4. **Skąd norma.** Przy każdym składniku zapisz rodzaj i źródło normy:
   - `karta`: z karty produktu albo wytycznych producenta (`get_product_card`, tylko pewna karta);
   - `budowa`: zakupy z jednej realizacji podzielone przez jej wymiar; napisz, z której;
   - `koszt`: kwota zakupów zapisana jako ilość jednego produktu, gdy nie da się policzyć zużycia; taka norma nie nadaje się do przenoszenia na inny materiał;
   - `zalozenie`: liczba od właściciela albo szacunek do potwierdzenia.
   Normy nie zgadujesz. Gdy jej nie ma, zapytaj właściciela i zapisz jako założenie.
5. **Pozycje z kwotą z oferty.** Pozycje, które nie mają stałej stawki (oferta podwykonawcy na to zlecenie, koszty stałe budowy liczone za każdym razem), opisz w treści modelu jako tabelę: kategoria, nazwa, z czego liczy się ilość, „kwota z oferty” albo wartość domyślna, gdy firma ją ma. Stałe stawki należą do cennika jako komponenty ze stawką, nie do tej tabeli.
6. **Treść modelu.** Zapisz ją w `upsert_estimating_model`: jak firma mierzy, tabela wymiarów, wybory, od których zależy komponent, pozycje z kwotą z oferty, kolejność pytań do klienta, uwagi do norm. Krótko i konkretnie: to czyta agent przy każdej wycenie.
7. **Komponenty.** Zapisz je przez `upsert_model_component`. Id komponentu zacznij od skrótu modelu i numeru kategorii (np. `DOM-07-POKRYCIE-DACHOWKA`), żeby spis układał się w kolejności robót. Komponent wspólny dla kilku modeli (rusztowanie, wywóz odpadów) oznacz jako wspólny dla firmy.
8. **Opisy produktów.** Produktom użytym w modelu, które nie mają opisu, zapisz krótki opis przez `set_product_description`, tak jak w umiejętności `wzbogac-katalog`. Parametry tylko z pewnej karty zasobu albo od właściciela.
9. **Sprawdzian.** Złóż z modelu wycenę jednej z realizacji, na których go budowałeś, i porównaj z jej kosztem w MIRR (`get_project_pnl`) albo z kalkulacją właściciela. Każdą różnicę ponad 10% omów z właścicielem: błąd normy, brak pracy w modelu albo wyjątek tej budowy.

## Zasady

- Zapisujesz to, co właściciel potwierdził. Po każdej porcji (wymiary, prace jednej kategorii) pokaż, co zapisujesz, i poczekaj na odpowiedź. Ogólne polecenie („podepnij cały cennik”, „dodaj powtarzalne prace z oferty”) nie zastępuje listy: nowe pozycje ze stawką i każdą zmianę istniejącej pozycji cennika (kategoria, nazwa, stawka, skład) pokaż w tabeli przed zapisem.
- Gdy stawki w ofertach właściciela różnią się od cennika, wypisz różnice i zapytaj, skąd się biorą, zanim model pójdzie do wycen. Są dwa powody: w ofercie stoi cena dla klienta, a w cenniku koszt (wtedy cennik zostaje), albo cennik jest nieaktualny (wtedy właściciel podaje aktualny koszt).
- Materiału, którego nie ma w katalogu, szukaj w zasobach z faktur poza katalogiem (`list_pending_resources`) i zaproponuj właścicielowi dodanie go do katalogu. Nowy produkt zakładasz tylko na jego prośbę.
- Istniejącego komponentu nie przerabiasz na inny wariant. Wariant to nowy komponent, bo stary jest w zapisanych wycenach i w głowie właściciela.
- Przepisów, które MIRR nazywa przepisami silnika wyceny, nie zmieniasz.
- Model ma opisywać, jak firma pracuje dziś. Gdy właściciel mówi „zapamiętaj, że przy takim zleceniu robimy tak”, dopisz to do treści modelu albo dodaj komponent i powiedz, co się zmieniło.
- Nie pokazujesz właścicielowi nazw narzędzi ani pól.
