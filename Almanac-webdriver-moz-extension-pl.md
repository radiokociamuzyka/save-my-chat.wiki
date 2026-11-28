[Angielski](Almanac-webdriver-moz-extension) · **Polski**

*Przetłumaczone przez maszynę ze strony angielskiej, która jest tym, któremu można zaufać. Wygenerowane z [docs/almanac/cataclistics/webdriver-moz-extension.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/cataclistics/webdriver-moz-extension.md); edytuj źródło, nie tę stronę.*

---

# WebDriver nie może otworzyć własnych stron rozszerzenia

- **Poznałem:** 2026-11-27, faza 4, pierwsze testy w prawdziwym Firefox (Q14).
- **Temat:** [badanie](Almanac-topic-testing-pl)

## Co się stało

Selenium testuje obciążenie `dist/extension/` jako tymczasowe add-on, ustawia swój wewnętrzny adres z preferencjami `extensions.webextensions.uuids` i otwiera `moz-extension://<uuid>/options/options.html`. Każdy adres `driver.get()` nie powiódł się: `UnsupportedOperationError: Navigation to "moz-extension://…" is not allowed in this context`. Firefox utrzymuje nawigację WebDriver do zawartości internetowej; strona rozszerzenia nie jest tym. Pytanie Firefox o chrom kontekstu nie powiodło się: `Argument --remote-allow-system-access can't be set via capabilities`.

Dwie rzeczy Firefox snap (Ubuntu) dodaje: geckodriver odmawia owijania `/usr/bin/firefox` ("binarny nie jest wykonywalny Firefox"), a przeglądarka nie widzi systemu `/tmp`, więc plik do wysłania musi leżeć gdzieś, gdzie może przeczytać.

## Roztwór

sam geckodriver jest uruchamiany z `--allow-system-access` (`ServiceBuilder().addArguments(...)`, nie możliwości przeglądarki). Sesja przełącza się do chromowego kontekstu, w którym okno Firefox otwiera stronę z `openTrustedLinkIn(url, "current")` i wraca do kontekstu treści, aby ją uruchomić (`tests/firefox/firefox.js`, `open()`). Dwustronny snap to `/snap/firefox/current/usr/lib/firefox/firefox`, znaleziony kiedy istnieje; pliki do testów przechodzą do `dist/`.

## Rozpoznaj to jeszcze raz

Test WebDriver, który może dotrzeć do stron `about:` lub `moz-extension:` tylko poprzez kliknięcie na własny interfejs przeglądarki; "niedozwolone w tym kontekście".
