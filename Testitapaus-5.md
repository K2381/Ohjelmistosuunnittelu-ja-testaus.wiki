### Testitapaus ID  : TCID1237

  * Testitapauksen suunnittelija: Topias Tonteri
  * Testitapauksen hyväksyjä: Topias Tonteri
  * Luontipvm : 12.03.2017

### Päivityshistoria

* versio 0.1 - 12.03.2017 - Topias Tonteri - testitapaus luotu
* versio 0.1 - 12.03.2017 - Topias Tonteri - testitapaus testattu
* versio 0.1 - 12.03.2017 - Topias Tonteri - testitapaus Hyväksytty


### Testitapauksen kuvaus

Unohtuneen salasanan vaihto

### Lähde testille



* | REQ005 | Palvelussa voi palauttaa unohtuneen salasanan |

### Alkutilanne (Pre-state): 

* Käyttäjä on rekistöröitynyt palveluun, mutta ei muista salasanaa

### Testiaskeleet (Test Steps)


 1. Step
* Käyttäjä painaa "unohditko salasanan" painikkeesta
 2. Step 
* Käyttäjä kirjoittaa saman sähköposti osoitteen sähköposti laatikkoon
 3. Step 
* Käyttäjä painaa palauta painikkeesta
 4. Step 
* Käyttäjä seuraa sähköposti viestissä saamiaan ohjeita
 5. Step 
* Käyttäjä yrittää kirjautua uudestaan palveluun uudella salasanallaan
 6. Step 
* Käyttäjä pääsee kirjautumaan sisään onnistuneesti

 


### Testin lopputilanne (End-State)

Käyttäjä saa onnistuneesti nollattua salasanansa ja pääsee kirjautumaan palveluun.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS
