---
name: wlasna-umiejetnosc
description: Zamiana powtarzalnej pracy właściciela (oferty, przeglądu tygodnia, rozliczenia budowy, odpowiedzi klientom) w jego własną umiejętność opartą na danych z MIRR. Użyj, gdy właściciel mówi „naucz się, jak to robię”, „zapamiętaj ten sposób”, „zrób z tego umiejętność” albo „rób to zawsze tak”.
---

# Własna umiejętność właściciela

Właściciel chce, żeby agent robił jakąś pracę jego sposobem także w następnych rozmowach. Wynikiem jest zasada firmy w MIRR, model wyceny w MIRR albo plik umiejętności w folderze firmy, czasem kilka z nich.

## 1. Zasada, model wyceny czy umiejętność

- **Zasada firmy** to krótka, stała reguła, którą agent ma stosować zawsze, w jednym albo dwóch zdaniach: „rabat tylko w zamian za zaliczkę albo termin”, „ceny w ofertach podajemy netto”. Trafia do MIRR przez `remember_company_fact`, po zgodzie właściciela, i działa wszędzie, gdzie pracuje agent MIRR: w tej rozmowie, w czacie aplikacji MIRR i na Telegramie.
- **Model wyceny**: jak firma wycenia dany rodzaj zleceń, z czego składa się praca, jak mierzy, jakie materiały i robociznę liczy. Ten sposób trzymamy w MIRR, w modelu wyceny, żeby korzystały z niego wszystkie wyceny firmy. Reguła dotycząca jednego rodzaju zleceń („zawsze dwie warstwy farby”) należy do modelu, nawet gdy właściciel mówi „zawsze”. Prowadź według umiejętności `zbuduj-model-wyceny`, a nie tej.
- **Umiejętność** to przebieg pracy: kilka kroków, dane, z których korzysta, decyzje po drodze, gotowy wynik. Działa w Claude, w folderze, w którym leży.

Powiedz właścicielowi, co z jego opisu jest zasadą, co sposobem wyceny, a co przebiegiem, i zapytaj, czy się zgadza. Gdy wszystko mieści się w zasadach i modelu wyceny, zapisz zasady po zgodzie, przejdź do modelu wyceny i zakończ tę umiejętność.

## 2. Przepytaj z przebiegu pracy

Przeczytaj `zasady-przepytania.md` z tego katalogu i prowadź według nich. Dowiedz się:

- kiedy ta praca się zaczyna i jakimi słowami właściciel o nią prosi;
- jakie są kroki, po kolei;
- skąd bierze dane: które pozycje cennika, komponenty, wyceny wzorcowe, faktury albo pliki;
- jakie decyzje podejmuje po drodze i według czego;
- jakie są wyjątki;
- jak wygląda gotowy wynik i gdzie ma trafić w MIRR;
- czy któryś krok ma się wydarzyć po czasie (po trzech dniach, co piątek). Plik umiejętności sam się nie uruchomi, więc taki krok zapisz w MIRR jako zadanie z terminem (`create_task`) albo zadanie startowe kolumny (`upsert_column_starter_task`), za zgodą właściciela.

To, co właściciel mówi o danych, sprawdzaj w MIRR na bieżąco: czy taka pozycja cennika albo komponent istnieje, jak się nazywa, czy ma cenę. Pytaj, gdy dane w MIRR nie zgadzają się z jego opisem.

Gotowe, gdy front jest pusty, a właściciel potwierdził podsumowanie przebiegu.

## 3. Napisz umiejętność

Plik `SKILL.md` zaczyna się nagłówkiem:

```
---
name: <nazwa małymi literami, słowa łączone myślnikiem>
description: <co robi, w jednym zdaniu>. Użyj, gdy <słowa, którymi właściciel o to prosi>.
---
```

W `description` wpisz po jednej frazie na każdy przypadek, w którym umiejętność ma się uruchomić, słowami właściciela. Opis widać w każdej rozmowie, więc niech będzie krótki.

Treść:

- Kroki po kolei. Każdy kończy się warunkiem „Gotowe, gdy…”, po którym widać, że krok jest skończony.
- Ceny, stawki, koszty i normy zużycia zostają w MIRR. Umiejętność mówi, którym narzędziem i z której pozycji cennika albo komponentu je wziąć, a w tekście nie ma żadnej kwoty. Dzięki temu po zmianie cen w MIRR umiejętność liczy dobrze bez poprawiania.
- Narzędzia MIRR nazywaj samą nazwą, na przykład `list_pricing_items`.
- Pisz, co agent ma zrobić. Przy decyzji podaj powód, który podał właściciel.
- Zostaw tylko to, czego agent nie wie sam: sposób firmy, jej wyjątki, jej powody. Materiał potrzebny tylko w części przypadków (na przykład osobne zasady dla jednej usługi) przenieś do osobnego pliku obok `SKILL.md` i napisz w kroku, kiedy go przeczytać.
- Wynik zapisuj w MIRR według zasad pracy z MIRR: wycena przez narzędzia wycen, notatka w karcie.

Gotowe, gdy plik ma nagłówek, kroki z warunkami ukończenia i ani jednej kwoty.

## 4. Pokaż, zapisz, wypróbuj

Pokaż właścicielowi treść i popraw ją według jego uwag. Po jego zgodzie zapisz plik w `.claude/skills/<nazwa>/SKILL.md` folderu, w którym działa ta rozmowa. Gdy folder ma `log.md`, dopisz w nim wpis o nowej umiejętności. Gdy rozmowa nie ma dostępu do plików, oddaj treść do skopiowania i powiedz, że plik trzeba zapisać w tym miejscu folderu firmy.

Zaproponuj próbę na prawdziwym przykładzie, na przykład na ostatniej ofercie albo budowie z MIRR, i porównaj wynik z tym, co zrobił właściciel. Różnice poprawiaj w pliku.

Gotowe, gdy plik jest zapisany albo przekazany, a zasady firmy (jeśli były) są w MIRR.

---

Na podstawie umiejętności `writing-for-agents` Matta Pococka (licencja MIT).
