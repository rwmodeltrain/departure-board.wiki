# Instellingen Koploper
Om `departure-board` te kunnen laten reageren op gebeurtenissen die in Koploper plaatsvinden, moet een koppeling worden gelegd. Het is software-technisch niet mogelijk om vanuit de RPi rechtstreeks met Koploper te communiceren, er is echter een alternatieve oplossing die goed werkt. Geïnspireerd door het programma 'Omroeper' wordt gebruik gemaakt van een tussenbestand - Koploper kan real-time meldingen in dat tussenbestand wegschrijven en `departure-board` kan real-time meldingen uit datzelfde bestand lezen. 

### Logging in Koploper
Koploper heeft de mogelijkheid om verschillende communicatie-berichten vast te leggen in een logbestand. Dit is vooral bedoeld om, wanneer Koploper niet goed werkt, te achterhalen wat er allemaal naar de centrale is gestuurd. Ditzelfde principe kan echter ook worden gebruikt om specifieke berichten in het logbestand te plaatsen, op het moment dat er iets op de baan gebeurt dat interessant is voor `departure-board`. We maken daarbij gebruik van het feit dat Koploper kan loggen wanneer een geluid wordt afgespeeld. Niet dat dit specifieke geluid interessant is, het is een manier iets in het logbestand te krijgen dat wij interessant vinden. 

**Scherm communicatielogging**

In het scherm 'communicatie-logging' kan opgegeven worden dat de 'herkomst van geluiden' moet worden gelogd. Open daarvoor het scherm met de communicatie-logging en doe de volgende instellingen. Hierbij is `C:\Data\Koploper\` Windows map die ook als share beschikbaar is gesteld voor de RPi.

![](https://raw.githubusercontent.com/rwmodeltrain/departure-board/master/wiki_images/Logging.png)

Hiermee zal Koploper een melding maken in het logbestand op het moment dat een geluid wordt afgespeeld. Nogmaals, het gaat niet om het geluid, maar om het bericht zelf. Om te zorgen dat Koploper 'real-time' gegevens naar het logbestand schrijft, is het nodig om de communicatie naar dit logbestand op gang te houden. Dit kan door Koploper iedere seconde een bericht te laten schrijven. Dit is geen bericht waar `departure-board` iets mee doet, het is alleen bedoeld om te zorgen dat Koploper een bericht dat wél interessant is voor `departure-board` direct wegschrijft. Als de communicatie niet op gang wordt gehouden zal Koploper de meldingen niet direct wegschrijven maar af en toe. Dit is voor gebruik op een vertrektijdenbord niet vaak genoeg.

**Communicatie op gang houden**

Om te zorgen dat er iedere seconde een bericht wordt weggeschreven in het logbestand, is een zogenaamde 'speciale actie' nodig. Speciale acties kunnen worden aangemaakt via het menu-item 'Onderhouden', 'Baandefinities' en vervolgens 'Speciale acties'. Maak een nieuwe speciale actie aan met als naam 'Iedere seconde een geluid' met de volgende instellingen:

![](https://github.com/rwmodeltrain/departure-board/blob/master/wiki_images/IedereSecondeGeluid.png)

In het tabblad 'actie' kan men instellen wat er iedere 

![](https://github.com/rwmodeltrain/departure-board/blob/master/wiki_images/IedereSecondeGeluid2.png)


![](https://github.com/rwmodeltrain/departure-board/blob/master/wiki_images/CommunicatieLogging.png)

![](https://github.com/rwmodeltrain/departure-board/blob/master/wiki_images/Koploper_LogischeActie.png)

![](https://github.com/rwmodeltrain/departure-board/blob/master/wiki_images/Koploper_LogischeActie2.png)

![](https://github.com/rwmodeltrain/departure-board/blob/master/wiki_images/Koploper_SpecialeActie.png)

![](https://github.com/rwmodeltrain/departure-board/blob/master/wiki_images/Koploper_SpecialeActie2.png)

![](https://github.com/rwmodeltrain/departure-board/blob/master/wiki_images/Win32DiskImager.png)