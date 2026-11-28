[Angielski](Changelog-phase-5) · **Polski**

*Przetłumaczone maszyną ze strony angielskiej, która jest tą, której można ufać. Wygenerowane z [docs/changelog/phase-5.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/changelog/phase-5.md); edytuj źródło, nie tę stronę.*

---

# Faza 5: więcej webapp

Tylko dodatki. Słowa właściciela są trzymane w tajemnicy.

## 2026-11-27, właściciel otwiera fazę 5 (czat, słowo w słowo)

> great work there! testing shows nothing to be adnoted for me i think at this point. according to decisions there you had situation when two diffrent licenses met and had to check if there is no problem with their compatibility - add as scenario in almanac, explain case and conclusions there. all of that you can make in phase 5 that will bring us more steps upnext related to diffrent chats, upgrade of interfacing, more integrations related with listing of available chats and gathering them all one by one (because sometimes i want just to perform standard backup) and more things like for example packing it all into zip file we had gather. are we ready? if yes then proceede your duties my friend

**Decyzja:** fazę 4 przyjmuje się jako testowaną w środowisku naturalnym, bez niczego do naprawienia. Faza 5 rozwija się poza nowymi czytelnikami:

- licencje spełnione w fazie 4 (ZenFS, LGPL- 3.0, wbudowane w rozszerzenie MPL- 2.0) stają się przypadkiem almanackim, z tym, o co prosi każda licencja i w jaki sposób to rozszerzenie się spełnia;
- biblioteka zapakowana w jedną `.zip`, kopię zapasową każdego zapisanego czatu, jako Markdown i JSON w folderach pobierania;
- rozmowy listy webapp (jej pasek boczny) znalezione przez czytelnika, i zebrane jeden po drugim do biblioteki przy kliknięciu użytkownika: każdy otwarty w tle karty tej webapp, przeczytany, zamknięty. Nic nie jest wysyłane nigdzie poza załadowanymi własnymi stronami webapp, jak wtedy, gdy użytkownik je otwiera, po kolei; następnie zip;
- czytelników czatów `planned`, każdy host opcjonalne pozwolenie udzielone z zakładki Czytelników;
- wyskakiwanie i opcje związane z tymi działaniami.

Połączenie z lekiem `master` jest ponownie wymagane (przełączenie zakończyło się fazą 4).

### RR7 (wydanie # 122, słowo w słowo)

> some where handled but not all were working
>
> - claude reads right way list, but gathers nothing due to wrong selectors - look at drafts
> - ai mode google search does not see any list
> - at gemini listed chats and gathers nothing - like in claude case does not see any message
> - same case of chatGPT - sees list, no mesage found at chat... also requires to scroll down list of chats there, for me at first loads around 20 of conversations, after scroll down a bit it found 31 conversations, then another scroll down loads another batch and shows 47. it has to load and wait, load and wait to get full list, same strategy at chats (some of them can contain hundrets of messages)
> - initialized also some drafts related with items that can be also supported

**Decyzja:** co każdy punkt mówi i co następuje:

- **Claude list, nic nie czyta.** Jego wiadomości nie są tam, gdzie czytelnik szukał: Snippet Sett (`drafted-snippets/claude-basic-handle.js`) czyta każdy wiersz `[data-perf-row]`. Czytelnik odczytuje te wiersze, rolę wiersza wyrażoną przez wartość atrybutu lub wiadomość użytkownika wewnątrz niego.
- **Lista ChatGPT i Bliźniąt, nic nie przeczytaj na zebranym czacie.** Ich selekcjonerami są długo stojące webapki, więc podejrzanym wspólnym dla wszystkich trzech jest karta tła: nigdy nie pokazane, webapp może nie rysować tam swojego czatu. Gromadzenie czatów otwiera się teraz w oknie własnym, gdzie karta jest tym pokazanym. Pytania o to, czy selektorzy trzymają czat przed użytkownikiem są zadawane w RR8.
- **Długie listy i długie rozmowy załadowane podczas przewijania.** Przed przekazaniem listy, popup przewija listę strony do końca, czeka, i znowu, aż nie ma więcej czatów; przed czytaniem zebranego czatu, jego strona jest przewijany do góry w ten sam sposób, aż nie pojawią się starsze wiadomości.
- **AI Mode niczego nie zawiera.** Jego historia nie znajduje się jako odnośniki adresu w `chats.yaml`, który chciał `q` przed `udm=50`: każde zamówienie jest podejmowane teraz, i RR8 pyta, z czego jego historia jest wykonana.
- **Nowe projekty** (DeepSeek, Google AI Studio, przestrzeń Gradio na Huging Face, Grok na grok.com i x.com, NotebookLM, Open WebUI) przejść do `chats.yaml` jako `planned`; każdy czeka na swój snippet. Open WebUI działa pod adresem swojego użytkownika, więc nie może być zadeklarowany jako inni: Q15.


### RR8 (wydanie # 130, słowo w słowo)

