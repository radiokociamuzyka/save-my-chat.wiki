[Angielski](Almanac-folder-add-swept-owners-file) · **Polski**

*Przetłumaczone przez maszynę ze strony angielskiej, która jest tym, któremu można zaufać. Wygenerowane z [docs/almanac/cataclistics/folder-add-swept-owners-file.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/cataclistics/folder-add-swept-owners-file.md); edytuj źródło, nie tę stronę.*

---

# Folder dodany do commit zamiótł do niego nowy plik właściciela

- **Poznałem:** 2026-11-28, faza 7, pisanie notatek na temat `dev/Cleo`.
- **Temat:** [przepływ](Almanac-topic-flow-pl)

## Co się stało

Sett napisał notatkę do `docs/devlog/` kiedy Cleo pracował. Cleo zobowiązał się do edycji na stronie `dev/Sarverott` (z oddzielnego drzewa roboczego), ale zostawił nieśledzoną kopię w drzewie roboczym. Następne commit Cleo upozorował `git add docs/devlog`, a notatka właściciela trafiła również do własnego commit Cleo (2943e5e). W międzyczasie Sett dopuścił się tej samej notatki na GitHub, z ostatnią nową linią: trzy egzemplarze, i dwa konflikty add/add na połączeniach, każdy rozwiązany przez utrzymanie kopii Setta.

## Co robić

- Pliki etapowe po nazwie, nie folderze, kiedy właściciel może pisać w nim.
- `git status --short` przed każdym commit: nieśledzony plik z tego kroku nie zostaje usunięty.
- Plik właściciela, raz popełniony na `dev/Sarverott`, pozostawia drzewo robocze innej gałęzi lub nie jest tam ustawiony.
- Przed wykonaniem duplikatu właściciel edytuje na GitHub (`git fetch`, `git log dev/Sarverott..origin/dev/Sarverott`).
