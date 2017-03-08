#Windows share

Koploper schrijft de logbestanden weg in een directory, deze directory moet benaderbaar zijn voor de Raspberry. Hiervoor moet de map waarin de logbestanden worden weggeschreven worden gedeeld, ofwel er moet een _share_ aangemaakt worden. Het aanmaken van een share is niet ingewikkeld en er zijn verschillende handleidingen om dit te doen, bijvoorbeeld bij [PC-Totaal](https://pc-totaal.com/bestanden-via-het-netwerk-delen/). Er is een share nodig waar voor een gebruiker zowel lees- als schrijfrechten zijn toegekend (niet via de Thuisgroep). Noteer de gebruikersnaam en wachtwoord, deze moet later in een bestanden op de RPi worden verwerkt.

Deze netwerkshare wordt ook gebruikt om de programmabestanden en ini-bestanden op te slaan, zodat ze op 1 plaats te onderhouden zijn. Ook de laatste baan-informatie (welke trein staat bij welk station) wordt in deze imi-bestanden opgeslagen. Het gebruik van de netwerk-share voor de programma- en ini-bestanden is met name belangrijk als met meerdere RPi's wordt gewerkt.

