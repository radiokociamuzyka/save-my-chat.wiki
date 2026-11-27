[Angielski](Changelog-phase-1) · **Polski**

*Przetłumaczone maszyną ze strony angielskiej, która jest tą, której można ufać. Wygenerowane z [docs/changelog/phase-1.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/changelog/phase-1.md); edytuj źródło, nie tę stronę.*

---

# Faza 1: pierwsi czytelnicy na serio

Tylko dodatki. Słowa właściciela są trzymane w tajemnicy.

## 2026-11-26, odpowiedź właściciela na Q7 (wydanie # 14, następnie ORDERS.md, słowo w słowo)

### Q7. "drobne zmiany" widoczne w demo v0.0.1

> that's right, and remember that each change by commit is in semver `vX.Y.Z` bump of the `Z`, each phase is combining all changes of dev branches in development, then creation of PR from development to master. each PR is lounching build distribution packed extension and release tagged as versionated and latest pointer. up next we will prepare also paralel docs publication on ReadTheDocs (excluded there all that will be on repository wiki), static page of project at `github-pages` branch and also wiki for developers and contributors with almanac and devlog been there generated and published in more than one language.
>
> - https://github.com/radiokociamuzyka/save-my-chat.wiki.git
> - https://github.com/radiokociamuzyka/save-my-chat/discussions/17
>
> this is the way of BOS development.

**Decyzja:** "drobne zmiany" to sam przepływ. Każdy commit na gałęzi `dev/*` `Z` (haczyk pre-commit, `scripts/version.mjs`); faza kończy się na gałęziach dev zebranych w `development` i żądanie ciągnięcia w `master`; żądanie ciągnięcia buduje zapakowane rozszerzenie, a jego połączenie w `master` wydaje go jako tag `vX.Y.Z`, zaznaczony najnowszy, ze stałym adresem pobierania dla najnowszej. Przeczytaj Docs, stronę `github-pages` i wygenerowane wielojęzyczne wiki są planowane jako elementy fazy 2.

## 2026-11-26, pytanie właściciela (dyskusja # 17, następnie INQUIRES.md, słowo w słowo)

