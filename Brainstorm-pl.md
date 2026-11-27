[Angielski](Brainstorm) · **Polski**

*Przetłumaczone maszyną ze strony angielskiej, która jest tą, której można ufać. Wygenerowane z [docs/devlog/BRAINSTORM.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/devlog/BRAINSTORM.md); edytuj źródło, nie tę stronę.*

---

# BRAINSTORM: pytania otwarte

Pytania do właściciela, `## Q<n>. <title>`, każdy z *Lean:* (co agent wybrałby). Odpowiedź w [ORDERS.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/devlog/ORDERS.md) (lub w czacie); odpowiedzi na pytania przenieść słowo słowo do `docs/changelog/phase-<n>.md` z ich **Decyzja:**.

Q1 - Q6 otrzymano odpowiedź (faza zmiennych 0), Q7 - Q11 (faza zmiennych 1). Otwarte: Q12 - Q14 (faza 4).

## Q12. Wpis na stronach rozszerzenia: renderowanie funkcji lub krok budowy

Faza 4 przynosi Vue i Bulma do strony opcji i popup (Q6 opuścił etap budowy do tej chwili). Firefox uruchamia strony rozszerzeń pod CSP, które uniemożliwiają `eval`, a szablony pełnej budowy Vue kompilują na stronie z `Function("Vue", code)` (widoczne w `vue.esm-browser.prod.js` 3.5.46); tylko runtime-build (`vue.runtime.esm-browser.prod.js`) nie ma takiego połączenia, ale szablony muszą być już skompilowane. Bulma jest zwykłym CSS i nie potrzebuje niczego.

- **a) Brak kroków budowlanych.** `vue.runtime.esm-browser.prod.js` i CSS Bulmy zebrały się bez zmian w `src/vendor/` (Q10), składniki zapisane jako funkcje renderowania (`h("button", { onClick }, "Save")`) zamiast szablonów. AMO odczytuje rozszerzenie jako pisemne (VISION 5); komponenty są gorsze niż szablony.
- **b) Etap budowy.** Składniki Single-file (`.vue`) skompilowane przez Vite na stronach rozszerzenia. Szablony dobrze odczytują, ale zapakowane rozszerzenie nie jest już jego źródłem: każda wersja umieszczona na AMO następnie potrzebuje źródła przesłanego z instrukcjami budowy, a `web-ext run` czeka na budowę.

*Lean:* a). Utrzymuje regułę, z którą rozpoczął się projekt, a strony są małe (popup, opcje, biblioteka i przeglądarka); b) mogą przyjść później bez wyrzucania komponentów.

## Q13. Miejsce Astro: strona projektu lub strony rozszerzenia

Astro tworzy strony internetowe; nie robi stron rozszerzenia (będą one wyjść jako pliki witryny, ze skryptami i ścieżkami). TODO mówi "Strona Astro do przeglądania strony ustawień i podręczników".

*Lean:* Astro buduje stronę publiczną na stronie `github-pages`, zastępując `resources/pages/` stronę projektu, wyskakujące rozszerzenia i opcje wyświetlane na żywo z API Firefox 'a zaciśnięte (te same składniki Vue, Q12), oraz przeglądarkę zapisanych czatów, które działają bez rozszerzenia (plik spadł na stronę, przeczytany w przeglądarce, wysłany nigdzie). Podręcznik pozostaje na Read the Docs (MkDocs), gdzie już jest.

## Q14. Testy w prawdziwym Firefox: Playwright nie może załadować tam rozszerzenia

Dokumentacja Playwrighta: "Rozszerzenia działają tylko w chromie, gdy są uruchamiane w sposób trwały". Puppeteer napędza Firefox nad WebDriver BiDi i ma `browser.installExtension()`, ale jego lekarze pokazują go tylko dla Chrome, i lista wyświetla pasek narzędzi (`triggerExtensionAction`) wśród tego, czego BiDi nie obsługuje.

- **a) Selen z Geckodriver**: `installAddon(path, true)` ładuje tymczasowe add-on, długo obsługiwane; strony rozszerzenia są otwierane przez adres `moz-extension://`, jego identyfikator jest ustawiony przez preferencje `extensions.webextensions.uuids`. Popup jest testowany jako strona, a nie przez pasek narzędzi.
- **b) Marionetka nad BiDi**: to samo w kształcie, nowsze, jego Firefox rozszerzenie wsparcie nieudokumentowane.

*Lean:* a) dla rozszerzenia w Firefox (czytelniki przeciwko zapisanych uchwytów na prawdziwych stronach, wyskakujące i opcje jako strony, prototypy przez skrypty użytkownika); Playwright zachował to, co robi dobrze, Astro (Q13) w Firefox i Chrom.
