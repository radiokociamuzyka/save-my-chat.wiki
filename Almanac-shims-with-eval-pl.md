[Angielski](Almanac-shims-with-eval) · **Polski**

*Przetłumaczone przez maszynę ze strony angielskiej, która jest tym, któremu można zaufać. Wygenerowane z [docs/almanac/cataclistics/shims-with-eval.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/cataclistics/shims-with-eval.md); edytuj źródło, nie tę stronę.*

---

# Zależność przynosiła ewaluację do budowy

- **Poznałem:** 2026-11-27, faza 4, odkrywca przechowywanych plików (Q8).
- **Temat:** [manifest](Almanac-topic-manifest-pl)

## Co się stało

Z izomorficy-git wbudowany w stronę opcji, `web-ext lint` (walidator AMO) znalazł `DANGEROUS_EVAL` dwa razy w `options/options.js`: "Konstruktor funkcji jest eval" w `function-bind`, i "eval może być szkodliwe" w tabeli `get-intrinsic` intrinsics silnika. Ani nasz kod, ani izomorficzny git: wchodzą przez `isomorphic-git → sha.js → to-buffer → typed-array-buffer → call-bound / call-bind / is-typed-array`, szymy do silników starszych niż jakikolwiek Firefox. Zasada 5 zabrania ocenianego kodu, a AMO go odrzuca.

`to-buffer` wywołuje `typed-array-buffer` tylko wewnątrz jego awaryjnego silnika bez `ArrayBuffer.isView`; Firefox zawsze go ma.

## Roztwór

`src/explorer/typed-array-buffer.js` jest tym pakietem w jego rodzimej formie, cztery linie: `ArrayBuffer` pod zapisaną tablicą lub `DataView`, `TypeError` inaczej. `vite.config.mjs` rozwiązuje `typed-array-buffer` do niej (`resolve.alias`), więc cały łańcuch szymów opuszcza budowę i walidator nie ma nic do powiedzenia. To nie jest ukrywanie kodu przed linterem: kod, który ocenia jest usunięty z jakich statków. Przekształcenie ostrzeżenia w znane znalezisko wysłałoby `Function()` do każdego użytkownika.

## Rozpoznaj to jeszcze raz

`DANGEROUS_EVAL` na stronie dołączonej, w pliku `node_modules`, który jest wieloskładnikiem lub shim (`function-bind`, `get-intrinsic`, `es-abstract`); `npm ls <package> --omit=dev` pokazuje, kto go przynosi.
