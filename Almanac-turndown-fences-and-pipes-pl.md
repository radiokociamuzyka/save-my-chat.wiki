[Angielski](Almanac-turndown-fences-and-pipes) · **Polski**

*Przetłumaczone maszyną ze strony angielskiej, która jest tą, której można ufać. Wygenerowane z [docs/almanac/cataclistics/turndown-fences-and-pipes.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/cataclistics/turndown-fences-and-pipes.md); edytuj źródło, nie tę stronę.*

---

# Odwrócenie zamyka płoty wcześnie i dzieli komórki stołowe

- **Poznany:** 2026-11-26, faza 1, przesunięcie zestawu na odwrót 7.2.5 i obrót - plugin-gfm 1.0.2.
- **Temat:** [markdown](Almanac-topic-markdown-pl)

## Co się stało

Testy starego ręcznego konwertera zostały przeprowadzone przeciwko odwróceniu. Dwa nieudane sposoby utraty danych w zapisanym czacie:

- `<pre><code>const a = "` '`";</code></pre>` stał się płotem trójkątnym wokół linii zawierającej trzy tyłki, więc blok kończy się pośrodku kodu, a reszta odpowiedzi zmienia się w kod. Odpowiedzi AI na temat samego Markdown trafiają to często.
- `<td>2|3</td>` w tabeli GFM pozostał `2|3`, więc wiersz otrzymuje jeszcze jedną kolumnę niż nagłówek.

## Roztwór

Dwie zasady dodawane z `addRule` po `use(gfm)` (zasady sprawdzania odchylenia dodawane później najpierw): `fence` pisze tło dłuższe niż najdłuższy bieg wewnątrz kodu, zachowując `language-*`; `cell` ucieka nieusuniętym rurom i składa nowe linie wewnątrz komórki. `src/core/kit.js`.

## Rozpoznaj to jeszcze raz

Zapisany blok kodu, który połyka tekst po nim, lub tabela, której wiersze są szersze niż nagłówek. Testy w `tests/kit.test.js` ("bloki kodu ogrodzenia"..., "pisze tabele") strzegają obu. Zaznacz je ponownie, gdy zostanie zaktualizowana wersja lub jej wtyczka (`task vendor`).
