[Angielski](Almanac-feed-edit-refused) · **Polski**

*Przetłumaczone przez maszynę ze strony angielskiej, która jest tym, któremu można zaufać. Wygenerowane z [docs/almanac/cataclistics/feed-edit-refused.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/cataclistics/feed-edit-refused.md); edytuj źródło, nie tę stronę.*

---

# Pasza odmówiła edycji własnej notatki

- **Poznałem:** 2026-11-27, `feed.yml` po v0.2.13.
- **Temat:** [przepływ](Almanac-topic-flow-pl)

## Co się stało

Drugi bieg stworzył nowe notatki, a następnie próbował zaktualizować notatkę "Faza 2 rozpoczął", którego ciało trzymało liczenie zaznaczonych kroków i tak zmienił się z każdym wydaniu. GitHub odpowiedział `Resource not accessible by integration` na znak przepływu pracy, a bieg zatrzymał się tam, z notatki wydania i dwie sprawy almanac jeszcze przyjść.

Wrócił po v0.3.18, w Q & A: przypadek `linter-userscripts-register` dostał linię w swoim rozwiązaniu, a edycja jego komentarza odpowiedzi została odrzucona w ten sam sposób. Pierwsze rozwiązanie utrzymywało edycję dla Pomysły i Q & A; żadna edycja przez token workflow nigdy nie przeszła.

## Roztwór

Nic nie jest edytowane. Notatka w ogłoszeniach jest wiadomością o jej momencie, napisaną raz, z niczym, co zmienia się w czasie. Dyskusja, która następuje po źródle (Pomysły, Q & A), którego źródło zmienione dostaje jeden komentarz mówiący to, co mówi teraz; zmienione rozwiązanie jest nowym komentarzem odpowiedzi, oznaczone jako odpowiedź, stare lewo. Każdy znajduje się ponownie w tekście, więc jest on napisany raz. Odmowa jednego stanowiska jest zgłaszana na końcu zamiast wstrzymania biegu.

## Rozpoznaj to jeszcze raz

`Resource not accessible by integration` na mutacji `update...` z tokerem workflow, podczas gdy `create...` przechodzi; pasza lub zmiennokształtny post, który jest przepisywany na każdym biegu; praca wsadowa, która umiera przy pierwszej odmowie, a reszta pozostaje niewykonana.
