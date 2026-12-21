# Testni scenarij 1 – Povpraševanje za termin

**Avtor:** Aljaž Grajžl

**ID testa:** TS-01

## Namen

Preveriti pravilno delovanje obrazca za povpraševanje za termin, vnos podatkov, izbiro storitve in prikaz obvestila po oddaji obrazca.

## Predpogoji

- Računalnik s spletnim brskalnikom.
- Omogočen JavaScript.
- Odprta začetna stran AutoShine (index.html).
- Uporabnik ima na voljo spodaj navedene testne podatke.

## Koraki za izvedbo testa

1. V navigacijskem meniju kliknite Povpraševanje.
2. V polje Ime in priimek vnesite Marko Novak.
3. V polje E-pošta vnesite marko@example.com.
4. V polje Telefon vnesite 041123456.
5. V spustnem seznamu Storitev izberite Zunanje pranje.
6. V polju Želeni datum izberite 15. 1. 2027.
7. V polju Želena ura nastavite 10:00.
8. V polje Opombe vnesite Volkswagen Golf.
9. Kliknite gumb Pošlji povpraševanje.
10. Preverite prikazano obvestilo pod obrazcem.

## Pričakovani rezultat

Obrazec sprejme pravilno vnesene podatke in prikaže obvestilo:

> Obrazec je pravilno izpolnjen. Pošiljanje povpraševanja trenutno še ni omogočeno. Termin ni potrjen.

Stran se ne osveži. Povpraševanje se dejansko ne pošlje in termin ni potrjen, saj pošiljanje podatkov v trenutni različici aplikacije še ni omogočeno.
