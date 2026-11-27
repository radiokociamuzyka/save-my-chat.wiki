[Angielski](Almanac-ai-mode-swapped-pairs) · **Polski**

*Przetłumaczone maszyną ze strony angielskiej, która jest tą, której można ufać. Wygenerowane z [docs/almanac/cataclistics/ai-mode-swapped-pairs.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/cataclistics/ai-mode-swapped-pairs.md); edytuj źródło, nie tę stronę.*

---

# Tryb AI zapisał każdą parę podmienioną

- **Poznany:** 2026-11-27, Sett testing v0.1.53 on a live AI Mode chat.
- **Temat:** [readers](Almanac-topic-readers-pl)

## Co się stało

W kolejności 1, 0, 3, 2, 5, 4: każda odpowiedź przed pytaniem. Zestaw odczytuje wszystkie role z jednym `querySelectorAll` "w porządku strony", ale kolejność jest tam, gdzie każdy element *otwiera*, a przodek otwiera przed tym, co posiada. Blok odpowiedzi w trybie AI (`.CKgc1d`) zawiera swoje pytanie (`.L4dlbc`), więc każda odpowiedź była pierwsza, a pytanie wycięło się z niego i uratowało po nim. Pierwsza wiadomość, która jest odpowiedzią, również sprawiła, że adres zwrotny dodał pierwsze pytanie po raz drugi.

## Roztwór

Jak to ujął Sett: znajdź każdą wiadomość, a następnie powiedz użytkownikowi od agenta. Wiadomości są zamawiane przez miejsce, w którym rozpoczyna się ich *własny* tekst, pierwszy widoczny tekst w elemencie, który nie znajduje się wewnątrz wiadomości o innej roli. Płaska strona utrzymuje porządek. The popup's report says `nested: 3 user in assistant` when the shape is there.

## Rozpoznaj to jeszcze raz

Pary zamienione, lub pytanie zapisane dwa razy na początku. Elementy różnych ról zagnieżdżone w sobie: porządek dokumentów elementów nie jest porządkiem, który czytelnik widzi.
