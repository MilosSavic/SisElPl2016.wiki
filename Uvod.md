Na ovom repozitorijumu se nalazi studentski projekat iz sistema elektronskog plaćanja, predmeta na master studijama na elektronskom poslovanju (FTN/Elektrotehnika i računarstvo/Računarstvo i automatika/Primenjene računarske nauke i informatika/Elektronsko poslovanje).

Sistem se sastoji iz pet različitih aplikacija i namenjen je simulaciji upotrebe sistema elektronskog plaćanja u svrhu kupovine međunarodnog putnog osiguranja.

Kompletna komunikacija učesnika u sistemu je opisana na slici 1. a same učesnike u sistemu čine:
* Kupac (Buyer) – Osoba koja obezbeđuje podatke potrebne za kupovinu polise osiguranja
* Prodavac (Merchant) – Organizacija koja omogućuje kupcima da odaberu i unesu podatke o željenom osiguranju putem web aplikacije
* Banka prodavca (Acquirer) – Banka koja je zadužena za naplaćivanje odabranog osiguranja delovanjem uvezanih komponenti arhitekture: Web aplikacije za prijem detalja plaćanja, Web servisa za autorizaciju i obavljanje plaćanja
* Centar za platne kartice (Payment Card Center) – Posrednik u komunikaciji između banaka učesnika koji omogućava ispravnu komunikaciju i transfer sredstava
* Banka kupca (Issuer) – Banka koja je zadužena za izdavanje platne kartice i upravljanje sredstvima kupca.

![Komunikacija između učesnika u sistemu](http://i.imgur.com/2LfSstz.png)

**Slika 1 - Komunikacija između učesnika u sistemu**

Učesnici u sistemu su predstavljeni odgovarajućim komponentama sistema. U svrhe optimizacije razvoja, sigurnije komunikacije između komponenata sistema i što boljeg oslikavanja potencijalne realne situacije odabrane su sledeće tehnologije za implementaciju komponenti sistema:
•	Node.js event-driven serversko JavaScript okruženje za izvršavanje aplikacija
•	Angular.js front-end razvojni framework baziran na JavaScript-u 
•	MongoDB NoSQL baza podataka document-oriented tipa
•	Spring razvojni framework za Java bazirane serverske aplikacije
•	H2 in-memory relaciona baza podataka
