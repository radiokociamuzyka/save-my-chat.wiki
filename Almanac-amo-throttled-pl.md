[Angielski](Almanac-amo-throttled) · **Polski**

*Przetłumaczone maszyną ze strony angielskiej, która jest tą, której można ufać. Wygenerowane z [docs/almanac/cataclistics/amo-throttled.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/cataclistics/amo-throttled.md); edytuj źródło, nie tę stronę.*

---

# AMO zagłuszył wysłanie, a strona, wiki i paszy zostały pominięte

- **Poznany:** 2026-11-28, faza 7, uwalnianie v0.7.38 (RR10).
- **Temat:** [przepływ](Almanac-topic-flow-pl)

## Co się stało

Każde połączenie z wydaniami `master`, a zadanie wydania `amo` przekazuje wersję do AMO (`scripts/release/amo.sh`). Tego dnia widziałem wiele wypuszczeń. AMO odmówił wysłania v0.7.38: "Zapytanie zostało zaciśnięte. Oczekiwany dostępny w 5491 sekund". Praca nie powiodła się, więc przepływ pracy nad uwolnieniem zakończył się niepowodzeniem, chociaż jego znacznik, spakowane rozszerzenie i połączenie z powrotem poszło dobrze. Strona, wiki i pasza zaczynają się na `workflow_run` wydania tylko wtedy, gdy dobrze się kończy: wszystkie trzy zostały pominięte, a strona zachowała przeddzień stron.

## Co robić

- Prędkość jest pauzą, a nie błędem wydania: `amo.sh` podaje ją jako ostrzeżenie w podsumowaniu przebiegu i dobrze się kończy, więc co następuje po wydaniu nadal działa. Wersja nie została wysłana do AMO przez następne wydanie lub poprzez uruchomienie zadania ponownie, gdy AMO pozwoli. Każda inna odmowa nadal zawodzi.
- Co zależy od wydania AMO wysyłanie powinno być tylko wysyłanie: witryny, wiki i paszy są o wydaniu GitHub.
- Releases close together hit the AMO 's limit: less merges into `master` in a day, or leases that don' t all go to AMO, keep under it.
