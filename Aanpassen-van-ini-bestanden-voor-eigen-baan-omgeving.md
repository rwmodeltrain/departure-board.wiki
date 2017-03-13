# Applicatie- en INI-Bestanden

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


## Lokatie 4: Bestanden met applicatie-informatie (op RPi)

###`train.sh`
`Train.sh` is een zogenaamd Bash script dat wordt uitgevoerd bij het opstarten van de RPi. 

###`appinit.ini`

###`departure-board.ini`
