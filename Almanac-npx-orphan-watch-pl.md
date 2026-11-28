[Angielski](Almanac-npx-orphan-watch) · **Polski**

*Przetłumaczone maszyną ze strony angielskiej, która jest tą, której można ufać. Wygenerowane z [docs/almanac/cataclistics/npx-orphan-watch.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/cataclistics/npx-orphan-watch.md); edytuj źródło, nie tę stronę.*

---

# Witalny obserwator przeżył zadanie i zamknął następną

- **Poznany:** 2026-11-28, faza 5, RR9.
- **Temat:** [badanie](Almanac-topic-testing-pl)

## Co się stało

Po nieudanym `task run`, następny zatrzymał się przy swojej pierwszej budowie: "Znalazłem inny proces budowy Vite dla tego projektu", z sugestią Vite, aby przejść `--bypass-lock`. `scripts/run.mjs` rozpoczął `vite build --watch` i `web-ext run` przez `npx`; kiedy Firefox zakończył, zabił tylko proces `npx`. Jego dziecko, obserwator Vite, zostało przekazane do systemu i kontynuowało obserwację i budowę w tym samym terminalu, trzymając zamek Vite.

## Co robić

- Zamek miał rację i pozostał: dwóch obserwatorów buduje się na sobie. Zbłąkany obserwator został zatrzymany.
- Narzędzie do długotrwałego działania jest uruchamiane jako `node <its bin>` w własnej grupie procesów (`detached: true`) i zatrzymywane przez jej grupę (`process.kill(-pid)`), więc cokolwiek się zaczęło, idzie z nim.
- Jedno dziecko kończy, Ctrl + C lub zawieszenie zatrzymuje je wszystkie.
