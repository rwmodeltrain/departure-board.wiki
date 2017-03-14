# MPEG 1 bestanden

Pygame, als add-on voor Python, kan alleen MPEG1 bestanden verwerken. Het programma ffmpeg kan een videobestand converteren naar het juiste formaat. Downloaden van ffmpeg kan ![hier](https://ffmpeg.org/download.html).

Ffmpeg werkt voornamelijk vanaf de command-line, voor de Mac is de juiste instructie:

`ffmpeg -i ./Desktop/sourcefile.mp4 -maxrate 60000k -bufsize 500kB -qscale:v 2 -vcodec mpeg1video -s 160x128 ./Desktop/outfile.mpg`

Hierbij wordt het bestand `sourcefile.mp4` op de desktop omgezet naar `outfile.mpg`, ook op de desktop.