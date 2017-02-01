## A10 Nevalidirani redirect-i i forward-i

## A9 Nesigurne komponente

Node security project (nsp) se koristi radi provere da li među kopmonentama koje se instaliraju posredstvom npm-a postoje nesigurne komponente.

## A8 Cross-Site Request Forgery

Zbog nepostojanja registrovanih korisnika, ovaj deo nije veoma značajan.

## A7 Kontrola pristupa

## A6 Zaštita osetljivih podataka

Za zaštitu osetljivih podataka se koristi enkripcija i dekripcija. Osetljivi podaci se enkriptuju pre slanja u bazu, i dekriptuju ukoliko ih je neophodno prikazati.

## A5 Loša konfiguracija (Security misconfiguration)

U skladu sa preporukama sa sajta http://nodegoat.herokuapp.com/tutorial/a5, koristimo najskoriju stabilnu verziju node-a i express-a, ne pokrećemo aplikaciju sa root privilegijama, menjali smo https header-e, između ostalog i preko helmet middleware-a. Helmet se preuzima preko npm-a i pomaže u obezbeđenju express aplikacija tako što setuje određene http header-e. Na ovaj način smo onemogućili da se sajt otvara u okviru frame-a ili iframe-a (zaštita od clickjacking-a), onemogućili cache, zahtevali da se komunikacija odvija isključivo preko https-a, naterali browser da koristimo samo Content-Type koji je podešen u header-u odgovora, umesto da ga nagađa ili snifuje.

## A4 Nesigurne direktne reference ka objektima

## A3 XSS

Za zaštitu od XSS-a je korišćen modul xss za node (https://www.npmjs.com/package/xss). Ovaj modul sanitizuje podatke pre prosleđivanja u bazu. 

## A2 Broken Authentication and Session Management

Zbog nepostojanja registrovanih korisnika, ovaj deo nije veoma značajan.

## A1 Injekcije

Za sprečavanje JavaScript injekcije na serverskoj strani, u skladu sa preporukama, izbegavali smo eval(), setTimeout(), setInterval(), Function() za obradu korisničkog unosa i koristili smo strict mode. Od NoSQL injekcija nas (ja mislim !!!) dovoljno štiti mongoose koji proverava da li uneti podaci odgovaraju predviđenim tipovima. `$where`, `db.eval`, `mapReduce`, `group` se smatraju nebezbednim funkcijama i mi ih ne koristimo.