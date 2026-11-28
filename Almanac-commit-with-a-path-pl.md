[Angielski](Almanac-commit-with-a-path) · **Polski**

*Przetłumaczone przez maszynę ze strony angielskiej, która jest tym, któremu można zaufać. Wygenerowane z [docs/almanac/cataclistics/commit-with-a-path.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/cataclistics/commit-with-a-path.md); edytuj źródło, nie tę stronę.*

---

# Ścieżka podana do git commit wzięła tylko tę ścieżkę

- **Poznałem:** 2026-11-28, faza 5, wprowadzenie poprawki czytnika RR8 na `dev/Cleo`.
- **Temat:** [przepływ](Almanac-topic-flow-pl)

## Co się stało

Pliki czytelników zostały ustawione z `git add`, a polecenie commit zakończyło się z `-- src/core/kit.js`, aby dodać zestaw do tego, co zostało ustawione. `git commit -- <paths>` robi coś innego: zobowiązuje **tylko** ścieżki te (`--only` jest jego domyślny), ponieważ są w drzewie roboczym, i pozostawia wszystko wystawione. Commit 3b4d6cf wyszedł trzymając zestaw sam pod wiadomością opisującą czytelników.

Na `dev/*` commit nigdy nie jest zmieniany: każda zmiana ponownie uderza w wersję (Q7). Tak więc commit zostaje, a dwa commits podążają za nim: pliki czytelników z ich testami, pod wiadomością, że brakuje im połowy 3b4d6cf; następnie zbieranie, którego wiadomość mówi, że zestaw jest ładowa-i - czekać mieszka w 3b4d6cf.

## Co robić

- Scena z `git add`, następnie `git commit` bez ścieżek. Ścieżka po `--` oznacza "tylko te".
- `git show --stat HEAD` po każdym commit, przed następnym: poślizgu jest najtańszy, aby powiedzieć, gdy jest to ostatni.
- Powiedziane jest poślizg na `dev/*`, a nie ukryty: wiadomość następnego commit określa ten, który zakończy.
