[Angielski](Almanac-snap-private-tmp-run) · **Polski**

*Przetłumaczone maszyną ze strony angielskiej, która jest tą, której można ufać. Wygenerowane z [docs/almanac/cataclistics/snap-private-tmp-run.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/cataclistics/snap-private-tmp-run.md); edytuj źródło, nie tę stronę.*

---

# profil task run nie istnieje dla snap 's Firefox

- **Poznany:** 2026-11-28, faza 5, RR9: Ustaw pierwszy `task run` z budowy debug.
- **Temat:** [badanie](Almanac-topic-testing-pl)

## Co się stało

Po zamknięciu Firefox, `task run` otworzył okno dialogowe Firefox mówiące, że jego profil nie istnieje. Firefox na Ubuntu jest snap, a snap ma `/tmp` własnego; `web-ext run` robi tymczasowy profil w systemie `/tmp`, którego snap Firefox nie może zobaczyć.

Testy w prawdziwym Firefox spotkały się już z tym samym `/tmp` ([webdriver-moz-extension](Almanac-webdriver-moz-extension-pl)) i zostały tam naprawione; `task run` nie były ponownie przeglądane, ponieważ Cleo nigdy go nie prowadził.

## Co robić

- Firefox działa na profilu w projekcie, `dist/firefox-profile/` (`--firefox-profile`, `--profile-create-if-missing`, `--keep-profile-changes`): snap widzi go, i zachowuje loginy webapps pomiędzy biegami, których brama debugowania potrzebuje.
- Lekcja, na którą składa się jeden ze sposobów uruchomienia Firefox, jest sprawdzana z każdym innym sposobem rozpoczęcia projektu (testy, `task run`, wydanie).
