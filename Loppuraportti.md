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

Azureen myös voi luoda CI ketjun jossa azure hakee github repositorista automaattisesti uuden koodin joka voidaan haluttujen testienläpi ja lopuksi buildata pilveen.

--------------------------------------------------------------------------------------------------------------------
### Ohjelmisto


### Toteutettu käyttöliittymä


### Bugit & Jatkokehitys


### Loppuajatukset


