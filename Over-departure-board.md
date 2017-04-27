# Over Departure-board

### RPi, Koploper en TFT scherm
Departure-board is geschreven voor Python op een Raspberry PI B+. Het gaat ervan uit dat Koploper gebruikt wordt voor de treinbesturing, waarbij met vaste routes wordt gewerkt. Wellicht dat het ook prima kan werken voor variabele routes, dat is niet bekend. Het laat vertrektijdeninformatie zien op een mini-TFT scherm (160x128 pixels), gevoed door real-time data uit Koploper. Wanneer bekend is welke trein binnenkomt wordt het juiste spoornummer toegekend en wordt de betreffende trein via een animatie bovenaan geplaatst. 

![](https://github.com/rwmodeltrain/departure-board/blob/master/wiki_images/VoorkantEpinal_4.jpg?raw=true)

Als een trein vertrekt is dit ook duidelijk zichtbaar via scrollende tekst. De vertrekkende trein wordt vervolgens weer onderaan de lijst geplaatst. Aankomst en vertrek kan ook worden ondersteund via audio, in de huidige implementatie worden audiobestanden met het geluid van een omroeper gebruikt bij aankomst (passend bij de betreffende trein), bij vertrek klinkt de hoorn van de trein. Als een omroeper-geluid wordt afgespeeld wordt een luidsprekersymbool op het scherm weergegeven. Met name bij gebruik van meerdere stations geeft dit duidelijkheid over de herkomst van geluiden.

![](https://github.com/rwmodeltrain/departure-board/blob/master/wiki_images/EpinalScreenShot.jpg?raw=true)

Er is rekening gehouden met aankomst- en vertrekinformatie van 6 treinen, als met meer treinen wordt gewerkt is waarschijnlijk een aanpassing in de lay-out nodig.

Departure board kan gebruikt worden voor meerdere stations op de baan, voor ieder station is dan een aparte RPi nodig. Er zit software-technisch geen limiet aan het aantal te gebruiken RPi's. Het is overigens ook mogelijk om slechts 1 RPi te gebruiken en daar afwisselend stationsinformatie van verschillende stations te laten zien. Het is ook mogelijk om de informatie op een HDMI scherm te laten zien, mocht een TFT scherm nog niet beschikbaar zijn. Daarnaast kan `departure-board` worden gebruikt zonder RPi en TFT scherm, zie daarvoor elders op deze wiki.

### Bediening
Via het numerieke deel van het toetsenbord is het vertrektijdenbord te bedienen, zo kan handmatig een trein aan- of afgemeld worden op een station [1-6], kan het volume aangepast worden [+ en -] en kan men schakelen tussen stations [*]. Met de [0] wordt het programma afgesloten waarbij de huidige baansituatie wordt opgeslagen. Als met 1 of meerdere RPi's wordt gewerkt is 1 van de RPi's de _master_. Deze kan op afstand andere RPi's rebooten of uitzetten - het is dan niet nodig om op iedere RPi een toetsenbord aan te sluiten, de RPi's starten automatisch op met departure-board en worden centraal door de _master_ RPi afgesloten. Bij de huidige implementatie wordt gewerkt met een los numeriek toetsenbord op de _master_, een gewoon toetsenbord is bij normaal gebruik (operatie) niet meer nodig.

[[https://github.com/rwmodeltrain/departure-board/blob/master/wiki_images/NumericKeyboard.png]]

### Reclamebord
Als er geen activiteiten op het station plaatsvinden, dat wil zeggen dat er geen treinen verwacht worden en dat er geen treinen op het station stilstaan, schakelt het vertrektijdenbord over naar een advertentiebord-modus, waarbij zowel JPG's als MPEG 1 bestanden getoond kunnen worden (inclusief audio). Via een instelling in het `departure-board.ini` bestand is dit uit te schakelen.

### Standaard image
Er is een RPi image beschikbaar (2GB) voor gebruik met een Raspberry PI B+, hierbij is alle software voorgeinstalleerd en hoeven alleen de juiste instellingen nog gedaan te worden. Kennis van Linux is dan een pre. Uiteraard is ook een schone installatie te doen, kennis van Linux is dan noodzakelijk. Niet zozeer voor de installatie zelf, hiervoor wordt een stappenplan opgenomen - wel voor als de praktijk net even anders is dan het stappenplan.

### Benodigdheden
* Een Windows PC met Koploper, via het netwerk gekoppeld aan de RPi. Een bedraad netwerk is aan te bevelen.
* Raspberry Pi (een B+ bij gebruik van standaard image) - [Verkrijgbaar bij o.a. SOS Solutions](https://www.sossolutions.nl/raspberry-pi-model-b-plus). Zorg voor een voldoende krachtige voeding van minimaal 2A.
* Een micro-SD card van minimaal 2GB
* Een 1,8" mini TFT scherm (160x128px) - [Verkrijgbaar bij o.a. Conrad](https://www.conrad.nl/nl/raspberry-pi-display-module-raspberry-pi-791898.html). Waarschijnlijk levert Conrad dan een Joy-IT scherm. Bij gebruik van dit Joy-IT scherm is een aanpassing van de kernel nodig, gebruik bij voorkeur een Sainsmart.com scherm! Zie ook [hier](https://github.com/rwmodeltrain/departure-board/wiki/Wat-te-doen-bij-vreemde-pixels-langs-de-randen-van-het-scherm)
* Jumper-draadjes (female-female) om het TFT schermpje te verbinden met de RPi. Zorg voor voldoende lengte van de draadjes. [Verkrijgbaar bij o.a. SOS Solutions](https://www.sossolutions.nl/jumper-female-female)
* Een luidspreker, bij voorkeur met versterker - [Verkrijgbaar bij o.a. Aliexpress](https://nl.aliexpress.com/item/2016-Hot-Selling-Leadsound-Portable-Mini-HIFI-3D-Surround-Speaker-3-5mm-Jack-Mini-Speaker-for/32698389386.html)
* Netwerkkabel, bij gebruik meerdere RPi's wellicht ook een switch
* Behuizing voor de Pi, het is handig om een behuizing te kiezen die vast te schroeven is aan de tafel, evt zelf 3D te printen met een ontwerp van [Thingiverse](http://www.thingiverse.com/thing:922740)
* Behuizing voor het TFT schermpje (in dit geval zelf gemaakt, zie daarvoor elders in de Wiki)