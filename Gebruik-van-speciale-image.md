# Image voor Raspberry B+

Er is een 'disk-image' beschikbaar met de complete installatie van departure-board, waarbij de instellingen van de Epinal baan zijn opgenomen. Er zijn nog een paar aanpassingen nodig om de image ook op het thuis-netwerk te laten functioneren, zo heeft iedere RPi een eigen IP nummer nodig dat past binnen het netwerk en moet worden aangegeven waar de gedeelde map op de Windows machine staat.

###Downloaden van image en wegschrijven naar Micro SD kaart
Het imagebestand is hier te vinden:
Na het downloaden van het image-bestand moet deze worden weggeschreven naar de Micro SD kaart. Er is een Micro SD kaart nodig met een minimale capaciteit van 2GB. Het wegschrijven van het image-bestand naar de Micro SD kaart kan met het programma Win32 Disk image, te vinden op [Sourceforge](https://sourceforge.net/projects/win32diskimager/). 
* Start het programma
* Selecteer het image-bestand dat je gedownload hebt
* Kies de drive waar de SD kaart zicht bevindt (kies de juiste!)
* Klik op 'Write' en wacht tot het image-bestand is weggeschreven
* Sluit het programma en verwijder (veilig) de SD kaart

###Aanpassen installatie
Plaats de Micro SD kaart in de Raspberry PI B+, zonder dat deze op het netwerk is aangesloten. De installatie gaat er nog niet vanuit dat een TFT scherm is aangesloten, het zal opstarten via het op de HDMI-poort aangesloten scherm. Er wordt automatisch ingelogd met gebruiker 'pi' en wachtwoord 'raspberry'. Er zijn twee bestanden die aangepast moeten worden: `interfaces` en `trains.sh`. 

###Aanpassen `interfaces`
In het bestand `interfaces` staat de netwerkconfiguratie van de RPi. Hierin staat een IP adres van de RPi, deze dient aangepast te worden naar de eigen netwerkomgeving. Om de RPi makkelijk bereikbaar te maken via bijvoorbeeld een terminal programma of een programma om bestanden van en naar de RPi te verplaatsen is het raadzaam om met een vast ip-adres te werken.

Om het bestand `interfaces` aan te passen zijn sudo (administrator) rechten nodig, open het bestand met:
`sudo nano /etc/network/interfaces`
 


