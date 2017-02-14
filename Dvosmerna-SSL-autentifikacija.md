S obzirom da se komunikacija odvija između sistema koji upravljaju osetljivim podacima, jako je bitno obezbediti bezbedan pristup razmeni podataka. 
U ovom slučaju, implementirana je dvosmerna SSL autentifikacija između WS (WebService) aplikacija koje komuniciraju, što insistira na autentifikaciji i klijenta i servera odgovarajućim sertifikatima. Za generisanje keystore i truststore fajlova, neophodnih sertifikata, upotrebljen je java keytool i u pitanju su self-signed sertifikati. Princip funkcionisanja dvosmerne SSL autentifikacije vidi se na slici 1.

![Dvosmerna SSL autentifikacija](http://i.imgur.com/exkxC1S.png)

**Slika 1. Princip rada dvosmerne SSL autentifikacije**

