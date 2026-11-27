[Angielski](Almanac-dependabot-branch-drift) · **Polski**

*Przetłumaczone maszyną ze strony angielskiej, która jest tą, której można ufać. Wygenerowane z [docs/almanac/cataclistics/dependabot-branch-drift.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/cataclistics/dependabot-branch-drift.md); edytuj źródło, nie tę stronę.*

---

# gałąź po lewej stronie

- **Poznany:** 2026-11-27, Sett scaling dependabot 's pull requests # 19, # 20, # 21 into `dev/dependabot`.
- **Temat:** [przepływ](Almanac-topic-flow-pl)

## Co się stało

`dev/dependabot` zostało wycięte z `development` w fazie 0 i nigdy się nie połączyło. Dependabot działa na gałąź, którą ma na celu, więc zobaczył tylko `checks.yml`: przejechał `actions/checkout`, `setup-node` i `upload-artifact` do v7 tam, i `release.yml` i `devlog.yml`, dodany do `development` później, pozostał na v5. Każde żądanie ciągnięcia było samo w sobie; połączone ręcznie gałąź wyglądała dobrze, a repozytorium zostało w połowie zaktualizowane. Git merged `development` in without a conflict, so nothing said so.

Jest cichszy jeden tego samego rodzaju: odkręcenie i jego wtyczka GFM są zależne npm *i* kopie w `src/vendor/`. Zależny guzek samego `package.json` pozostawia rozszerzenie uruchamiające starą kopię.

## Roztwór

Oddział połączył się z `development` i dwa przepływy robocze przyniesione do v7. `dependabot.yml` (przepływ pracy) łączy `development` z `dev/dependabot` po każdym przyciśnięciu do `development` i otwiera żądanie ciągnięcia `dev/dependabot` → `development` kiedy coś wylądowało; kolizja staje się problemem z trybem Jarvisa (`.github/prompts/dependabot.prompt.md`). Test nie powiódł się, gdy `src/vendor/` różni się od `node_modules/`, więc guzek bez `task vendor` nie może przejść.

## Rozpoznaj to jeszcze raz

Oddział zależności za `development`; jedno narzędzie w dwóch wersjach w różnych plikach; biblioteka wpadła w `package.json` Podczas gdy jego kopia zostaje.
