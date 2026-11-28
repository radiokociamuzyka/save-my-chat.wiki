[Angielski](Changelog-phase-2) · **Polski**

*Przetłumaczone maszyną ze strony angielskiej, która jest tą, której można ufać. Wygenerowane z [docs/changelog/phase-2.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/changelog/phase-2.md); edytuj źródło, nie tę stronę.*

---

# Faza 2: Integracja gitHub

Tylko dodatki. Słowa właściciela są trzymane w tajemnicy.

## 2026-11-27, właściciel tłumaczenia i transmisji (czat, słowo w słowo)

> for multilingual translating can used for example LibreTranslate api of hosted on server container or argos-translate locally. feed over there hits some sort of limit, check these logs, it sais something about too many requests. continue, that's all looks very nice there

**Decyzja:** wiki jest tłumaczone przez LibreTranslate (serwer lub kontener uruchomiony przez `task translate:server` i przez `wiki.yml` w biegaczu) lub Argos Translate na maszynie, wybrany w `resources/data/wiki.yaml`; Najpierw angielski i polski. Pasza trafiła na limit średniej stawki GitHub w zakresie tworzenia treści ("zostało przedstawione zbyt szybko") po dyskusjach 34; teraz jest ona zgodna ze swoimi pisami i czeka, gdy odmówiono, a jej kolejny bieg dodaje brakującą sprawę almanaku.

## 2026-11-27, właściciel po przerwaniu sesji przez sieć (czat, słowo w słowo)

> there were some errors from side of my net provider i think. check last point where you endup and continue. after all notice that i removed cached precompiled python file. add to gitignore related with it excludings and commit that deletion later when you finish what was interrupted please

**Decyzja:** przerwany wiki został ukończony z miejsca, gdzie się zatrzymał (`translate.mjs` i `wiki.yaml` zostały napisane, budowa nie). Usunięty `scripts/github/__pycache__/` nigdy nie został wyśledzony, na żadnej gałęzi, więc nie ma żadnego usunięcia do commit; `.gitignore` otrzymuje pliki zestawione przez Pythona w całości i `discussions.py` już ich nie pisze.

## 2026-11-27, właściciel na Read the Docs (czat, słowo w słowo)

> great! ready for next steps then. the project's documentation setups on readthedocs is almost ready, waiting for it's setup files. continue

**Decyzja:** `.readthedocs.yaml` i `mkdocs.yml` budują dokumentację projektu z MkDocs and Material: podręcznik użytkownika (instalacja, oszczędzanie, czytnik, który coś pomija, prywatność) i przewodniki deweloperów; devlog, changelog i almanac pozostają wiki. Usterka kanału po v0.2.13 (edycja własnej notatki odmówionej) jest ustalona: ogłoszenia są napisane raz, a odmowa nie zatrzymuje już biegu.

## 2026-11-27, właściciel po v0.2.21 upublicznił (czat, słowo w słowo)

> alright! all wents public, continue

**Decyzja:** na żywo po wydaniu v0.2.21: Przeczytaj Docs buduje podręcznik na https://save-my-chat.readthedocs.io, Wiki jest publikowana w języku angielskim i polskim, a trzeci ciąg transmisji opublikował dwie brakujące notatki wydania i trzy brakujące sprawy almanac, z niczym nie odmówiono. Adres wchodzi do README, Wiki 's Home i `mkdocs.yml`; następna strona jest statyczna na `github-pages`.

## 2026-11-27, właściciel RR i fazy 3 (czat, słowo w słowo)

> done... i think so at least. if nothing left more here then continue. any stuff that i should do as RRs (each RR is "requirement request" like that is on my side to be done, placed in separed file inside devlog) that reflects mechanics when instead of my inquiries makes you bring them as directives, RR is inquiry toward me that you need me to do that particular task for our work. this makes us equal toward planning and leading across project. begin phase 3 with that RR usage from now on.

**Decyzja:** wyświetlane na żywo: Strony GitHub służą stronie statycznej na stronie https://radiokociamuzyka.github.io/save-my-chat/ i jest to strona główna repozytorium. Nowy plik devlog, `docs/devlog/REQUESTS.md`, zawiera żądania wymagane `RR<n>`: praca po stronie właściciela, że agenci muszą zrobić, lustro INQUIRIES. Właściciel zgłasza powrót w czacie lub poniżej jego `---`; raport przenosi słowo słowo do changelog jako `### RR<n>`, a RR opuszcza plik. Podobnie jak Q i PP, każdy RR staje się problemem (`task github:devlog`). Pozostała jedna pozycja fazy 2, wymagane przed połączeniem się z `master`, jest ustawieniem repozytorium i staje się RR1. Faza 3 (prototypy) rozpoczyna się od `0.3.x`.
