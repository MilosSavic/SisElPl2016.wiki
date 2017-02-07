## A10 Nevalidirani _redirects and forwards_

U ovim aplikacijama se ne koristi korisnički input za redirekciju, tj. sve url-ove za redirekciju formira sama aplikacija, tako da nismo u opasnosti od ovakvih napada.

## A9 Nesigurne komponente

Node security platform (nsp, https://github.com/nodesecurity/nsp) se koristi za otkrivanje nesigurnih komponenti u node aplikacijama. Ovaj alat se instalira preko npm-a i zatim se može pokrenuti iz komandne linije. Potrebno je izvršiti komandu `nsp check` i posle toga će biti prikazane komponente u aplikaciji za koje je poznato da su ranjive. Lista ranjivih komponenti se nalazi [ovde](https://nodesecurity.io/advisories/).

U Merchant aplikaciji je na ovaj način otkriveno da nools koristi [nesigurnu verziju uglify-a](https://nodesecurity.io/advisories/48).

## A8 Cross-Site Request Forgery

Zbog nepostojanja registrovanih korisnika, ovaj deo nije veoma značajan.

## A7 Kontrola pristupa

Naša aplikacija nema različite kategorije korisnika, niti bilo kakvu registraciju i logovanje tako da je nemoguće vršiti klasičnu kontrolu pristupa.

## A6 Zaštita osetljivih podataka

Za zaštitu osetljivih podataka (kao što je npr. JMBG) se koristi enkripcija i dekripcija. Za enkripciju i dekripciju se koristi crypto modul za node. (https://nodejs.org/api/crypto.html)
Osetljivi podaci se enkriptuju pre slanja u bazu, i dekriptuju ukoliko ih je neophodno prikazati. Algoritam korišćen za enkripciju je AES256.  

Takođe, sve aplikacije (uključujući i IssuerBank, AcquirerBank, PCC) koriste HTTPS za bezbednu komunikaciju.

## A5 Loša konfiguracija (Security misconfiguration)

U skladu sa preporukama sa sajta http://nodegoat.herokuapp.com/tutorial/a5, koristimo najskoriju stabilnu verziju node-a i express-a, ne pokrećemo aplikaciju sa root privilegijama, menjali smo https header-e, između ostalog i preko helmet middleware-a. 

[Helmet](https://www.npmjs.com/package/helmet) se preuzima preko npm-a i pomaže u obezbeđenju express aplikacija tako što setuje određene http header-e. Na ovaj način smo onemogućili da se sajt otvara u okviru frame-a ili iframe-a (zaštita od clickjacking-a), onemogućili cache, zahtevali da se komunikacija odvija isključivo preko https-a, naterali browser da koristi samo Content-Type koji je podešen u header-u odgovora, umesto da ga nagađa ili snifuje.

## A4 Nesigurne direktne reference ka objektima

Ovaj problem se mogao javiti prilikom prebacivanja sa merchant na payment aplikaciju, jer se tada generiše link koji sadrži ID transakcije i nasumično generisani string. Međutim, u našoj aplikaciji ne bi došlo do ugrožavanja podataka u slučaju da neko pogodi ID transakcije i nasumično generisani string jer sa tim podacima nije moguće pristupiti ličnim podacima korisnika osiguranja, već samo formi za plaćanje. Naime, prilikom dolaska na Acquirer Web App se samo proverava validnost linka slanjem zahteva na interni servis. Kao odgovor se dobija podatak o tome da li je link validan, i još par podataka sa kojima napadač teško može da uradi bilo šta opasno (Merchant Order ID, osnova error url-a). Takođe, URL se invalidira posle 15 minuta.

Još jedan potencijalno problematičan segment je redirekcija na success/error/failed url. Prilikom redirekcija smo formirali url-ove u kojima se nalazio i Merchant Order Id kako bismo znali kome da pošaljemo mejl. U ovom slučaju, najgore što bi se moglo desiti je da neko dobije mejl za koji nije bilo predviđeno da ga dobije, ali i taj slučaj smo pokrili tako što smo naveli određene uslove da bi nekom mejl bio poslat - transakcija mora biti završena (sa bilo kakvim ishodom), i da mejl nije bio ranije poslat korisniku.
  
## A3 XSS

Za zaštitu od XSS-a je korišćen modul xss za node (https://www.npmjs.com/package/xss, http://jsxss.com/en/index.html). Ovaj modul sanitizuje podatke pre prosleđivanja u bazu. On kontroliše upotrebu tagova i atributa koristeći whitelist. Ovo funkcioniše na sledeći način:  
Ako tag nije na white listi, tada se karakteri '<' i '>' zamenjuju sa '\&lt;' i '\&gt;'.  
Ako tag jeste na white listi, ali atribut u okviru taga nije, onda će taj atribut biti uklonjen.   
Može se koristiti default whitelist, ali i onaj koji sami definišemo. U našoj aplikaciji je korišćen default whitelist.


## A2 Broken Authentication and Session Management

Zbog nepostojanja registrovanih korisnika, ovaj deo nije veoma značajan.

## A1 Injekcije

Za sprečavanje JavaScript injekcije na serverskoj strani, u skladu sa [preporukama](http://nodegoat.herokuapp.com/tutorial/a1), izbegavali smo `eval()`, `setTimeout()`, `setInterval()`, `Function()` za obradu korisničkog unosa i koristili smo strict mode. Od NoSQL injekcija nas dovoljno štiti mongoose koji proverava da li uneti podaci odgovaraju predviđenim tipovima. Kada bi neko poslao objekat kao što je `{ $ne: null }`, mongoose bi to pretvorio u tip koji je naveden u šemi (npr. String) tako da injekcija ne bi uspela. 
Mongoose nije komponenta za koju je poznato da ima bezbednosne propuste.

`$where`, `db.eval`, `mapReduce`, `group` se smatraju nebezbednim funkcijama i mi ih ne koristimo.