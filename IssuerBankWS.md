##IssuerBankWS

Web servis banke kupca ima zadatak da obradi i validira primljeni zahtev (primer zahteva se može videti na slici 1) za proveru i rezervaciju sredstava sa računa. 

![AuthRequest zahtev](http://i.imgur.com/zXPyB8G.png)

**Slika 1 - Primer zahteva za rezervaciju sredstava**

Osnovne provere koje se vrše u IssuerBankWS se svode na:
* Validaciju formata pristiglog zahteva
* Postojanje korisničkog naloga za koji se traži provera
* Proveru ispravnosti BIN-a
* Proveru ispravnosti kompletnog broja kartice
* Proveru važenja korisničkog naloga za koji se traži provera
* Proveru stanja korisničkog računa

S obzirom na pojednostavljenje arhitekture sistema realne banke, u svrhu potvrđivanja transakcije I rezervacije neophodne količine sredstava, web servis aplikacije koriste dve tabele, povezane vezom 1 ka n, kao što je prikazano na slici 2. Osnovna ideja je da jedna banka može imati više različitih identifikacionih brojeva (BIN) na osnovu kojih se korisniku kreira kartica u formatu na slici 3.

![Model podataka](http://i.imgur.com/sR1SnBM.png)

**Slika 2 - ključni deo modela podataka**


![CCN](http://i.imgur.com/7XJaeFq.jpg)

**Slika 3 - format broja kartice**