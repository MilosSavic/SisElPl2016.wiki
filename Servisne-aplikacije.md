Komponente banke prodavca (Acquirer), kupca (Issuer) i centra za platne kartice (PCC), namenjene pružanju usluga u vidu web servisa zamišljene su kao deo back-end arhitekture kompletnog sistema koje komuniciraju međusobno. Direktan rad sa korisnicima nije predviđen način upotrebe stoga ovakav tip komponente nema zaseban grafički korisnički interfejs.

Tehnologija izrade
Sve tri web servis komponente su izrađene upotrebom sledećih tehnologija:
* Spring Boot
* Spring Data
* H2 DB

# Spring Boot
Osnovnu podlogu za funkcionisanje servisa čini Spring Boot tehnologija sa ugrađenim Tomcat serverom. Spring Boot predstavlja skup metodologija i konvencija implementiranih u sistem za kreiranje web aplikacija sa ciljem stvaranja nezavisnih aplikacija koje samostalno pokreću i ne zahtevaju dodatno podešavanje okruženja u kojem se izvršavaju. Osnovne prednosti ovakvog pristupa se ogledaju u bržem početnom razvoju, izbegavanju preopširnih konfiguracija i generisanja koda gdje je to moguće izbeći. Pored toga, omogućuju niz nefunkcionalnih osobina aplikacija poput ugrađenih servera, vanjskih konfiguracija, praćenja stanja rada, koje su standardno dostupne u većim, kompleksnijim projektima. Sa tehničke strane, Spring Boot predstavlja kombinaciju postojećeg Spring Framework-a zajedno sa ugrađenim HTTP Serverom (Tomcat ili Jetty) kao na slici 1.

![Spring Boot](http://i.imgur.com/fFU1WAc.png)

**Slika 1 - Spring Boot**

# Spring Data
Spring Data je skup modula Spring tehnologija za implementaciju pristupa podacima koji se čuvaju u skladištima poput relacionih baza podataka, no-sql baza podataka ili API servisa drugih kompanija. Ključni moduli korišćeni za implementaciju sistema web servisa uključuju: Spring Data Commons, Spring Data JPA,  Spring Data REST. 
* Spring Data Commons je modul sa osnovnim mehanizmima za pristup različitim izvorima podataka koji je sastavni deo svakog drugog modula iz Spring Data familije. 
* Spring Data JPA omogućava implementaciju standardizovanog Java API-ja za saradnju sa serverima relacionih baza podataka. 
* Spring Data REST koristimo za implementaciju REST API-ja putem kojeg omogućujemo pristup podacima unuta samog sistema.

# H2
H2 je sistem za upravljanje relacionom bazom podataka koja može biti čuvana u memoriji (in-memory data store) ili na zasebnom serveru. Sam sistem je pisan u Java programskom jeziku i zauzima par megabajta prilikom pokretanja. Zbog relacione prirode same baze i činjenice da se kompletna baza čuva u memoriji, glavna prednost koju H2 ima, u ovom slučaju, je mogućnost brzog testiranja komponenti koje dobijaju podatke iz baze podataka.

