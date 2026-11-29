[Angielski](TODO) · **Polski**

*Przetłumaczone maszyną ze strony angielskiej, która jest tą, której można ufać. Wygenerowane z [docs/devlog/TODO.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/devlog/TODO.md); edytuj źródło, nie tę stronę.*

---

# TODO

Nad czym teraz pracujemy. Pomysł każdej fazy: [VISION.md](Vision-pl); wersje: [ROADMAP.md](Roadmap-pl); pytania: [BRAINSTORM.md](Brainstorm-pl); historia: [.. / changelog /](Changelog-phase-0-pl).

Każdy element jest jednym commit na `dev/<name>` (`dev/Cleo`, lub `dev/Sarverott` dla edycji właściciela), zaznaczając swoje pole. Element czekający na odpowiedź nazywa swój `Q<n>`. Każdy przystanek pracy otwiera żądanie ciągnięcia `development` → `master`; jego połączenie uwalnia testy Sett build w dziczy, a raporty Sett są napisane w `docs/.agents/NOTES.md` przez Cleo (Sett, 2026-11-27). Anonizowane strony jako `tests/fixtures/` przychodzą, gdy potrzebny jest problem.

## Faza 0: szkielet

- [x] Standardowa anatomia projektu BOS: README, LICENSE, AGENTS.md + CLAUDE.md, Taskfile, src /, docs /, tests /, .github /
- [x] Devlog w standardowym wyglądzie BOS; słowa właściciela słowa 2026-11-26 słowo słowo w `docs/changelog/phase-0.md`
- [x] Manifest V3 dla Firefox: strona zdarzenia, gecko id, `data_collection_permissions: none`, Firefox 142 +
- [x] Zestaw: ujednolicony format `save-my-chat/0`, DOM do Markdown, rejestracja czytelników, `validate`
- [x] Wyjście Markdown i JSON, nazwy plików `save-my-chat/<reader>/<day>-<title>.<ext>`
- [x] Tło: włączone czytniki zarejestrowane pod adresem `scripting.registerContentScripts`, wstrzykiwane na żądanie do zakładek wcześniej otwartych; zapisz poprzez pobieranie API
- [x] Popup (który czytelnik widzi tę kartę, zapisać jako md / json) i opcje (czytelniki włączone i wyłączone)
- [x] Projekt czytników dla Google AI Mode i GitHub Copilot, oznaczone niezweryfikowane
- [x] Kontrole: Biome, `web-ext lint`, vitest with jsdom; `task verify` zielone
- [x] Po raz pierwszy commit on `master`, następnie `development`, `dev/Sarverott`, `dev/Cleo`, `dev/Jarvis`, `dev/Joker`, `dev/dependabot` (Q4)
- [x] Odpowiedzi właściciela i zapytania przeniosły słowo w słowo do Zmiennokształtnego; plan został zmieniony
- [x] Licencja MPL- 2.0 (Q1)
- [x] Gecko id `save-my-chat@radiokociamuzyka.pl` (Q2, sprostowanie 2026-11-27)
- [x] Cleo in `.github/AUTHORS`; AGENTS.md: a commit per step, the branch set (Q4)
- [x] Haczyki Husky: combilint on `commit-msg`, `task verify` on `pre-push`
- [x] Dependabot do `dev/dependabot`
- [x] `.github/workflows/checks.yml` widziałem zielony na GitHub
- [x] Wersja skośna hakiem na commit: `Z` z `vX.Y.Z` na każdym commit `dev/*`, sterownik połączenia przyjmujący wyższą wersję (Q7)
- [x] Release on `master`: połączenie żądania ciągnięcia z `development` tagów `vX.Y.Z`, dołącza zapakowane rozszerzenie, oznacza go najnowszy; `master` połączenie z powrotem do `development` (Q7)

## Faza 1: pierwsi czytelnicy na serio

