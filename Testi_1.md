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
 
  * Käyttötapaus: [Usecase_1_2](Usecase_1_2)
  * Ominaisuus: [ominaisuus 3](ominaisuus 3)

### Alkutilanne (Pre-state): 

esim 1: Palvelu saavutettavissa, Käyttäjätili aktivoitu ja käyttäjä on kirjautunut sisään.

### Testiaskeleet (Test Steps)


| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Anna uusi kaksi merkkiä liian lyhyt salasana | Järjestelmä herjaa kelvottomasta salasanasta |
| 2. Anna uusi kelpo salasana | Järjestelmä toteaa salasanan sopivaksi |
| 3. Uusi salasana otetaan käyttöön | |
| 4. Kirjaudu sisään käyttäen uutta salasanaa | kirjautuminen onnistuu |


### Huomioitava testin aikana

 * *Huomioi:* Järjestelmä tallentaa uuden salasanan välittömästi.

### Testin lopputilanne (End-State)

 - salasanan vaihto onnistui

### Testin "tuomio"/tulos (Pass/Fail Criteria):

esim 1:

PASS Uusi salasana on otettu käyttöön ja se on vaatimusten mukainen.

FAIL Uuden salasanan käyttöönotto epäonnistuu tai järjestelmä hyväksyy kelpaamattoman salasanan.
