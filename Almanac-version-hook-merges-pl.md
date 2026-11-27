[Angielski](Almanac-version-hook-merges) · **Polski**

*Przetłumaczone maszyną ze strony angielskiej, która jest tą, której można ufać. Wygenerowane z [docs/almanac/cataclistics/version-hook-merges.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/cataclistics/version-hook-merges.md); edytuj źródło, nie tę stronę.*

---

# Hak wersji dotykał więcej niż wersja

- **Poznany:** 2026-11-27, połączenie `development` z `dev/dependabot` i `dev/Cleo` po v0.1.3.
- **Temat:** [przepływ](Almanac-topic-flow-pl)

## Co się stało

Dwie rzeczy, obie z `scripts/version.mjs` (Q7):

1. Połączenie, którego wiadomość nie została przekazana, ustało i zakończono z `git commit`. To działa `pre-commit`, przez które połączenie nie przechodzi, więc połączenie przeskoczyło `Z` (0.1.8 do 0.1.9).
2. Driver łączący z `.gitattributes` wziął wyższą wersję `package.json`, `package-lock.json` i `src/manifest.json` i odpisał wszystkie zwroty przez `JSON.stringify(value, null, 2)`. manifest, przechowywany w zakładkach z krótkimi tablicami na jednej linii, pojawił się w przestrzeniach i rozprzestrzenił się na linie; `biome check` nie powiódł się na gałęzi.
3. (Met later the same day, splitting Q10 into two commits.) The hook staged its files with `git add`, so unstaged edits of `package.json` went into a commit they were not meant for (`38dbfc3`).

## Roztwór

`bump-commit` nie robi nic, podczas gdy `MERGE_HEAD` istnieje. Driver zastępuje tylko tekst `"version"` (oraz z pakietu root pliku lockfile) i sprawdza, czy wynik przechodzi z powrotem do niego; formatowanie pliku nigdy nie jest dotykane. Test trzyma oba. Hak zapisuje tylko nową wersję do indeksu (`git hash-object`, `git update-index`), pozostawiając inne edycje bez filmowania. 0.1.9 już w historii pozostaje: wersje nie są przepisywane.

## Rozpoznaj to jeszcze raz

Połączenie, które samo zmienia wersję; połączenie, które reformatuje plik JSON, którego nikt nie edytował. Zaangażowanie posiadające więcej plików niż zostało upozorowane. Narzędzie, które edytuje plik w połączeniu lub haku powinno się zmienić, a etap, najmniej tekst może.
