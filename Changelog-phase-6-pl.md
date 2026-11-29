[Angielski](Changelog-phase-6) · **Polski**

*Przetłumaczone maszyną ze strony angielskiej, która jest tą, której można ufać. Wygenerowane z [docs/changelog/phase-6.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/changelog/phase-6.md); edytuj źródło, nie tę stronę.*

---

# Faza 6: zwolnienie

Tylko dodatki. Słowa właściciela są trzymane w tajemnicy.

Wydanie dla wszystkich, 1.0.0, następuje po fazach 7-9 (Q16). Prace tej fazy - ikony, media, oświadczenia, lista sklepów - są wykonywane przed nią (Sett, 2026-11-28).

## 2026-11-28, media i oświadczenia (wydanie # 7, słowo w słowo)

> as for files like images and such:
>
> - here is header of website and socialmedia banner: `https://huggingface.co/buckets/Sarverott/mediacontainer/resolve/save-my-chat_banner.png`
> - here is image for logo of addon and favicon for readthedocs: `https://huggingface.co/buckets/Sarverott/mediacontainer/resolve/save-my-chat_logo.png`
> - here is image for poster: `https://huggingface.co/buckets/Sarverott/mediacontainer/resolve/save-my-chat_poster.png`
>
> and all of them are listed with variations in `resources/media/.index.json`. files can be copied but all beside `.index.json` and `README.md` inside media dir shall be gitignored by gitignore file inside (so exclude also that gitignore by gitignore entry)
>
> all of files are higher quality than needed so you can manipulate sizing and such stuff to be done with `ffmpeg` tool. privacy statement should be place like other statements inside `docs/statements/` to be later on refered by website directly by raw read of repo file content of master branch.
>
> all resized and reshaped once files should be also placed there to be reused in future to skip repetitive operations. 
>
> https://huggingface.co/buckets/Sarverott/mediacontainer

A w czacie: "w sprawach zrobiłem komentarz do fazy 6. Przeczytaj go i dbać o zamknięcie tych tematów tam. Po zakończeniu tej fazy kontynuować to, co musimy zrobić przez listę rozmów, które chcemy poprzeć. Kontynuuj"

**Decyzja:** na piśmie:

- `task media` (`scripts/media.mjs`) pobiera pliki `resources/media/.index.json` z wiadra, gdy brakuje, rozmiar je ffmpeg raz do `resources/media/derived/`, i umieszcza małe; `resources/media/.gitignore` utrzymuje wszystkie oprócz `.index.json`, `README.md` i sam z git.
- Logo jest ikoną add-on (16 do 128 px, przycisk paska narzędzi też) oraz favicon i logo Read the Docs i witryny; nagłówek strony i karta wspólnego łącza (1200 x 630); rozmiar plakatu dla listy.
- Małe kopie, z których korzystają budowle, są popełniane tam, gdzie je budują (`src/icons/`, `docs/assets/`, `site/public/`): wydanie, CI i recenzenci AMO budują ze źródła, a następnie nie potrzebują ani wiadro, ani ffmpeg.
- `docs/statements/privacy.md`, oświadczenie o ochronie prywatności, i `listing.md`, wykaz sklepów; strona o ochronie prywatności strony przeczyta oświadczenie surowe z `master` po otwarciu, jedyną rzeczą, którą miejsce ładuje z innego miejsca; Przeczytaj Docs pokazuje oba.
- Wypełnianie listy AMO jest Sett (RR10).

### RR10 (wydanie # 160, słowo w słowo)

> done, but while releasing error stops some things for unknown reason - please investigate it

I w czacie: "to trafia błąd, RR10 ma komentarz"

**Decyzja:** Lista AMO jest wypełniona. Błąd był wydaniem v0.7.38 (PR # 161): jego znacznik, spakowane rozszerzenie i połączenie z powrotem poszło dobrze, ale AMO odmówił wysłania - "Zapytanie zostało zaciśnięte. Oczekiwany dostępny w 5491 sekund". - po wielu wydaniach dnia. Niepowodzenie zadania nie powiodło się, a strona, wiki i pasza, które działają tylko po wydaniu, które poszło dobrze, zostały pominięte: strona nie uzyskała strony Prywatności i baner. `amo.sh` teraz mówi duszne wysłanie w podsumowaniu przebiegu i kończy się dobrze (następne wydanie przenosi swoje zmiany do AMO, lub zadanie jest uruchamiane ponownie, gdy AMO pozwala); wszelkie inne odmowy nadal nie. Almanac: amo-totled.

