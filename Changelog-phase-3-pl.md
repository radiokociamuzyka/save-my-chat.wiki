[Angielski](Changelog-phase-3) · **Polski**

*Przetłumaczone przez maszynę ze strony angielskiej, która jest tym, któremu można zaufać. Wygenerowane z [docs/changelog/phase-3.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/changelog/phase-3.md); edytuj źródło, nie tę stronę.*

---

# Faza 3: prototypy

Tylko dodatki. Słowa właściciela są trzymane w tajemnicy.

## 2026-11-27, właściciel po v0.3.11 (czat, słowo w słowo)

> okidoki, that was fun! check these issues there... not all was solved but at least partially success - concept of that RRs will be adopted into whole BOS i think. proceede further actions there

**Decyzja:** na trzy poniższe sprawozdania, napisane na temat kwestii RR, odpowiedzi udziela się jeden po drugim; RR nie zostały jeszcze zakończone pobyt w PROQUESTS.md, przeredagowane przez to, czego nauczano w sprawozdaniach. Dla repozytorium BOS (`~/__WORKSHOP/forge/NOTES-for-repositories.md`) zapisuje się, że RR trafiają do całego BOS.

### RR1 (wydanie # 79, słowo w słowo, jeszcze nie zrobione)

> huh, that was too hard for me until now each time i had notifications about that ruleset stuff...
>
> ### RR1... wait... not done
>
> there is no app "GitHub Actions" there when i want to add it in bypass list.
>
> all other things added, but disabled because of that for now

**Decyzja:** GitHub nie oferuje żadnych "GitHub Actions" na liście bajpasowych zasad w tym repozytorium, więc wersja nie potrzebuje już jednego: kiedy wersja została już wydana, `release.sh` tags a hotfix bump on top of `master` bez pchnięcia `master`, a release 's covere back to `development` pobiera znacznik. RR1 jest przepisywany bez bajpasu: zbiór zasad może być włączony tak jak jest.

### RR2 (wydanie # 80, słowo w słowo, jeszcze nie zrobione)

> ### error at step 2
> - unable to save it. 
> - that results with message `The code registers no reader: it needs SaveMyChat.reader({...}).` aside that save and delete buttons under scripts.
> - codes even when remains unchanged prototype boilerplates results with that
> - no devlog notes in console related with it _(yes, i mean inspection for addons version of devtools that also is used to debug standard webapps)_

**Decyzja:** błąd strony opcji: zapisywanie szukało `SaveMyChat.reader(`, ale domyślny czytelnik nazywa to `SMC.reader(` (`const SMC = globalThis.SaveMyChat`), więc nawet niezmieniona kopia została odrzucona; test zacisnął plik z samego tekstu, którego chciał sprawdzić. Czek szuka teraz `.reader(`, a test kopiuje prawdziwe pliki czytelników. RR2 czeka na kolejną premierę.

### RR3 (wydanie # 82, słowo w słowo)

> > wait, no way...
> >
> > huh, than okay!
>
> # Cleo, file it please
> ### thx a lot!

**Decyzja:** Cleo rejestruje problem na stronie mozilla/addons-linter z `gh`, po tym, jak szuka już otwartego i łączy go ze sprawą almanaca.

## 2026-11-27, właściciel po v0.3.18 (czat, słowo w słowo)

> yay! all done there, proceede next moves amigo

**Decyzja:** obydwa pozostałe RR zostały zgłoszone (poniżej): faza 2 i faza 3 są zamknięte, a faza 4 (frontend) rozpoczyna się od `0.4.x`. Pasza jest uruchomiona po v0.3.18 nie powiodło się przy edycji odpowiedzi: pasza nie edytuje już nic, co napisała (almanac: feed-edit-odmówił, drugi raz).

### RR1, done (issue # 79, word for word)

> understood, ruleset was reactivated then

**Decyzja:** sprawdzone przez API: reguła `master` jest aktywna, bez bajpasu, wymagająca polecenia ciągnięcia i sprawdzenia `verify`, oraz odmowa usunięcia i pchnięcia siłą. Ostatni element fazy 2 jest zaznaczony.

### RR2, done (issue # 80, word for word)

> all went well, no errors, without problems
>
> > console output of devlog inspect (f12):
> ```log
> save-my-chat: prototype loaded, reader github-copilot
> ```
>
> we can mark it as done

**Decyzja:** prototypy działają w prawdziwym Firefox: pozwolenie, kopia zachowana, prototyp załadowany na stronie czatu. Ostatni element fazy 3 jest zaznaczony.
