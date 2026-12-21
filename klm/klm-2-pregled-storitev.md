# KLM ocena – Pregled storitev in cenika

**Avtor:** David Lazić

**ID testa:** TS-02

**Testni scenarij:** [Pregled storitev](../testni-scenariji/scenarij-2-pregled-storitev.md)

## Tabela KLM

| Korak | Operatorji | Čas (s) |
| --- | --- | ---: |
| 1. Klik na Storitve in cenik | M + P + 2B + R | 2,7375 |
| 2. Preverjanje naslova strani | M | 1,35 |
| 3. Pregled zunanjega pranja | M | 1,35 |
| 4. Pregled čiščenja notranjosti | M | 1,35 |
| 5. Pregled globinskega čiščenja | M | 1,35 |
| 6. Pregled celovite nege | M | 1,35 |
| 7. Preverjanje obvestila o cenah | M | 1,35 |
| 8. Klik na Nazaj na domov | M + P + 2B + R | 2,727 |

## Meritev odzivnega časa

Meritev je bila izvedena v brskalniku Google Chrome
v lokalnem okolju z ukazom:

`performance.getEntriesByType('navigation')[0].duration`

- Nalaganje strani storitve.html: 87,5 ms (0,0875 s).
- Nalaganje strani index.html ob vrnitvi: 77 ms (0,077 s).

Čas nalaganja strani je uporabljen kot približek
odzivnega časa sistema (R).

## Skupni predvideni čas

- M: 8 x 1,35 = 10,80 s
- P: 2 x 1,10 = 2,20 s
- B: 4 x 0,10 = 0,40 s
- R: 0,0875 + 0,077 = 0,1645 s

**Skupaj: 13,5645 s oziroma približno 13,56 s.**

## Predpostavke

Uporabnik ima miško že v roki, domača stran je odprta
in celoten cenik je viden brez pomikanja.
Branje in preverjanje vsebine je približno ocenjeno
z eno miselno operacijo M na posamezen korak.

## Komentar in predlog izboljšave

Največ časa skupaj vzame pregledovanje storitev,
opisov in cen ter preverjanje informacij.

Predlog izboljšave je izmenično obarvanje vrstic
v tabeli, kar bi olajšalo sledenje posameznim
storitvam in njihovim cenam.
