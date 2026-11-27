[Angielski](Almanac-ignored-site-dir) · **Polski**

*Przetłumaczone przez maszynę ze strony angielskiej, która jest tym, któremu można zaufać. Wygenerowane z [docs/almanac/cataclistics/ignored-site-dir.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/cataclistics/ignored-site-dir.md); edytuj źródło, nie tę stronę.*

---

# Folder strony publicznej został zignorowany jako wyjście MkDocs

- **Poznałem:** 2026-11-27, faza 4, strona publiczna przeniosła się do Astro (Q13).
- **Temat:** [przepływ](Almanac-topic-flow-pl)

## Co się stało

Strona Astro weszła do `site/`, dobrze zbudowana i przetestowana, jednak `git status` wymieniła tylko arkusz stylów, który się tam przeniósł. `.gitignore` trzymał `site/`, domyślny folder wyjściowy MkDocs, dodany z Read the Docs; i `site/` miał już starą budowę podręcznika. Zaangażowany, jak to było, strona zostałaby pominięta bez słowa: jej źródła nigdy nie dotrzeć do repozytorium, strony pracy nie działa na biegacza.

## Roztwór

MkDocs buduje się w `dist/docs` (`site_dir` w `mkdocs.yml`; Przeczytaj Docs i tak ustawia swój własny folder), linia `site/` została pozostawiona `.gitignore`, a stara budowa została usunięta. `git check-ignore -v <file>` określa linię, która ukrywa plik.

## Rozpoznaj to jeszcze raz

Nowe pliki, których `git status` nie zawiera listy; nazwa folderu niektóre narzędzie domyślnie używa dla swojego wyjścia (`site/`, `build/`, `public/`, `out/`).
