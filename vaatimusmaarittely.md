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
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus



### Palvelukuvaus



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



![](https://raw.githubusercontent.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/master/images/UseCase%20-%20Imgur.png)

| Käyttötapaus | Linkki | Muuta |
|:-:|:-:|:-:|
| Käyttötapaus LOREM IPSUM1 | [Use Case 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-kayttotapauskuvaus.md) | - |
| Käyttötapaus LOREM IPSUM2 | [Use Case 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-kayttotapauskuvaus.md) | - |
| Käyttötapaus LOREM IPSUM3 | [Use Case 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-kayttotapauskuvaus.md) | - |
| Käyttötapaus LOREM IPSUM3 | [Use Case 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-kayttotapauskuvaus.md) | - |
| Käyttötapaus LOREM IPSUM3 | [Use Case 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-kayttotapauskuvaus.md) | - |


## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)



| Id | Vaatimuksen kuvaus | kategoria | 
|:-:|:-:|:-:|
| GENREQ001 | Ohjelmalla ei voi arvioda kuin kerran yhtä aihealuetta. | Mikä osa-alue | 
| GENREQ002 | Ohjelma on mahdollista saada englanniksi,suomeksi ja ruotsiksi. Suomi kuitenkin oletettuna kielenä. | Mikä osa-alue |  
| GENREQ003 | Ohjelma näyttää ketkä ovat työn jo arvioineet. | Mikä osa-alue |
| GENREQ004 | Työn tekijä pystyy katsomaan jo saatuja arvosanoja työstään. | Mikä osa-alue | 
| GENREQ005 | Palvelun tulee olla käytettävissä 24/7 | Mikä osa-alue |




## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)



| Id | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|
| REQ001 | Mahdollinen "Help" valikko | Mikä osa-alue |  
| REQ002 | Palvelu toimii vähintään internet explorer,mozilla firefox ja google chrome selaimilla. | Mikä osa-alue | 
| REQ003 | Palvelu toimii vähintään windows, android ja IOS puhelimilla. | Mikä osa-alue |
| REQ004 | Palveluun pitää pystyä kirjautumaan sisään. | Mikä osa-alue | 

 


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
| REQ00x | Vaatimus? | Luotettavuus |
| REQ00x | Vaatimus? | Luotettavuus | 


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
| REQ00x | Vaatimus? | Käytettävyys | 
| REQ00x | Vaatimus? | Käytettävyys | 
| REQ00x | Vaatimus? | Käytettävyys | 
| REQ00x | Vaatimus? | Käytettävyys | 


## Palvelu MockUp-prototyyppi




![](https://openclipart.org/image/800px/svg_to_png/236916/1452485143.png&disposition=attachment)


## Tärkeimmät tunnistetut ominaisuudet (Features)



| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet



*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 


