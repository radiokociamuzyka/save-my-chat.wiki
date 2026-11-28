[Angielski](Almanac-chatgpt-fallback-keys) · **Polski**

*Przetłumaczone maszyną ze strony angielskiej, która jest tą, której można ufać. Wygenerowane z [docs/almanac/cataclistics/chatgpt-fallback-keys.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/cataclistics/chatgpt-fallback-keys.md); edytuj źródło, nie tę stronę.*

---

# Długi czat ChatGPT odczytany jako jedno okno, 75 razy nad

- **Poznany:** 2026-11-28, faza 7, długi czat odczytywany w całości przez bramę debugowania.
- **Temat:** [readers](Almanac-topic-readers-pl)

## Co się stało

Cały odczyt zachowuje każdą wiadomość przy pomocy identyfikatora strony (`turnsBy` 's `key`). Czytnik ChatGPT użył `data-chatgpt-search-unit-key`, którego wartość wyglądała jak `<uuid>:<n>:<role>`. Na długim czacie jest `fallback-turn-<n>:<n>:<role>`: `<n>` liczy zakręty załadowane do tej pory, a każda starsza partia załadowana renumbers każdy obrót poniżej niego. Wiadomości 10 na końcu wróciły po każdym pociągnięciu do końca, za każdym razem pod nowymi kluczami, więc były przechowywane ponownie: 750 wiadomości, 14 z nich inne, po 31 minut.

Keyed słusznie, drugi błąd pokazał: ChatGPT ciągnie widok z powrotem do końca czatu, gdy jest przewijana, i czytanie krok w górę z miejsca, gdzie widok stał nieruchomo, aż jego cierpliwość zabrakło wiadomości 12.

## Co robić

- Kluczem jest wiadomość, a nie jej miejsce: najpierw ChatGPT 's `data-chatgpt-search-message-ids`; klucz jednostkowy rozpoczynający `fallback-` nigdy nie jest (tekst jest wtedy zwrotem).
- `readWhole` kroczy w górę od najdalej osiągniętego punktu, mierzonego od końca (starsze wiadomości ładujące się nad wierzchołkiem przesuwają górę, a nie koniec), nigdy nie mijając wierzchołka. Widok wycofany jest raz. Spotkanie z oknem nic nie przechowywane jest czytane ponownie po dłuższej przerwie, bez poruszania się: cofnięcie odczytu było zbyt powolne i skończyło się na 224 z 734.
- Pokazane: 734 wiadomości w 17 minutach, to samo dwa razy; świeża karta może zakończyć się od razu z 10 załadowanym (ChatGPT nie dał nic starszego na górze), drugi odczyt następnie czyta wszystko.
- Test ze sztucznymi stronami powinien również zmienić numerację swoich kluczy, jak to robi strona: test ze stabilnymi klawiszami nie złapałby go.
