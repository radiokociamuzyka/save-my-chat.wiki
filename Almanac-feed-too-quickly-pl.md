[Angielski](Almanac-feed-too-quickly) · **Polski**

*Przetłumaczone maszyną ze strony angielskiej, która jest tą, której można ufać. Wygenerowane z [docs/almanac/cataclistics/feed-too-quickly.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/cataclistics/feed-too-quickly.md); edytuj źródło, nie tę stronę.*

---

# Pasza została przedłożona zbyt szybko

- **Poznany:** 2026-11-27, pierwszy ciąg `feed.yml` po v0.2.4.
- **Temat:** [przepływ](Almanac-topic-flow-pl)

## Co się stało

Pierwszy bieg napisał całą historię naraz: 34 dyskusje, a komentarz plus znak odpowiedzi dla każdej sprawy almanac, około pięćdziesięciu pisze w minutę. GitHub odmówił następnego z `was submitted too quickly` i bieg nie powiódł się, gdy ostatnia sprawa z almanakiem zaginęła. GitHub ogranicza tworzenie treści wykraczających poza zwykły limit stawki API (jej "limity stawki wtórnej": nie więcej niż o 80 content-tworzenie żądań na minutę, a sekunda pomiędzy pismami jest proszona o).

## Roztwór

`discussions.py` zatrzymuje się dwie sekundy po każdym napisaniu, a kiedy GitHub odpowie "zbyt szybko" (lub wymienia limit stawki drugorzędnej) czeka 60, 120, 240, 480 sekund i próbuje ponownie. Jego markery sprawiły, że ponowne uruchomienie było bezpieczne: to, co istnieje, jest odnalezione i pozostawione w spokoju.

## Rozpoznaj to jeszcze raz

Skrypt, który pisze wiele problemów, dyskusji lub komentarzy w jednym uruchomieniu nie udaje się w części z "zbyt szybko" lub "limit stawki wtórnej". Pisma potrzebują tempa, a powtórka musi znaleźć to, co nieudany bieg już zrobił.
