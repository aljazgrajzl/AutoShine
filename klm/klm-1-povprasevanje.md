# KLM ocena – Povpraševanje za termin

**Avtor:** Aljaž Grajžl

**ID testa:** TS-01

## Operatorji KLM

- K – pritisk tipke: 0,28 s
- P – premik miške na cilj: 1,1 s
- B – pritisk ali spust gumba miške: 0,1 s
- H – premik roke med miško in tipkovnico: 0,4 s
- M – miselna priprava: 1,35 s
- R – izmerjeni odziv sistema

## Ocena izvedbe testnega scenarija

| Korak | Operatorji | Čas (s) |
|---|---|---:|
| 1. Klik na Povpraševanje | M + P + 2B + R | 2,675 |
| 2. Vnos imena in priimka | M + P + 2B + H + 11K | 6,13 |
| 3. Vnos e-pošte | M + H + P + 2B + H + 17K | 8,21 |
| 4. Vnos telefona | M + H + P + 2B + H + 9K | 5,97 |
| 5. Izbira storitve | M + H + 2P + 4B | 4,35 |
| 6. Vnos datuma | M + P + 2B + H + 8K | 5,29 |
| 7. Vnos ure | M + H + P + 2B + H + 4K | 4,57 |
| 8. Vnos opomb | M + H + P + 2B + H + 15K | 7,65 |
| 9. Klik na Pošlji povpraševanje | M + H + P + 2B + R | 3,065 |
| 10. Preverjanje obvestila | M | 1,35 |

## Skupni predvideni čas

49,260 s

## Meritev odziva sistema

Meritve so bile izvedene 21. 12. 2026 v brskalniku Safari na lokalno odprti spletni strani.

- Nalaganje strani: 0,025 s.
- Prva meritev odziva obrazca: 0,015 s.
- Druga meritev odziva obrazca: 0,015 s.
- Tretja meritev odziva obrazca: 0,015 s.
- Povprečni odziv obrazca: 0,015 s.
- Skupni odzivni čas sistema: 0,040 s.

Za merjenje nalaganja strani je bil uporabljen Navigation Timing API, za približno merjenje odziva obrazca pa performance.now() in requestAnimationFrame().

## Predpostavke

Uporabnik pozna testne podatke, uporablja miško oziroma sledilno ploščico in tipkovnico ter ne dela napak. Število pritiskov tipk je ocenjeno glede na vnesene znake. Dodatne tipke za velike črke, posebne znake in premikanje med deli datuma niso vključene.

## Komentar

Največ časa zahteva vnos e-poštnega naslova, saj vsebuje največ znakov. Odziv sistema je zelo hiter in predstavlja majhen delež skupnega časa.

Predlagana izboljšava je podpora samodejnemu izpolnjevanju kontaktnih podatkov z atributi autocomplete, kar bi zmanjšalo število pritiskov tipk in skrajšalo čas izpolnjevanja obrazca.
