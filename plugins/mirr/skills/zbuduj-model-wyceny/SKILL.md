---
name: zbuduj-model-wyceny
description: Budowa i rozwijanie modelu wyceny firmy w MIRR, czyli komponentów z materiałem i robocizną oraz opisu, jak firma mierzy i wycenia dany rodzaj zleceń. Użyj, gdy właściciel mówi „zbudujmy model wyceny”, „naucz się, jak wyceniam”, „dodaj to do modelu”, „zapamiętaj, że przy takim zleceniu robimy tak”, albo gdy wycena z modelu pokazała brak komponentu.
---

# Zbuduj model wyceny firmy

Model wyceny to wiedza firmy zapisana w MIRR tak, żeby agent umiał z niej złożyć wycenę zlecenia, także takiego, które różni się od poprzednich. Składa się z trzech rzeczy:

- **komponenty**: prace z materiałem i robocizną w środku; każdy ma opis, kiedy wchodzi, i wymiar, z którego liczy się jego ilość;
- **opisy produktów**: czym jest materiał, gdzie idzie, czym go zastąpić;
- **treść modelu**: jak firma mierzy, od jakich wyborów zależy komponent, pozycje z kwotą albo stawką, o co pytać klienta i w jakiej kolejności.

Ceny zostają w katalogu MIRR i biorą się z faktur. Do modelu ich nie wpisujesz.

## Zanim zaczniesz

1. Sprawdź katalog: `get_company_info` (pole `overhead_hourly`), `list_products` i `list_resources` z `limit: 500`. Gdy nie ma produktu robocizny w godzinach z ceną (zasób typu robocizna w h, godz, godz. albo rbh, w produkcie, z ceną) albo w katalogu brakuje materiałów do pierwszej pracy, powiedz to właścicielowi i zaproponuj, żebyście najpierw uporządkowali katalog według umiejętności `wzbogac-katalog`. Gdy MIRR nie zna kosztów firmy na godzinę, też to powiedz: bez nich ekran ceny liczy procentem.
2. Sprawdź, co już jest: `list_estimating_models`, a dla istniejącego modelu `get_estimating_model`. Rozwijasz istniejący model, nie zakładasz drugiego na to samo.
3. Ustal z właścicielem jeden rodzaj zleceń na jeden model (np. dom szkieletowy, wykończenia, dachy). Firma może mieć kilka modeli.
4. Poproś o dwie albo trzy prawdziwe realizacje tego rodzaju: wyceny, kalkulacje albo budowy z fakturami w MIRR. Model budujesz na nich, a nie z ogólnej wiedzy.

## Kolejność

1. **Jak firma mierzy.** Wypisz wymiary, z których właściciel liczy prace (powierzchnia ścian, obwód, metry rynien, sztuki). Przy każdym zapisz jego definicję słowami właściciela: od czego do czego, z otworami czy bez. Ten sam wymiar ma mieć w całym modelu jedną nazwę.
2. **Prace.** Rozpisz zlecenie na prace w kolejności robót. Jedna praca to jeden komponent liczony z jednego wymiaru. Gdy praca ma odmiany (inny materiał, inna grubość, inny sposób), każda odmiana jest osobnym komponentem z opisem, kiedy wchodzi. Nie rób jednego dużego komponentu z wyborami w środku.
3. **Skład komponentu.** Dla każdej pracy: materiały z katalogu firmy (`list_products`, `list_product_resources`) z normą na jednostkę pracy i robocizna jako składnik z produktem robocizny, w godzinach na jednostkę. Materiał, który zależy od drugiej wielkości (grubość, liczba warstw), zrób osobnym komponentem, a w wymiarze napisz wprost, przez co mnożyć, z przykładem.
4. **Skąd norma.** Przy każdym składniku zapisz rodzaj i źródło normy:
   - `karta`: z karty produktu albo wytycznych producenta (`get_product_card`, tylko pewna karta);
   - `budowa`: zakupy z jednej realizacji podzielone przez jej wymiar; napisz, z której;
   - `koszt`: kwota zakupów zapisana jako ilość jednego produktu, gdy nie da się policzyć zużycia; taka norma nie nadaje się do przenoszenia na inny materiał;
   - `zalozenie`: liczba od właściciela albo szacunek do potwierdzenia.
   Normy nie zgadujesz. Gdy jej nie ma, zapytaj właściciela i zapisz jako założenie.
5. **Pozycje z kwotą albo stawką.** Podwykonawcy, koszty stałe budowy i inne pozycje, które nie mają składu, opisz w treści modelu jako tabelę: kategoria, nazwa, z czego liczy się ilość, cena albo „kwota z oferty”, wartość domyślna, gdy firma ją ma.
6. **Treść modelu.** Zapisz ją w `upsert_estimating_model`: jak firma mierzy, tabela wymiarów, wybory, od których zależy komponent, pozycje z kwotą albo stawką, kolejność pytań do klienta, uwagi do norm. Krótko i konkretnie: to czyta agent przy każdej wycenie.
7. **Komponenty.** Zapisz je przez `upsert_model_component`. Id komponentu zacznij od skrótu modelu i numeru kategorii (np. `DOM-07-POKRYCIE-DACHOWKA`), żeby spis układał się w kolejności robót. Komponent wspólny dla kilku modeli (rusztowanie, wywóz odpadów) oznacz jako wspólny dla firmy.
8. **Opisy produktów.** Produktom użytym w modelu, które nie mają opisu, zapisz krótki opis przez `set_product_description`, tak jak w umiejętności `wzbogac-katalog`. Parametry tylko z pewnej karty zasobu albo od właściciela.
9. **Sprawdzian.** Złóż z modelu wycenę jednej z realizacji, na których go budowałeś, i porównaj z jej kosztem w MIRR (`get_project_pnl`) albo z kalkulacją właściciela. Każdą różnicę ponad 10% omów z właścicielem: błąd normy, brak pracy w modelu albo wyjątek tej budowy.

## Zasady

- Zapisujesz to, co właściciel potwierdził. Po każdej porcji (wymiary, prace jednej kategorii) pokaż, co zapisujesz, i poczekaj na odpowiedź.
- Materiału, którego nie ma w katalogu, szukaj w zasobach z faktur poza katalogiem (`list_pending_resources`) i zaproponuj właścicielowi dodanie go do katalogu. Nowy produkt zakładasz tylko na jego prośbę.
- Istniejącego komponentu nie przerabiasz na inny wariant. Wariant to nowy komponent, bo stary jest w zapisanych wycenach i w głowie właściciela.
- Przepisów, które MIRR nazywa przepisami silnika wyceny, nie zmieniasz.
- Model ma opisywać, jak firma pracuje dziś. Gdy właściciel mówi „zapamiętaj, że przy takim zleceniu robimy tak”, dopisz to do treści modelu albo dodaj komponent i powiedz, co się zmieniło.
- Nie pokazujesz właścicielowi nazw narzędzi ani pól.
