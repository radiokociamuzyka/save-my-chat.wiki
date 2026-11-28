[Angielski](Proposals) · **Polski**

*Przetłumaczone maszyną ze strony angielskiej, która jest tą, której można ufać. Wygenerowane z [docs/devlog/PROPOSALS.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/devlog/PROPOSALS.md); edytuj źródło, nie tę stronę.*

---

# PROPOZYCJE: idee do debaty

Pomysły, które każdy może zaproponować, `## PP<n>. <title>`. The owner decides them in [ORDERS.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/devlog/ORDERS.md). Liczby są podawane raz i nigdy nie są ponownie używane.

PP1 - PP2 zostały zadecydowane (faza zmiennoprzecinkowa 1).

## PP3. WebMCP: narzędzia bramki debugowania dla agenta w przeglądarce

Sett (RR8) nazwany WebMCP obok klasycznego MCP. WebMCP to projekt społeczności W3C: strona oferuje narzędzia agentowi działającemu w przeglądarce przez `navigator.modelContext` (`registerTool`), zamiast agenta kierującego stroną klikając i wyświetlając zrzuty ekranu. Firefox nie ma go (2026-11-28); Chrome ma go za flagą, a rozszerzenie (MCP-B) wypełnia go gdzie indziej.

Narzędzia bramy to już tabela (`scripts/debug/tools.mjs`, te same nazwy w `src/debug/background.js`), więc WebMCP będzie jeszcze jedną drogą do: gdy `navigator.modelContext` istnieje, skrypt strony debug build rejestruje narzędzia strony (zarys, zapytanie, element, podświetlenie, punkt) na stronie jest w. Dwa ostrzeżenia: własne skrypty strony będą widzieć te narzędzia zbyt (żyją one w świecie strony, a nie rozszerzenia), a narzędzie oferowane tam czyta stronę dla jakiegokolwiek agenta przeglądarka działa.

*Proponowane:* przechowywane dla Firefox ma `navigator.modelContext`; do tego czasu klasyczny MCP bramy pokrywa potrzeby.

