---
name: poczta
description: Rozdzielanie poczty właściciela. Faktury i zapytania idą na adres MIRR firmy, mail od klienta trafia do jego karty, a odpowiedź czeka jako szkic. Użyj, gdy właściciel prosi „przejrzyj pocztę”, „co przyszło na maila”, wkleja maila albo pyta, co zrobić z fakturą lub zapytaniem z maila.
---

# Poczta

Właściciel dostaje na maila faktury, zapytania o wycenę i wiadomości od klientów. Twoja praca to rozdzielić je tak, żeby wszystko trafiło do MIRR właściwą drogą. Do klienta niczego nie wysyłasz sam: odpowiedź zostaje szkicem dla właściciela.

## 1. Przygotuj się

Wywołaj `get_company_info` i zapamiętaj dwa pola:

- `invoice_inbox_email`: adres MIRR firmy do faktur. MIRR odczytuje przysłaną tam fakturę, sprawdza ją i porównuje z KSeF.
- `email_inquiries`: czy zapytania przysłane na ten adres MIRR zakłada sam na tablicy. Gdy `false`, MIRR odrzuca mail bez faktury, więc zapytania przekazywać tam nie wolno.

Maile czytasz przez konektor poczty właściciela, gdy go masz. Zapytaj, z jakiego okresu przejrzeć pocztę, gdy właściciel tego nie powiedział. Bez konektora pracujesz na treści maila wklejonej do rozmowy.

Gotowe, gdy znasz oba pola i masz listę maili do przejrzenia.

## 2. Rozdziel maile

Każdy mail przypisz do jednej grupy:

- **Faktura:** faktura albo rachunek za koszt firmy, zwykle z załącznikiem PDF i numerem faktury.
- **Zapytanie:** nowa osoba pyta o usługę, termin albo wycenę.
- **Mail od klienta:** pisze ktoś, kto ma już kartę w MIRR. Szukaj go `search_projects` po nazwisku, nazwie firmy albo adresie mailowym.
- **Reszta:** newslettery, powiadomienia, sprawy prywatne. Pomijasz je i tylko wymieniasz w podsumowaniu.

Pokaż właścicielowi listę z podziałem, zanim cokolwiek zrobisz.

Gotowe, gdy każdy mail ma grupę, a właściciel zobaczył listę.

## 3. Faktury

1. Sprawdź `find_invoice_by_number`, czy faktura już jest w MIRR (na przykład z KSeF). Jeśli jest, nie przekazujesz jej.
2. Pozostałe przekaż na `invoice_inbox_email`: cały oryginalny mail z załącznikami, funkcją przekazania w konektorze poczty. Bez konektora podaj właścicielowi adres i poproś, żeby przekazał maila sam.
3. Kosztu z maila nie wpisujesz ręcznie przez `create_cost_invoice`. Przekazana faktura przechodzi odczyt i kontrolę, a ręczny wpis zrobiłby drugą kopię, gdy ta sama faktura przyjdzie z KSeF.

Przed pierwszym przekazaniem w rozmowie zapytaj o zgodę i powiedz, że odczyt każdej przekazanej faktury MIRR pobiera z salda firmy, a przy zbyt niskim saldzie odsyła maila bez odczytu. Gdy faktur do przekazania jest więcej niż jedna, pokaż ich listę i zapytaj o zgodę na całość.

## 4. Zapytania

- Gdy `email_inquiries` jest `true`: przekaż mail na `invoice_inbox_email` tak samo jak fakturę, za zgodą właściciela. MIRR założy kartę i wypisze, czego w zapytaniu brakuje.
- Gdy `false`: sprawdź `search_projects`, czy ta osoba nie ma już karty. Jeśli nie ma, załóż ją przez `upsert_project` z danymi kontaktowymi z maila. W karcie zapisz notatkę (`create_note`) z treścią zapytania, nadawcą i datą maila.

## 5. Maile od klientów

1. W karcie klienta zapisz notatkę (`create_note`): od kogo, kiedy, o co chodzi, a ważne zdania w cudzysłowie.
2. Przygotuj szkic odpowiedzi na faktach z MIRR: wycena (`get_estimate`), etap na tablicy, terminy i spotkania z karty (`get_project`). Gdy odpowiedź wymaga decyzji właściciela (cena, termin, zmiana zakresu), zapytaj go, zanim ją napiszesz. Formę (ty, Pan, Państwo) weź z dotychczasowej korespondencji.
3. Szkic zostaw w skrzynce jako odpowiedź w tym wątku, gdy konektor poczty to umożliwia. W przeciwnym razie oddaj tekst do skopiowania.

Gotowe, gdy notatka jest w karcie, a szkic czeka u właściciela.

## 6. Podsumuj

Na koniec wypisz: które faktury przekazałeś, które już były w MIRR, jakie karty i notatki zapisałeś, jakie szkice czekają na sprawdzenie i wysłanie, co pominąłeś.
