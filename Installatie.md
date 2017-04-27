# Gebruik zonder RPi en TFT scherm

## Ubuntu 

Het is mogelijk om `departure-board` te gebruiken zonder Raspberry en TFT scherm. Wel is een PC met Linux nodig, in deze Wiki gaan we uit van Ubuntu 14.4. 

## Inrichten Ubuntu

Gewerkt kan worden met een standaard installatie van Ubuntu, hierop is Python al geïnstalleerd (volgens laatste informatie, graag bericht als dit niet zo is). Installatie van pygame is wel nodig. Open een terminal venster en installeer pygame via:

```
sudo apt-get update
sudo apt-get install python.pygame
```

### Koppeling met de koploper PC

Net als bij de RPi moet een koppeling gemaakt worden naar de share van de Windows-PC waarop Koploper zich bevindt. Maak daarvoor eerst een mount-point aan op Ubuntu en koppel de Windows Share. 

```
sudo mkdir /mnt/koploper
sudo mount //192.168.1.61/Data /mnt/koploper -o username=username,password=password
```
Klik [hier](https://github.com/rwmodeltrain/departure-board/wiki/Windows-share-aanmaken) voor informatie over het aanmaken van de Windows share op de koploper PC.

De installatie van de bestanden nodig voor `departure-board` is vrijwel gelijk aan het installeren van de bestanden op de RPi, alleen het bestand train.sh wordt niet gebruikt. Omdat Ubuntu een grafische interface heeft kunnen de bestanden met bestandsbeheer worden gekopieerd. Informatie over de te kopiëren bestanden, klik [hier](https://github.com/rwmodeltrain/departure-board/wiki/Installatie-van-programma-en-mediabestanden).



