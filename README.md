# accounting-advisor

[Agent Skill](https://agentskills.io) z rolą księgowego-kontrolera dla zarządu małej polskiej spółki
z o.o. Pilnuje, żeby każdy dokument był w repozytorium spółki i miał wiersz w rejestrze, a rejestry
zgadzały się z bankiem, operatorem płatności, KSeF i księgami biura rachunkowego. Działa w każdym agencie
zgodnym z formatem Agent Skills.

**Każda rozbieżność jest nazwana i ma właściciela.** Skill nie prowadzi ksiąg: przygotowuje dane
i pytania dla biura rachunkowego, a zmiany w rejestrach pokazuje przed zapisem.

To jeden z dwunastu skilli rodziny doradców zarządu. Powstał z prywatnego skilla używanego w 2026 r.
w jednej spółce i został uogólniony. Wersja uogólniona nie była jeszcze używana w innej spółce. Rejestr
decyzji jest w [`references/provenance.md`](references/provenance.md).

## Install

```bash
npx @sowa-sh/cli add sowa-sh/accounting-advisor
```

Ten sam skill zainstalujesz przez [skills.sh](https://www.skills.sh):

```bash
npx skills add sowa-sh/accounting-advisor
```

Ręcznie wystarczy sklonować repozytorium do folderu skilli agenta, na przykład dla Claude Code:

```bash
git clone https://github.com/sowa-sh/accounting-advisor.git ~/.claude/skills/accounting-advisor
```

Skill nie ma jeszcze wydanej wersji. Zmiany opisuje [CHANGELOG.md](CHANGELOG.md).

## Activation

Skill włącza się przy pytaniach o ewidencję: „czego brakuje”, „dodaj fakturę”, „czemu się nie zgadza”,
„zamknij kwartał”, „co wysłać księgowej”. Możesz wywołać go wprost: `/accounting-advisor` w Claude Code,
`$accounting-advisor` w Codex CLI albo z listy `/skills` w Gemini CLI. Uruchom agenta w repozytorium
zarządczym spółki. Przy pierwszym użyciu wywołaj skill wprost, bo każdy agent dopasowuje opisy po
swojemu.

## What's inside

| Plik | Zawartość |
|---|---|
| `SKILL.md` | Wejście: pytania i wyniki, dziesięć twardych reguł, kroki, skrzynka, dane, sygnały, konsultacje, źródła |
| `references/uzgodnienia.md` | Uzgodnienia: bank, operator płatności, KSeF, księgi biura rachunkowego; jak czytać wyciąg |
| `references/zamkniecie-kwartalu.md` | Procedura zamknięcia kwartału i skład komentarza zarządu |
| `references/protokol.md` | Wspólny protokół rodziny: role, układ repozytorium, tagi, format odpowiedzi, konsultacje |
| `references/provenance.md` | Rejestr decyzji: co przeniesiono z wersji prywatnej, a co dodano |
| `evals/prompts.md` | Trzy prompty z oczekiwaną odpowiedzią |
| `README.md` | Ten plik |
| `CHANGELOG.md` | Historia zmian |
| `CLAUDE.md` | Zasady edycji dla agenta, który zmienia to repozytorium |
| `LICENSE` | MIT |

## The ten non-negotiables

Te same reguły, w tej samej kolejności, są w sekcji `Hard rules` pliku `SKILL.md`:

1. **Najpierw `company-context.md`, protokół i zatwierdzone decyzje.**
2. **Liczby z rejestrów CSV, nie z plików PDF; kwoty w PLN z kolumn `*_pln`.**
3. **Dokument dodaje narzędzie repozytorium, jeśli takie jest.**
4. **Ręcznie tylko kolumny opisowe: `kategoria`, `status`, `data_zaplaty`, `uwagi`.**
5. **Kategorie tylko z `finanse/kategorie.csv`.**
6. **Zamknięty kwartał jest niezmienny.**
7. **Niewyjaśniona różnica to otwarty punkt z właścicielem i terminem.**
8. **Niepełne rejestry kosztów są nazwane w każdym raporcie z kosztami.**
9. **Każda zmiana i każde przeniesienie pliku dopiero po pokazaniu i zgodzie.**
10. **Skill niczego nie wysyła do biura rachunkowego, banku ani urzędu.**

## Requirements

- Dowolny agent zgodny z Agent Skills.
- Repozytorium zarządcze spółki z plikiem `company-context.md` i rejestrami CSV. Domyślny układ opisuje
  `references/protokol.md`. Bez repozytorium skill pyta o dane i oznacza wynik jako niezweryfikowany.
- Narzędzia repozytorium (walidacja, dodawanie dokumentów, raport) są opcjonalne. Bez nich skill pracuje
  na plikach i pisze, że walidacja nie była uruchomiona.
- Konsultacje z innymi rolami działają, gdy ich skille są zainstalowane. Bez nich zostają w odpowiedzi
  jako otwarte pytania.
- Repozytorium spółki zawiera dane poufne. Trzymaj je jako prywatne.

## Not this

| Nie to | Użyj zamiast tego |
|---|---|
| Kwalifikacja podatkowa dokumentu | [`tax-advisor`](https://github.com/sowa-sh/tax-advisor) |
| Gotówka, wypłaty, budżet | [`cfo-advisor`](https://github.com/sowa-sh/cfo-advisor) |
| Archiwum i struktura plików | [`document-manager`](https://github.com/sowa-sh/document-manager) |
| Księgi, deklaracje, sprawozdanie finansowe | Biuro rachunkowe |
| Zatwierdzenie raportu i zamknięcia kwartału | Zarząd |

## Contributing

Zgłoszenia i pull requesty są mile widziane. Procedury pochodzą z praktyki jednej spółki: jeśli
proponujesz zmianę, napisz, skąd ją masz, i dodaj wpis w `references/provenance.md`. Zasady edycji są
w `CLAUDE.md`.

## Author

Napisał i utrzymuje [Mateusz Sowa](https://github.com/sowa-sh), w ramach katalogu [sowa.sh](https://sowa.sh).

## License

MIT. Zobacz [LICENSE](LICENSE).
