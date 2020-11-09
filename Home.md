## Welkom bij de Raspberry-Pi-IoT-Vogelhuisje wiki!

In dit project gaan we een IoT vogelhuisje maken met behulp van de Raspberry Pi. Dit vogelhuisje zal beschikken over een camera module en een PIR motion sensor. Als er een motion word gedetecteerd zal de camera beginnen filmen. Deze video's worden achteraf automatisch opgeslagen op ownCloud opslag server van de Raspberry Pi. De Raspberry Pi zal geconfigureerd zijn als gateway waardoor hij geen internet nodig heeft. Als je de video's wilt bekijken moet je in de buurt van de Raspberry Pi staan en ermee verbinden daarna kan je de vieo's downloaden en bekijken. De Raspberry Pi zal ook beschikken over zijn eigen batterij en zonnenpaneel. Hierdoor kan hij dag en nacht draadloos blijven draaien.


![raspi 4 screen](https://user-images.githubusercontent.com/61274077/98560477-178e8b80-22a8-11eb-8200-8a61ade8b74a.png)


### Onderdelen

* Raspberry Pi 4
* Raspberry Pi NoIR Camera V2
* PIR motion sensor HC-SR501
* 2x PiJuice Hat 12.000 mAh batterij
* 2x PiJuice Solar Panel 40 Watt

### Opbouw

* Raspberry Pi NoIR Camera V2
* PIR motion sensor HC-SR501
* Voeding
* Volledig schema

## Installatie

### Python programma

Dit is het python programma dat ervoor gaat zorgen dat de camera begint met filmen als de pir sensor een motion detecteert. Deze opnames zullen maximaal 5 minuten duren en achteraf op de owncloud opgeslagen worden.

### File sharing

Voor file sharing gaan we gebruik maken van owncloud. Dit zorgt ervoor dat we vanop afstand de video's kunnen bekijken als we verbinden met onze raspberry pi zodat we niet het vogelhuisje telkens moeten opendoen.

### Wifi netwerk

Omdat we geen internet verbinding hebben bij ons nestkastje gaan we de raspberry pi omvormen tot gateway zodat we toch nog met onze raspberry pi kunnen verbinden om de videos te bekijken.

### Script

Je kan dit project maken door de tutorial stap voor stap te volgen. Maar je kan ook gebruik maken van een beshscript waardoor alles al meteen geinstalleerd word en geconfigureerd wordt.





