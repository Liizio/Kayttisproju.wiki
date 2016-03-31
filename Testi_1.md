### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Liizio
  * Testitapauksen hyväksyjä: Anttuov
  * Luontipvm : 31.03.2016

### Päivityshistoria

* versio 1.0 - 31.03.2016 - Liizio - testitapaus luotu

### Testin kuvaus

Tarkistetetaan salasanan vaihdon toiminta.

### Testin tavoite

Tarkistetaan, että järjestelmä hyväsksyy vain ja ainostaan oikeanlaisen salasanan, kun käyttäjä haluaa vaihtaa sen.

### Linkit
 
  * Käyttötapaus: [Usecase_1_2]()
  * Ominaisuus: [ominaisuus 3]()

### Alkutilanne (Pre-state): 

esim 1: Palvelu saavutettavissa, Käyttäjätili aktivoitu ja käyttäjä on kirjautunut sisään.

### Testiaskeleet (Test Steps)

esim 1:
Toista seuraavat testiaskeleet palvelun kuormitusasteilla 30%, 50% ja 80%

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Vaihda salasana käyttäjätilin asetuksissa | Järjestelmä tarkistaa salasanan sopivuuden |
| 2. Uusi salasana otetaan käyttöön | |
| 3. Kirjaudu sisään käyttäen uutta salasanaa | kirjautuminen onnistuu |


### Huomioitava testin aikana

 * *Huomioi:* Järjestelmä tallentaa uuden salasanan välittömästi.

### Testin lopputilanne (End-State)

esim 1:
 - salasanan vaihto onnistui


### Testin "tuomio"/tulos (Pass/Fail Criteria):

esim 1:

PASS Kirjaantumiseen kului aikaa =< 3 sekuntia

FAIL Kirjaantumiseen kului aikaa  > 3 sekuntia