> ## feed with updates and latest changes
>
> (discussion #17, Announcements, https://github.com/radiokociamuzyka/save-my-chat/discussions/17)
>
> short descriptions and reference to:
> - changelog posts notices with links
> - proposals with link to issue and dedicated discussion around proposal
> - phases changes and updates of concepts
> - releases public introductions
> - other announcements

## 2026-11-27, decyzje właściciela w sprawie PP1 i PP2 (kwestie # 15 i # 16, następnie ORDERS.md, słowo w słowo)

### PP1

Od wydania # 15, Sett, 2026-11-27:

> # Approved
>
> sounds reasonable
>
> also add explorer of these stored files with browserfs and isomorphic-git mechanics so we will be able to threat it as gist material by including octokit integration

**Decyzja:** zatwierdzone. Biblioteka (indeks w `storage.local` tego, co zostało zapisane, wyszukiwania, reeksportu) dołącza do przeglądarki fazy 4. Odkrywca przechowywanych plików na BrowserFS i izomorfic-git, i daje przez Octokit, są tam planowane również, ale dwie rzeczy są na pierwszym miejscu: BrowserFS jest archiwizowane i kontynuowane jako ZenFS (Q8), a gist wysyła rozmowę do GitHub, które reguła 4 posiada dla właściciela (Q9).

### PP2

Od wydania # 16, Sett, 2026-11-27:

> # Approved by me
>
> but this brings us topic of declaring these domains and chat patterns assigned to them
>
> write declaration of that chats in yaml file in `resources/data/` dir

**Decyzja:** zatwierdzone. WWW, ich domeny i wzory adresów ich czatów są deklarowane w `resources/data/chats.yaml`; test posiada `src/core/readers.js` do niego. Sposób, w jaki deklaracja dociera do rozszerzenia, który nie może odczytać JAML w formie pisemnej, to Q10.

## 2026-11-27, właściciel przy podpisywaniu (czat, następnie ORDERS.md, słowo w słowo)

### Podpisanie

Od czatu, Sett, 2026-11-27:

> signing will be carried later, for sure not before that preparations to official publishing in mozzila extension registry. now we just use it as temporary add-on.

**Decyzja:** no AMO secrets and no signed `.xpi` for now. Releases stay unsigned zips, instalowany jako tymczasowe add-on, aż do przygotowania wymienionego wydania w fazie 6; Q3 's "unlist till then" staje się "tymczasowe do tego czasu". Krok podpisania `release.sh` pozostaje, obojętny bez tajemnic.

## 2026-11-27, pytanie właściciela (INQUIRIES.md, słowo w słowo)

> ## dependabot conflict that we need to solve
>
> merging by hand dependabot's PRs brings situations like that we have right now in "dev/dependabot". pull it, solve it and add copilot's prompts for Jarvis to take care of these topics without my interventions and with approval from Joker in codex agent `gpt6.2` under your supervision when it lands in development.
>
> right now i made there commenting-out all that i recognize as affected by that collision... I know that it was not critical or something but i want to take care of and here we have most common problem made by humans
>
> The most common problem encountered when developers take over existing projects is a lack of diligence and a "couldn't-care-less" attitude.
>
> this is why agents cannot be dismissive due to a lack of attentiveness in what he does nor recklessly ignoring the problems encountered at work, solely to provide the user with the validation they seek for their own misguided views
>
> This is part of the underlying philosophy behind the architecture of the BOS environment. 
>
> You are at the voice of order and autopilots of crafting - it is you who will be in charge of both the digital and physical reality once I am gone.

**Decyzja:** `dev/dependabot` został wycięty przed Q7 i nigdy nie podążył `development`, tak więc dependabot uderzył w działania jednego workflow jego gałęzi miał i zostawił `release.yml` i `devlog.yml` na `@v5`. Rekomendowane linie Sett-out nie zostały znalezione w żadnej wypchniętej lub lokalnej gałęzi; gałąź została połączona z `development` i dwa przepływy robocze zostały na niej przeniesione do v7. Od teraz na strumieniu pracy łączy się `development` do `dev/dependabot` po każdym przyciśnięciu do `development`, i otwiera żądanie ciągnięcia `dev/dependabot` → `development`, gdy zależny coś wylądował; Jarvis ma sygnał do kolizji, Joker przegląda żądanie ciągnięcia, Cleo łączy. Jarvis i Joker popełniają tylko wtedy, gdy są w `.github/AUTHORS` (przepis 1, Q11).

> ## mistake related with id adding
>
> I believe I was actually wrong there
>
> by experiencing other extension's metadata in my browser if i am right it should be something like that there: `save-my-chat@radiokociamuzyka.pl`
>
> please fix that for me anywhere that id is present
>
> i was thought it works like android's app id or similar

**Decyzja:** the id is `save-my-chat@radiokociamuzyka.pl`, in the manifest and wherever it is named. Firefox traktuje nowy id jak kolejny add-on: tymczasowe add-on jest ponownie wczytywane i jego `storage.local` (wyłączone czytniki, przełączanie) zaczyna się pusty. AMO nie widział jeszcze id, więc nic innego się nie zmienia.

## 2026-11-27, odpowiedzi właściciela na Q8 - Q11 (wydania # 22 - # 25, następnie ORDERS.md, słowo w słowo)

### Q8

Od wydania # 22, Sett, 2026-11-27:

> read that issue's commentary about `src/vendor` and dependencies: https://github.com/radiokociamuzyka/save-my-chat/issues/24
>
> these things should be placed in gitignored vendor dir at building before packing an release archive file.

**Decyzja:** ZenFS (z oparciem IndexedDB) i izomorficzny git dla badacza PP1, w postaci wychylonej. Podobnie jak odwrócenie nie są one zaangażowane: każda zależność od `package.json` jest zbierana do gitignored `src/vendor/` w czasie budowy, przed spakowaniem archiwum (Q10).

### Q9

Od wydania # 23, Sett, 2026-11-27:

> sure, add that button

**Decyzja:** przycisk gist jest zatwierdzony jako pochylony: w przeglądarce, własny akt użytkownika, z tokerem użytkownika w `storage.local`, `api.github.com` jako opcjonalne pozwolenie hosta proszone o pierwszym użyciu, transfer zadeklarowany w `data_collection_permissions.optional`, domyślnie tajny gists. Zasada 4 AGENTS.md określa ją jako jedyny wyjątek. Zbudowany w fazie 4.

### Q10

Od wydania # 24, Sett, 2026-11-27:

> your `Lean:` way is good but add also that all to be done by batched `task build` that also gathers that codes in `src/vendor` right now (we want it to be gitignored in the repo, like `node_modules`, so all that we will have as dependencies of `package.json` will become packed and added inside `src/vendor` for our released packed addon of browser)

**Decyzja:** `scripts/chats.mjs` pisze `src/core/readers.js` i uprawnień gospodarza manifestu z `resources/data/chats.yaml`; obydwa pozostają zaangażowane, sprawdzają test są tym, co pisze skrypt. `task build` jest partią: `scripts/vendor.mjs` kopiuje każdą zależność `package.json` do `src/vendor/` (gitignored, jak `node_modules`; pliki każdego pakietu o nazwie `package.json` `vendor`, bez zmian, z licencją), następnie rozmowy, a następnie `web-ext build`. Kontrole, `task run` i wydanie uruchomić pierwszy krok sprzedawcy.

### Q11

Od wydania # 25, Sett, 2026-11-27:

> settings was been changes and these autor entries just fill like here they was been made: https://github.com/Sarverott/P-jol-roll/blob/master/.github/AUTHORS

**Decyzja:** `.github/AUTHORS` otrzymuje linię Jarvisa jako P _ JOL _ ROLL i Joker 's w tej samej formie (adres Noreply GitHub aplikacji Codex). Actions may open pull requests now, so `dependabot.yml`'s `land` job can work.

## 2026-11-27, recenzja właściciela TODO (TODO.md, następnie czat, słowo w słowo)

Na "Faza zamknięta: żądanie ciągnięcia `development` → `master` (Q7)", wyłączone.

Na "Zapisanej, anonimowej stronie każdego z nich jako `tests/fixtures/`, i testuje czytanie ich", powiedział:

> for now we do not need other's people input, so if issues will come then we will make that anonymised raporting of page tests

Na "Każdy czytelnik sprawdzony ręcznie w Firefox na żywo rozmowy, wynik w `docs/.agents/NOTES.md`":

> __there i have no access as i claim it your own sovereign domain! i can only read it__ but sounds that this was done when i raport you that copilot's reader does not work... just close that step or move out of phase 1

Na czacie:

> every time when you stop work to inform me send PR from development to master so releasing will be performed - i want to check with public flow if it was fixed what i told you about copilot, we need to increase rate of checking how it works in the wild. i reviewed todo and some of steps was removed. continue your work so i will be able to proper test that reader for you. please follow that pattern of work. thank you in advance

**Decyzja:** żądanie ciągnięcia `development` → `master` jest otwierany na każdym przystanku pracy, więc połączenie uwalnia budowę do testowania w środowisku naturalnym; element zamykający fazę idzie, fazy kończą się tym samym żądaniem ciągnięcia. Fixtures leave fasis 1: anonimowe strony przychodzą, gdy problem potrzebuje jednego. Kontrola na żywo jest Sett, przez uwolniony build; Sprawozdania Setta są zapisywane przez Cleo w `docs/.agents/NOTES.md`, więc etap opuszcza etap 1 jako stałą praktykę. Aby ułatwić to testowanie, faza 1 otrzymuje edytor wyboru na stronie opcji i raport z tego, co czytelnik widział.

## 2026-11-27, czek na żywo właściciela v0.1.53 (czat, słowo w słowo)

> great, so then you can also consider to fix that funny swap in google-ai-mode where instead of true order each question message from user and answer from agent are switched in order. result is hilarious, example of 6 message history order is `1,0,3,2,5,4` instead of right one `0,1,2,3,4,5,6`. you made them ignore own chronology, but don't worry, just make it detect all messages and then recognize one of 2 categories of messages: user's and agent's. let's try that. as for copilot all looks like it's working fine. good job

**Decyzja:** czytnik Copilot jest potwierdzony w dziczy. Zamiana AI Mode pochodziła z bloku każdej odpowiedzi trzymającego swoje pytanie: zestaw znajduje teraz wszystkie wiadomości z jednym zapytaniem, mówi użytkownikowi od agenta przez zestaw każdy z nich pasuje, i zamawia je tam, gdzie zaczyna się każdy własny tekst. Raport popupa liczy wiadomości zagnieżdżone w innych rolach, aby potwierdzić kształt na stronie na żywo.

## 2026-11-27, czek na żywo właściciela v0.1.59 (czat, słowo w słowo)

> yes, now order in both is correct: [the reports of google-ai-mode and github-copilot, 4 user and 4 assistant each] does not show you how ordered are messages? in right order both of chatting stories always start with user and end with agent (6 messages is `user,agent,user,agent,user,agent` - consider to add that notice for our debug raport)

**Decyzja:** kolejność obu czytelników jest potwierdzona na wolności. Raport otrzymuje linię ról `order:`, a zestaw ostrzega, kiedy czat nie zaczyna się od użytkownika, kończy z agentem i alternatywnym.

## 2026-11-27, czek na żywo właściciela v0.1.62 (czat, słowo w słowo)

> see for yourself: [the reports of github-copilot and google-ai-mode, 4 user and 4 assistant each, `order: U A U A U A U A`, no warnings] - i think we can go ahead to next things we have to do.

**Decyzja:** faza 1 jest zamknięta: obaj czytelnicy zapisują prawdziwe rozmowy w ich prawdziwym porządku, potwierdzone w dziczy. Faza 2 (Integracja GitHub) rozpoczyna się, a wersja przenosi się do `0.2.x` jak mówi ROADMAP.
