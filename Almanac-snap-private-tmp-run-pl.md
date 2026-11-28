[Angielski](Almanac-snap-private-tmp-run) · **Polski**

*Przetłumaczone przez maszynę ze strony angielskiej, która jest tym, któremu można zaufać. Wygenerowane z [docs/almanac/cataclistics/snap-private-tmp-run.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/cataclistics/snap-private-tmp-run.md); edytuj źródło, nie tę stronę.*

---

# profil task run nie istnieje dla snap 's Firefox

- **Poznałem:** 2026-11-28, faza 5, RR9: Ustaw pierwszy `task run` budowy debug.
- **Temat:** [badanie](Almanac-topic-testing-pl)

## Co się stało

Po zamknięciu Firefox, `task run` otworzył okno dialogowe Firefox mówiące, że jego profil nie istnieje. Firefox na Ubuntu to snap, a snap ma własny `/tmp`; `web-ext run` tworzy tymczasowy profil w systemie `/tmp`, którego Firefox snap nie widzi.

Testy w prawdziwym Firefox spotkały się już z tym samym `/tmp` ([webdriver-moz-extension](Almanac-webdriver-moz-extension-pl)) i zostały tam naprawione; `task run` nie były ponownie przeglądane, ponieważ Cleo nigdy go nie prowadził.

## Co robić

- Firefox działa na profilu w projekcie, `dist/firefox-profile/` (`--firefox-profile`, `--profile-create-if-missing`, `--keep-profile-changes`): snap widzi go i zachowuje loginy webapp między biegami, których brama debugowania potrzebuje.
- Lekcja, którą spotkał jeden ze sposobów uruchomienia Firefox, jest sprawdzana z każdym innym sposobem rozpoczęcia projektu (testy, `task run`, wydanie).
