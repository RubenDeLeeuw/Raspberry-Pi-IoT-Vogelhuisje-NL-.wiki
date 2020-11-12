### Script

Natuurlijk is er ook een bashscript dat alles meteen zal instaleren voor jou. Dit is een soort van 'one-click-intsall' bestand.

1. Download deze zipfile

`git clone https://github.com/RubenDeLeeuw/Raspberry-Pi-IoT-Vogelhuisje-NL-.git`

2. Geef het installatiescript alle rechten

`sudo chmod 777 bashscript.sh`

3. Voer nu het installatiescript uit

`./bashscript.sh`

4. Nu moet je nog een paar stappen volgen om de OwnCloud inorde te maken 

`mysql -u root -p`

`CREATE USER 'newuser'@'localhost' IDENTIFIED BY 'password';` 

**natuurlijk verander je 'newuser' voor je eigen gebruikersnaam en 'password' voor je eigen veilig en sterk paswoord**

**De volgende stap is een nieuwe MySQL database aanmaken voor de OwnCloud en de nodige rechten eraan toekennen**

`CREATE DATABASE 'database_name';`

`GRANT ALL PRIVILEGES ON 'database_name'* TO 'newuser'@'localhost';`

`FLUSH PRIVILEGES;`

**We zijn nu klaar met met de MySQL database aan te maken**

![](https://camo.githubusercontent.com/1275c81bd97f729657ab7b1a627e5a160e32b565d72e070c962448aec66c0591/68747470733a2f2f7777772e686f77746f666f7267652e636f6d2f696d616765732f6f776e636c6f75645f64656269616e5f6a65737369652f6269672f6f776e636c6f75645f696e7374616c6c2e706e67)

**Ga terug naar je webbrowser naar het IP adres van je raspberry pi en login met de gegevens die je net gebruikt hebt om de MySQL database en user aan te maken en je komt op dit scherm terecht**

![foto 1](https://user-images.githubusercontent.com/61274077/98818706-34ec6280-242c-11eb-9a02-1cc683a84c29.png)

**Het laatste wat we nu nog moeten doen is de map koppelen aan onze OwnCloud waarin onze video's in terechtkomen. Dit doen we door eerst een lijn code aan de map 'config.php' toe te voegen**

`sudo nano /var/www/htm/owncloud/config/config.php`

![foto 3](https://user-images.githubusercontent.com/61274077/98818932-85fc5680-242c-11eb-8ca8-ff417aa9c049.png)

**Tenslotte gaan we naar terug de OwnCloud en gaan we naar oplsaglimiet en maken we daar een externe opslag aan**

![foto 2](https://user-images.githubusercontent.com/61274077/98818781-4df51380-242c-11eb-9331-7a3b69a9524c.png)

5. alles is nu inorde. Je kan altijd nakijken of alle config bestanden correct zijn aangepast. Hieronder vind je een link met alle config bestanden en hoe ze eruit moeten zien 

[Lijst config bestanden](https://github.com/RubenDeLeeuw/Raspberry-Pi-IoT-Vogelhuisje-NL-/tree/main/Config%20bestanden)


[Terug naar home pagina](https://github.com/RubenDeLeeuw/Raspberry-Pi-IoT-Vogelhuisje-NL-/wiki)