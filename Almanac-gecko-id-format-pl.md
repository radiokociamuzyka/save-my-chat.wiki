[Angielski](Almanac-gecko-id-format) · **Polski**

*Przetłumaczone maszyną ze strony angielskiej, która jest tą, której można ufać. Wygenerowane z [docs/almanac/cataclistics/gecko-id-format.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/cataclistics/gecko-id-format.md); edytuj źródło, nie tę stronę.*

---

# Domena nie jest add-on id

- **Poznany:** 2026-11-26, Q2 odpowiedział `save-my-chat.radiokociamuzyka.pl`; poprawiony przez właściciela 2026-11-27.
- **Temat:** [manifest](Almanac-topic-manifest-pl)

## Co się stało

Właściciel wybrał domenę `save-my-chat.radiokociamuzyka.pl` jako id add-on, myśląc o niej jak o id aplikacji Android. Firefox validates `browser_specific_settings.gecko.id` against `^[a-zA-Z0-9-._]*@[a-zA-Z0-9-._]+$` (or a GUID in braces), so a plain domain would fail `web-ext lint` and AMO 's load.

Pierwsza poprawka trzymała łańcuch właściciela w całości i postawiła przed nim `@`: `@save-my-chat.radiokociamuzyka.pl`. Mija czek, ale to nie jest to, co oznacza id tej formy: część po `@` jest domeną, którą posiada autor, część, zanim nazwie add-on w tej dziedzinie. Patrząc na identyfikatory innych rozszerzeń w przeglądarce, właściciel zobaczył to i poprawił.

## Roztwór

`save-my-chat@radiokociamuzyka.pl`: the add-on's name, `@`, the owner's domain. `web-ext lint` passes with it. Firefox traktuje zmieniony id jako inny add-on, więc tymczasowe add-on jest załadowany ponownie i jego `storage.local` rozpoczyna się pusty; AMO nigdy nie widział starego dowodu.

## Rozpoznaj to jeszcze raz

Identyfikator bez `@` i nie w aparatach na zęby; lub cała domena przyklejona za wiodącym `@` gdzie nazwa i domena były oznaczane. Zapytaj, która dziedzina jest utrzymywana i co add-on jest w niej wywoływany. AMO wiąże id przy pierwszym podpisaniu na dobre, więc uregulować go przed podpisaniem (faza 6).
