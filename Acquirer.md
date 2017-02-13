##Acquirer veb aplikacija

Ovo je aplikacija na kojoj korisnik unosi podatke o svojoj kartici za plaćanje, i kada se ti podaci pošalju, dolazi do autorizacije transakcije. 

Ona prvo dobije podatke o transakciji od Merchant aplikacije, zatim proverava njihovu korektnost i ako je sve u redu generiše link na koji će se korisnik redirektovati. U linku se nalaze nasumično generisani string (generisan pomoću crypto modula za node) i Acquirer Order Id. Ovim linkovima je moguće pristupiti 15 minuta, a nakon toga budu proglašeni nevalidnim. Na Acquirer Web App back endu se čuva lista validnih linkova i ažurira. 

Acquirer aplikacija proverava korektnost dobijenih podataka na sledeći način:
Prvo proverava da li merchant uopšte postoji u bazi Acquirer aplikacije (tabela _sellers_), i ako postoji, da li lozinka odgovara ID-u. Za ostale podatke (Merchant Order ID, Merchant Timestamp, iznos transakcije, error url) samo se proverava da li postoje.

Kada korisnik unese podatke o PAN-u, security code-u, datumu isticanja kartice i imenu i prezimenu, ti podaci se prosleđuju Acquirer veb servisu i tada se podaci proveravaju i izvršava se autorizacija transakcije. Od Acquirer veb servisa Acquirer veb aplikacija dobija rezultate o ishodu transakcije. Te podatke Acquirer veb aplikacija šalje Merchant veb aplikaciji kako bi dobila url na koji će se korisnik redirektovati. 

** Da bi komunikacija normalno funkcionisala, trgovac mora biti registrovan kod Acquirer veb aplikacije, tj. prosleđeni Merchant ID i Merchant Password moraju postojati u tabeli _sellers_ u okviru baze podataka Acquirer Web App-a. **