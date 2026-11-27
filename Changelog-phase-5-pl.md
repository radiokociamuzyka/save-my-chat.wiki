[Angielski](Changelog-phase-5) · **Polski**

*Przetłumaczone przez maszynę ze strony angielskiej, która jest tym, któremu można zaufać. Wygenerowane z [docs/changelog/phase-5.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/changelog/phase-5.md); edytuj źródło, nie tę stronę.*

---

# Faza 5: więcej webapp

Tylko dodatki. Słowa właściciela są trzymane w tajemnicy.

## 2026-11-27, właściciel otwiera fazę 5 (czat, słowo w słowo)

> great work there! testing shows nothing to be adnoted for me i think at this point. according to decisions there you had situation when two diffrent licenses met and had to check if there is no problem with their compatibility - add as scenario in almanac, explain case and conclusions there. all of that you can make in phase 5 that will bring us more steps upnext related to diffrent chats, upgrade of interfacing, more integrations related with listing of available chats and gathering them all one by one (because sometimes i want just to perform standard backup) and more things like for example packing it all into zip file we had gather. are we ready? if yes then proceede your duties my friend

**Decyzja:** fazę 4 przyjmuje się jako testowaną w środowisku naturalnym, bez niczego do naprawienia. Faza 5 rozwija się poza nowymi czytelnikami:

- licencje spełnione w fazie 4 (ZenFS, LGPL- 3.0, wbudowane w rozszerzenie MPL- 2.0) stają się przypadkiem almanackim, z tym, o co prosi każda licencja i w jaki sposób to rozszerzenie się spełnia;
- biblioteka zapakowana do jednego `.zip`, kopii zapasowej każdego zapisanego czatu, jako Markdown i JSON w folderach pobierania;
- rozmowy listy webapp (jej pasek boczny) znalezione przez czytelnika i zebrane jeden po drugim do biblioteki za kliknięciem użytkownika: każdy otwarty w tle karty tej webapp, przeczytany, zamknięty. Nic nie jest wysyłane nigdzie poza wpisami własnych stron webapp, jak wtedy, gdy użytkownik je otwiera, jeden po drugim; następnie zip;
- czytelników czatów `planned`, każdy host opcjonalne pozwolenie przyznane z zakładki Czytelników;
- wyskakiwanie i opcje związane z tymi działaniami.

Połączenie z `master` jest ponownie wymagane (przełączanie zakończyło się fazą 4).
