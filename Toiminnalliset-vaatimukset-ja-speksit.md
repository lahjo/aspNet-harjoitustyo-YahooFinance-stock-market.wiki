## Harjoitustyö suunnitelma
Harjoitustyönä on tarkoitus tehdä pörssiosakkeiden seuranta sivusto. Sivustto rakentuu Asp.net frameworkkin ympärille ja pörssiosakekurssit haetaan Yahoon finance REST API:a hyödyntäen. Muitakin mahdollisia REST API:a voidaan käyttää mikäli ne koetaan hyödyllisiksi. Harjoitukseen lisätään oma tietokanta joka sisältää pörsissä olevat yritykset ja näiden lyhenne symboolit. Api:sta saatu data lopussa analysoidaan ja näytetään dashboard tapaisella sivulla.

## Tärkeimmät toiminnallisuudet & Ohjelmistoarkkitehtuuri kaavio
Ohjelmiston tärkeimpiä ominaisuuksia on saada tietoa halutun yrityksen tämänhetkisen osakekurssista, päivän heilahtelu eli siis päivän ylin ja alin osakekurssi sekä kuukausi katsaus kuluneesta kuukaudesta joka esitettään graafisesti dasboardi:ssa. Saatu datan analysoidaan ja sitä vertaillaan aiempiin pörssitietoihin.

Alla olevassa kuvassa on käyttötapauskaaviolla kuvastettu tärkeimpiä ominaisuuksia
![](https://github.com/lahjo/aspNet-harjoitustyo-YahooFinance-stock-market/blob/master/wiki-kuvat/useCase.png)

Alla olevassa kuvassa on kuvastettu yksinkertaistettu versio ohjelman toiminnallisuudesta

![](https://github.com/lahjo/aspNet-harjoitustyo-YahooFinance-stock-market/blob/master/wiki-kuvat/toiminta.png)


Alla olevassa arkkitehtuuri kaaviossa on kuvastettu ohjelmassa käytettäviä sovellusrajapintoja ja frameworkejä
![](https://github.com/lahjo/aspNet-harjoitustyo-YahooFinance-stock-market/blob/master/wiki-kuvat/arkkitehtuuri.png)


### Tietokanta
Ohjelman oma tietokantaa tarvitaan yritysten nimien ja pörssi symbolien tallentamiseen. Tietokanta on MySQL pohjainen ja sisältää yhden taulun  johon tarvittava tieto saadaan tallennettua

![](https://github.com/lahjo/aspNet-harjoitustyo-YahooFinance-stock-market/blob/master/wiki-kuvat/database.png)

### Mockup
![](https://github.com/lahjo/aspNet-harjoitustyo-YahooFinance-stock-market/blob/master/wiki-kuvat/mockup.png)

### Aikataulutus
Ohjelmaan pyritään käyttämään kurssin loppuaika ja lisätään ominaisuuksia aikarajan puitteissa.
Kyseisen harjotustyöhön vaativa aika on arviolta noin 90 tuntia.

#### Lisäominaisuudet
Lisäominaisuuksina mikäli on aikaa sovellukseen lisätään uutisten haku yrityksen perusteella jotka näytetään omassa sarakkeessaan pörssikurssin yhteydessä. Alkeellista kurssien ennakointia olemassa olevan datan perusteella.

