##Payment Card Center

Web servis banke prodavca ima ulogu posrednika za komunikaciju u lancu back-end web servisa. Osnovni zadatak je prosleđivanje i validacija primljenog zahteva (primer zahteva se može videti na slici 1).

![Primer zahteva](http://i.imgur.com/zXPyB8G.png)

**Slika 1 - Primer zahteva**

Sa validnog zahteva se, na osnovu izvučenog identifikacionog broja banke, pronalazi putanja na koju zahtev mora biti prosleđen, što se postiže pomoću tabele na slici 2.

![Banka](http://i.imgur.com/TIXKMPb.png)

**Slika 2 - pojednostavljen model banke u sistemu centra za platne kartice**