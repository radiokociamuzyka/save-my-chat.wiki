[Angielski](Almanac-npx-orphan-watch) · **Polski**

*Przetłumaczone przez maszynę ze strony angielskiej, która jest tym, któremu można zaufać. Wygenerowane z [docs/almanac/cataclistics/npx-orphan-watch.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/cataclistics/npx-orphan-watch.md); edytuj źródło, nie tę stronę.*

---

# Vite obserwator przeżył zadanie uruchomić i zablokował następny

- **Poznałem:** 2026-11-28, faza 5, RR9.
- **Temat:** [badanie](Almanac-topic-testing-pl)

## Co się stało

Po nieudanym `task run`, następny zatrzymał się przy swojej pierwszej budowie: "Znalazłem inny proces budowy Vite dla tego projektu", z sugestią Vite, aby przejść `--bypass-lock`. `scripts/run.mjs` rozpoczął `vite build --watch` i `web-ext run` przez `npx`; kiedy Firefox zakończył, zabił tylko proces `npx`. Jego dziecko, obserwator Vite, zostało przekazane do systemu i kontynuowało obserwację i budowę w tym samym terminalu, trzymając zamek Vite.

## Co robić

- Zamek miał rację, i pozostaje: dwóch obserwatorów budował nad sobą. Zbłąkany obserwator został zatrzymany.
- Długoterminowe narzędzie jest uruchamiane jako `node <its bin>` w własnej grupie procesowej (`detached: true`) i zatrzymywane przez jej grupę (`process.kill(-pid)`), więc cokolwiek się zaczęło, idzie z nim.
- Jedno dziecko kończy, Ctrl + C lub zawieszenie zatrzymuje je wszystkie.
