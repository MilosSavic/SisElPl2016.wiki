Na ovom repozitorijumu se nalazi studentski projekat iz sistema elektronskog plaćanja, predmeta na master studijama na elektronskom poslovanju (FTN/Elektrotehnika i računarstvo/Računarstvo i automatika/Primenjene računarske nauke i informatika/Elektronsko poslovanje).

Sistem se sastoji iz pet različitih aplikacija i namenjen je simulaciji upotrebe sistema elektronskog plaćanja u svrhu kupovine međunarodnog putnog osiguranja.

Kompletna komunikacija učesnika u sistemu je opisana na slici 1. a same učesnike u sistemu čine:
* Kupac (Buyer) – Osoba koja obezbeđuje podatke potrebne za kupovinu polise osiguranja
* Prodavac (Merchant) – Organizacija koja omogućuje kupcima da odaberu i unesu podatke o željenom osiguranju putem web aplikacije
* Banka prodavca (Acquirer) – Banka koja je zadužena za naplaćivanje odabranog osiguranja delovanjem uvezanih komponenti arhitekture: Web aplikacije za prijem detalja plaćanja, Web servisa za autorizaciju i obavljanje plaćanja
* Centar za platne kartice (Payment Card Center) – Posrednik u komunikaciji između banaka učesnika koji omogućava ispravnu komunikaciju i transfer sredstava
* Banka kupca (Issuer) – Banka koja je zadužena za izdavanje platne kartice i upravljanje sredstvima kupca.

           ![Komunikacija između učesnika u sistemu](http://i.imgur.com/2LfSstz.png)