[Angielski](Almanac-verify-beside-task-run) · **Polski**

*Przetłumaczone maszyną ze strony angielskiej, która jest tą, której można ufać. Wygenerowane z [docs/almanac/cataclistics/verify-beside-task-run.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/cataclistics/verify-beside-task-run.md); edytuj źródło, nie tę stronę.*

---

# Czeki nie mogły powstać podczas wykonywania zadań

- **Poznany:** 2026-11-28, faza 5, pchanie, podczas gdy Sett 's `task run` utrzymywał otwartą bramę debugowania.
- **Temat:** [badanie](Almanac-topic-testing-pl)

## Co się stało

Hak przedpush działa `npm run verify`, którego `lint:ext` wbudowało rozszerzenie w `dist/extension/` i go podłączyło. Sett 's `task run` oglądał ten sam projekt: Vite odmówił drugiej budowy, "Found another Vite build process for this project", i pchnięcie zatrzymało. Gdyby został przepuszczony przez (`--bypass-lock`), budowa wydania byłaby nadpisana przez debug budowy Firefox był uruchomiony, i wziął bramę w dół.

## Co robić

- Czek buduje wydanie do własnego folderu `dist/verify/` (`SMC_OUT`, `SMC_DEBUG=0`), z Vite cache własnego (`node_modules/.vite-verify`): Zamki Vite w folderze pamięci podręcznej, więc obie buduje się dalej, każdy na swoje miejsce. `web-ext lint --source-dir dist/verify`.
- `dist/extension/` pozostaje co `task run`, `task build` i testów w użyciu Firefox.
- Ani zamek, ani haczyk nie zostały pominięte.
