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

Asetuksissa annetaan azuren web aplication ftp osoite, käyttäjä nimi, salasana ja loppu urli. Visual studio pushaa projektin azureen ja avaa lopuksi selaimen.

![ftp asetukset](https://github.com/lahjo/aspNet-harjoitustyo-YahooFinance-stock-market/blob/master/wiki-kuvat/pub01.png)


Mikäli azuressa ei vielä ole nostettu web applicationia pystyyn voi sen myös tehdä visual studion kautta ja samalla pushata projektin azureen.

Azureen myös voi luoda CI ketjun jossa azure hakee github repositorista automaattisesti uuden koodin joka voidaan haluttujen testienläpi ja lopuksi buildata pilveen.

--------------------------------------------------------------------------------------------------------------------
### Ohjelmisto & Toiminta
Ohjelma ja luokat on pyritty rakentamaan palapemiäisiksi osiksi, jotta ylläpitäminen ja mahdollinen ohjelman osan poistaminen tai päivittäminen olisi helpompaa.

![code map](https://github.com/lahjo/aspNet-harjoitustyo-YahooFinance-stock-market/blob/master/wiki-kuvat/codeMap.png)

Ohjelmassa pääasiallisena Application programming interfacena käytetännn Yahoon tarjoamaa YQL rajapintaa, mutta tueksi on laitettu Googlen finance rajapinta siltä varalta jos Yahoon rajapinta kaatuu tai antaa vajaavaista tietoa.
Yahoosta tai Googlesta haetaan osakeyhtiön osakekurssi, päivän ylin ja alin osake heilahdus sekä haetaan yrityksen markkina-arvo. Samalla myös noudetaan yrityksen osake kurssi tiedot maksimissaan vuoden ajalta. Tämä siitä syystä koska Application programming interface on julkinen rajapinta jossa on rajoitettu kutsu määrä ja tätä kutsumäärää pyritään pitämään mahdollisimman alhaisen mutta silti saada tarvittava tieto.

![Osake kurssi](https://github.com/lahjo/aspNet-harjoitustyo-YahooFinance-stock-market/blob/master/wiki-kuvat/quote.png)
![Mennyt osake kurssi](https://github.com/lahjo/aspNet-harjoitustyo-YahooFinance-stock-market/blob/master/wiki-kuvat/chartHistoricData.png)

Ohjelma hakee uutiset Yahoon RRS feedistä jonka jälkeen feedi parsetaan ja listataan sivustolle. Uutiset heitetään IBM bluemixiin jossa niille tehdään Sentiment analyysi sekä etsitään tärkeimmät avainsanat jonka jölkeen saatu tulos liitetään kuhunkin uutiseen.

![uutiset](https://github.com/lahjo/aspNet-harjoitustyo-YahooFinance-stock-market/blob/master/wiki-kuvat/news.png)

![avainsanat](https://github.com/lahjo/aspNet-harjoitustyo-YahooFinance-stock-market/blob/master/wiki-kuvat/keywords.png)

Yrityksen tuotiedot haetaan Morningstar's rajapinnasta ja tiedot esitetään sivustolla taulukko muodossa sekä kaaviona.

![Tulot](https://github.com/lahjo/aspNet-harjoitustyo-YahooFinance-stock-market/blob/master/wiki-kuvat/incomeStatement.png)

Haku toiminto on toteutettu Markit On Demand Application programming interfacen avulla josta noudetaan tekstikenttään suotetyn tekstin mahdollisia yritys ehdottuksia.

![Haku](https://github.com/lahjo/aspNet-harjoitustyo-YahooFinance-stock-market/blob/master/wiki-kuvat/search.png)

Viimeinen Application programming interface jota on käytetty on DBpedian josta noudetaan yrityksen lyhyt kuvaus.

--------------------------------------------------------------------------------------------------------------------
### Jatkokehitys
Mahdollisina jatkokehityksinö voisi olla oman tietokannan pystytys johon tieto kerättäisiin data mining tyyppiseen data lake ajattelu mallin tapaan, näin myös Application programming interfacejen jatkuva kysely ja kuormitus vähenisi koska tieto saataisiin omasta tietokannasta ja vain uusi data louhittaisiin Application programming interfacejen avulla omaan tietokantaan.

Myös ohjelmaan voisi lisätä osake hakua rajapinnan laajutta, tällä hetkellä ei välttämättä esim Helsingin pörssiin kuuluvien yhtiöiden tietoja saada noudettua toivotulla tavalla koska käytetyt Application programming interfacet ovat suuntautuneita Amerikan pörssiosake kurssi seurantaan pääsääntöisesti.

--------------------------------------------------------------------------------------------------------------------
### Loppuajatukset
Itse olen tyytyväinen lopputulokseen ja harjoitus oli sopivan haastava eri Apien hallinnan kannalta ja datan esittämisestä Single page tyyppiselle ohjelmalle.

Tunteja tyhön käytetty keskimäärin noin 40h.

