[Angielski](Almanac-topic-testing) · **Polski**

*Przetłumaczone przez maszynę ze strony angielskiej, która jest tym, któremu można zaufać. Wygenerowane z [docs/almanac/solutions/testing.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/solutions/testing.md); edytuj źródło, nie tę stronę.*

---

# badanie

Testy w prawdziwym Firefox (Selenium, Q14) i strony publicznej (Playwright, Q13), i co ich narzędzia robią na drodze.

- [webdriver-moz-extension](Almanac-webdriver-moz-extension-pl): geckodriver `--allow-system-access`, własne okno Firefox otwiera `moz-extension://`; binarny snap i `/tmp`
- [vite-glob-befor-import](Almanac-vite-glob-before-imports-pl): chętny import glob idzie do góry swojego modułu: daj mu moduł własnego
- [snap-private-tmp-run](Almanac-snap-private-tmp-run-pl): `task run` on a snap 's Firefox: a profile in the project, not in `/tmp`; a lesson checked against every way Firefox is started
- [npx-head-watch](Almanac-npx-orphan-watch-pl): killing `npx` left Vite 's watcher and its lock: tools started as node in a group of their own, stopped by the group
- [verify-beside-task-run](Almanac-verify-beside-task-run-pl): kontrole budują się w `dist/verify/` z Vite cache własnych, więc działają podczas `task run` zegarków
