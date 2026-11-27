[Angielski](Almanac-copilot-reader-blind) · **Polski**

*Przetłumaczone maszyną ze strony angielskiej, która jest tą, której można ufać. Wygenerowane z [docs/almanac/cataclistics/copilot-reader-blind.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/cataclistics/copilot-reader-blind.md); edytuj źródło, nie tę stronę.*

---

# Czytnik Copilot nie widział żadnych wiadomości

- **Poznany:** 2026-11-27, Sett wypróbowuje czytnik kopii na `https://github.com/copilot/c/*`.
- **Temat:** [readers](Almanac-topic-readers-pl)

## Co się stało

Pierwszy czytnik Copilot został napisany bez strony na żywo, jak pierwszy czytnik trybu AI ([lost-user-messages](Almanac-lost-user-messages-pl)). Domyślił się klasy `[data-testid$='-message']` i `ChatMessage-module__chatMessage` i wziął rolę z słów takich jak "użytkownik" lub "drugi pilot" w nich. Strona nie ma żadnego, więc nic nie pasuje, a wyskakujący powiedział, że nie znaleziono wiadomości.

## Roztwór

Sett 's devtools snippet (`src/readers/drafted-snippets/github-copilot.turndown.js`) pokazał prawdziwy kształt: każda wiadomość a `.message-container`, użytkownik z klasą `user__…`, Copilot `ai__…`. Są to teraz zestawy wyboru czytelnika; hashed tail after `__` może się zmieniać przy pomocy budów GitHuba, przedrostek jest dopasowany, a nowa nazwa może być dodana jako obejście bez wydania.

## Rozpoznaj to jeszcze raz

Czytnik oznaczony `// NOTE: unverified` jest przypuszczeniem i po cichu zawodzi. Domyślny czytnik jest zainstalowany z fragmentu uruchomionego na stronie na żywo, lub z zapisanej strony, zanim statek.
