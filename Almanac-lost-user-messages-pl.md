[Angielski](Almanac-lost-user-messages) · **Polski**

*Przetłumaczone maszyną ze strony angielskiej, która jest tą, której można ufać. Wygenerowane z [docs/almanac/cataclistics/lost-user-messages.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/cataclistics/lost-user-messages.md); edytuj źródło, nie tę stronę.*

---

# Tryb AI zapisany bez wiadomości użytkownika

- **Poznany:** 2026-11-26, Sett testing v0.0.1 on real AI Mode conversations.
- **Temat:** [readers](Almanac-topic-readers-pl)

## Co się stało

Pierwszy czytnik trybu AI został napisany bez strony na żywo. Domyślił się struktury bloków wymiany z nagłówkiem pytania i odpowiedzią, i wrócił do głównej kolumny jako jedna odpowiedź. AI Mode nie ma takiej struktury, więc pytania nigdy nie zostały znalezione, a zapisane pliki zawierały tylko odpowiedzi. Nic takiego nie było powiedziane: akta wyglądały na kompletne.

Sett 's own devtools snippet, written before the extension, found the messages by Google' s class names (`.ilZyRc`, `.L4dlbc` for the user, `.CKgc1d` for the agent) in one `querySelectorAll`, and still missed some user messages: Google zmienia nazwy tych wygenerowanych klas z jego budowania, a jedna rozmowa może nosić więcej niż jedną nazwę dla tej samej roli.

## Roztwór

- Selektory **zestawy kandydatów** na rolę, najnowszy pierwszy, z przekroczeniami użytkownika z `storage.local` z przodu (`src/core/kit.js`, `effective`, `selector`).
- Turny są zbierane **w porządku strony we wszystkich rolach** natychmiast (`turnsBy`), tak jak to zrobił zagnieżdżony zakręty innej roli są rozdzielone, duplikaty pomijane.
- Pierwsze pytanie brzmi: **pobrane z adresu** (`q=`) gdy żaden z użytkowników nie otwiera rozmowy, oznaczony `from: "address"`.
- A **ostrzeżenie** w wyskakiwaniu, gdy pytania i odpowiedzi nie łączą się w pary (`suspicions`), więc przestarzały selektor jest natychmiast zauważany.

## Rozpoznaj to jeszcze raz

"N odpowiada, ale M pyta". Otworzyć inspektora strony na brakującej wiadomości, wziąć jego klasę, i umieścić go przed zestawem czytelnika (`docs/guides/readers.md`, "Naprawianie czytelnika bez wydania"); następnie dodać go do samego czytelnika w commit.

Czytelnik nigdy nie jest zaufany, dopóki nie zostanie sprawdzony na stronie na żywo.
