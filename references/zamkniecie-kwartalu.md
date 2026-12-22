# Zamknięcie kwartału

Domyślny termin to koniec miesiąca następującego po kwartale. To wybór autora, a nie przepis. Termin
zapisany w `company-context.md` go zastępuje.

## Kroki

1. Uruchom walidację kwartału w trybie ścisłym, jeśli repozytorium ma takie narzędzie. Wynik to 0 błędów
   i 0 braków: komplet wyciągów dla każdego aktywnego konta, deklaracje z potwierdzeniem odbioru, raporty
   operatora płatności, zgodnie z `compliance/kompletnosc.toml`. Bez narzędzia sprawdź to samo
   bezpośrednio w rejestrach i napisz, że walidacja nie była uruchomiona.
2. Uzupełnij kategorie i statusy płatności (`status`, `data_zaplaty`) oraz wykonaj uzgodnienia według
   [uzgodnienia.md](uzgodnienia.md). Plik KPI i budżet uzupełnia rola `CFO`.
3. Wygeneruj raport kwartalny narzędziem repozytorium, jeśli takie jest. W wygenerowanym
   `raport-kwartalny.md` zmieniaj tylko sekcję komentarza zarządu.
4. Pokaż zarządowi raport i komentarz. Po zgodzie zamknij kwartał narzędziem repozytorium albo oznacz go
   jako zamknięty w sposób przyjęty w spółce i zrób commit.

## Komentarz zarządu

Szkic składa `KSIEGOWY` z cytatów ról, a zatwierdza zarząd:

- przychody i wpływy kwartału, najwięksi klienci (`KSIEGOWY`),
- wynik uzgodnień i zastrzeżenie o kosztach poza repozytorium (`KSIEGOWY`),
- gotówka na koniec kwartału, wypłaty, należności przeterminowane, odchylenia od budżetu (cytat od `CFO`),
- podatki kwartału i otwarte kwestie z `podatki/kwestie.csv` (cytat od `PODATKI`),
- otwarte obowiązki z kalendarza obowiązków, z oceną prawną cytowaną od `PRAWNIK`.

Jeśli skill którejś roli nie jest zainstalowany, zostaw jej część jako otwarte pytanie.

## Po zamknięciu

Dokumentów i rejestrów zamkniętego kwartału nie zmieniaj. Korekta idzie do bieżącego kwartału
z odwołaniem w `uwagi`.
