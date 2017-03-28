# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Testitapaukset]()
* [Lähteet]()

## Johdatus

Vaatimusmäärittelyn aiheena on opinnäytetyön arviointi palvelu, jonka tarkoitus on helpottaa opinnäytetyön arviointia ja palautusta.

### Palvelukuvaus

Netissä toimiva palvelu, jonka tarkoitus on helpottaa opinnäytetyön palautusta ja arviointia.


### Vaatimusmäärittelytyön tilaaja

Karo Saharinen

### Vaatimusmäärittelyn toimittaja

Topias Tonteri

## Asiakastarina

Oppilas kirjautuu palveluun tunnuksillaan ja ehdottaa opinnäytetyön aihetta koulutusvastaavalle, joka hyväksyy tai hylkää ehdotuksen. Hyväksyttyä ehdotusta opiskelija alkaa työstämään. Kun työ on saatu jonkinlaiseen vaiheeseen opiskelija lataa työnsä palveluun ja näkee sieltä ohjaajilta kommentteja ja parannusehdotuksia. Kun työ on valmis opinnäytetyö arvioidaan palvelua käyttämällä ja opiskelija näkee ketkä kaikki ovat jo arvioineet työnsä (1. ohjaaja, 2. ohjaaja, koulutusvastaava,vertainen ja itsearvio.) ja hyvällä tuurilla opiskelija valmistuu.

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

