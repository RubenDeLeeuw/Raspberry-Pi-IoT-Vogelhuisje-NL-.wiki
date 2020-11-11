### Python programma

Om video's te kunnen maken van de vogels in het nestkastje hebben we een python script geschreven. Dit python script zal ervoor zorgen dat wanneer de PIR motion sensor HC-SR501 een vogel detecteert de camera begint met filmen. We hebben in ons python script ervoor gezorgd dat de video's maar maximaal 5 minuten duren en achteraf op de owncloud worden opgeslagen.

### File sharing

Het doel van ownCloud is om serveronafhankelijke online opslagruimte aan te bieden. iedereen kan zijn eigen ownCloud-server opzetten, en verschillende computers ermee verbinden via de clientapplicaties. OwnCloud is ideaal voor dit project omdat we geen internetverbinding hebben bij ons vogelhuisje kunnen we via OwnCloud nog toch nog altijd onze video's bekijken die onze Raspberry Pi NoIR Camere V2 heeft gemaakt.

![1200px-OwnCloud2-Logo svg](https://user-images.githubusercontent.com/61274077/98693666-dca45a80-2370-11eb-840b-c0fc4e0c608c.png)

**Voor we beginnen met de OwnCloud te installeren gaan we eerst een update en upgrade uitvoeren op de Raspberry Pi 4. Dit kunnen we doen met het volgende commando :**

`sudo apt-get update`

`sudo apt-get upgrade`

**Vervolgens gaan we apache2 downloaden en enkele php bestanden door de volgende commando's in te voeren :**

`sudo apt-get install apache2`

`sudo apt-get install php7.3`

`sudo apt-get install php7.3-fpm php7.3-gd php7.3-curl php7.3-mysql mysql-server -y`

`sudo service apache2 restart`

**Surf nu naar je Raspberry Pi's IP adres ( dit kan je vinden met het commando ipconfig `eth0` ) in de zoekbalk van je internetbrowser en je zult dit als resultaat krijgen :**

![Screen-Shot-2016-09-02-at-23 48 23](https://user-images.githubusercontent.com/61274077/98696440-188cef00-2374-11eb-8b7b-2624df4f92ee.png)

**Dit betekent dat je succesvol een web server op je Raspberry Pi 4 hebt geïnstalleerd.**

**Nu gaan we veranderen van directory en de ´ibdex.htm´ file verwijderen. Dit kunnen we doen met de volgende 2 commando's :**

`cd /var/www/html`

`sudo rm index.html`

**Vervolgens maken we een nieuwe map aan in onze owncloud directory genaamd "data" en geven we hem rechten**

`cd /var/www/html/owncloud`

`sudo mkdir data`

`sudo chown -R www-data:www-data /var/www/`

**Nu gaan we de OwnCloud zip bestanden downloaden en unzippen**

`sudo wget https://download.owncloud.org/community/owncloud-complete-20200731.zip`

`sudo unzip owncloud-complete-20200731.zip`

**surf nu opnieuw naar je Raspberry Pi zijn IP adres en dan krijg je het volgende scherm te zien :**

![](https://i0.wp.com/learn.pi-supply.com/wp-content/uploads/2016/09/Screen-Shot-2016-09-03-at-17.31.10.png?w=858&ssl=1)

**klik op de link om naar de setup wizard te gaan**

![](https://i2.wp.com/learn.pi-supply.com/wp-content/uploads/2016/09/Screen-Shot-2016-09-03-at-17.29.03.png?w=1000&ssl=1)

**Voer alle stappen uit totdat je dit scherm bereikt**

![](https://www.howtoforge.com/images/owncloud_debian_jessie/big/owncloud_install.png)

**Nu gaan we de MariaDB software downloaden met het volgende commande :**

`sudo apt install mariadb-server`

**Vervolgens gaan we een MySQL user aanmaken met de volgende commando's :**

`mysql -u root -p`

`CREATE USER 'newuser'@'localhost' IDENTIFIED BY 'password';` 

**natuurlijk verander je 'newuser' voor je eigen gebruikersnaam en 'password' voor je eigen veilig en sterk paswoord**

**De volgende stap is een nieuwe MySQL database aanmaken voor de OwnCloud en de nodige rechten eraan toekennen**

`CREATE DATABASE 'database_name';`

`GRANT ALL PRIVILEGES ON 'database_name'* TO 'newuser'@'localhost';`

`FLUSH PRIVILEGES;`

**We zijn nu klaar met met de MySQL database aan te maken**

**Ga terug naar je webbrowser en login met de gegevens die je net gebruikt hebt om de MySQL database en user aan te maken en je komt op dit scherm terecht**

![foto 1](https://user-images.githubusercontent.com/61274077/98818706-34ec6280-242c-11eb-9a02-1cc683a84c29.png)

**Het laatste wat we nu nog moeten doen is de map koppelen aan onze OwnCloud waarin onze video's in terechtkomen. Dit doen we door eerst een lijn code aan de map 'config.php' toe te voegen**

`sudo nano /var/www/htm/owncloud/config/config.php`

![foto 3](https://user-images.githubusercontent.com/61274077/98818932-85fc5680-242c-11eb-8ca8-ff417aa9c049.png)

**Tenslotte gaan we naar terug de OwnCloud en gaan we naar oplsaglimiet en maken we daar een externe opslag aan**

![foto 2](https://user-images.githubusercontent.com/61274077/98818781-4df51380-242c-11eb-9331-7a3b69a9524c.png)

**Nu heb je succesvol een externe oplsagplaats aangemaakt op Owncloud voor de video's !**


### Wifi netwerk

We gaan onze Raspberry Pi 4 omvormen tot gateway zodat we een lokaal netwerk hebben. Hierdoor kunnen we via onze computer verbinden met onze pi en toegang krijgen tot de OwnCloud. Vanaf we op de OwnCloud zitten kunnen we onze video's downloaden en bekijken.

**We beginnen met een aantal dingen te downloaden**

`sudo apt install hostapd`

`sudo systemctl unmask hostapd`

`sudo systemctl enable hostapd`

`sudo apt install dnsmasq`

`sudo DEBIAN_FRONTEND=noninteractive apt install -y netfilter-persistent iptables-persistent`

**Vervolgens gaan we in het configuratiebestand 'dhcpcd.conf' een statisch IP adres toevoegen**

`sudo nano /etc/dhcpcd.conf`

0000000000000000000000000000000000000000000000

**We moeten ook nog een stukje code toevoegen in de file 'routed-ap.conf'**

`sudo nano /etc/sysctl.d/routed-ap.conf`

**In de volgende stap gaan we onze firewall aanpassen**

`sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE`

`sudo netfilter-persistent save`

**Nu gaan we het 'dnsmasq.conf' bestand van verplaatsen en aanpassen**

`sudo mv /etc/dnsmasq.conf /etc/dnsmasq.conf.orig``

`sudo nano /etc/dnsmasq.conf`

0000000000000000000000000000000000

**Vervolgens moeten we nog een aantal dingen toevoegen in het bestand genaamd 'hostapd.conf'**

`sudo rfkill unblock wlan`

`sudo nano /etc/hostapd/hostapd.conf`

000000000000000000000000000000000000

**Tenslotte rebooten we de Raspberry pi en zal je nu je Raspberry pi zien als netwerk**

`sudo systemctl reboot`

`sudo reboot µ`

0000000000000000000000000000000000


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

**Ga terug naar je webbrowser en login met de gegevens die je net gebruikt hebt om de MySQL database en user aan te maken en je komt op dit scherm terecht**

![foto 1](https://user-images.githubusercontent.com/61274077/98818706-34ec6280-242c-11eb-9a02-1cc683a84c29.png)

**Het laatste wat we nu nog moeten doen is de map koppelen aan onze OwnCloud waarin onze video's in terechtkomen. Dit doen we door eerst een lijn code aan de map 'config.php' toe te voegen**

`sudo nano /var/www/htm/owncloud/config/config.php`

![foto 3](https://user-images.githubusercontent.com/61274077/98818932-85fc5680-242c-11eb-8ca8-ff417aa9c049.png)

**Tenslotte gaan we naar terug de OwnCloud en gaan we naar oplsaglimiet en maken we daar een externe opslag aan**

![foto 2](https://user-images.githubusercontent.com/61274077/98818781-4df51380-242c-11eb-9331-7a3b69a9524c.png)

5. alles is nu inorde. Je kan altijd nakijken of alle config bestanden correct zijn aangepast. Hieronder vind je een link met alle config bestanden en hoe ze eruit moeten zien 

[Lijst config bestanden](https://github.com/RubenDeLeeuw/Raspberry-Pi-IoT-Vogelhuisje-NL-/tree/main/Config%20bestanden)



