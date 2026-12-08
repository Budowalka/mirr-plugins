---
name: wzbogac-katalog
description: Porządkowanie katalogu firmy w MIRR przed budową modelu wyceny, czyli robocizna (godziny własnej ekipy albo stawki za metr, punkt i komplet), koszty firmy, kolejka zasobów z faktur, przeliczniki opakowań, zasoby domyślne, opisy produktów i braki w komponentach. Użyj, gdy właściciel mówi „uporządkujmy katalog”, „przypiszmy zasoby z faktur”, „przygotuj katalog pod wyceny”, gdy kolejka do przypisania ma setki zasobów albo gdy budowa modelu wyceny stoi na braku robocizny lub materiałów.
---

# Wzbogać katalog

Produkt to grupa zasobów, które mogą się nawzajem zastąpić, z jednostką i zasobem domyślnym. Zasób to konkretna pozycja z faktur albo wpisana ręcznie. Ceny biorą się z faktur. Razem z właścicielem doprowadzasz katalog do stanu, w którym da się zbudować model wyceny dla wybranego rodzaju zleceń. Nie przerabiasz całej kolejki.

## Zasady

- Nic hurtem bez zgody. Pokazujesz propozycję i zapisujesz po odpowiedzi właściciela tylko to, co potwierdził. Zgoda dotyczy partii, którą pokazałeś.
- Po każdej partii podajesz stan liczbami: ile zostało w kolejce, ile jest produktów, ile bez zasobu domyślnego.
- Ceny zostają z faktur. Ceny ręcznej nie zmieniasz, chyba że właściciel wprost o to prosi.
- Przelicznika nie zgadujesz: liczysz go z pewnej karty albo pytasz.
- Przepisów, które MIRR nazywa przepisami silnika wyceny, nie zmieniasz.
- Nie pokazujesz właścicielowi nazw narzędzi ani pól.

## 1. Stan

Odczytaj:

- `get_company_info`: `overhead_hourly` (koszty firmy na godzinę), `overhead_pct` (koszty firmy w procentach obrotu) i `price_settings` (pensja właściciela `owner_salary_monthly`, zapas, zysk, średnia sprzedaż `avg_monthly_sales`, średnie godziny firmy `avg_monthly_hours`). Źródło `override` znaczy wpisane przez właściciela, `computed` wyliczone przez MIRR z faktur albo ewidencji czasu, `missing` brak.
- `list_products`: produkty z jednostką, zasobem domyślnym i jego ceną, opisem; `pending_count` to liczba zasobów w kolejce.
- `list_resources` z `limit: 500`, do końca stron: aktywne zasoby z produktem, typem, jednostką, ceną do wyceny i przelicznikiem (`unit_factor`, ile jednostek produktu to 1 jednostka zasobu).

Zapytaj właściciela o dwie rzeczy. Pod jaki rodzaj zleceń porządkujecie (np. dachy, elewacje, wykończenia): od tego zależy, które zasoby są ważne. I jak firma liczy robotę: godzinami własnej ekipy czy stawkami za jednostkę (metr, punkt, komplet), także płaconymi podwykonawcom. Firma może mieć jedno i drugie.

Katalog jest gotowy do budowy modelu, gdy:

- przy godzinach: jest produkt robocizny w godzinach z ceną (zasób typu robocizna, `item_type` Labor, w jednostce h, godz, godz., rbh albo r-g, przypisany do produktu, z ceną do wyceny) i MIRR zna koszty firmy na godzinę;
- przy stawkach: stawki robocizny mają cenę w katalogu, jako produkty robocizny w jednostce roboty albo jako pozycje cennika ze stawką, i MIRR zna koszty firmy w procentach. Robocizny w godzinach ani kosztów na godzinę wtedy nie wymagasz;
- materiały do prac wybranego rodzaju zleceń są produktami z zasobem domyślnym, ceną i sprawdzonym przelicznikiem.

Sprawdź też pensję właściciela. Gdy jej nie ma, ekran ceny liczy ją jako zero. Gdy jest, a brakuje średnich godzin firmy (przy godzinach) albo średniej sprzedaży (przy stawkach), MIRR też liczy ją jako zero. Powiedz to wprost.

Powiedz właścicielowi zwykłymi słowami, co jest, czego brakuje i od czego zaczniecie. Przy powrocie zaczynasz od tego samego odczytu, bo stan jest w katalogu.

## 2. Robocizna

**Firma liczy godzinami.** Gdy nie ma produktu robocizny w godzinach z ceną:

- Gdy MIRR ma koszty ekipy i ewidencję czasu z ostatnich miesięcy (`list_labor_cost_items` dla kilku miesięcy), policz koszt godziny: koszt ekipy podzielony przez jej godziny, narzędziem `calculate`. Pokaż rachunek i zapytaj, czy to dobra liczba.
- Inaczej zapytaj o koszt godziny pracownika z ZUS, bez narzutu firmy.