> # nope, another fails
>
> - loading of chatgpt stops, it still does not get all that chats, only loads some of them. 
> - for handling claude i extended further that drafted snippet
> - i think adding you gate for debugging in developer mode with additional webmcp in frontend and access to addon by mcp can solve our lack of hands for you to touch real-life examples
> - we will need to prepare samples of all available interfaces, so i will make share public links of mine conversations and give them to you in `resources/samples/.map.json` and each example `resources/samples/DN_example.com/` dir with sampling data garthered - this give us result we predict to gather from there in later time.

I w czacie, z projektem: "Zrobiłem, co mogłem w krótkim czasie, mam nadzieję, że byłem użyteczny tam na wszystkich miejscach zrobiłem coś. Ten pomysł z komentarzem na temat McPa i Webpccp brzmi obiecująco. Śmiało, twoja kolej"

**Decyzja:** co każdy punkt mówi i co następuje:

- **Lista ChatGPT się kończy.** Jego następna partia pojawia się, gdy pojawia się znak na końcu listy; lista już na końcu nie przynosi jej ponownie, a partia wolniejsza niż jedno oczekiwanie wyglądała jak koniec. Ładunek - i - czekać teraz kroki wstecz od końca przed pójściem do niego, każda runda, i bierze koniec po trzech ciche rundy 1.5 s; każdy czat widziany po drodze jest zachowany, w przypadku, gdy strona upuszcza te przewinięte przeszłości. Popup mówi, żeby go nie otwierać, gdy się przewija.
- **Ślimak Claude 'a** daje wartości: `human` dla wierszy użytkownika, `assistant` dla wierszy Claude 'a; czytelnik najpierw przekazuje wiersze. **Uwagi ChatGPT** (`drafted-snippets/chatgpt.js`): komunikaty użytkownika posiadają klasę `group/user-message`, wszystkie komunikaty znajdują się w jednym transkrypcie; czytnik odczytuje dzieci transkrypcji jako wiersze, gdy atrybut autora niczego nie znajduje.
- **Brama debugowania.** W budowaniu debug tylko (`task run`), nigdy w tym, co idzie do AMO: karta debug rozszerzenia łączy, przez natywną wiadomość Firefox, z hostem na maszynie (`task debug:install`), do którego dociera serwer MCP agenta (`.mcp.json`). Jego narzędzia konfigurują stronę, znajdują to, co znajduje selektor, spróbuj wybrać na czytniku bez zatrzymywania ich, narysować znaki na tym, co agent uważa, że należy przeczytać, i niech użytkownik wskazuje na elementy i oznaczyć je. Biorą selektory, nigdy nie kodują (zasada 5). To, co czytają, idzie do agenta, a karta Debug mówi tak przed połączeniem. WebMCP, którego Firefox nie ma, to PP3.
- **Próbki.** `resources/samples/.map.json` jest Sett 's do napisania; brama jest `sample` narzędzie zapisuje stronę tylko wtedy, gdy jej adres znajduje się na tej mapie, skrypty zostały pominięte i adresy e-mail zamaskowane, aby być przejrzane przed commit.

### Q15 (wydanie # 129, słowo w słowo)

> I think option `a` is here required.
>
> self-hosted solutions can have every kind of url pattern so very selective declaration can only be a collar for us here. wide openness is required for proper work at that stage of development. reviewers at Mozilla that can approve it stays silent for many hours now so when they notice our existence and only once they provide an opinion on something for the first time will their voice begin to carry any weight for us. If we receive feedback indicating that they do not consent to allowing access beyond a limited list of AI-chat providers, then we will reconsider that very `Q`.
>
> add that to predicted scenario where we in order to solve that situation it is reconsidered to discuss again about that answer here.
>
> right now this extension need to be able access us tools to recognize web ui dom elements, define proper selectors, handle new changes of known pages and analize new websites - here i think that we can use webmcp and classic mcp for debug purposes and sandboxing. 
>
> make yourself comfortable suite to look at items with me in dev's debug mode.
>
> I need to has easy way to point you what we want reach and you to be able show me what you was thinking should be grabbed - results of diffrences between your assumptions and my corrections can also be a lesson for you.

**Decyzja:** a). Czytnik samohostowanej webapp to domyślny plik; użytkownik wpisuje swój adres w zakładce Czytniki; `https://*/*` i `http://*/*` są opcjonalnymi uprawnieniami hosta, a tylko ten wpisany jest wymagany. Ląduje z pierwszym takim czytelnikiem (Open WebUI, z próbki). Przewidywany (VISION, * Przewidywane scenariusze *): jeżeli recenzenci AMO odmawiają dostępu poza listą dostawców czatu AI, Q15 zostaje ponownie otwarty. Build debug deklaruje dwa już, aby brama spojrzeć na każdą stronę, na którą pozwala użytkownik. Ustaw korekty tego, co oznaczono, są przechowywane jako typy; to, czego się od nich nauczyliśmy, idzie do `docs/.agents/`.

### Zapytanie: przekazany kontener medialny (INQUIRIES, słowo w słowo)

