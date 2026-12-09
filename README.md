# Mirr — konektor Claude Code

Plugin łączy [Claude Code](https://claude.com/claude-code) z **[Mirr](https://app.mirr.pl)** — systemem Budowalki dla firm budowlanych (projekty, wyceny, oferty, faktury kosztowe, czas pracy ekipy). Po instalacji pracujesz na danych swojej firmy prosto z czatu: „zrób wycenę remontu łazienki dla Kowalskiego", „zapisz fakturę za paliwo na budowę przy Polnej", „ile godzin ekipa zrobiła w tym tygodniu".

## Co dostajesz

- **Konektor do Twojego konta Mirr** — Claude czyta i zapisuje projekty, wyceny, faktury i czas pracy bezpośrednio w Mirr. Dane zostają w systemie, nie w rozmowie.
- **Skill `wycena`** — prowadzi wycenę krok po kroku: ceny brane z Twojego cennika (nie zgadywane), braki dopytywane, wynik zapisany w Mirr.
- **Skill `wycen-zlecenie`** — gdy firma ma w Mirr model wyceny: z opisu zlecenia i wymiarów dobiera pozycje cennika, zapisuje wycenę kosztów i podaje link. Inny materiał w jednej wycenie zmienia bez ruszania cennika.
- **Skill `zbuduj-model-wyceny`** — buduje z Tobą model wyceny firmy: opowiadasz, jak mierzysz i liczysz dany rodzaj zleceń, a Claude zapisuje to w Mirr. Działa przy robocie liczonej godzinami ekipy i przy stawkach za metr, punkt i komplet.
- **Skill `wzbogac-katalog`** — porządkuje z Tobą katalog przed budową modelu wyceny: robocizna (godzina własnej ekipy albo stawki za metr, punkt i komplet), koszty firmy, pozycje z faktur czekające na przypisanie (partiami, po Twojej zgodzie), przeliczniki opakowań, zasoby domyślne i opisy produktów.
- **Skill `policz-koszty-firmy`** — liczy z Tobą koszty stałe firmy i ustawia je w Mirr: plan kosztów na miesiąc, godziny ekipy albo średnia sprzedaż, na które się je rozkłada, Twoja pensja, zapas i zysk. Ekran ceny dolicza je potem do każdej wyceny, także w firmie, która nie ma jeszcze faktur w Mirr. Zapisuje dopiero to, co potwierdzisz.
- **Skill `praca-z-mirr`** — pilnuje, żeby efekty pracy (oferty, faktury, wpisy czasu) trafiały do Mirr, a nie ginęły w czacie.
- **Skill `poczta`** — rozdziela Twoją pocztę: faktury i zapytania przekazuje na adres Mirr Twojej firmy (za Twoją zgodą), maile od klientów dopisuje do ich kart w Mirr i przygotowuje szkic odpowiedzi. Niczego nie wysyła do klienta sam.
- **Skill `przepytaj-mnie`** — przepytuje Cię z planu albo decyzji rundami pytań, z gotową propozycją przy każdym. Fakty (koszty, godziny, wyniki budów) sprawdza w Mirr sam, ustalenia o kliencie zapisuje w jego karcie, a pytania, na które odpowiedź zna tylko klient, zbiera w jedną wiadomość do niego.
- **Skill `zrob-widok`** — buduje Ci własny widok z danych Mirr (tablica budów, przegląd finansów na piątek), który sam pobiera aktualne dane i niczego w Mirr nie zmienia.
- **Skill `wlasna-umiejetnosc`** — zamienia Twoją powtarzalną pracę (odpowiedzi klientom po ofercie, przegląd tygodnia, rozliczenie budowy) w Twoją własną umiejętność w folderze firmy. Krótkie reguły zapisuje w Mirr jako zasady firmy, a sposób wyceny przekazuje do modelu wyceny.

## Wymagania

- Konto w [Mirr](https://app.mirr.pl). Konektor jest częścią wdrożenia Budowalki.
- Aplikacja Claude na komputerze albo [Claude Code](https://claude.com/claude-code) w terminalu.

Klucz API nie jest potrzebny. Logujesz się mailem i hasłem do Mirr.

## Instalacja

### W Claude (aplikacja na komputerze albo claude.ai)

1. Wejdź w **Plugins** i kliknij **Add** → **Add marketplace** → **Add from a repository**.
2. Wpisz `Budowalka/mirr-plugins`, wybierz repozytorium z listy i kliknij **Sync**. Zostaw włączone **Sync automatically**, wtedy nowe wersje pluginu przyjdą same.
3. Dodaj plugin **Mirr** plusem.
4. W pluginie Mirr przy konektorze `mirr` kliknij **Connect**.
5. Na stronie logowania Mirr podaj swój mail i hasło i kliknij **Zezwól**.

Sprawdź połączenie: napisz w rozmowie „pokaż moje projekty w Mirr”. Jeśli Claude pokaże Twoje projekty, wszystko działa.

Połączenie widzisz i możesz unieważnić w Mirr w [Ustawieniach → Połączenia](https://app.mirr.pl/ustawienia/polaczenia#konektor).

### W Claude Code w terminalu

Każdy krok to jedna komenda: wklej ją do terminala i naciśnij Enter.

1. Dodaj katalog pluginów Budowalki:

   ```bash
   claude plugin marketplace add Budowalka/mirr-plugins
   ```

2. Zainstaluj plugin Mirr:

   ```bash
   claude plugin install mirr@mirr-plugins
   ```

3. Uruchom Claude Code, wpisz `/mcp`, wybierz `mirr` i zaloguj się mailem i hasłem do Mirr.

4. Sprawdź połączenie: napisz „pokaż moje projekty w Mirr”.

## Aktualizacja

W Claude: **Plugins** → **Add** → **Manage marketplaces**, przy `mirr-plugins` menu **…** → **Check for updates**. Przełącznik **Sync automatically** w tym samym menu pobiera nowe wersje sam.

W Claude Code w terminalu:

```bash
claude plugin marketplace update mirr-plugins
```

Od wersji 1.2.0 plugin nie używa klucza API. Jeśli masz starszą wersję z kluczem, po aktualizacji zaloguj się przez `/mcp` tak jak przy instalacji.

## Klucz API zamiast logowania

Klucze API nadal działają. Przydają się tam, gdzie nie ma jak zalogować się w przeglądarce, na przykład w automatyzacji. Serwer dodajesz wtedy sam, z kluczem w zmiennej `MIRR_TOKEN`:

```bash
claude mcp add --transport http mirr https://app.smova.se/mcp --header 'Authorization: Bearer ${MIRR_TOKEN}'
```

Klucz daje dostęp do danych Twojej firmy w Mirr, więc traktuj go jak hasło:

- nie wklejaj go do plików projektów, repozytoriów ani wiadomości,
- trzymaj go wyłącznie w zmiennej środowiskowej `MIRR_TOKEN` na swoim komputerze,
- gdy podejrzewasz wyciek albo zgubisz komputer, napisz na hej@budowalka.pl. Unieważnimy klucz od ręki i wydamy nowy, a stary przestanie działać natychmiast.

Repozytorium nie zawiera żadnych danych ani sekretów. Bez zalogowania plugin niczego nie odczyta.

## Dla kogo

Mirr budujemy dla małych firm budowlanych w Polsce. Jeśli chcesz pracować tak u siebie: [budowalka.pl](https://budowalka.pl).
