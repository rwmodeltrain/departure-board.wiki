# Instellingen Koploper
Om `departure-board` te kunnen laten reageren op gebeurtenissen die in Koploper plaatsvinden, moet een koppeling worden gelegd. Het is software-technisch niet mogelijk om vanuit de RPi rechtstreeks met Koploper te communiceren, er is echter een alternatieve oplossing die goed werkt. Geïnspireerd door het programma 'Omroeper' wordt gebruik gemaakt van een tussenbestand - Koploper kan real-time meldingen in dat tussenbestand wegschrijven en `departure-board` kan real-time meldingen uit datzelfde bestand lezen. 

### Logging in Koploper
Koploper heeft de mogelijkheid om verschillende communicatie-berichten vast te leggen in een logbestand. Dit is vooral bedoeld om, wanneer Koploper niet goed werkt, te achterhalen wat er allemaal naar de centrale is gestuurd. Ditzelfde principe kan echter ook worden gebruikt om specifieke berichten in het logbestand te plaatsen, op het moment dat er iets op de baan gebeurt dat interessant is voor `departure-board`. We maken daarbij gebruik van het feit dat Koploper kan loggen wanneer een geluid wordt afgespeeld. Niet dat dit specifieke geluid interessant is, het is een manier iets in het logbestand te krijgen dat wij interessant vinden. In het scherm 'communicatie-logging' kan opgegeven worden dat de 'herkomst van geluiden' moet worden gelogd. Open daarvoor het scherm met de communicatie-logging en doe de volgende instellingen:



![](https://github.com/rwmodeltrain/departure-board/blob/master/wiki_images/CommunicatieLogging.png)

![](https://github.com/rwmodeltrain/departure-board/blob/master/wiki_images/IedereSecondeGeluid.png)

![](https://github.com/rwmodeltrain/departure-board/blob/master/wiki_images/IedereSecondeGeluid2.png)

![](https://github.com/rwmodeltrain/departure-board/blob/master/wiki_images/Koploper_LogischeActie.png)

![](https://github.com/rwmodeltrain/departure-board/blob/master/wiki_images/Koploper_LogischeActie2.png)

![](https://github.com/rwmodeltrain/departure-board/blob/master/wiki_images/Koploper_SpecialeActie.png)

![](https://github.com/rwmodeltrain/departure-board/blob/master/wiki_images/Koploper_SpecialeActie2.png)

![](https://github.com/rwmodeltrain/departure-board/blob/master/wiki_images/Win32DiskImager.png)