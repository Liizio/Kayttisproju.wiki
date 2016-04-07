### Testitapaus ID  : TCID8888

  * Testitapauksen suunnittelija: anttuov
  * Testitapauksen hyväksyjä: Liizio
  * Luontipvm : 31.3.2016

### Päivityshistoria

* versio 0.1 - 31.3.2016 - anttuov- testitapaus luotu

### Testin kuvaus

esim 2: Testataan automaattisen ruuanjaon toimiminen tarkotetulla tavalla

### Testin tavoite

Tarkistetaan, että ruokalisälaite jakaa ruuan asetettuna päivänä ja kellonaikana.

### Linkit

  * Käyttötapaus: [Usecase_2_3](Usecase_2_3)
  * Ominaisuus: [ominaisuus-2](ominaisuus-2)

### Alkutilanne (Pre-state): 

Petcapsule-sovelluksessa ruokalisälaitteen hallinnassa

### Testiaskeleet (Test Steps)

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |

| 1. Aseta ruuanjako eilisille päivälle | Järjestelmä antaa virheilmotuksen |
| 2. Aseta ruuanjako samalle päivälle 5 minuuttia eteenpäin | Lisälaite jakaa ruuan viiden minuutin kuluttua |
| 3. Aseta ruuanjako huomiseksi klo 09:00 | Lisälaite jakaa ruuan huomenna klo 09:00 |


### Huomioitava testin aikana

 * *Huomioi:* Tarkka kellonaika milloin jakaminen alkaa. Jaon pitää tapahtua 1 minuutin sisään sovelluksessa asetettuun aikaan.

### Testin lopputilanne (End-State)

 - Järjestelmä jakaa ruuan 

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS: Lisälaite jakoi ruuat 1 minuutin sisään asetetusta ajankohdasta

FAIL: Lisälaite ei jakanut ruokia, tai jakoi ne yli minuutin ajankohdasta ohi
