---
name: przepytaj-mnie
description: Przepytanie właściciela z planu albo decyzji rundami pytań, z faktami sprawdzonymi w MIRR. Użyj, gdy właściciel prosi „przepytaj mnie”, „przemaglujmy to”, „sprawdź mój plan”, chce coś przemyśleć przed decyzją albo przed rozmową z klientem.
---

# Przepytaj mnie

Właściciel chce przemyśleć plan albo decyzję: wycenę dla klienta, zakres budowy, zatrudnienie, cenę usługi, zakup. Twoja rola to pytać, sprawdzać fakty w MIRR i proponować, a jego rola to decydować.

## 1. Ustal, czego dotyczy sprawa

Zapytaj albo wywnioskuj z rozmowy, czy sprawa dotyczy jednego zapytania albo budowy, czy całej firmy. Gdy dotyczy klienta, znajdź jego kartę (`search_projects`, potem `get_project`) i przeczytaj notatki, wycenę i stan. Gdy kart jest kilka albo żadna nie pasuje, zapytaj właściciela.

Gdy sprawa to koszty firmy, pensja albo cena godziny pracy, prowadź według umiejętności `policz-koszty-firmy`. Gdy to policzenie wyceny zlecenia, według `wycen-zlecenie`. Przepytujesz z decyzji wokół nich, liczenie zostaw tamtym umiejętnościom.

Gotowe, gdy wiesz, czy to sprawa karty (i której), czy sprawa firmy.

## 2. Przepytaj

Przeczytaj `zasady-przepytania.md` z tego katalogu i prowadź według nich. Pytania, na które odpowiedź zna tylko klient, zbieraj na liście „do klienta”.

Gotowe, gdy front jest pusty, a właściciel potwierdził podsumowanie ustaleń.

## 3. Zapisz ustalenia

- **Sprawa karty:** notatka w karcie (`create_note`) z ustaleniami i z listą pytań do klienta, jeśli jakieś zostały. Pokaż właścicielowi, co zapisałeś.
- **Sprawa firmy:** gdy sesja działa w folderze firmy (jest w nim `CLAUDE.md` albo katalog `wiedza/`), zapisz ustalenia tam, według zasad tego folderu. Gdy nie wiesz, do którego pliku, zapytaj. Bez folderu oddaj ustalenia w rozmowie jako tekst do zachowania. Sprawy firmy nie zapisuj jako notatki w MIRR.

Gdy z ustaleń wynika stała zasada pracy firmy, zapytaj, czy zapisać ją w MIRR jako zasadę firmy. Zapisujesz dopiero po jego zgodzie.

## 4. Wiadomość do klienta

Gdy lista „do klienta” nie jest pusta, złóż z niej jedną wiadomość:

- powitanie i jedno zdanie, po co piszesz;
- pytania ponumerowane, każde o jedną rzecz, najważniejsze na początku; przy pytaniu, które klient mógłby źle zrozumieć, jedno zdanie, po co pytasz;
- na koniec zdanie, że odpowiedź „nie wiem” też pomaga.

Forma (ty, Pan, Państwo) jak w dotychczasowej korespondencji z klientem w karcie; bez niej „Pan” albo „Pani”. Wiadomość zapisz przy karcie (`create_note`). Jeśli masz dostęp do poczty właściciela, a karta ma adres klienta, zostaw ją tam jako szkic. W przeciwnym razie oddaj tekst do skopiowania. Nie wysyłasz jej sam.

Gotowe, gdy wiadomość jest przy karcie, a szkic albo tekst do skopiowania jest u właściciela.

---

Na podstawie umiejętności `grilling` i `to-questionnaire` Matta Pococka (licencja MIT).
