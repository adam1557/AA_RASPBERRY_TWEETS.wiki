# **Témaválasztás**
Projektünknek témájaként azért egy Twitter-bot elkészítését választottuk, ugyanis számunka a [Mikroelektromechanikai rendszerek](https://szelearning.sze.hu/mod/page/view.php?id=163542) tantárgyig ismeretlen volt a Raspberry Pi világa, így érdekesnek és lehetőségekkel telinek találtuk a Twitter fejlesztői fiókhozzáféréssel és a kis mikroszámítógép kombinációjával megnyíló lehetőségek tárházát.



# **Tervezési fázis**
## **Melyik Raspberryt válasszuk?**
Az első kérdésünkre sokáig kerestük a választ, ugyanis ez egy többismeretlenes egyenletnek bizonyult. A járványhelyzet végett kialakult chip-hiány azzal a negatív hatással volt a tervezésünkre, hogy Magyarországon a Webshopok 95%-a nem rendelkezett egyáltalán Raspberryvel, a maradék 5% is csak 2022-es szállít tudott garantálni. Így maradt a Facebook Marketplace, a Jófogás, és a Hardverapró. Több mint 8 eladóval való konzultáció után sikerült egyet vásárolnunk, mégpedig egy Raspberry Pi Zero W -t, amiben a külön modul nélkül használható a Bluetooth és a Wi-Fi szolgáltatás.

![Raspberry Pi Zero W](https://cdn.prohardver.hu/dl/cnt/2017-02/135638s.jpg)

## **Hardver és Szoftver specifikációk**
### Tápegység
Szükségünk volt egy tápra, amiből mindenképpen az eredetit szerettük volna megvásárolni, és nagy szerencsénkre gyorsan találtunk is egyet. 


![Tápegység](https://www.hestore.hu/images/comp/full/UDQgSVNQUlU.jpg)
### SD kártya - 32GB
Ugyan az AA_RASPBERRY_TWEETS robotunkon futó _**Raspberry Pi OS**_ telepítéséhez és használatához elég lett volna egy kisebb is, de mi a tesztek és a képek tárolása miatt egy 32GB-os beszerzése mellett döntöttünk.

![SD kártya](https://ce8dc832c.cloudimg.io/v7/_cdn_/22/4C/B0/00/0/771106_1.jpg?width=640&height=480&wat=1&wat_url=_tme-wrk_%2Ftme_new.png&wat_scale=100p&ci_sign=246ed40d184d275058529fdf8b3c80948c703895)
### Kamera modul - Raspberry cam v1.2
A kezdeti internetről letöltött képek adatbázisban való tárolása, és azok meghívása majd Twitter posztolása ötletet elvetettük, és beépítettünk egy kamera modult, ugyanis úgy gondoltuk ez pozitívabb hatást kelthet majd, és talán jobban tükrözi az órán megszerzett ismeretek használatát.

![Raspberry Cam V1.2 ](https://images.squarespace-cdn.com/content/v1/59b037304c0dbfb092fbe894/1569785609730-ZNHUH6VNXQYN74XLDHIT/picamera_front.JPG?format=2500w)
### Szenzor - AM2302-DHT22
Emellett a viszonylag gyors, és pontos hőmérséklet és páratartalom mellett döntöttünk, ugyanis sok helyen ajánlották, és előszeretettel használják világszerte Raspberryvel kapcsolatos projektekhez.

![Am2302-DHT22 szenzor](https://s13emagst.akamaized.net/products/29628/29627209/images/res_f5db6815244d496155752d671737b280.jpg)
### "Gépház"->Tok
Az alapgép vásárlásakor járt hozzá egy tok is, azonban ehelyett egy másikat kellett beszereznünk, amit később a "felmerülő problémák" címszó alatt kifejtünk.


![Tok](https://cdn.prohardver.hu/dl/upc/2021-10/1091085_39c83ed1-ed1e-4588-8197-6844f6d616d3_jpg.jpg)
### Mini HDMI to HDMI átalakító
A Raspberry Pi Zero W-n egy Mini HDMI port található, így a monitorhoz való csatlakoztatás végett szükségünk volt egy átalakítóra.


![Mini HDMi to HDMi](https://3.pcx.hu/pcx_upload/termek-kepek/11/b/AkygaAK-AD-04HDMI-miniHDMItalakt_1.jpg)
### USB HUB - Gembird UHB-OTG-02 OTG 3 portos USB2.0 HUB
A kis Twitter robotunkon csak egyetlen USB-C port volt, azonban mi szerettünk volna csatlakoztatni hozzá billentyűzetet és egeret is, így szükségünk volt egy USB HUB-ra, ami egy USB-C-ből 2 USB-A és egy USB-C töltőhellyel rendelkezik. (Így már Pendriveot is tudtunk csatlakoztatni)


![USB-HUB](https://2.pcx.hu/pcx_upload/termek-kepek/74/b/GembirdUHB-OTG-02OTG3portosUSB2.0HUB_1.jpeg)
### Twitter fejlesztői fiók igénylése
A lehetőség mindenki számára adott, a következő: [Twitter fejlesztő leszek](https://developer.twitter.com ) linre kattintással. Az előző mondat kiegészítéseként, egy pár éve itt a lépések véget is értek, azonban számos visszaélés történt a Twitter jelentései szerint, így megszigorították az igénylést, számos kérdésre kell válaszolni.

Például: Mire lesz használva a fejlesztői hozzáférés? Milyen adatokat fogunk gyűjteni? Iskolai vagy magáncélú projekt? stb...

A kérelmünk benyújtás után, nekünk 3 munkanapon belül elfogadásra került, azonban hallottunk olyanról is ahol akár egy hetet is igénybe vett a felülvizsgálat.

![Twitter fejlesztoi fiok](https://miro.medium.com/max/1838/1*gRuxCZ9OMORkBWy8PiNU1g.png)

### Raspberry Pi OS
Maga az operációs rendszer telepítése egyszerű, csupán egy SD kártya olvasására alkalmas laptop szükséges hozzá. Az OS letölthető ingyenesen a [raspberrypi.com](https://www.raspberrypi.com/software/operating-systems/) oldalról, telepítése pedig egyszerű: [Telepítési lépések](https://namerre.hu/raspberry-pi-os-operacios-rendszer-telepitese-a-raspberry-pi-mini-pc-re/)


![Raspberry pi operating system](https://www.techcoil.com/blog/wp-content/uploads/Raspbian-Buster-first-time-setup-wizard-animation.gif)
# **Felmerülő problémák**
1. **Chip hiány**, így a beszerzés körülményessé vált.
2. Az eredeti tokba a kamerát nem tudtuk volna beépíteni, így egy másik, direkt erre a célra lévő tokot választottunk.
3. A Mini HDMI porthoz, hogy tudjunk csatlakozni a monitorunkhoz, szükségünk volt egy Mini HDMI to HDMI átalakítóra. Továbbá az átalakítónk és az új tokunk nem volt kompatibilis, így abból le kellett faragnunk, hogy működés közben többé ne csúszhasson ki.
4. Az egy USB-C port kevésnek bizonyult, az egér, billentyűzet, pendrive csatlakoztatása végett szükségünk volt egy USB HUB-ra.

# **Rendszerkövetelmények**
A Twitter posztolás miatt internetkapcsolat szükséges a működéshez.
Továbbá néhány feltételnek teljesülnie kell ahhoz, hogy a kódunk működhessen:


`coverage==3.6.0`


`requests>=2.1.0`


`requests_oauthlib>=0.4.0`


`python-coveralls==2.1.0`


`nose-cov==1.6`


`responses==0.3.0`


`six>=1.10.0`


`PySocks>=1.5.7`

# **Összeszerelés/Áramköri rajzok**
### Tok
A Raspberryt könnyen beillesztettük a tokba, csak bele kellett pattintani.
### Kamera
A CSI portba való illesztése, és a Raspberry bekapcsolása után a "Raspberry Pi Configuration utility" menüben engedélyezni kellett a kamera hozzáférést, ugyanis az alapértelmezetten letiltásra került, majd a konzol megnyitása után a `raspistill -o image.jpg` paranccsal tesztelhető is újonnan beszerelt kameránk.
### Szenzor - AM2302-DHT22
Az összekötése nem volt nehéz dolog, azonban előtte szükségünk volt a lábak nyáklapra való forrasztására is, amit ezután a tutorial videó után könnyen abszolváltunk is. [Forrasztás TUTORIAL](https://www.youtube.com/watch?v=LH3E0l8aSqM)


### Szenzor csatlakoztatása:


![Szenzor csatlakoztatása:](https://i.stack.imgur.com/publF.jpg)



Raspberry Pi Zero W pin kiosztása


![Raspberry Pi Zero W pinout](https://www.seeedstudio.com/blog/wp-content/uploads/2019/11/image-18.png)

**# Kód részletezése**


`#-*- coding: utf-8 -*-` -->UTF-8 kódolás az ékezetek miatt


`import sys` -->Konstansokkal, Funkciókkal, Metódusokkal kapcsolatos segítséget nyújt a Python fordítójának.


`from twython import Twython` --> Twitter API-hoz használható csomag [->TWYTHON<-](https://twython.readthedocs.io/en/latest/)


`import Adafruit_DHT` --> DHT szenzorokhoz, többek közt AM2302-DHT22 szenzorunkhoz használható. [->ADAFRUIT-GIT<-](https://github.com/adafruit/Adafruit_Python_DHT)


`import tweepy` --> Python könyvtár TWITTERHEZ [->TWEEPY<-](https://www.tweepy.org)


`from subprocess import call` --> Call metódus használata végett szükséges


`from datetime import datetime` -->Dátum használatához szükséges


`API_KULCS = 'WhBF8H3Q4uIcQSCEnfDbV2gUn'` --> Twitter nyilvános API kulcs


`API_KULCS_TITKOS = 'Qw25YmYlk1SMwB7GTjxProRXrU6bRApeik7C7h37IdBpbh7icU'` --> Twitter titkos API kulcs


`HOZZAFERES_KULCS = '2762628255-l5f7d7sxqyyoK0PR4gbMCQzSz6RFvQN0L9rqwnI'` --> Twitter nyilvános hozzáférési kulcs


`HOZZAFERES_KULCS_TITKOS = 'b5K30HuugSCi1IAQ6jQZZi8u2wQMjbjFJGNRDc0MmlEBy'` --> Twitter titkosAPI kulcs


`api=Twython(API_KULCS,API_KULCS_TITKOS,HOZZAFERES_KULCS,HOZZAFERES_KULCS_TITKOS)`


`sensor=22`


`pin=4`


`h, t = Adafruit_DHT.read_retry(sensor,pin)` --> Szenzorunkról való hőmérséklet és páratartalom beolvasása, a 4-es pinről, a szenzorunk pedig DHT22-es(fentebb)


`BEV=('AZ AA_RASPBERRY_TWEETS ISMÉT JELENTKEZIK:\n\n')`


`FO= ('A hőmérséklet: {0:0.1f} celsuius-fok, a páratartalom: {1:0.1f}%.'.format(t,h))`


`i = datetime.now()`


`datum_most = i.strftime('%Y%m%d-%H%M%S')` -->dátumból string típusúvá alakítás.


`fenykep_nev = datum_most + '.jpg'`


`cmd = 'raspistill -t 500 -w 1024 -h 768 -o /home/pi/' + fenykep_nev` --> fénykép készítése, tárolása, elnevezése


`call ([cmd], shell=True)`


`auth = tweepy.OAuthHandler(API_KULCS, API_KULCS_TITKOS)`


`auth.set_access_token(HOZZAFERES_KULCS, HOZZAFERES_KULCS_TITKOS)`


`api = tweepy.API(auth)`


`foto_eleresiut = '/home/pi/' + fenykep_nev` --> fénykép hozzáférési útvonala


`BEF = '\n\nA TWEET alján található  pillanatkép az AA_RASPBERRY_TWEETS állomáson  lett megörökítve, az alábbi dátummal: ' + i.strftime('%Y/%m/%d %H:%M:%S')`


`api.update_with_media(foto_eleresiut, status=BEV+FO+BEF)` --> update_with_media lehetővé teszi a szöveg mellett a kép hozzáadását, míg a sima update csupán a szöveg hozzáadását engedi.

# **Működés közben**
Egy szobahőmérsékleti és egy szabadlevegős működési megvalósulást teszteltünk, amelyek eredményei a következők lettek:  


### Szobahőmérsékleti teszt:


![Szobahőmérsékleti teszt1](https://i.imgur.com/8psHz58.png)


### Szabadlevegős teszt:


![Kinti teszt](https://i.imgur.com/Ux6SjoV.png)


### Vagy tekintsd meg Twitteren: [->KATT<-](https://twitter.com/Adamcapitain)


