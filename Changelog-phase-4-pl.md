[Angielski](Changelog-phase-4) · **Polski**

*Przetłumaczone maszyną ze strony angielskiej, która jest tą, której można ufać. Wygenerowane z [docs/changelog/phase-4.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/changelog/phase-4.md); edytuj źródło, nie tę stronę.*

---

# Faza 4: frontend

Tylko dodatki. Słowa właściciela są trzymane w tajemnicy.

## 2026-11-27, właściciel po v0.4.6 (czat, słowo w słowo)

> done. also i uploaded latest version to be verified: https://addons.mozilla.org/pl/firefox/addon/save-my-chat/ - v0.4.6 release awaits for being reviewed now

**Decyzja:** save-my-chat jest na addons.mozilla.org, wymienione, v0.4.6 czeka na recenzję: wcześniej niż zaplanowano ROADMAP (pierwsza lista miała być 1.0.0 w fazie 6), więc ROADMAP tak mówi. Dwie rzeczy następują. Z krokiem budowy Q12 każda wersja wysłana do AMO potrzebuje również swojego źródła, w jaki sposób go zbudować: każde wydanie załącza archiwum źródłowe, a README mówi, jak je zbudować (RR5 prosi Sett o dodanie go przy każdym wysyłaniu). `release.sh` znaki nie są wymienione, gdy ustawione są klawisze AMO; numer wersji istnieje raz na AMO, w każdym kanale, tak, że podpisanie pozostaje wyłączone, podczas gdy Sett wysyła ręcznie listy wersji.

### Q12 (wydanie # 91, słowo w słowo)

> - **option b: we want that `.vue` files and build rouitines with vite**

**Decyzja:** b). Składniki plików single-, zbudowane przez Vite. Strony rozszerzenia (popup, opcje) są wbudowane w `dist/extension/` z resztą `src/` skopiowanych tak jak jest; `web-ext` uruchamia i pakuje ten katalog i `task run` przebudowuje się na zmianie. Budowa nie jest miniona, więc recenzenci AMO pozostają blisko źródła. Bulma jest uzależniona od stron.

### Q13 (wydanie # 92, słowo w słowo)

> your `Lean` sounds like proper one, let's do it
>
> for now it will fits enought and if it will be needed in future to make displayer we can delegate that viewing mechanics to obsidian deeplinking url handling

**Decyzja:** jak wychylony: Astro buduje stronę publiczną na `github-pages` (strona projektu, popup i opcje wyświetlane z Firefox API zaciśnięte, przeglądarka zapisanych czatów nie potrzebuje rozszerzenia); instrukcja pozostaje na Read the Docs. Bogata przeglądarka później może przekazać zachowany czat do Obsidian przez jego `obsidian://` linki, odnotowane w Vision.

### Q14 (wydanie # 93, słowo w słowo)

> hmmmm...
>
> - **option a** - it sounds solid choice

**Decyzja:** a) Selen z Geckodriver napędza rozszerzenie w prawdziwym Firefox (tymczasowe add-on, jego strony pod adresem `moz-extension://`); Playwright testuje stronę Astro.

### RR4 (wydanie # 94, słowo w słowo)

> looks like it work
>
> before implementing vue i can see interface as-is. saved conversations are stored well. there is issue with accessing that "preferences" of it. 
>
> add that option to context menu of icon at toolbar of addons.

**Decyzja:** biblioteka pracuje w Firefox. Strona opcji jest trudna do osiągnięcia (`about:addons`, rozszerzenie, Preferencje): menu kontekstowe paska narzędzi otrzymuje "Biblioteka i ustawienia", otwieranie go przez `menus` API (pozwolenie własne, brak gospodarza, nic nie wysłane).

### RR5 (wydanie # 101, słowo w słowo)

> okidoki
>
> #### DONE
>
> awaits for approval from mozilla now

**Decyzja:** v0.4.14 jest przesyłany do AMO z archiwum źródłowego i czeka na recenzję Mozilli; Popup Vue jest uznawany za pracujący w Firefox.

## 2026-11-27, właściciel pyta o AMO w CI/CD (czat, słowo w słowo)

> done. check all around the repo and continue. also can we bring into CI/CD that procedures wit AMO? is there needed some kind of API token or ssh key? we need to automatize processes related with updates delivery in near future

**Decyzja:** tak. AMO podpisuje API potrzebuje klucza API i jego tajemnicy (emitent JWT i sekret, wykonane na stronie AMO "Zarządzanie API Keys"), bez klucza SSH. Po każdym wydaniu, zadanie `release.yml` (`scripts/release/amo.sh`) przekazuje wersję na podany kanał AMO: sam zip wydania GitHub, z archiwum źródłowego, i notatki wydania. To nie czeka na recenzję Mozilli, i podczas gdy tajemnice są rozpięte, to nic nie robi. Połączenie żądania ciągnięcia przez właściciela z `master` jest pytaniem o regułę 2 dla tego przesłania. Ustalanie sekretów to ruch właściciela: RR6. Po ich ustawieniu wersje nie są już przesyłane ręcznie (AMO przyjmuje numer wersji tylko raz).

## 2026-11-27, właściciel ustawia tajemnice AMO i przekazuje połączenia (czat, słowo w słowo)

> i added releasing environment for github actions with 2 secrets variables "AMO_JWT_SECRET" and "AMO_JWT_ISSUER". the `.env` file and example of it also has them in our local repo with github PAT for radiokociamuzyka wide access. if we are ready then let's add automatic publication upload when releasing so our work here will be solved by itself where we can handle things by automations. proceede all that you can without me, including PR creation and merging them into master until phase 4 is done or troubles requires my attention - feel free to work on your own for a while right now, i believe i can leave you making these decisions right now. let me know if you met any problem you want to ask about - i'm here for you Cleo. thanks in advance, good luck and have a fun!

**Decyzja:** `amo` zadanie `release.yml` działa w środowisku `releasing`, którego tajemnice odczytuje, i przekazuje każde wydanie na wymieniony kanał AMO (`scripts/release/amo.sh`); `release.sh` już nie znaki niewymienione. Wersje nie są już wpisywane ręcznie. Dopóki faza 4 nie zostanie zakończona, Cleo połączy żądania ciągnięcia również w `master`, każde połączenie zostanie uwolnione do GitHub i AMO; kłopoty idą do Sett. Zasada AGENTÓW 2 tak mówi. `.env.example` określa zmienne `.env` (które pozostają ignorowane).
