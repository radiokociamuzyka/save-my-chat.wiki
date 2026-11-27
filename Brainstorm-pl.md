[Angielski](Brainstorm) · **Polski**

*Przetłumaczone maszyną ze strony angielskiej, która jest tą, której można ufać. Wygenerowane z [docs/devlog/BRAINSTORM.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/devlog/BRAINSTORM.md); edytuj źródło, nie tę stronę.*

---

# BRAINSTORM: pytania otwarte

Pytania do właściciela, `## Q<n>. <title>`, każdy z *Lean:* (co agent wybrałby). Odpowiedź w [ORDERS.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/devlog/ORDERS.md) (lub w czacie); odpowiedzi na pytania przenieść słowo słowo do `docs/changelog/phase-<n>.md` z ich **Decyzja:**.

Q1 - Q6 otrzymano odpowiedź (faza zmiennych 0), Q7 - Q11 (faza zmiennych 1). Q12 - Q14 (zmiana fazy 4).

## Q15. Webapps pod adresem użytkownika: Open WebUI, przestrzeń Gradio

Sett 's drafts name Open WebUI and a Gradio space on Huging Face (RR7). Obie te opcje różnią się od wszystkich dotychczasowych webapp: Open WebUI działa tam, gdzie zainstalował go użytkownik (`http://localhost:3000`, serwer domowy, domena firmy), a aplikacja Gradio działa w ramach własnej przestrzeni, `https://<owner>-<space>.hf.space`. Więc `chats.yaml` nie może zadeklarować swoich gospodarzy, a manifest nie może ich wymienić.

- **a)** Użytkownik wpisuje adres w zakładce Czytelnicy. manifest deklaruje `https://*/*` i `http://*/*` wśród swoich opcjonalnych uprawnień hosta i prosi tylko o wpisany. Czytnik to domyślny plik jak pozostałe. Recenzenci AMO mogą przyjrzeć się bliżej tak szerokiemu zezwoleniu fakultatywnemu, chociaż tylko host wpisany jest kiedykolwiek przyznany.
- **b)** Żaden czytelnik nie wysłał. Użytkownik tworzy prototyp (faza 3) z szablonu dla każdego, pod własnym adresem. Pozwolenie na używanie skrywa je, a jawne nic nie zyskuje.
- **c)** Gradio tylko na `*.hf.space` (stały wzór, opcjonalny) i Open WebUI jako b).

*Lean:* a). Jednym ze sposobów dla obu, ten sam Pozwolić ChatGPT, a czytelnik pozostaje nasz naprawić. b) stawia utrzymanie czytelnika na każdego użytkownika.

