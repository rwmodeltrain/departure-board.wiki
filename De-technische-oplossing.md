# Technische oplossing

Koploper draait op de Windows PC en schrijft continue (iedere seconde) via zogenaamde speciale acties informatie weg in een logfile in een lokale directory, deze directory is lees- en schrijfbaar voor de RPi (via een Windows Share). De RPi scant dit logbestand voortdurend op wijzigingen. Als de wijzigingen interessant zijn voor departure-board, zal de software een actie uitvoeren. Een wijziging is interessant als de laatste 16 tekens van het bericht beginnen met 'msg'. Voor meer informatie hierover, zie ....

### Bestandslocaties en rechten
![](https://raw.githubusercontent.com/rwmodeltrain/departure-board/master/wiki_images/departure-board_Technical.png)

Departure-board maakt gebruik van bovenstaande directories, de namen van de directories zijn variabel en zijn opgenomen in een INI-bestand. Zie daarvoor [deze pagina](https://github.com/rwmodeltrain/departure-board/wiki/Inregelen-Koploper-voor-gebruik-meldingen).

1. Directory waar Koploper het logbestand wegschrijft. De RPi heeft leesrechten op deze directory en controleert het laatste logbestand continue op wijzigingen.
2. Directory waar de informatie over de modelbaan is opgenomen, denk aan stations, treinen en advertenties. De informatie is opgeslagen in INI-bestanden, waar de RPi uit leest. Bij het afsluiten van departure-board schrijft de 'master' RPi ook de laatste treininformatie (welke trein staat waar) op in één van de INI-bestanden.
3. Directory waar de laatste versie van departure-board.py staat. De RPi start het Python script vanaf hier. Er is bewust gekozen om het script niet lokaal op de RPi te plaatsen omdat het onderhouden van het script eenvoudiger is wanneer het centraal is opgeslagen - zeker bij gebruik van meerdere RPi's.

4. De 'home' directory van de standaard pi-gebruiker. Hier staat een script dat gestart wordt bij het opstarten van de RPi, zowel een bash script als een Python script. Departure-board schrijft in deze directory ook een logbestand weg, hierin wordt beperkt bijgehouden wat departure-board voor acties doet en mochten er fouten optreden, dan worden deze ook in dit bestand opgenomen. Iedere keer als departure-board wordt opgestart, wordt dit bestand verwijderd en opnieuw aangemaakt.
5. De directory waar alle audiobestanden met mededelingen staan. Ook staan hier andere geluiden die gebruikt worden, zoals de hoorngeluiden.
6. De directory waar de logo's staan die op het scherm worden gebruikt. In het geval van de Epinal-baan gaat het om het SNCF logo en de logo's van de verschillende treintypes (TER, TGV)
7. De directory waar alle advertentiebestanden staan, zowel de JPG, PNG als MPG bestanden.