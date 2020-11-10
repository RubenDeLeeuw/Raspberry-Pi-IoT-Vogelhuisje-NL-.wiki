### Python programma

Om video's te kunnen maken van de vogels in het nestkastje hebben we een python script geschreven. Dit python script zal ervoor zorgen dat wanneer de PIR motion sensor HC-SR501 een vogel detecteert de camera begint met filmen. We hebben in ons python script ervoor gezorgd dat de video's maar maximaal 5 minuten duren en achteraf op de owncloud worden opgeslagen.

### File sharing

Het doel van ownCloud is om serveronafhankelijke online opslagruimte aan te bieden. iedereen kan zijn eigen ownCloud-server opzetten, en verschillende computers ermee verbinden via de clientapplicaties. OwnCloud is ideaal voor dit project omdat we geen internetverbinding hebben bij ons vogelhuisje kunnen we via OwnCloud nog toch nog altijd onze video's bekijken die onze Raspberry Pi NoIR Camere V2 heeft gemaakt.


![266px-OwnCloud2-Logo svg](https://user-images.githubusercontent.com/61274077/98693570-bda5c880-2370-11eb-97fb-bb963b583d00.png)


### Wifi netwerk

We gaan onze Raspberry Pi 4 omvormen tot gateway zodat we een lokaal netwerk hebben. Hierdoor kunnen we via onze computer verbinden met onze pi en toegang krijgen tot de OwnCloud. Vanaf we op de OwnCloud zitten kunnen we onze video's downloaden en bekijken.

### Script