> ### delegated mediacontainer where images are
>
> logo for icon and other images including more massive files will be thrown there and loaded to be prepared for each release's graphics.
>
> also that stuff can be added in `manifest.json` of page and into documentation we produce to throw onto readthedocs.

**Decyzja:** indeks Sett napisany, `resources/media/.index.json`, jest przechowywany (usunięty przecinek, więc się przenika). Wklejanie plików do wydania - ikona do rozmiarów manifestu, plakat i baner do strony oraz strony Read the Docs - jest TODO fazy 6, gdzie ikony i lista sklepu są; pobiera się tylko w czasie budowy, nigdy z rozszerzenia.

### RR9, the first try (issue # 133, word for word)

> attempts brings errors at step 2 
>
> if firefox were closed dialog windows pops up and tells that profile does not exist
>
> if other window were open it makes error message in shell. 
>
> this is fill output of `task run` in second case:

(Następne wyjście: `npm run extension` 's build zatrzymany przez "Error: Found another Vite build process for this project (PID 1626923). Podaj -- bypass-lock, aby obejść ten czek"., wtedy `task: Failed to run task "run": exit status 1`

> any ideas?

A w czacie: "gotowy. sprawdź, że kwestie tam"

**Decyzja:** dwa problemy, oba z `task run` (almanac: snap-private-tmp-run, npx-head-watch). Firefox na Ubuntu Setta jest snap, którego `/tmp` jest swoim własnym: tymczasowego profilu web-ext nie istnieje dla niego. Firefox działa teraz na `dist/firefox-profile/`, przechowywane, co również zachowuje logowania webapps. Zamek był `vite build --watch` left running by the first try, `npx` killed and its child not; Cleo stop it, and `run.mjs` now starts Vite and web-ext as node process in groups of their own and stops both groups. RR9 pozostaje otwarty na kolejne kroki.

### PP3 (wydanie # 132, słowo w słowo)

> sure, if it works then the choice is yours
>
> # you have my approval
>
> this should be more choice of digital entity than humanoid, so targeted main clients _(AI)_ know better what they prefer here than producer _(Human)_ IMO at least.

**Decyzja:** zatwierdzony, wybór pozostawiony agentowi. Cleo 's: WebMCP przychodzi, gdy może działać - kiedy Firefox ma `navigator.modelContext` - jako jeden sposób na te same narzędzia; klasyczny MCP służy do tego czasu.

### RR9, brama otwarta (w czacie, słowo w słowo)

> i think we are ready to use our mcp. can you controll that firefox there?

> alright, now we are logged in. look at how it looks inside there in a live ui

> in opened tabs there you can find more than one chat app. look at them all and bring your notes into scrapnotes in dir devlog so your knowledge will be not lost. consider also check that scrolling down of sidebar where listed are conversation inside `chatgpt.com`. reading of long chats requires inspecting if loading of more content is performed or after scrolling as far as possible now checking if our position after pause to let loading be done we are yet able to scroll into further past. besides that all we need to export somehow artifacts and linked them inside where across all that conversations their where born. as someone said once: small steps method. all undone in phase 5 and before that waits for us pull from where they are now and with all other resulting steps from this all we now discuss should be placed in phase 7 and further ones if you think to split them more. and yes - marks maches! at least that `assistant` and `user` ones there.

**Decyzja:** brama działa zakończyć się na Sett 's snap Firefox (rodzimy host rozpoczął przez portal pulpitu). Cleo spojrzał na ChatGPT, Claude, AI Mode, DeepSeek, Grok i Grok na X; notatki są siedem scrapnots w `docs/devlog/` (tylko struktura, brak tekstu rozmów). Co znaleźli:

- **ChatGPT** odczytuje jedną wiadomość na cztery: jej wiadomości znajdują się przez `data-chatgpt-search-unit-key` kończącą się w `:user` / `:assistant` (Sett: the marks match), ukryty kierunek do pominięcia; jego rozmowy są wirtualizowane. Jego boczne ładunki 31 czaty w tle zakładki i 47 z przodu: wyświetla tylko listę ładunków.
- **Przewodniczący** odczyt poprawny; jeden z wymienionych adresów nosi `?artifact=`.
- **Historia trybu AI** jest przyciskami z idami nitek (215), a nie linkami.
- **DeepSeek**: `.ds-message`, wirtualizowany, Cloudflare sprawdzić go.
- **Grok Przewodniczący**: czat otwarty jest potrzebny na obu.
- **Długie rozmowy** są czytane podczas przewijania, każdy obrót utrzymywany przez klucz, aż strona, po przerwie, nie może iść dalej w przeszłość (słowa Sett); liczenie elementów nie może powiedzieć go w wirtualizowanym czacie.
- **Artefakty** uratowana obok ich czatów i połączona tam, gdzie się urodzili.

Etap 5 jest zakończony i te kroki idą do fazy 7 (czytelniki na live pages), 8 (artefakty) i 9 (więcej webapp), w małych krokach; czy zwolnienie dla każdego (faza 6) czeka na nich jest Q16. RR9 pozostawia REQUESTS.

