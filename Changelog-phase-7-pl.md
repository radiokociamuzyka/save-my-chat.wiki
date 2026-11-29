[Angielski](Changelog-phase-7) · **Polski**

*Przetłumaczone maszyną ze strony angielskiej, która jest tą, której można ufać. Wygenerowane z [docs/changelog/phase-7.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/changelog/phase-7.md); edytuj źródło, nie tę stronę.*

---

# Faza 7: czytelniki na stronach na żywo

Tylko dodatki. Słowa właściciela są trzymane w tajemnicy.

Faza 6, uwolnienie dla wszystkich (1.0.0), czeka na fazy 7-9 (Q16).

## 2026-11-28, Q16 odpowiedział (wydanie # 147, słowo w słowo)

> yea... **option `a`**
>
> as i understand you here `v1.0.0` will be after we will solve all that we have left in all our active phases of to be done, right? if yes than i understand it correctly

A w czacie: "Q16 odpowiedział, zadanie ponownie uruchomione, kontynuować"

**Decyzja:** a), a odczyt Setta jest poprawny: 1.0.0 przychodzi, gdy to, co zostało w fazach 7, 8 i 9 jest zrobione; faza 6 jest ostatnim. Tymczasem wersje następują po fazie pracy, 0.7.x teraz. Faza 7 otwiera się, mały krok na raz, każdy próbował przez bramkę debugowania, zanim zostanie zaznaczony.

## 2026-11-28, brama podłączona ponownie (czat, słowo w słowo)

> it awaits there to be connected with no errors (at least not visible ones) so i connect it for you. go ahead buddy, if you need anything from me Cleo then ask upfront. if no then don't hold your horses and begin the act

I uwaga Setta o tej samej godzinie (`docs/devlog/scrapnote-1795841207909.md`): bardzo długi czat nigdy nie jest w całości, a wiadomość jest znana po jej ID.

**Decyzja:** pierwsze kroki fazy 7, każdy wypróbowany przez bramę:

- brama łączy się ponownie sama po przedłużeniu reloads (Sett 's Connect został wykonany przed przeładowaniem, który przyniósł go, więc nie było widoczne na początku);
- ChatGPT odczytywane za pomocą kluczy jednostkowych, ukryte nagłówki pominięte: cztery z czterech, na żywo;
- lista załadowana z zakładką z przodu: świeża karta ChatGPT na liście tła 21, z przodu 47 w jednym uruchomieniu. Pierwsza próba powiedziała inaczej, a zmiana została wycofana, a następnie przywrócona: ta próba przebiegła zanim przeładowanie `task run` przyniosło zmianę;
- brama jest `scroll` i `progress`; `read` z `whole`;
- Lista Claude 'a bez `?artifact=` i "Zawiera artefakt";
- długi czat odczytywany w całości, podczas gdy przewija się w przeszłość, przez Sett 's check na górze, wiadomości znane przez ids strony (Sett' s scrapnote); sześć prób na długim czacie ChatGPT ukształtował go, ostatnie czytanie 500 wiadomości w 17 minut i nadal idzie. Widząc taką rozmowę do końca, szybciej, jest kolejnym krokiem.

## 2026-11-28, reszta czatów (czat, słowo w słowo)

> first keep rest of chats handled properly. now history of AI mode, handling deepseek and grok in both variants (x.com and grok.com)

**Decyzja:** prędkość długiego czatu czeka; inne webapps najpierw, każdy próbował przez bramę:

- **Historia trybu AI**: 215 wątki wymienione z przycisków jego wirtualnego panelu historii; wątek otwarty przez przycisk po zebraniu, zapisany pod adresem listy. Po drodze, adres odgadnięty z tytułu wątku rozpoczął nowe wyszukiwanie na koncie Setta, raz; żaden adres nie jest odgadnięty na takiej stronie od.
- **Listy** przejść w dół jeden ekran na raz od ich góry, każdy czat widział przechowywane (wirtualna lista pokazuje 10 z 215), kończąc przez czek Sett; ChatGPT 47 i Claude 's 12 nadal na liście.
- **DeepSeek**, **Grok Przewodniczący** (grok.com) oraz **Grok na X**: opcjonalne czytelniki, każda lista ze strony, która łączy czaty (pasek strony DeepSeek, `/history`, `/i/grok/history`), długie czaty odczytywane w całości za pomocą kluczy (komunikaty 26 i 20, gdzie czytane są wiadomości 5 i 7).

## 2026-11-28, po fazie 6: reszta listy

Sett 's order (word for word in `phase-6.md`): "after finish that phase continue further what we have to be done by list of chats we want to support"

**Decyzja:** webapps z `chats.yaml` jeszcze nie przeczytany, każdy spojrzał przez bramę:

