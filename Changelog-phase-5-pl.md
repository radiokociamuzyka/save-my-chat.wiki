[Angielski](Changelog-phase-5) · **Polski**

*Przetłumaczone maszyną ze strony angielskiej, która jest tą, której można ufać. Wygenerowane z [docs/changelog/phase-5.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/changelog/phase-5.md); edytuj źródło, nie tę stronę.*

---

# Faza 5: więcej webapp

Tylko dodatki. Słowa właściciela są trzymane w tajemnicy.

## 2026-11-27, właściciel otwiera fazę 5 (czat, słowo w słowo)

> great work there! testing shows nothing to be adnoted for me i think at this point. according to decisions there you had situation when two diffrent licenses met and had to check if there is no problem with their compatibility - add as scenario in almanac, explain case and conclusions there. all of that you can make in phase 5 that will bring us more steps upnext related to diffrent chats, upgrade of interfacing, more integrations related with listing of available chats and gathering them all one by one (because sometimes i want just to perform standard backup) and more things like for example packing it all into zip file we had gather. are we ready? if yes then proceede your duties my friend

**Decyzja:** fazę 4 przyjmuje się jako testowaną w środowisku naturalnym, bez niczego do naprawienia. Faza 5 rozwija się poza nowymi czytelnikami:

- licencje spełnione w fazie 4 (ZenFS, LGPL- 3.0, wbudowane w rozszerzenie MPL- 2.0) stają się sprawą almanacką, z tym, o co prosi każda licencja i w jaki sposób to rozszerzenie się spełnia;
- biblioteka zapakowana w jedną `.zip`, kopię zapasową każdego zapisanego czatu, jako Markdown i JSON w folderach pobierania;
- rozmowy listy webapp (jej pasek boczny) znalezione przez czytelnika, i zebrane jeden po drugim do biblioteki przy kliknięciu użytkownika: każdy otwarty w tle w zakładce tej webapp, przeczytany, zamknięty. Nic nie jest wysyłane nigdzie poza załadowanymi własnymi stronami webapp, jak wtedy, gdy użytkownik je otwiera, po kolei; następnie zip;
- czytelników czatów `planned`, każdy host opcjonalne pozwolenie udzielone z zakładki Czytelników;
- wyskakiwanie i opcje związane z tymi działaniami.

Połączenie z `master` jest ponownie wymagane (przełączanie zakończyło się fazą 4).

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
- **AI Mode niczego nie zawiera.** Jego historia nie znajduje się jako odnośniki adresu w `chats.yaml`, który chciał `q` przed `udm=50`: każde zamówienie jest podjęte teraz, i RR8 pyta, z czego jest wykonana jego historia.
- **Nowe projekty** (DeepSeek, Google AI Studio, przestrzeń Gradio na Huging Face, Grok na grok.com i x.com, NotebookLM, Open WebUI) przejść do `chats.yaml` jako `planned`; każdy czeka na swój snippet. Open WebUI działa pod adresem swojego użytkownika, więc nie może być zadeklarowany jako inni: Q15.