- [x] Turndown (z wtyczką GFM) konwertuje wiadomości zamiast ręcznie napisanego konwertera, wendored unplayed na `src/vendor/`
- [x] Selektory jako zestawy kandydatów; zestaw zbiera obroty każdej roli w kolejności stron
- [x] Czytnik trybu AI Google odbudowany z dowodu pracy Setta, fragment przechowywany w `src/readers/drafted-snippets/` (Q5)
- [x] Zaginione wiadomości użytkownika w almanacu: przypadek, przyczyna, rozwiązanie
- [x] Przekroczenie wyboru z `storage.local`, więc zmieniona nazwa klasy jest ustalana bez wydania
- [x] Strona opcji edytuje nadmiarki wyboru każdego czytnika
- [x] Popup informuje, co czytelnik widział: wiadomości na rolę, który selektor znalazł je, więc test w dziczy mówi, co naprawić
- [x] Raport pokazuje kolejność ról (`U A U A`) i ostrzega, kiedy czat nie zaczyna się od użytkownika, kończy z agentem i zastępcą (Sett)
- [x] Czytnik kopii GitHub z fragmentu Setta (`.message-container`, `user__` / `ai__`)
- [x] Tryb AI w swojej prawdziwej kolejności, gdy pytanie znajduje się wewnątrz bloku odpowiedzi (Ustaw: 1, 0, 3, 2, 5, 4); wiadomości zamówione tam, gdzie zaczyna się ich własny tekst
- [x] Identyfikator add-on poprawiony do `save-my-chat@radiokociamuzyka.pl` (Zapytanie Setta)
- [x] `dev/dependabot` dogonił `development`, każdy przepływ pracy nad tymi samymi działaniami; przypadek almanaku
- [x] Hak wersji: połączenie ani guzów ani reformacji pliku; sprawa almanac
- [x] `src/vendor/` trzymany do swoich pakietów npm przez test, więc boom zależności nie może zostawić starej kopii
- [x] Workflow `dependabot.yml`: `dev/dependabot` następujące `development`, ląduje na żądanie ciągnięcia; kolizja staje się problemem dla Jarvis
- [x] Instrukcje Jarvisa i polecenie zależności (`.github/copilot-instructions.md`, `.github/prompts/`); Wytyczne Jokera dotyczące przeglądu w AGENTS.md
- [x] Jarvis i Joker w `.github/AUTHORS` (Q11)
- [x] `resources/data/chats.yaml`: chat webapps, ich domeny i adresy rozmów, przechowywane do `readers.js` przez test (PP2)
- [x] `readers.js` i uprawnienia hosta napisane z `chats.yaml` (`task chats`), sprawdzone przez test (Q10)
- [x] `src/vendor/` out of git, every independence gapped into it by `task build`, the partity: developer, chats, pack (Q10)
- [x] Hak wersji jest stopniem samej wersji

## Faza 2: Integracja gitHub