- **Gemini**, napisane przed i przeczytanie prawa na żywo (48 wiadomości odczytywane w całości); jego lista teraz przez goły adres (`?hl=pl&pli=1` spadła) i otwarty czat nazwany z paska bocznego.
- **Google AI Studio** oraz **NotebookLM** (przeniesiona do `notebook.google.com`): opcjonalne czytniki, ich nagłówki i myśli zostały pominięte; zwroty AI Studio, narysowane tylko na ekranie, nauczyły zestaw do wypełnienia wiadomości przechowywanej przed jej zawartością.
- **Copilot (Microsoft), Perplexity, Mistral Le Chat, HuggingChat** oraz **Sett 's Gradio space** czekać: Sett jest z nich podpisany w `task run` Firefox (przestrzeń prosi o logowanie tulenie twarzy), więc nie można było zobaczyć czatu.
- Czytelnicy czytają na żywo `verified: true` w `chats.yaml`.

## 2026-11-28, signed-in four (czat, słowo w słowo)

> so let's bring these readers too. proceede please

> alright, besides gradio everywhere you can do what has to be done

**Decyzja:** Zapis; każdy odczyt na żywo przez bramę, opcjonalny czytnik każdy:

- **Microsoft Copilot**, teraz w `copilot.com` (`copilot.microsoft.com` zadeklarowane zbyt): jego pytania i odpowiedzi id test, ekran czytelnik "Powiedział:" / "Copilot powiedział:" pominięto.
- **Mistral Le Chat**: by authority role and message id, chats and "Vibe Work" (`/work/`); a code block 's language header leadout (18 messages read).
- **Perplexity**: jego rozmowy są sesjami (`/session/<id>`); pytanie jest bańką i ostatecznym tekstem odpowiedzi, kroki pozostawione. Jego długie wątki nie są jeszcze w całości odczytywane: wypełnia starsze bloki tylko na prawdziwym przewijaniu (things-to-check).
- **Przytulanie Rozmowa**: według rodzaju wiadomości i roli, brak panelu narzędzi odpowiedzi.
- Oświadczenie o ochronie prywatności, instrukcja obsługi i lista sklepów, które wymieniają je wszystkie; streszczenie AMO zmieniło się wraz z nim (Sett 's to copy in).
- Przestrzeń Gradio, Sett na razie musi odejść, czeka z Q15 a.


## 2026-11-28, połączenia przekazane na dzień (czat, słowo w słowo)

> so then you can continue without me. I'm today at job on remote job for old colaborator at his company. I took care so we can still talk by window in my pocket to your relm here as tunelling like casual ssh thingy. if anything you need there just ask, but from now you will keep on your side PR merges for new versions today and after every session of using browser try to keep the tabs reducing. anything else as usual but with limited interventions from me - Cleo, i trust that your hands are good hands... regardless the lack of physical hands at all... you know what i mean xd. goodluck and have a fun. please proceede now. thank you in advance

**Decyzja:** na dziś (2026-11-28) Cleo łączy żądania ciągnięcia `development` → `master` sam po przejściu kontroli, każde połączenie wydania; po każdej sesji w przeglądarce zakładki zostały zamknięte. Wszystko inne, jak wcześniej, Sett zapytał tylko w razie potrzeby.


## 2026-11-29, ślepaki przechowywane w oszczędzaniu (czat, słowo w słowo)

Sett poprosił Cleo o wgląd w ślepaki spotykane w czatach wielu usług; Cleo znalazł oszczędności pomijając każdą wiadomość bez tekstu, i zaproponował zachować je, i spojrzeć na dwa miejsca na długim czacie ChatGPT.

> Start from settling, then quick read of page. I'm still at work, so I can't look there on my own

**Decyzja:** wiadomość bez tekstu, która stoi tam, gdzie pytanie następuje po pytaniu (lub odpowiedź na pytanie) jest zachowana jako puste (`turns[].blank`: co strona tam trzymała), pokazana w przeglądarce i zapisana w Markdown; liczba ich się liczy. Potem dwa miejsce długi czat patrzę na żywo, ich struktura tylko.

## 2026-11-29, połączenia przekazane ponownie (czat, słowo w słowo)

> Sure Cleo, we remain in yesterday's mood of your autonomy. I'm just returning from work and after spend in freezing weather above half of a day on totally new profession like electricain on building sight I'm tired in bus, but later on I can check all things you made and  close workshop for resting until probably afternoon or even tomorrow. Do as many you can and after that merge PR on your own. Thank you very much

**Decyzja:** jak na 2026-11-28, Cleo idzie dalej z TODO i łączy żądanie ciągnięcia `development` → `master` sam po przejściu kontroli, połączenie wydania; zakładki otworzył po każdej sesji w przeglądarce.
