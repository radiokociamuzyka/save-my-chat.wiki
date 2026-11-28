**English** · [Polski](Almanac-topic-testing-pl)

*Generated from [docs/almanac/solutions/testing.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/solutions/testing.md); edit the source, not this page.*

---

# testing

The tests in a real Firefox (Selenium, Q14) and of the public site
(Playwright, Q13), and what their tools do on the way.

- [webdriver-moz-extension](Almanac-webdriver-moz-extension): geckodriver `--allow-system-access`, Firefox's own window opens `moz-extension://`; a snap's binary and `/tmp`
- [vite-glob-before-imports](Almanac-vite-glob-before-imports): an eager glob's imports go to the top of its module: give it a module of its own
- [snap-private-tmp-run](Almanac-snap-private-tmp-run): `task run` on a snap's Firefox: a profile in the project, not in `/tmp`; a lesson checked against every way Firefox is started
- [npx-orphan-watch](Almanac-npx-orphan-watch): killing `npx` left Vite's watcher and its lock: tools started as node in a group of their own, stopped by the group
- [verify-beside-task-run](Almanac-verify-beside-task-run): the checks build into `dist/verify/` with a Vite cache of their own, so they run while `task run` watches
