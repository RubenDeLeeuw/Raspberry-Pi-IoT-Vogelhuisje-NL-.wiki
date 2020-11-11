## Welkom bij de Raspberry-Pi-IoT-Vogelhuisje wiki!

In dit project gaan we een IoT vogelhuisje maken met behulp van de Raspberry Pi. Dit vogelhuisje zal beschikken over een camera module en een PIR motion sensor. Als er een motion word gedetecteerd zal de camera beginnen filmen. Deze video's worden achteraf automatisch opgeslagen op ownCloud opslag server van de Raspberry Pi. De Raspberry Pi zal geconfigureerd zijn als gateway waardoor hij geen internet nodig heeft. Als je de video's wilt bekijken moet je in de buurt van de Raspberry Pi staan en ermee verbinden daarna kan je de vieo's downloaden en bekijken. De Raspberry Pi zal ook beschikken over zijn eigen batterij en zonnenpaneel. Hierdoor kan hij dag en nacht draadloos blijven draaien.

### Onderdelen

* Raspberry Pi 4
* Raspberry Pi NoIR Camera V2
* PIR motion sensor HC-SR501
* PiJuice Hat 12.000 mAh batterij
* 2x PiJuice Solar Panel 40 Watt

### Opbouw

* Raspberry Pi NoIR Camera V2
* PIR motion sensor HC-SR501
* Voeding

## Installatie

### Python programma

Dit is het python programma dat ervoor gaat zorgen dat de camera begint met filmen als de pir sensor een motion detecteert. Deze opnames zullen maximaal 5 minuten duren en achteraf op de owncloud opgeslagen worden.

[Klik hier voor het python programma](https://github.com/RubenDeLeeuw/Raspberry-Pi-IoT-Vogelhuisje-NL-/wiki/Installatie#Python-programma)

### File sharing

Voor file sharing gaan we gebruik maken van owncloud. Dit zorgt ervoor dat we vanop afstand de video's kunnen bekijken als we verbinden met onze raspberry pi zodat we niet het vogelhuisje telkens moeten opendoen.

[Klik hier voor de tutorial van file sharing](https://github.com/RubenDeLeeuw/Raspberry-Pi-IoT-Vogelhuisje-NL-/wiki/Installatie#File-sharing)

### Wifi netwerk

Omdat we geen internet verbinding hebben bij ons nestkastje gaan we de raspberry pi omvormen tot gateway zodat we toch nog met onze raspberry pi kunnen verbinden om de videos te bekijken.

[Klik hier voor de tutorial van Wifi netwerk](https://github.com/RubenDeLeeuw/Raspberry-Pi-IoT-Vogelhuisje-NL-/wiki/Installatie#Wifi-netwerk)

### Script

Je kan dit project zelf maken door de tutorial stap voor stap te volgen. Maar je kan ook gebruik maken van een bashscript waardoor alles al meteen geinstalleerd word.

[Klik hier voor het bashscript](https://github.com/RubenDeLeeuw/Raspberry-Pi-IoT-Vogelhuisje-NL-/wiki/Installatie#Script)