Po zgodzie załóż zasób przez `upsert_resource` z `create_if_missing: true`, nazwą w `name` i w `search`, `item_type: "Labor"`, `unit: "h"` i ceną w `unit_cost`, a potem produkt z niego (`create_product_from_resource`). Firma z kilkoma stawkami (własna ekipa, hala, pomocnik) dostaje osobny produkt na każdą.

**Firma liczy stawkami.** Produktu w godzinach nie zakładasz. Stawka to to, co firma płaci za jednostkę roboty, bez swojego narzutu. Zapytaj, czy stawki są już w cenniku (`list_pricing_items`) albo wśród zasobów robocizny. Stawkę, która ma wejść do komponentu razem z materiałem, załóż jako zasób robocizny w jednostce roboty (`item_type: "Labor"`, `unit` np. m², mb, szt, kpl) i zrób z niego produkt. Stawka za całą pracę bez materiału zostaje pozycją cennika i wejdzie do modelu przy jego budowie.

## 3. Koszty firmy

Gdy MIRR nie zna kosztów firmy (źródło `missing`), nie ma pensji właściciela albo brakuje podstawy do pensji (średnich godzin przy godzinach, średniej sprzedaży przy stawkach), powiedz to i zaproponuj, żebyście policzyli koszty firmy według umiejętności `policz-koszty-firmy`. Tam właściciel podaje koszty stałe, a MIRR liczy z nich koszty firmy na godzinę albo w procentach.

Gdy źródło to `computed` albo `planned`, powiedz, ile wychodzi i skąd (z faktur albo z planu kosztów), i zapytaj, czy ta liczba zgadza się z tym, co właściciel wie o firmie. Procent z faktur jest fałszywy, gdy część sprzedaży albo kosztów nie przechodzi przez MIRR albo gdy materiał trafił do kategorii kosztów firmy.

## 4. Kolejka partiami

**Firma bez faktur.** Gdy kolejka jest pusta, a katalog nie ma materiałów, nie czekaj na faktury. Zapytaj o cennik hurtowni albo starą wycenę i załóż z właścicielem pierwsze 15–30 produktów, których używa najczęściej, partiami po zgodzie: zasób z ceną ręczną (`upsert_resource` z `create_if_missing: true`, nazwą w `name` i w `search`, jednostką i ceną w `unit_cost`), potem produkt z niego (`create_product_from_resource`). Powiedz, co będzie dalej: zakup z faktury pojawi się w kolejce jako osobny zasób, wtedy przypisuje się go do tego samego produktu i ustawia jako domyślny. Cena ręczna nie zmienia się sama.


`list_pending_resources` z `detail: true` oddaje zasoby od najczęściej kupowanych, z dostawcą, powodem oczekiwania, propozycją produktu i kartą z internetu. Bierz po 15–20. To, co nie jest materiałem do żadnej wyceny (usługi, leasing, programy, paliwo, narzędzia, kaucje, biuro), proponuj wykluczyć niezależnie od rodzaju zleceń, także z początku kolejki. Materiały do innych rodzajów zleceń zostaw w kolejce i czytaj dalsze strony (`offset`).

Dla każdej partii pokaż jedną tabelę: zasób, dostawca, ile razy kupiony, cena, propozycja. Propozycja to jedno z:

- wyklucz: paliwo, narzędzia, kaucje, transport, opłaty, biuro, odzież (`exclude_resource`);
- nowy produkt: nazwa bez dostawcy i kodu, z parametrem, który odróżnia towar (grubość, wymiar, kolor), i jednostką (`create_product_from_resource`, albo `create_product` i przypisanie);
- do istniejącego produktu (`assign_resource_to_product`), z przelicznikiem, gdy jednostki się różnią (krok 6);
- zostaw w kolejce.

Propozycja produktu i powód „propozycja: nie do wyceny” w kolejce to podpowiedzi MIRR. Sprawdź je, zanim pokażesz.

Ten sam towar z kilku hurtowni to osobne zasoby jednego produktu: przypisz każdy do tego samego produktu. Scalenie nazw (`merge_resource_alias`) jest tylko dla dwóch nazw tego samego towaru od jednego dostawcy; przy różnych dostawcach MIRR odmówi.

Zasób z pustą albo niejasną jednostką (np. „METR”, „godz.” przy materiale) popraw przed przypisaniem: `upsert_resource` z jego `id` i właściwą jednostką, po zgodzie właściciela.

## 5. Aktywne zasoby bez produktu

W odczycie `list_resources` aktywny zasób bez produktu to pozycja starego cennika: ma cenę, ale nie wejdzie do składu komponentu. Przejdź je partiami jak kolejkę, materiały i stawki robocizny osobno. Dla każdego zaproponuj: przypisanie do istniejącego produktu (`assign_resource_to_product`), produkt z tego zasobu (`create_product_from_resource`) albo wykluczenie, gdy firma już go nie używa.

## 6. Opakowania i przeliczniki

