# Uzgodnienia: bank, operator płatności, KSeF, biuro rachunkowe

Każde uzgodnienie ma tę samą postać: suma A ze źródłem, suma B ze źródłem, różnica, pozycje, które ją
tłumaczą, i pozycje nierozpoznane. Nierozpoznana różnica inna niż zero to otwarty punkt z właścicielem
i terminem, a nie błąd zaokrągleń.

## Bank i rejestry

- Saldo zamknięcia miesiąca M równa się saldu otwarcia miesiąca M+1. Sprawdzaj każde konto osobno,
  w walucie konta (`wyciagi.csv`).
- Wpływy z wyciągu porównaj z fakturami sprzedaży, które mają `data_zaplaty` w tym miesiącu
  (`faktury-sprzedaz.csv`, w walucie faktury). Typowe różnice: zapłaty częściowe, opłaty banku
  pośredniczącego, przelew na rachunek VAT w mechanizmie podzielonej płatności, zwroty, wpływy
  niefakturowe (pożyczki, dopłaty wspólników).
- Rachunek VAT: wpływy z podzielonej płatności i wypłaty na podatki uzgadniaj z ewidencją VAT od biura
  rachunkowego.

### Jak czytać wyciąg

Wskazówki z praktyki autora, z wyciągów jednego banku. Układ kolumn w innym banku może być inny.

- Płatność kartą ma zwykle dwie daty: dzień płatności w tytule operacji i dzień księgowania. To jedna
  operacja. Faktury szukaj po dniu płatności, walucie oryginalnej i kwocie, a `data_zaplaty` w rejestrze
  to dzień księgowania. W prośbie o dokument podaj obie daty.
- Kilka płatności tej samej kwoty u jednego dostawcy dopasowuj po dacie, a nie po samej kwocie. Liczba
  płatności i liczba dokumentów muszą się zgadzać.
- Faktura bywa o kilka dni wcześniejsza od płatności. Jeśli nie ma trafienia w zakresie ±3 dni, sprawdź
  szerszy zakres, zanim uznasz, że dokumentu nie ma.
- Płatność zagraniczna może nie mieć w tytule waluty oryginalnej. Wtedy dopasuj ją po dostawcy i dacie.
- Kursu podanego przez bank w tytule operacji nie używaj do przeliczenia faktury. Rejestr liczy kurs
  NBP.
- Tytuł operacji często zawiera identyfikator transakcji, numer paragonu albo numer faktury dostawcy.
  Użyj go do dopasowania.
- Ta sama operacja bywa w dwóch wierszach: zasilenie z rachunku VAT i przelew do urzędu albo
  przewalutowanie widoczne na obu kontach. To nie jest wpływ ani koszt.
- Kwota zablokowana z nagłówka wyciągu to płatność jeszcze niezaksięgowana. Nie ma jej w operacjach,
  a saldo dostępne jest o nią niższe. Potwierdzi ją wyciąg następnego miesiąca.

## Operator płatności, rejestry i bank

Przykładem operatora jest Stripe.

- Raport transakcji salda: obciążenia minus zwroty minus prowizje równa się wypłaty.
- Faktury z operatora w `faktury-sprzedaz.csv` porównaj z obciążeniami z raportu: numer faktury, kwota,
  waluta.
- Wypłaty porównaj z wpływami na właściwe konto bankowe. Data wypłaty i data księgowania w banku różnią
  się o kilka dni.
- Prowizje operatora są kosztem w kategorii opłat płatniczych. Fakturę operatora księguje biuro
  rachunkowe.

## KSeF i rejestry

Stan wiedzy autora na 2026 r., 🟡: do potwierdzenia w źródle albo u roli `PODATKI` przed użyciem.

- Faktura sprzedaży dla krajowej firmy z okresu, w którym spółka wystawia faktury w KSeF, ma numer KSeF.
  Brak numeru przy nabywcy z NIP to sygnał dla `PODATKI`.
- Faktury zakupu pobrane z KSeF porównaj z listą od biura rachunkowego: czy biuro ma wszystkie.
- Jeśli ta sama faktura jest w rejestrze z dwóch źródeł, usuń ją z jednego z odwołaniem w `uwagi`.

## Repozytorium i księgi biura rachunkowego

- Przychód netto kwartału z `raport-kwartalny.md` porównaj z przychodem w księgach, według zestawienia
  od biura rachunkowego.
- Jeśli rejestry kosztów w repozytorium są niepełne, uzgadniaj sumę kosztów z ksiąg z wydatkami
  z wyciągów. Kategorie będą wtedy przybliżone.
- Różnice kursowe: rejestr pokazuje kurs NBP z dnia roboczego przed wystawieniem faktury, a różnicę przy
  zapłacie liczy biuro rachunkowe. Stan wiedzy autora na 2026 r., 🟡: do potwierdzenia u `PODATKI` albo
  w biurze rachunkowym.
- Wynik uzgodnienia zapisz w sekcji komentarza zarządu w raporcie albo jako pytania do biura
  rachunkowego.
