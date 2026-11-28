[Angielski](Almanac-vite-glob-before-imports) · **Polski**

*Przetłumaczone maszyną ze strony angielskiej, która jest tą, której można ufać. Wygenerowane z [docs/almanac/cataclistics/vite-glob-before-imports.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/cataclistics/vite-glob-before-imports.md); edytuj źródło, nie tę stronę.*

---

# Przywóz Globa przebiega przed przywozem opisanym powyżej

- **Poznany:** 2026-11-27, faza 4, demo opcji na stronie publicznej (Q13).
- **Temat:** [badanie](Almanac-topic-testing-pl)

## Co się stało

Strona uruchamia zestaw rozszerzeń i domyślne czytniki jako moduły, więc panel czytników opcji znajduje ich wbudowane selektory. `demo.js` najpierw zaimportował `src/core/kit.js`, potem czytelników z gorliwym `import.meta.glob("../../../src/readers/*.js")`. Na wybudowanej stronie obu wysp nie udało się nawodnić: `Cannot read properties of undefined (reading 'reader')`, czytnik dzwoniący `SaveMyChat.reader` zanim zestaw został wykonany `SaveMyChat`. Vite zmienia gorliwy glob w `import` oświadczenia umieszczone na szczycie modułu, powyżej przywozu, który został przed nim napisany, i przywóz prowadzony w tej kolejności.

## Roztwór

Zestaw posiada własny moduł (`site/src/components/kit.js`) i inny glob (`readers.js`); `demo.js` importuje najpierw moduł zestawu. Pomiędzy modułami obowiązuje kolejność linii `import`.

## Rozpoznaj to jeszcze raz

Import efektów ubocznych w jednym module, który musi działać w kolejności, jednym z nich jest glob; błąd, że globalny dokonany przez wcześniejszy import jest niezdefiniowany.