Sprawdź przelicznik zasobu, który:

- ma inną jednostkę niż produkt;
- ma tę samą jednostkę, a nazwa mówi o opakowaniu (rolka, paczka, worek, wiadro, karton, op.);
- ma cenę za jednostkę produktu wyraźnie inną niż pozostałe zasoby tego produktu;
- jest jedynym zasobem produktu liczonego w m², mb albo kg.

Cena za jednostkę produktu to cena do wyceny podzielona przez przelicznik. Przeczytaj kartę (`get_product_card`). Gdy karta ma wysoką pewność i podaje zawartość opakowania (rolka 75 m², paczka 3,60 m², worek 25 kg), wylicz przelicznik i pokaż rachunek. Gdy karta ma niską pewność albo jej nie ma, zapytaj właściciela, ile jest w opakowaniu, albo poproś o adres strony towaru i dopiero z nim użyj `lookup_resource_card`.

Zapis po zgodzie: przy przypisaniu `assign_resource_to_product` z `unit_factor`, dla zasobu już w produkcie `set_resource_unit_factor`. Gdy MIRR odmawia przypisania, bo brakuje przelicznika, zapytaj właściciela o liczbę.

## 7. Zasoby domyślne

`suggest_default_resources` daje propozycje z zakupów dla produktów bez zasobu domyślnego albo z domyślnym, który nie nadaje się do wyceny. Sam przejrzyj też produkty, których zasób domyślny nie pasuje do nazwy produktu (inny towar, inna grubość, akcesorium zamiast materiału), i zaproponuj lepszy zasób tego produktu (`list_product_resources`).

Produkt, którego zasób domyślny nie ma ceny, też jej nie ma: poszukaj zakupu tego towaru w kolejce, a gdy go nie ma, zapytaj właściciela o cenę i zapisz ją jako cenę ręczną zasobu (`upsert_resource` z `unit_cost`). Produkt bez żadnego zasobu nie ma ceny. Poszukaj jego zasobu w kolejce, a gdy go tam nie ma, zapytaj właściciela, co pod nim kupuje i u kogo. Gdy firma go nie używa, zaproponuj wyłączenie produktu (`deactivate_product`).

Pokaż tabelę: produkt, obecny zasób domyślny, propozycja, powód. Zapisz po zgodzie (`set_default_resource`). Gdy wynik mówi, że zmienia się koszt komponentów, powiedz, ilu.

## 8. Opisy produktów

Weź produkty potrzebne do wybranego rodzaju zleceń, które nie mają opisu albo mają opis bez materiału, czyli taki, który mówi tylko, w czym się go liczy i gdzie idzie. Gdy zasób domyślny ma kartę z wysoką pewnością, napisz z niej opis: czym jest, do czego służy, parametry. O produkty bez pewnej karty pytaj po kilka naraz: co pod tym kupujesz, gdzie to idzie, czym to zastąpić. Zamiennik wpisujesz tylko ze słów właściciela. Pokaż treść i zapisz po zgodzie (`set_product_description`).

## 9. Komponenty

Gdy firma ma komponenty, z modelem wyceny albo bez: `list_pricing_items` daje listę z kosztem, a `get_model_components` pełny skład do 15 naraz. Przeglądaj po 15 i szukaj braków:

- brak opisu, kiedy komponent wchodzi;
- brak wymiaru, z którego liczy się ilość;
- brak składnika robocizny w komponencie ze składem, gdy firma liczy godzinami;
- składnik bez ceny albo pozycja ze stawką bez ceny;
- skład z normą zero albo koszt ze składu dużo niższy od tego, co firma bierze za tę pracę (MIRR liczy koszt ze składników, nie ze stawki wpisanej obok);
- norma oznaczona jako koszt zapisany jako ilość albo norma z jednej budowy.

Pozycja ze stawką nie ma składu i to nie jest brak. Pokaż listę i zapytaj o to, co da się uzupełnić od razu. Poprawkę zapisz przez `upsert_model_component` po zgodzie; skład podajesz wtedy w całości, a stawkę w `unit_cost`.

## 10. Koniec i powrót

Kończysz, gdy katalog jest gotowy do budowy modelu dla wybranego rodzaju zleceń (warunki z kroku 1), a nie gdy kolejka jest pusta. Podsumuj liczbami, co zrobiliście i co zostało (kolejka, produkty bez zasobu domyślnego i bez opisu, komponenty z brakami). Powiedz, że można wrócić w każdej chwili, a gdy katalog jest gotowy, zaproponuj budowę modelu wyceny według umiejętności `zbuduj-model-wyceny`.

Podsumowania nie zapisujesz jako notatki w MIRR. Gdy sesja działa w folderze firmy (jest w nim `CLAUDE.md` albo katalog `wiedza/`), zapisz tam, gdzie skończyliście i co zostało, według zasad tego folderu. Bez folderu oddaj podsumowanie na koniec rozmowy jako tekst do zachowania.
