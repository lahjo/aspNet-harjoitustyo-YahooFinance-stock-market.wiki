### Ohjelma lyhyesti
Ohjelmalla on mahdollista hakea yrityksen finanssi tietoja viiden vuoden ajalta ja saada yrityksen osakemarkkina tietoja maksimissaan kuluneen vuoden ajalta. Ohjelma myös etsii samalla valittuun yritykseen koskevia uutisia ja analysoi uutisen mielipide sävyn (Sentiment analysis) ja samalla poimii tärkeimpiä avainsanoja ja analysoi niiden relevanssin uutiseen.

Ohjelmassa on pyritty käyttämään mahdollisimman paljon julkisia ja avoimia Application programming interfaceja jotta käytännössä ohjelmasta on mahdollista ottaa haluttu luokka ja implementoida se toiseen ohjelmaan ilman että tarvitsee hankkia erillisiä Application programming interface avaimia.

Ohjelma on deployjattu Microsoftin azure pilvipalveluun jossa se pyörii omana ohjelmanaan web application muodossa. Halutessaan ohjelmaa voi kokeilla seuraavasta linkistä:

http://finance-asp.azurewebsites.net/

--------------------------------------------------------------------------------------------------------------------
### Asennus & Järjestelmä vaatimukset
Mikäli ohjelmaa ajetaan localisti visual studion kautta riittää pelkkä repositorin cloonaaminen ja avata projekti tiedosto. Repositorissa tulee mukana kaikki vaaditut kirjastot ja tiedostot ohjelman täysimittaisen ajaamiseen.

Mikäli ohjelman haluaa deployjata Microsoftin azureen pitää index.aspx tiedoston nimi vaihtaa Default.aspx:si koska asp.net:ssä aloitus sivu Default nimellä index nimen sijaan. Deployjaaminen azureen onnistuu esim visual studion avulla jossa projektin kohdalla valitan publish jonka jälkeen valitaan haluttu pushaus tapa kuten esim ftp tiedoston siirto tapa.

![visual studio publish ftp](https://github.com/lahjo/aspNet-harjoitustyo-YahooFinance-stock-market/blob/master/wiki-kuvat/pub.png)

Asetuksissa annetaan azuren web aplication ftp osoite, käyttäjä nimi, salasana ja loppu urli. Visual studio push projektin azureen ja avaa lopuksi selaimen.

![ftp asetukset](https://github.com/lahjo/aspNet-harjoitustyo-YahooFinance-stock-market/blob/master/wiki-kuvat/pub01.png)


Mikäli azuressa ei vielä ole nostettu web applicationia pystyyn voi sen myös tehdä visual studion kautta ja samalla pushata projektin azureen.

Azureen myös voi luoda CI ketjun jossa azure hakee github repositorista automaattisesti uuden koodin joka voidaan testata ja lopuksi buildata pilveen.

### Ohjelmisto
Ohjelmaan ei saatu toteutettua kaikkea mitä alkusuunitelmaan oli listattu. Ohjelman alkuperäisestä suunitelmasta saatiin toteutettua tiedon haku kannasta sekä datan käsittely työpöytäpuolella.

Toteutumatta jääneiden ominaisuuksia oli veikkaus sivustojen kertoimien haku ohjelmaan, koska miltein jokainen veikkaus sivusto käytti flash pohjaista palveua ja näin ollen sivuston crawlaus oli hankalaa koska ohjelman olisi pitänyt tunnistaa milloin kontentti on latautunut sivulle ennekuin data olisi otettu talteen sivulta.

Tietokanta haku Linqu:lla jätettiin toteuttamatta ja jouduttiin korvaamaan json parseauksella koska kyseiseen tietokantaan ei saatu yhdistettyä ulkopuolelta.

### Toteutettu käyttöliittymä
<img src="https://github.com/lahjo/Windows-ohjelmointi-harjoitustyo-IMGLMM/blob/master/kuvat/main1.PNG" width="450">
<img src="https://github.com/lahjo/Windows-ohjelmointi-harjoitustyo-IMGLMM/blob/master/kuvat/main2.PNG" width="450">
<img src="https://github.com/lahjo/Windows-ohjelmointi-harjoitustyo-IMGLMM/blob/master/kuvat/gameInfo.PNG" width="450">

### Bugit & Jatkokehitys
Tietoiset bugit liittyy tietokantaan. Tietokanta suunitelma on ontuva ja pitäisi suunitella uusiksi sekä ohjelmaan pitäisi saada tietokanta johon voidaan yhdistää suoraan.

Jatkokehityksenä parantaa käyttöliittymä paremmaksi ja saada parempi ratkaisu nykyiseen tiedon hallintaan.

### Loppuajatukset
Kulunut aika tunteina lähentelee 110 h yhteensä (55h/hlo). Harjoitustyössä opetti että kannataa tutkia kaikki toiminallisuudet palveluissa ennekuin alkaa rakentaa sen varaan ohjelmistoa.


