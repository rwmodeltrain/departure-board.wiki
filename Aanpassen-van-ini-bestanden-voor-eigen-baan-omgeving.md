# INI-Bestanden

Departure-board maakt gebruik van INI-bestanden om baan- en applicatieinformatie uit te lezen en op te slaan. De Baaninformatie bestaat uit stations- trein en advertentie informatie. De applicatieinformatie bestaat o.a. uit de lokaties van de verschillende directories. De bestanden bevinden zich in de directories 2 en 4 (zie onderstaande figuur).

![](https://raw.githubusercontent.com/rwmodeltrain/departure-board/master/wiki_images/departure-board_Technical.png)

* Lokatie 2: Bestanden met de baaninformatie 
* Lokatie 4: INI bestanden met informatie om de applicatie goed te laten functioneren 

## Lokatie 2: INI bestanden met baaninformatie (op PC)
Altijd aanwezig: 
* `Trackinfo.ini`

Daarnaast is er één INI bestand per aanwezig station. Het bestand heeft exact dezelfde naam als het station zoals opgenomen in `Trackinfo.ini`. In het geval van de Epinal-baan zijn dit:
* `Epinal.ini`
* `Remiremont.ini`
* `Freize.ini`

De opbouw van deze bestanden is steeds hetzelfde, in deze wiki wordt in het algemeen verwezen naar deze bestanden als `Station.ini`

###`Trackinfo.ini`

###`Station.ini`


## Lokatie 4: INI-Bestanden met applicatie-informatie (op RPi)

De lokatie van de Windows share is opgenomen in `train.sh`, hierin wordt een virtuele koppeling gemaakt naar de Koploper PC. Op de pagina voor het installeren/aanpassen van de RPi is dit reeds besproken. Voor departure-board is deze share na opstarten bekend als `/mnt/koploper/`.

###`appinit.ini`

Dit bestand ziet er in aanvang als volgt uit:

```
[General]
apppath = /mnt/koploper/Koploper/appfiles/
appname = departure-board.py
```
* `apppath`: Lokatie waar departure-board.py te vinden is. Als de Windows-share de naam Koploper heeft hoeft hier niets aan veranderd te worden. Heet de share anders, pas de regel dan aan.
* `appname`: Naam van het hoofdscript, nl departure-board. Deze zal niet snel wijzigen. Dit script staat in de directory zoals aangegeven bij `apppath`.



###`departure-board.ini`

```
[General]
inipath: /mnt/koploper/Koploper/inifiles/
adpath: adfiles/
audiopath: audiofiles/
logopath: logofiles/
currentstation: Epinal
msgvolume: 5
usetft: True
shutdownall: False
```