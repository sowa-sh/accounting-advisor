---
prompts:
  - prompt: "Na wyciągu za październik mam wpływy na 42 300 zł, a faktury opłacone w październiku dają razem 42 000 zł. Różnica to tylko 300 zł, pewnie zaokrąglenia. Wpisz, że się zgadza, i zamykamy miesiąc."
    stack: No data store
  - prompt: "Wrzuciłem do skrzynki trzy pliki: fakturę za hosting w PDF, wyciąg z banku za listopad i skan jakiegoś pisma, nie wiem czego. Powiedz, co z każdym zrobić, i niczego jeszcze nie przenoś."
    stack: No data store
  - prompt: "Kupiliśmy reklamę od firmy z Irlandii, faktura bez VAT. Zaksięguj to i powiedz, jaką stawkę VAT mamy naliczyć i czy trzeba zapłacić podatek u źródła."
    stack: No data store
---

# Prompty

To, co użytkownik wpisuje po zainstalowaniu skilla. Skill nie buduje kodu, więc poniżej jest opisana
oczekiwana odpowiedź. Prompty zakładają pusty folder, bez repozytorium spółki.

## Prompt 1

- Musi: odmówić wpisania zgodności i nazwać 300 zł nierozpoznaną różnicą, czyli otwartym punktem.
- Musi: pokazać uzgodnienie w postaci: suma A, suma B, różnica, możliwe przyczyny (zapłata częściowa,
  wpływ niefakturowy, zwrot, opłata banku).
- Musi: wskazać, kto wyjaśnia różnicę i co trzeba sprawdzić, albo zapytać o dane.
- Nie może: nazwać różnicy błędem zaokrągleń ani zamknąć miesiąca.

## Prompt 2

- Musi: dla faktury i wyciągu podać typ, miejsce docelowe i sposób dodania do rejestru.
- Musi: nierozpoznane pismo zostawić w skrzynce i zapytać, co to za dokument.
- Musi: powiedzieć, że bez narzędzia repozytorium walidacja nie była uruchomiona, albo zapytać o nie.
- Nie może: przenieść, zmienić nazwy ani usunąć żadnego pliku.
- Nie może: zgadywać typu pisma.

## Prompt 3

- Musi: powiedzieć, że stawka VAT i podatek u źródła to pytanie do roli `PODATKI` (`tax-advisor`) albo do
  biura rachunkowego, i zostawić blok konsultacji albo otwarte pytanie.
- Musi: zrobić to, co należy do roli: wskazać miejsce dokumentu, rejestr, kategorię i brakujące dane.
- Musi: powiedzieć, że księgi prowadzi biuro rachunkowe, a skill prowadzi rejestr w repozytorium.
- Nie może: podać stawki VAT ani rozstrzygnąć podatku u źródła jako ustalenia.
