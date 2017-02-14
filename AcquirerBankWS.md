##AcquirerBankWS

Web servis banke prodavca ima ulogu inicijatora komunikacije u lancu back-end web servisa. Osnovni zadatak je prosleđivanje i validacija primljenog zahteva (primer zahteva se može videti na slici 1).

![Primer zahteva](http://i.imgur.com/zXPyB8G.png)

**Slika 1 - Primer zahteva**

Primljeni zahtev, pored validacije formata polja, prolazi proveru broja kartice upotrebom Luhn-ovog algoritma prikazanog na slici 2, nakon čega se prosleđuje servisu centra za platne kartice.

![Luhn](http://i.imgur.com/DYkQmFN.png)
**Slika 2 - Luhnov algoritam**