- [x] `task github:devlog`: kamień milowy na kamień milowy ROADMAP, problem na fazę (jej pozycje to lista zadań), na `Q<n>` i na `PP<n>`; odpowiedział i zdecydował tych zamkniętych słowami właściciela
- [x] Zarząd projektu dla devlog (projekt organizacyjny # 1, prywatny dopóki Sett go nie otworzy)
- [x] Ogłoszenia (dyskusja # 17): krótkie notatki z linkami - Changelog posty, propozycje z ich problemem i dyskusja o ich własnych, zmiany faz i koncepcji, wydania wprowadzone, inne wiadomości
- [x] Przypadki Almanac jako dyskusje Q & A, ich rozwiązanie odpowiedź
- [x] Wiki (`save-my-chat.wiki.git`) dla deweloperów i współtwórców: almanac i devlog wygenerowane do niego, angielski i polski, przetłumaczone przez LibreTranslate lub Argos (`task wiki`, `wiki.yml` po każdym wydaniu)
- [x] Wiki opublikowane przez `wiki.yml`
- [x] Przeczytaj dokumenty: dokumentacja projektu, bez tego, co posiada wiki - instrukcja i przewodniki (`mkdocs.yml`, `.readthedocs.yaml`, `task docs`)
- [x] Widziana dokumentacja zbudowana na Read the Docs
- [x] Statyczna strona projektu w gałęzi `github-pages` (`resources/pages/`, `task pages`, `pages.yml` po każdym wydaniu)
- [x] Strona obsługiwana przez strony GitHub (Strony ustawione do wdrożenia gałęzi `github-pages`: ustawienie repozytorium, Sett)
- [x] Workflow `devlog.yml`: devlog synchronizowany przy każdym pchnięciu do `development`
- [x] Przepływy pracy: wydanie (`release.yml`) i sprawdzenie każdego wniosku o wciągnięcie do `master`
- [x] Kontrole wymagane przed połączeniem się z `master` (ochrona gałęzi, ustawienie repozytorium: RR1)
- [x] `task github:discussions` i `feed.yml`: pasza # 17 i Q & A almanaca, napisane po każdym wydaniu

## Faza 3: prototypy

- [x] Strona opcji: skopiować domyślny czytnik do edytora, zapisać jako prototyp w `storage.local`
- [x] `userScripts` Zapytanie o pozwolenie ze strony opcji (opcjonalne pozwolenie w Firefox)
- [x] Prototypy zarejestrowane przez `userScripts.register` w świecie `USER_SCRIPT`, wiadomości na (`configureWorld`), ponownie zarejestrowane na aktualizacji
- [x] Prototyp zastępuje domyślną wartość dla tych samych meczów; wyłączenie powoduje powrót domyślnej wartości
- [x] Eksport i import prototypów jako plików
- [x] Prototypes sprawdzone w prawdziwym Firefox: pozwolenie, zmiana widziana w zapisanym pliku, domyślny powrót po wyłączeniu (RR2)

## Faza 4: frontend

- [x] Etap budowy (Q12): Vite buduje strony z plików `.vue` do `dist/extension/` wraz z resztą `src/`, jak jest; `web-ext` działa i pakuje, że; `task run` odbudowuje się na zmianie
- [x] Każde wydanie dołącza swoje archiwum źródłowe do AMO, a README mówi, jak go zbudować
- [x] Menu kontekstowe paska narzędzi otwiera bibliotekę i ustawienia (RR4)
- [x] Każda wersja przekazana na wymieniony kanał AMO przez `release.yml` (`amo.sh`), ze swoim źródłem i uwagami, tajemnice środowiska `releasing`
- [x] Komponenty Vue, Style Bulma dla opcji i popup
- [x] Widz zapisanych rozmów (Markdown i JSON jednolitego formatu)
- [x] Testy jazdy rozszerzenia w prawdziwym Firefox: Selenium z Geckodriver, tymczasowe add-on, jego strony pod adresem `moz-extension://` (Q14)
- [x] Publiczna strona na stronie `github-pages` zbudowana przez Astro: strona projektu, popup i opcje wyświetlane z Firefox API zaciśnięte, Widz zapisanych czatów nie potrzebuje rozszerzenia; Playwright testuje go (Q13)
- [x] Biblioteka (PP1): indeks zapisanych czatów w `storage.local`, wyszukiwanie, ponowny eksport, czat, który wzrósł, ponieważ został zapisany
- [x] Odkrywca przechowywanych plików na ZenFS (IndexedDB) z izomorfic-git, obie zależności zebrane przez `task build` (Q8)
- [x] Przycisk "gist": zapisany czat jako tajny gist poprzez Octokit, token użytkownika, `api.github.com` opcjonalny, zadeklarowany w `data_collection_permissions.optional` (Q9)

## Faza 5: więcej webapp

- [x] Licencje spotkały się w fazie 4 (LGPL- 3.0 w MPL- 2.0) przypadku almanac: co każdy pyta, jak rozszerzenie spełnia go
- [x] Biblioteka zapakowana w jeden `.zip`: każdy czat jako Markdown i JSON, w folderach pobierania (kopia zapasowa)
- [x] Rozmowy na liście webapp znalezione na jej stronie: linki pasujące do adresów czatu w `chats.yaml`, lub własne czytelniki `list()`
- [x] Gromadzenie ich po kolei do biblioteki, po kliknięciu przez użytkownika: każdy otwarty w taśmie tła, odczyt, zamknięty; postęp, przystanek, a następnie zip
- [x] Opcjonalne czytniki: czytnik przesłany ze swoimi gospodarzami opcjonalne pozwolenie, przyznane z zakładki Czytniki (`status: optional`)
- [x] Readers of ChatGPT, Claude and Gemini, fakultatywny, z ich znanej struktury strony (niezweryfikowane); Claude revided to Sett 's rows (RR7)
- [x] Listy i rozmowy załadowane w całości, zanim zostaną przeczytane: przewinięte do końca, załadowane i czekać, aż nie nadejdzie więcej (RR7)
- [x] Gromadzenie się w oknie własnym, gdzie wyświetlany jest czat (RR7)
- [x] Lista ChatGPT załadowana w całości: krok do tyłu przed każdym przewijaniem do jego końca, trzy ciche rundy, każdy czat widziałem przechowywane (RR8)
- [x] ChatGPT odczytuje wiersze transkrypcji, wiersze Claude 'a `human` / `assistant` (RR8)
- [x] Brama debugowania, tylko w budce debugowania: karta debugowania, native messaging do hosta, serwer MCP dla agenta; zarys, zapytanie, próba, znaki, użytkownik wskazujący (RR8, Q15)
- [x] `task run` on a snap 's Firefox: a profile headed in `dist/firefox-profile/`; Vite i web-ext zatrzymane jako grupy (RR9)
- [x] Live webapps spojrzał przez bramę, notatki w notatkach (`docs/devlog/scrapnote-*.md`); co zostało z fazy 5 przeniósł się do fazy 7-9 (Sett, 2026-11-28: "metoda małych kroków")

## Faza 6: zwolnienie

- [x] Ikony, lista magazynów, oświadczenie o prywatności: ikona w manifeście (16-128 px), `docs/statements/privacy.md` i `listing.md`, strona o Prywatności przeczytana z `master` (Sett, # 7)
- [x] Kontener multimedialny (`resources/media/.index.json`): `task media` pobiera, rozmiar przez ffmpeg raz, umieszcza małe na budowach; logo ikona i favicon, baner nagłówek i karta strony, rozmiar plakatu (Sett, # 7)
- [x] Lista AMO wypełniona przez `docs/statements/listing.md`, jej obrazy, powiązana polityka prywatności (Sett, RR10)
- [x] Przesyłka do AMO została przekazana i przekazana, nie zawodząc wydania i co za tym idzie (błąd RR10)
- [ ] 1.0.0, zwolnienie dla wszystkich, po fazach 7-9 (Q16)
- [x] Identyfikator rozliczany na dobre i pierwsze podpisanie (`AMO_JWT_*` tajemnice, Sett), wymienione na AMO

## Faza 7: czytelniki na stronach na żywo

Małe kroki, każdy wypróbowany przez bramkę debugowania zanim zostanie zaznaczony (Sett, 2026-11-28). Uwagi: `docs/devlog/scrapnote-*.md` z 2026-11-28.

- [x] ChatGPT czytane przez `[data-chatgpt-search-unit-key$=":user"]` / `":assistant"`, jego ukryte `h4[data-conversation-role]` pominął (znaki dopasowane przez Sett)
- [x] Lista załadowana z zakładką z przodu (ChatGPT, świeże karty: 21 w tle, 47 w jednym biegu z przodu; oglądane z narzędziem `scroll`)
- [x] Adresy Claude 'a bez ich zapytania (`?artifact=`), tytuły bez "Zawiera artefakt"
- [x] Brama ponownie łączy się sama po przedłużeniu, gdy została podłączona (w wersji każdego commit przeładowuje go pod `task run`, zamykając port)
- [x] Narzędzie `scroll` do bramy: pole do góry lub dołu, jego pozycja przed i po, aby obejrzeć obciążenie webapp
- [x] Długie czaty zebrane podczas przewijania: każda kolej zachowana przez klucz, przewijana aż do pola, po przerwie, nie może iść dalej w przeszłość (wirtualizowane: ChatGPT, DeepSeek); na żywo: czat ChatGPT, wiadomości 500 w 17 min i nadal będzie
- [x] Cały długi czat czytany do końca na żywo: ChatGPT, 736 wiadomości w 17 min ze świeżej karty, ten sam dwa razy; oczarowany idami wiadomości (jego klucze jednostkowe renumer), krok od końca i oddanie z powrotem widok ChatGPT ciągnie tam (almanac: chatgpt-fallback-keys)
- [x] Wiadomość bez tekstu zachowana jako puste miejsce, gdzie pytanie następuje po pytaniu (`turns[].blank`: co strona trzymała), więc zapis pokazuje lukę (Sett, 2026-11-29); dwa miejsca długiego czatu ChatGPT patrzyły na żywo: 347-348 ChatGPT własne (brak elementu odpowiedzi), 496-497 luka odczytu, gdzie ChatGPT nie może narysować tego, co następuje (widok z bramą `scroll` `hold`)
- [ ] Rozciągnięcie długiego czatu ChatGPT nie może rysować (skacze do końca): powiedział w save jako szczelina, gdzie leży, i przeczytać inny sposób, jeśli istnieje jeden, który trzyma wszystko na maszynie
- [ ] Długi czat zebrany (w oknie własnym, 17 min): strona wydarzenia utrzymywana przy życiu w międzyczasie? dwa pytania pod rząd i jedno ostrzeżenie luki na czacie ChatGPT spojrzał
- [x] Ten sam koniec dla list: pole nie może zejść dalej po przerwie; na żywo: ChatGPT 's 47 w 11 s, trzy kolejne zwoje na dole z 4 s waitings brought no (AI Mode 215 of 215 before)
- [x] Historia AI Mode: jego wątki wymienione z ich przycisków (`data-thread-id`, wirtualna lista: 215 z 215), każdy otwarty kliknięciem po zebraniu i zapisaniu pod adresem listy (`smc-thread`); adres nie może otworzyć wątku (`mtid` nie jest identyfikatorem wątku)
- [x] Notebooki AI Mode przeglądały na żywo (`button[data-journey-id]`, 12, każdy otwarty przez swój przycisk, jego adres następnie `ajid=<id>`): nazwę, instrukcje, źródła (pliki, strony, skopiowany tekst) i wątki; Ustawienia 12 nie trzymać wątku, więc nie ma jeszcze czatu do przeczytania: ich źródła przechodzą do fazy 8
- [x] Brama jest `close`: zakładki, które otworzył po sesji, nigdy użytkownika (Sett, 2026-11-28)
- [x] Czytnik DeepSeek, opcjonalny: `.ds-message` with or without `.ds-markdown`, keyed by its virtual list; live: 12 chats listed, a 26-message chat read whole (5 at once)
- [ ] DeepSeek 's Cloudflare Check spotkał się podczas zbierania; DeepThink rozumowanie odpowiedzi
- [x] Grok na grok.com, opcjonalnie: jego identyfikatory testowe, pozycje 'Ty' / 'Grok' pozostawione, wyreżyserowane przez `response-<uuid>`; lista z `/history` (czaty boczne są przyciskami); na żywo: 5 czaty, czat komunikacyjny 20 -przeczytaj w całości
- [x] Grok na x.com, opcjonalnie: X 's turns (`data-turn-id`), część użytkownika i kwantyfikowalna odpowiedź (grok.com' s ids); lista z `/i/grok/history`; na żywo: 5 chats, te same wiadomości 20 jak na grok.com
- [ ] Próbki stron każdej webapp z akcji publicznych Listy Sett w `resources/samples/.map.json`, zapisane przez bramkę `sample`; testy odczytywania ich jako oprawy
- [x] Wzory każdego czytelnika sprawdzone na live webapp, `verified: true` w `chats.yaml`: AI Mode, GitHub Copilot, ChatGPT, Claude, Gemini (jego lista i tytuł stały), DeepSeek, AI Studio, Grok, Grok na X, NotebookLM

## Faza 8: artefakty, gdzie się urodziły

- [ ] Jakie są artefakty każdej webapki i gdzie mieszkają na jej stronie: obrazy i pliki ChatGPT, artefakty Claude 'a, biblioteka Groka (uwagi: scrapnote artefaktów)
- [ ] Załączniki ujednoliconego formatu: obrazek nadaje nazwy swoim plikom, `save-my-chat/1` (stup wersji `format.md`)
- [ ] Artefakty zapisane obok ich czatu i połączone w Markdown, gdzie się urodziły; w zip, widz i odkrywca
- [ ] Notebooki w trybie AI: źródła notebooków (`.h30KKd[aria-label]` > `.vhVYm`, nazwa i rodzaj każdego; strony przy ich linku) i jego wątki, zapisane wraz z nim, raz jest widoczny notebook z nitką
- [ ] Pobieranie pliku, którego strona nie posiada jest już żądaniem sieciowym: `Q<n>` dla Sett przed jego wybudowaniem (reguła 4)

## Faza 9: więcej webapp

- [x] Google AI Studio (obraca się przez rolę, nagłówki i myśli pominięte, czytaj w całości) i NotebookLM (teraz notebook.google.com), opcjonalne czytniki, na żywo
- [x] Microsoft Copilot (teraz copilot.com), Perplexity (sesje), Mistral Le Chat (czaty i Vibe Work), HuggingChat: opcjonalne czytniki, czytaj na żywo
- [ ] Długie wątki Perplexity odczytują się w całości: posiada widok na dole i wypełnia starsze bloki tylko na prawdziwym zwoju
- [ ] Pomocnik Google Colab
- [ ] Self-host czytniki webapps na adres typ użytkownika, `https://*/*` i `http://*/*` opcjonalne (Q15 a), z pierwszym z nich: Sett 's Gradio space (prosi o Huging Face logowanie: czat w nim najpierw), Open WebUI
- [ ] WebMCP: narzędzia bramy oferowane agentowi w przeglądarce, kiedy Firefox ma `navigator.modelContext` (PP3, zatwierdzony)

