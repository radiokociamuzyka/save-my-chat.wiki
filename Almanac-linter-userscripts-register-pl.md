[Angielski](Almanac-linter-userscripts-register) · **Polski**

*Przetłumaczone przez maszynę ze strony angielskiej, która jest tym, któremu można zaufać. Wygenerowane z [docs/almanac/cataclistics/linter-userscripts-register.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/cataclistics/linter-userscripts-register.md); edytuj źródło, nie tę stronę.*

---

# Linter AMO wywołuje użytkownika Scripts.register usunięty w MV3

- **Poznałem:** 2026-11-27, faza 3, pchnięcie prototypów.
- **Temat:** [manifest](Almanac-topic-manifest-pl)

## Co się stało

Tło rejestruje prototypy z `browser.userScripts.register`, Manifestem V3 API, że dokumenty MDN dla Firefox. `web-ext lint` ostrzegał `UNSUPPORTED_API: "userScripts.register" has been removed in Manifest Version 3`, a ponieważ `web-ext-config.mjs` powoduje błędy ostrzeżeń, hak przedpchający odmówił każdego pchnięcia. addons-linter 10.14 (nasz) i 10.16 (najnowszy) to robią: ich schemat list `userScripts` dwukrotnie, schemat `register` z MV2 z `max_manifest_version: 2` i MV3 z `min_manifest_version: 3`, a czek znajduje pierwszy. Inline `eslint-disable` komentarze nic nie robią (`allowInlineConfig: false`).

## Roztwór

`scripts/lint.mjs` uruchamia `web-ext lint --output json` i nazywa swoje znane fałszywe pozytywy jeden po drugim, dopasowane przez kod, plik i wiadomość, z powodem. Wszystko inne nadal zawodzi: inne ostrzeżenie, to samo w innym pliku lub dwa razy, a także znany, że linter już nie mówi, więc wpis jest usuwany po ustawieniu lintera. Wyłączenie `warningsAsErrors` lub zasady `UNSUPPORTED_API` ukryłyby prawdziwe problemy; wywołanie API przez aliasa, aby przejść przez linter, ukryłoby go przed recenzentami AMO.

Zgłoszony w górę rzeki jako [mozilla/addons-linter # 6282](https://github.com/mozilla/addons-linter/issues/6282) (RR3, złożony przez Cleo na słowo Setta); wpis w `scripts/lint.mjs` idzie, gdy zwolnienie lintera zamyka go.

## Rozpoznaj to jeszcze raz

Walidator, który odrzuca API własną dokumentację przeglądarki oferuje w tej wersji manifest; schemat z jedną nazwą funkcji dla dwóch wersji manifest.
