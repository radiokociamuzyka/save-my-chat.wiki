[Angielski](Almanac-folder-add-swept-owners-file) · **Polski**

*Przetłumaczone maszyną ze strony angielskiej, która jest tą, której można ufać. Wygenerowane z [docs/almanac/cataclistics/folder-add-swept-owners-file.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/cataclistics/folder-add-swept-owners-file.md); edytuj źródło, nie tę stronę.*

---

# Folder dodany do commit wyrzucił do niego nowy plik właściciela

- **Poznany:** 2026-11-28, faza 7, pisanie notatek z długim czatem na `dev/Cleo`.
- **Temat:** [przepływ](Almanac-topic-flow-pl)

## Co się stało

Sett napisał notatkę do `docs/devlog/` kiedy Cleo pracował. Cleo wyznaczył go jako edytor właściciela `dev/Sarverott` (z oddzielnego drzewa roboczego), ale zostawił nieśledzoną kopię w drzewie roboczym. Następny commit Cleo zainscenizował `git add docs/devlog`, a notatka właściciela trafiła również do własnego commit Cleo (2943e5e). W międzyczasie Sett dopuścił się tej samej notatki na GitHub, z ostatnią nową linią: trzy egzemplarze, i dwa konflikty add/add na połączeniach, każda rozwiązana przez zachowanie kopii Setta.

## Co robić

- Pliki etapowe po nazwie, a nie folderze, kiedy właściciel może pisać w nim.
- `git status --short` przed każdym commit: nieśledzony plik z tego kroku pozostaje na zewnątrz.
- Plik właściciela, raz popełniony na `dev/Sarverott`, pozostawia drzewo robocze innej gałęzi lub nie jest tam ustawiony.
- Przed wykonaniem duplikatu właściciel edytuje na GitHub (`git fetch`, `git log dev/Sarverott..origin/dev/Sarverott`).