[Asiakasprofiili 1](https://github.com/K2381/Ohjelmistosuunnittelu-ja-testaus/wiki/Asiakasprofiili-1)
<br>
[Asiakasprofiili 2](https://github.com/K2381/Ohjelmistosuunnittelu-ja-testaus/wiki/Asiakasprofiili-2)
<br>
[Asiakasprofiili 3](https://github.com/K2381/Ohjelmistosuunnittelu-ja-testaus/wiki/Asiakasprofiili-3)
<br>
[Asiakasprofiili 4](https://github.com/K2381/Ohjelmistosuunnittelu-ja-testaus/wiki/Asiakasprofiili-4)
<br>
[Asiakasprofiili 5](https://github.com/K2381/Ohjelmistosuunnittelu-ja-testaus/wiki/Asiakasprofiili-5)
<br>
[Asiakasprofiili 6](https://github.com/K2381/Ohjelmistosuunnittelu-ja-testaus/wiki/Asiakasprofiili-6)



## Sidosryhmäkuva (Stakeholder map)



![](https://i.imgur.com/i3Bmtz5.png)

## Asiakaspolku (Customer Journey)

### Touchpoint kuva

![](https://i.imgur.com/F5AD0OC.png)

Asiakaspolku oppilaan näkökulmasta (Asiaskasprofiili 1)

![](https://i.imgur.com/BF9ZlBo.png)

## Yleiset käyttötapaukset (General Use Cases)


![]()

| Käyttötapaus | Linkki |
|:-:|:-:|
| Opinnäytetyön arviointi | [Use Case 1](https://github.com/K2381/Ohjelmistosuunnittelu-ja-testaus/wiki/Use-Case-1) |
| Opinnäytetyön lataus palveluun | [Use Case 2](https://github.com/K2381/Ohjelmistosuunnittelu-ja-testaus/wiki/Use-Case-2) |



## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)



| Id | Vaatimuksen kuvaus | kategoria | 
|:-:|:-:|:-:|
| GENREQ001 | Ohjelmalla ei voi arvioda kuin kerran yhtä aihealuetta. | Yleinen | 
| GENREQ002 | Ohjelma on mahdollista saada englanniksi,suomeksi ja ruotsiksi. Suomi kuitenkin oletettuna kielenä. | Yleinen |  
| GENREQ003 | Ohjelma näyttää ketkä ovat työn jo arvioineet. | Yleinen |
| GENREQ004 | Työn tekijä pystyy katsomaan jo saatuja arvosanoja työstään. | Yleinen | 
| GENREQ005 | Palvelun tulee olla käytettävissä 24/7 | Yleinen |




## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)



| Id | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|
| REQ001 | Mahdollinen "Help" valikko | Toiminnallinen |  
| REQ002 | Palvelu toimii vähintään internet explorer,mozilla firefox ja google chrome selaimilla. | Toiminnallinen | 
| REQ003 | Palvelu toimii vähintään windows, android ja IOS puhelimilla. | Toiminnallinen |
| REQ004 | Palveluun pitää pystyä kirjautumaan sisään. | Toiminnallinen |
| REQ005 | Palvelussa voi palauttaa unohtuneen salasanan | Toimminnallinen |  

 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)


### Suorituskyky? (Performance)



| Id | Vaatimuksen kuvaus | kategoria | 
|:-:|:-:|:-:|
| REQ00x | Järjestelmän tulee pystyä hallitsemaan vähintään 100 yhtäaikaista käyttäjää. | Suorituskyky |
| REQ00x | Järjestelmän tulee toimia enintään 700ms vasteajalla | Suorituskyky |


### Luotettavuus?



| Id | Vaatimuksen kuvaus | kategoria | 
|:-:|:-:|:-:|
| REQ00x | Tietoja voi katsoa vain ne joilla on siihen oikeus. | Luotettavuus |



### Tietoturva?


| Id | Vaatimuksen kuvaus | kategoria | 
|:-:|:-:|:-:|
| SEC001 | SSL-Sertifikaatti  | Tietoturva |
| SEC002 | Palvelu käyttää salattua yhteyttä | Tietoturva |
| SEC003 | Palvelu käyttää kaksivaiheista vahvistusta | Tietoturva | 
| SEC004 | Salasana palveluun tulee käyttää vähintään yhtä isoa kirjainta ja erikoismerkkiä. | Tietoturva | 
| SEC005 | Salasana pitää olla vähintään 10 merkkiä pitkä. | Tietoturva |


### Käytettävyys


| Id | Vaatimuksen kuvaus | kategoria | 
|:-:|:-:|:-:|
| REQ00x | Palvelu skaalautuu pienempiinkin näyttöihin esimerkiksi puhelimen näyttö. | Käytettävyys | 



## Palvelu MockUp-prototyyppi




![](https://i.gyazo.com/3219d9079cf9ad38436acd46a930918c.png)

[Prototyyppi](https://www.fluidui.com/editor/live/livePreview/cF82TnZNeTV2bU5NZGlNNFRXczlmVUtLcXNOQjJHUW1YdQ==)

## Tärkeimmät tunnistetut ominaisuudet (Features)



| Ominaisuus |
| :-: |
| [Ominaisuus 1](https://github.com/K2381/Ohjelmistosuunnittelu-ja-testaus/wiki/Ominaisuus-1) |
| [Ominaisuus 2](https://github.com/K2381/Ohjelmistosuunnittelu-ja-testaus/wiki/Ominaisuus-2) | 
| [Ominaisuus 3](https://github.com/K2381/Ohjelmistosuunnittelu-ja-testaus/wiki/Ominaisuus-3) |


## Testitapaukset

| Testi |
| :-: |
| [Palveluun kirjautuminen](https://github.com/K2381/Ohjelmistosuunnittelu-ja-testaus/wiki/Testitapaus-1) |
| [Salasanan vaihto](https://github.com/K2381/Ohjelmistosuunnittelu-ja-testaus/wiki/Testitapaus-2) |
| [Kielen vaihto](https://github.com/K2381/Ohjelmistosuunnittelu-ja-testaus/wiki/Testitapaus-3) |
| [Opinnäytetyön lataaminen palveluun](https://github.com/K2381/Ohjelmistosuunnittelu-ja-testaus/wiki/Testitapaus-4) |
| [Unohtuneen salasanan vaihto](https://github.com/K2381/Ohjelmistosuunnittelu-ja-testaus/wiki/Testitapaus-5) |




### Dokumentit, standardit ja lähteet



*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 


