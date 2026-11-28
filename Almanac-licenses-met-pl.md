[Angielski](Almanac-licenses-met) · **Polski**

*Przetłumaczone maszyną ze strony angielskiej, która jest tą, której można ufać. Wygenerowane z [docs/almanac/cataclistics/licenses-met.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/cataclistics/licenses-met.md); edytuj źródło, nie tę stronę.*

---

# Spełnione dwie licencje: LGPL- 3.0 wewnątrz rozszerzenia MPL- 2.0

- **Poznany:** 2026-11-27, faza 4, odkrywca przechowywanych plików (Q8); sprawdzony w fazie 5 na prośbę Setta.
- **Temat:** [licencje](Almanac-topic-licenses-pl)

## Co się stało

Odkrywca zachowuje bibliotekę jako pliki w git na ZenFS (`@zenfs/core`, `@zenfs/dom`). ZenFS jest pod GNU LGPL 3.0 lub później od jego v2.4.0 (wcześniej MIT). save-my-chat jest na licencji Mozilla Public License 2.0, a Vite pakuje ZenFS do strony opcji: dwie licencje o różnych zasadach, spełnione w jednym pliku, że AMO wysyła do każdego użytkownika. Pytanie było, czy mogą żyć razem i o co każdy z nich pyta.

Bliżej niż ZenFS znaleziono więcej niż: trzech pomocników tego samego autora, `@zenfs/streams`, `utilium` i `memium`, są LGPL- 3.0 i dołączone do niego; `npm ls` wymienia je, nic w konstrukcji nie powiedział. Każdy inny pakiet w pakiecie to MIT, ISC, BSD, Apache- 2.0 lub Zlib.

## Dlaczego pasują

- **MPL- 2.0 jest słabym copyleft na plik.** Domaga się, aby nasze własne pliki pozostawały dostępne w MPL, a ich źródło pozostawało dostępne; "Większa praca" (MPL 3.3) może posiadać kod pod innymi licencjami obok nich. Nie dociera do plików ZenFS.
- **LGPL- 3.0 pozwala na "Praca połączona" pod wszelkimi warunkami** (jego sekcja 4), o ile warunki te nie zatrzymują użytkownika zmieniającego bibliotekę i debugującego takie zmiany, oraz gdy osoba, która je przekazuje:
  - a) informuje z każdym egzemplarzem, że biblioteka jest używana i objęta LGPL;
  - b) wysyła wraz z nim teksty LGPL i GPL (odnośniki ZenFS `COPYING.md` pozwalają na ich miejsce, tylko dla ZenFS);
  - c) pokazuje informację o prawach autorskich biblioteki obok jej własnych, jeśli pokazuje jakiekolwiek podczas uruchamiania (save-my-chat nie pokazuje żadnego);
  - d) 0) podaje źródło biblioteki w wersji wbudowanej, a nasz własny kod w formie, którą użytkownik może odbudować ze zmienioną biblioteką;
  - e) podaje informacje o instalacji, tylko dla "Produktu Użytkownika" sekcji GPL 6 (urządzenia); nie w tym przypadku.
- **Nie stosuje się własnego wyjątku ZenFS dla aplikacji internetowych:** rozszerzenie działa na komputerze użytkownika, nie przez sieć. Więc 4 (d) jest spotykany przez pełną trasę, a nie przez krótką.
- **Bundling jest dozwolone.** The LGPL speaks of "linking"; a bundle that keeps ZenFS's code apart and unchanged, unminified, with our own source and build attached, lets anyone rebuild it with their own ZenFS: what 4(d)0 asks. ZenFS's `COPYING.md` says outright that bundling is fine.

## Roztwór

Co teraz rozszerzenie robi dla każdego warunku:

| LGPL- 3.0 pyta | save-my-chat robi |
| --- | --- |
| 4 (a) zawiadomienie z każdym egzemplarzem | `THIRD-PARTY.md` u źródła rozszerzenia, napisanego przez build (`scripts/notice.mjs`, wtyczkę Vite): każdy pakiet dołączony lub skopiowany, jego wersja, licencja i źródło; LGPL nazwane z tym, co je obejmuje |
| 4(b) the LGPL and GPL texts | `vendor/zenfs-core.LICENSE` (LGPL, z `COPYING.md`), `licenses/GPL-3.0.txt` (GPL, opublikowane przez FSF) |
| 4 (d) 0 źródło biblioteki | podłączony do ogłoszenia w dokładnej wersji wbudowanej; `package-lock.json` pins it |
| 4 (d) 0 nasz kod, można odbudować | archiwum źródłowe każdego wydania (również wysłane do AMO), "Building from source" w README, strony nie minione |
| nie ma warunków przeciwko zmianie go | mPL- 2.0 nie ogranicza nikogo od zmiany ZenFS lub inżynierii wstecznej |
| Sekcja LGPL 2: zmiany w wspólnej bibliotece | ZenFS jest stosowany w postaci niezmienionej; na podstawie LGPL zostanie opublikowany plaster |

Strażnik, który tak zachowuje: zawiadomienie jest napisane z tego, co posiada budowa, a nie ręcznie, a licencja, o której nie wie, zatrzymuje budowę (`LICENSES` w `scripts/notice.mjs`, `tests/notice.test.js`). Pakiet w ramach GPL (nie LGPL), AGPL czy "MIT OR GPL" pojawia się jako nieudany projekt i pytanie do Setta, nie po cichu.

## Wnioski

- Biblioteka LGPL może być zbudowana w programie MPL- 2.0 (lub MIT, lub zamkniętym): warunki to: zawiadomienie, teksty, źródło biblioteki oraz program, który użytkownik może odbudować ze zmienioną biblioteką.
- Biblioteka GPL nie może być: GPL obejmowałoby całe rozszerzenie.
- Spójrz na licencje tego, co jest **połączone**, nie tylko zależności `package.json`: pomocnicy LGPL byli na dwóch poziomach głęboko.
- Zawiadomienie napisane ręcznie jest przestarzałe przy następnym wzroście zależności; jedno napisane przez budowę z modułów, które jest w pakiecie nie.
- Nie porady prawnej: przeczytane tutaj są teksty licencji i własne ZenFS `COPYING.md`. Wątpliwość trafia do autorów (ZenFS prosi o nią w swoich dyskusjach) lub prawnika.

## Rozpoznaj to jeszcze raz

Nowa zależność, lub guz, który nie udaje się zbudować z "licencje jeszcze nie spojrzał na"; `LGPL`, `GPL`, `AGPL`, `MPL` lub `EUPL` w `npm ls --omit=dev --all` (przeczytaj każde pole `license`; pakiet, którego licencja zmieniła się między wersjami, jak to zrobił ZenFS w v2.4.0.
