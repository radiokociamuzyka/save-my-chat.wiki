[Angielski](Vision) · **Polski**

*Przetłumaczone maszyną ze strony angielskiej, która jest tą, której można ufać. Wygenerowane z [docs/devlog/VISION.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/devlog/VISION.md); edytuj źródło, nie tę stronę.*

---

# WIZJA

## Dlaczego istnieje

Rozmowy z AI czat webapps trzymać prawdziwa praca: odpowiedzi, kod, rozumowanie, które zajęło czas, aby osiągnąć. Żyją wewnątrz każdej usługi, we własnym układzie, za własnym kontem, i mogą zniknąć z przeprojektowaniem, oczyszczoną historię lub zamknięte konto. save-my-chat pobiera rozmowę ze strony, z której użytkownik ma otwarte i utrzymuje ją na dysku użytkownika, w jednym formacie, który czyta taką samą usługę, z której pochodzi.

## Zasady

1. **Tylko maszyna użytkownika.** Rozszerzenie odczytuje otwartą stronę i pisze plik. Nie ma serwera, konta, telemetrii, niczego nie wysłano.
2. **Jeden czytnik na webapp, mały i zamienny.** Webapps często zmieniają swoją markę. Czytnik to jeden krótki plik, który użytkownik może odczytać, skopiować i naprawić bez oczekiwania na wydanie.
3. **Domyślne i prototypy.** Statki rozszerzone testowały domyślne czytniki. Użytkownik może skopiować każdy z nich do własnego prototypu, zmienić go i uruchomić go zamiast, lub napisać czytnik dla webapp rozszerzenia nie wie jeszcze.
4. **Jeden jednolity format.** Markdown dla ludzi, JSON dla narzędzi, zarówno prowadzenie tej samej rozmowy: źródło, tytuł, czas, i obraca się z ich ról.
5. **Kod AMO potrafi czytać.** Brak zdalnego kodu, brak `eval`; prototypy użytkownika przechodzą przez własny Firefox `userScripts` API. Strony są zbudowane z plików Vue przez Vite (Q12), a każda wersja idzie do AMO ze swoim źródłem i jak go zbudować; skrypty treści i tło pozostają proste JavaScript, działać jak napisane.

## Pomysł każdej fazy

- **Faza 0, szkielet.** BOS anatomia, devlog, kontrakt czytelnika, ujednolicony format z Markdown i JSON, dwóch projektów czytelników, kontrole; następnie pełny zestaw gałęzi i husky haki automatyzacji standardowego przepływu.
- **Faza 1, pierwsi czytelnicy na serio.** Turndown konwertuje wiadomości, tak jak w dowodzie pracy Setta; selektorzy są zbiorami kandydatów, ponieważ generowane przez webapp nazwy klas zmieniają się wraz z każdym z jego budowania; Snippety Setta trzymane w `src/readers/drafted-snippets/` i montowane w czytelnikach.
- **Faza 2, integracja GitHub.** Devlog pokazany na GitHub: każdy `Q<n>` i `PP<n>` problem, kamienie milowe i etapy z planu działania, tablica projektu; dyskusje na ogłoszenia i dla almanac Q & A o znanych przypadkach i rozwiązań; przepływy pracy dla standardowego przepływu.
- **Faza 3, prototypy.** Strona opcji kopiuje domyślny czytnik do edytora; prototyp użytkownika jest przechowywany lokalnie i uruchamiany przez `userScripts` API zamiast domyślnego pochodził z.
- **Faza 4, frontend.** Astro, Vue i Bulma dla strony ustawień, podręczniki i widz zapisanych rozmów; Testy Playwrighta w prawdziwym Firefox. A build step comes with it, if needed (Q6). Zapisane czaty stają się biblioteką (PP1): indeksem tego, co zostało zapisane, i odkrywcą przechowywanych plików na ZenFS z gitem w nim (izomorfic-git, Q8) i przyciskiem, który tworzy czat gist (Octokit, Q9). Zbogatsza przeglądarka może później przekazać zachowany czat do Obsidian poprzez swoje linki `obsidian://` (Q13).
- **Faza 5, więcej webapp.** Nowe domyślne czytniki (PP2), każdy z utrwaleniem, zadeklarowane jako pierwsze w `resources/data/chats.yaml` z domenami i adresami konwersacyjnymi (Q10). I kopia zapasowa: rozmowy listy webapp, zebrane jeden po drugim w bibliotece przy kliknięciu użytkownika, a cała biblioteka zapakowana w jedną `.zip` (Sett, 2026-11-27).
- **Faza 7, czytelników na stronach na żywo.** Każdy czytelnik oglądał i próbował przez bramkę debugowania na żywo webapp, w małych krokach: listy i długie rozmowy załadowane podczas wyświetlania strony, wirtualizowane rozmowy zebrane podczas przewijania, aż strona nie może iść dalej.
- **Faza 8, artefakty.** Co za rozmowa - obrazy, pliki, dokumenty - zapisane obok niego i połączone w nim, gdzie się urodził.
- **Faza 9, więcej webapp.** Inni planowani czytelnicy, samohostowani (Q15), WebMCP, kiedy Firefox go ma.
- **Faza 6, zwolnić.** Ikony, lista sklepów, oświadczenie prywatności; wymienione na AMO, pierwszy podpis z nim (do tego czasu tymczasowe add-on).

## Przewidywane scenariusze

Co może nadejść i co się wtedy stanie.

- **Recenzenci AMO odmawiają dostępu poza listą dostawców czatu AI** (Q15, Sett 2026-11-28). Opcjonalne `https://*/*` i `http://*/*`, wymagane tylko pod adresem typów użytkowników, nosić czytniki samohostrowanych webapps (Open WebUI, przestrzeń Gradio). Jeśli recenzja mówi im "nie", Q15 zostaje ponownie otwarty z tą recenzją: b) prototypy z szablonu, c) stałe `*.hf.space`, lub w inny sposób.
