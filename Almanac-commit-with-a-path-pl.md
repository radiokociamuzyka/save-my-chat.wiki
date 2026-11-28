[Angielski](Almanac-commit-with-a-path) · **Polski**

*Przetłumaczone maszyną ze strony angielskiej, która jest tą, której można ufać. Wygenerowane z [docs/almanac/cataclistics/commit-with-a-path.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/cataclistics/commit-with-a-path.md); edytuj źródło, nie tę stronę.*

---

# Ścieżka podana do git commit wzięła tylko tę ścieżkę

- **Poznany:** 2026-11-28, faza 5, wprowadzenie poprawki czytnika RR8 na `dev/Cleo`.
- **Temat:** [przepływ](Almanac-topic-flow-pl)

## Co się stało

Pliki czytelników zostały ustawione z `git add`, a polecenie commit zakończyło się z `-- src/core/kit.js`, miało na celu dodanie zestawu do tego, co zostało ustawione. `git commit -- <paths>` robi coś innego: zobowiązuje **tylko** te ścieżki (`--only` jest jego domyślny), jak są w drzewie pracy, i pozostawia wszystko wystawione. Commit 3b4d6cf wyszedł trzymając zestaw sam pod wiadomością opisującą czytelników.

Na `dev/*` commit nigdy nie jest zmieniany: każda zmiana ponownie uderza w wersję (Q7). Tak więc commit zostaje, a dwa commits podążają za nim: pliki czytelników z ich testami, pod wiadomością, że brakuje im połowy 3b4d6cf, a następnie zebrania, których wiadomość mówi, że zestaw jest załadowany i czekać mieszka w 3b4d6cf.

## Co robić

- Scena z `git add`, następnie `git commit` bez ścieżek. Ścieżka po `--` oznacza "tylko te".
- `git show --stat HEAD` po każdym commit, przed następnym: poślizg jest najtańszy, aby powiedzieć, gdy jest to ostatni.
- Poślizgu na `dev/*` jest powiedziane, a nie ukryte: wiadomość następnego commit nazywa ten, który wypełnia.
